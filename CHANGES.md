# Changes from upstream Zimodem

This is a fork of Bo Zimmerman's [Zimodem](http://www.zimmers.net) (see `NOTICE`),
targeting the ESP32-S3-16R8 DevKitC-1 specifically, with a 24x2 character VFD status
display added. This document describes every functional change from upstream, based
on a direct diff against the upstream source tree.

## New: 24x2 character VFD status display

Entirely new files, `vfd.h` / `vfd.ino`. Drives a Noritake CU24025ECPB-W1J (24x2)
VFD directly over its 4-bit parallel bus - no I2C bridge, no second microcontroller.
See `PIN_MAP.md` for wiring.

- **Splash screen** on boot: "Zimodem", firmware version. Re-sent periodically for a
  short window after boot, since a VFD controller that isn't fully awake yet can lose
  a one-shot write.
- **Top row**: WiFi status ("No WiFi"), or IP address + "Ready" when idle, or the
  current/destination host address while connected - alternates between pages,
  scrolling if a hostname is too long to fit.
- **Bottom row**: `TX`/`RX` activity indicators (custom arrow glyphs, held briefly
  after each byte so brief activity is visible), an `Sd` indicator (2 columns,
  reserved whether or not shown) when the SD shell is available, the current baud
  rate (abbreviated above 9600, e.g. "115.2k"), and the current flow control mode
  ("RTS/CTS", "XON/XOFF", or "NONE"), right-aligned.
- **Brightness control**: `AT$VFDB=<0-4>` - 0 blanks the display (and powers down the
  VFD's internal converter, a real power saving, not just a dark screen), 1-4 select
  25/50/75/100% brightness. The hardware only has 4 real brightness levels, so this
  maps 1:1 rather than approximating a finer scale.

The flow control field required a genuine architectural fix, not just wiring up a
read: `ZSerial::flowControlType` was a plain per-instance member, but each mode
(`ZCommand`, `ZStream`, `ZConfigMode`, etc.) keeps its own separate `ZSerial`
instance. An AT command like `ATF0`/`AT&K3`, issued in command mode, updated
`ZCommand`'s own copy - but the display read `ZStream`'s copy (`streamMode`), which
is only otherwise touched on connect, from that connection's own remembered
preference. The physical UART itself was always being reconfigured correctly
(`uart_set_hw_flow_ctrl()` doesn't care which `ZSerial` instance calls it) - only the
display's copy of the setting was stale. Fixed by making `flowControlType` a `static`
member of `ZSerial`, shared across every instance, matching how `baudRate` already
works as a single global (`serout.h`, `serout.ino`).

The VFD status line only ever distinguished "RTS/CTS" from "NONE" at first - a
missing "XON/XOFF" label meant that mode silently displayed as "NONE" too. Added.

## Fixed: hardware RTS/CTS flow control silently hung TX

Two independent bugs in `zimodem.ino`, both required to reproduce: enabling hardware
RTS/CTS flow control (`AT&K3`/`ATF0`) caused all further serial output to be silently
and permanently withheld - the command's own echo transmitted, but its `OK` never
arrived, and every command after it was silent too, with no software recovery.

1. **`pinSupport[]` never marked the CTS pin as supported.** The setup loop that
   marks which GPIOs are registered had a gap between two disjoint ranges
   (`5..17` and `19..21`) that happened to exclude GPIO18 - this board's default CTS
   pin - for its entire life. `ZSerial::setFlowControlType()` gates the actual
   `uart_set_pin()` CTS registration behind this check, so the CTS pin was never
   wired into the UART peripheral at the driver level, even though hardware flow
   control was still unconditionally enabled with no valid CTS input. Fixed with a
   single contiguous range.

2. **Unclamped `dequeSize` made the TX throttle a silent no-op at common baud
   rates.** `dequeSize` controls how many bytes `serialOutDeque()` releases from the
   software output buffer into the hardware TX ring per pass. The formula
   (`1+(baud/380)`) isn't clamped against the hardware ring's actual size
   (`SER_BUFSIZE`, 127 usable bytes) - at 115200 baud it evaluates to 304, larger
   than the buffer could ever report as "used," making the throttle condition
   permanently false. Once bug #1 was fixed and flow control genuinely started
   applying backpressure, this became actively harmful rather than a no-op:
   `serialOutDeque()` would drain the entire pending output buffer in one pass the
   moment flow control released, rather than trickling it, producing jumbled,
   misaligned multi-response output. Fixed with `calcDequeSize()`, which clamps the
   formula's result to `SER_BUFSIZE-1`.

Verified against real hardware across the full baud range Zimodem offers (300 through
921600), both directions (ESP32-to-DTE via RTS, DTE-to-ESP32 via CTS backpressure).

## Fixed: SD shell status could be wrong if the card wasn't ready yet at cold boot

`initSDShell()` runs very early in `setup()`, before anything else gives a
cold-booted SD card time to settle on the SPI bus. Added up to 5 retries, 50ms apart.

## Fixed: a connection you `+++`'d away from could interrupt command mode

`ZCommand::sendNextPacket()`'s condition for announcing buffered incoming data from a
non-foreground connection didn't exclude the connection you're actively `+++`'d away
from (`current`) - now it stays silent until you explicitly `ATO` back to it or `ATH`
it, matching how a real Hayes dialup modem behaves: it doesn't announce data from a
call you've stepped away from, it just waits quietly. `NO CARRIER` still fires
normally if that connection drops while you're away from it.

## ESP32-S3-16R8 DevKitC-1 pin map

The upstream `ARDUINO_ESP32S3_DEV` pin block existed but needed real hardware
verification and several corrections for this specific module (N16R8, octal PSRAM).
See `PIN_MAP.md` for the full current pin table and rationale. Notable corrections
from the original block:

- `DSR` moved from GPIO9 to GPIO7, closing a gap in an otherwise-contiguous run.
- SD card moved off the ESP32-S3 core's *default* SPI pins onto dedicated ones
  (CS=GPIO13, MOSI=GPIO14, MISO=GPIO1, SCK=GPIO2), requiring an explicit `SPIClass`
  instance rather than the bare `SD.begin(cs)` call upstream used.
- The onboard addressable RGB LED (GPIO38) is explicitly cleared to off at boot -
  it holds whatever it last received indefinitely, it doesn't reset itself just
  because the pin goes idle otherwise.

## Minor

- A commented-out debug line was removed from `ZSerial::isSerialCancelled()`
  (`serout.ino`) - dead code, no behavior change.
- A `Serial.begin(115200)` call was added in `setup()` as a standing diagnostic hook -
  this board's `DBSerial` (UART0) pins don't reach the USB port, so native
  `Serial` (USB-CDC) is the only way to get debug output out of this specific board
  without an external UART bridge.
