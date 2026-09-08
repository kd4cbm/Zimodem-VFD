# Zimodem VFD

A fork of Bo Zimmerman's [Zimodem](http://www.zimmers.net) targeting the
ESP32-S3-16R8 DevKitC-1, adding a 24x2 character VFD status display.

Zimodem provides an API for communication between a serial terminal and an ESP32,
simulating the old-style Hayes "AT" command set so the board appears to the terminal
as a Hayes modem. AT commands connect it to a wireless access point and from there to
one or more managed internet connections. It also includes a streaming serial
"telnet" mode and server/port listener capabilities. See `NOTICE` and `LICENSE` for
attribution and license terms - this fork is distributed under the same Apache 2.0
license as upstream.

For everything changed relative to upstream Zimodem, see [`CHANGES.md`](CHANGES.md).
For GPIO wiring specific to this board, see [`PIN_MAP.md`](PIN_MAP.md).

## What's added: 24x2 VFD status display

- **Top row**: WiFi status, IP address when idle ("Ready"), or the current/destination
  host while connected.
- **Bottom row**: TX/RX activity indicators, an `Sd` indicator when the SD shell is
  available, current baud rate, and current flow control mode (RTS/CTS, XON/XOFF, or
  NONE).
- **Brightness control**: `AT$VFDB=<level>`
  - `0` - display off (also powers down the VFD's internal converter - a real power
    saving, not just a dark screen)
  - `1` - 25%
  - `2` - 50%
  - `3` - 75%
  - `4` - 100% (default)

## Building

Built with `arduino-cli` against the ESP32 Arduino core, targeting
`esp32:esp32:esp32s3`. Recommended board options:

```
FlashSize=16M,PSRAM=opi,PartitionScheme=default_8MB,CDCOnBoot=cdc
```

`CDCOnBoot=cdc` is required for this board specifically - its `DBSerial` (UART0)
debug pins don't reach the USB port, so native USB-CDC (`Serial`) is the only debug
output path without an external UART bridge.

```bash
arduino-cli compile --fqbn esp32:esp32:esp32s3:FlashSize=16M,PSRAM=opi,PartitionScheme=default_8MB,CDCOnBoot=cdc zimodem
arduino-cli upload -p <PORT> --fqbn esp32:esp32:esp32s3:FlashSize=16M,PSRAM=opi,PartitionScheme=default_8MB,CDCOnBoot=cdc zimodem
```

Before building, review the `#define`s near the top of `zimodem/zimodem.ino` -
particularly `INCLUDE_SD_SHELL`, `INCLUDE_VFD`, `DEFAULT_BAUD_RATE`, and the
`DEFAULT_PIN_*` assignments - to match your hardware. `INCLUDE_VFD` only takes effect
on the `ARDUINO_ESP32S3_DEV` pin block; see `PIN_MAP.md` for the full wiring this
fork expects.

## Using

On first boot (or after a factory reset), the modem sets a baud rate of 1200 and
displays `INITIALIZED` to indicate no previous WiFi configuration was found. Once the
terminal displays `READY`, it's ready for commands.

- **`AT+CONFIG`** - the first command you'll likely want; connects to a wireless
  router and sets flow control and other command-mode settings.
- **Baud rate** - `ATB9600` (or any supported rate) changes it; reconnect your
  terminal at the new rate, then `AT&W` to persist it across restarts. This fork has
  been verified reliable across the full 300-921600 baud range with hardware RTS/CTS
  flow control engaged.
- **Flow control** - `AT&K3` or `ATF0` for RTS/CTS, `AT&K4`/`AT&K5` or `ATF1` for
  XON/XOFF, `AT&K0` or `ATF4` to disable. Reflected live on the VFD status line.
- **`AT+SHELL`** - with an SD card present (see `PIN_MAP.md` for wiring), gives a
  shell command prompt; `?` lists shell commands.
- **`AT+PING`** - `AT+PING"google.com"` checks WiFi connectivity and DNS resolution.
- **`AT+PRINT`** - `AT+PRINT?:<host>:<port>/<path>` prints to a CUPS/IPP printer,
  where `?` is `A`)scii, `P`)etscii, or `R`)aw.
- **`AT+IRC`** - enter a nickname and IRC host as a phone-book entry, then `/join`
  channels, chat, or `/quit`.
- **Linefeeds** - if your terminal doesn't need linefeeds (e.g. a C64), `ATR0` for
  carriage-return-only mode, then `AT&W` to persist it.

## Enclosure

[`enclosure/`](enclosure/) - 3D-printable drill and router-template jigs
for mounting this build in a Hammond 1455U2201BK case: VFD window, status
LEDs, VFD mounting holes on the front panel; DB9, USB-C, power jack/switch,
boot/reset, and an external antenna connector on the rear panel. See its
own [README](enclosure/README.md) for the preliminary-hardware disclaimer,
print settings, and full hole-position table - **not yet printed or fitted
to real hardware**.
