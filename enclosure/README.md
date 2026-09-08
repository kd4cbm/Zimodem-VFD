# Enclosure - Hammond 1455U2201BK panel jigs

## ⚠️ Preliminary - not yet used on real hardware

**These jigs have not been printed, fitted, or test-drilled on a real
Hammond enclosure panel yet.** Positions are derived from real sourced
data (the actual Noritake VFD mechanical drawing, the real Hammond
1455U2201BK STEP-derived geometry, a standard reference drawing for the
DB9 cutout), not guesses - but "derived from real data" is not the same
as "verified against physical hardware." Treat everything here as a
first-pass draft.

**These jigs were originally developed for a sibling project (EngModem
Mini, a custom PCB built around this same firmware) and are shared here
because the physical enclosure is identical regardless of what's inside
it** - a bare ESP32-S3-DevKitC-1 wired point-to-point per
[`PIN_MAP.md`](../PIN_MAP.md) needs the same DB9, USB-C passthrough,
power input, external antenna, and status-LED panel holes as a custom
PCB build does. What's deliberately **not** included here: anything
tied to a specific PCB's internal wiring (e.g. LED-to-signal label
mapping) - see the note under LEDs below.

## Enclosure

**Hammond 1455U2201BK** - extruded aluminum, card-slot mount, black
finish. 220 x 191 x 66mm overall, max PC board size 220 x 186.48mm. Real
panel thickness (both end panels): **1.63mm**, from the manufacturer's
own STEP file bounding box.

## Tool spec

**1/8" (3.175mm) bit for both drilling and routing** - the same
physical bit does both jobs. The router bit has **no bearing**: the
non-cutting shaft rides the template edge directly, shaft diameter
equals cutting diameter, so template openings are cut to the *exact*
final dimensions with no offset compensation.

**Workflow, in order:**
1. Register the jig on the panel using the wrap-around registration
   pocket (sized to the panel's real outer edge, ~0.15mm clearance for
   a snug slip-fit).
2. Drill all guide holes in the main drill-guide jig.
3. Swap to the offset drill-guide jig (same registration, offset
   perimeter holes for the DB9/USB-C openings) - the two passes
   interleave to roughly half the effective hole spacing, so adjacent
   holes overlap and the perimeter should mostly punch free by hand with
   minimal filing.
4. Punch/break out the remaining thin webs between holes by hand.
5. Swap to the router template. With the panel still registered in the
   same pocket, run the router bit's shaft along the template's inner
   edge to smooth the already-open edge to the final line. **This is a
   light finishing pass on already-open material, not a through-cut** -
   the two-step drill-then-route sequence exists specifically so the
   router bit is never cutting through solid material while its shaft
   rides directly against the printed jig, which could otherwise
   generate enough friction heat to soften the jig itself.
6. **Round holes (LEDs, boot/reset, power switch/jack, antenna) are
   pilot-center only** - a single small guide hole marks the center,
   then drill to the real target diameter afterward with the
   appropriate bit. No perimeter/router treatment needed for these.

## Print settings

- **40-50% infill**, gyroid or cubic pattern.
- **4+ perimeter walls, 3+ solid top/bottom layers** - more important
  than infill % here. The thin webs between adjacent drill-guide holes
  are almost entirely perimeter shell, not infill lattice, and the top
  plate needs to stay flat and accurate under repeated drill pressure.
- **PLA (or PLA Pro+/PLA+) is fine for the drill guides. Use PETG for
  the router template specifically** - its higher heat-deflection temp
  (~70-80°C vs standard PLA's ~50-55°C) is cheap insurance against the
  router bit's shaft-friction heat softening the template during the
  finishing pass.
- **Hole compensation**: FDM printers reliably print round holes
  undersized. In your slicer, add positive XY hole compensation
  (+0.10-0.15mm for PETG, +0.08-0.12mm for PLA/PLA Pro+) and print a
  small test coupon with a few holes at the actual nominal diameters
  used here before committing to a full jig print.

## Jigs

### Front panel (VFD + LEDs + mounting holes)
- `jigs/front_panel_drill_guide.stl` - VFD window perimeter, LED
  pilot-centers, VFD mounting-hole pilots.
- `jigs/front_panel_drill_guide_2_offset.stl` - offset interleave pass
  for the VFD window perimeter.
- `jigs/front_panel_router_template_vfd.stl` - exact 82.80 x 11.50mm
  window opening, verified against Noritake's real CU24025ECPB-W1J
  mechanical drawing (DOC NO. 37813).

VFD mounting holes: 4x ⌀2.50mm, 113.00mm horizontal x 31.00mm vertical
spacing (center-to-center), each hole 2.50mm inset from its nearest
edge of the VFD's 125x36mm envelope. **Mounting hole diameter has an
unresolved discrepancy across sources** - 2.50mm (the drawing used for
this jig), "3.5mm dia" (an older Noritake datasheet's text note), and
2.25mm (a direct caliper measurement) - re-check with calipers on the
real part before ordering standoffs/screws. **Standoff length: 7.74mm**
(from that same older datasheet's side cross-section - the module's own
internal support legs, PCB-top-surface to housing-bottom; not a stock
length, so plan on an 8mm standoff plus a thin shim, or a printed custom
spacer).

LEDs: pilot-center only (not full perimeter) - 3mm THT LEDs with 5mm
panel-mount snap-in clips, drilled to full size afterward at the marked
centers, evenly spaced at 15.625mm pitch under the VFD window. **What
this repo's own [`PIN_MAP.md`](../PIN_MAP.md) actually wires to these 8
positions is up to your build** - GPIO10/11/12 are marked spare here
(no LED buffer/driver circuit exists in this bare-DevKitC-1 project the
way it does on the EngModem Mini's custom PCB), so there's no fixed
label/signal mapping to document for this repo. The hole positions and
sizes are still directly reusable; the labeling is your call.

### Rear panel (DB9, USB-C, power, switches, antenna)
- `jigs/rear_panel_drill_guide.stl` - DB9 + USB-C perimeters, plus
  pilot-center holes for boot, reset, power switch, power jack, and the
  external antenna connector.
- `jigs/rear_panel_drill_guide_2_offset.stl` - offset interleave pass
  for the DB9/USB-C perimeters.
- `jigs/rear_panel_router_template.stl` - both non-round openings (DB9
  window, USB-C window) in one template, single registration.

Layout (see `renders/rear_panel_layout.png` for the full dimensioned
diagram), left to right:

| Feature | Size | X position (mm, panel-local) |
|---|---|---|
| USB-C (TC005 panel-mount jack) | 10.5 x 5.2mm opening, 2x⌀2.0mm mount holes @14.5mm spacing | 30.0 |
| Reset | pilot, finish to ⌀7mm | 52.0 |
| Boot | pilot, finish to ⌀7mm | 68.0 |
| DB9 | standard DE-9 cutout | 95.5 (centered) |
| Power switch | pilot, finish to ⌀6mm | 134.0 |
| Power jack | pilot, finish to ⌀11mm | 155.0 |
| SMA/RP-SMA antenna | pilot, finish to ⌀9.5mm (3/8") | 175.0 |

All items sit on the panel's shared Y=33mm centerline. Checked against
the enclosure's real internal floor rail (a 152.4 x 4.29mm structural
rail extracted from Hammond's own STEP file, sitting along the very
bottom edge of the panel) - everything above is 27mm+ clear of it
vertically, which is what actually matters here (the rail only occupies
the bottom 4.29mm of the panel's 66mm height, so X-position relative to
it is not the real constraint). Corner mounting-screw-boss positions
were not independently extracted from the STEP file - generous edge
margins (9mm+ between adjacent features, 20mm+ at the outer edges) are
used as a conservative stand-in.

USB-C (TC005) and the DB9 cutout profile both involved real interpretive
calls reconciling ambiguous source dimensions - see this repo's own
build history/commit notes for the full trace if you need it, and
test-fit both against your actual connectors before committing to final
material.

## Renders

`renders/rear_panel_layout.png` / `renders/front_panel_layout.png` -
dimensioned 2D layout diagrams used to verify each panel's hole
positions and clearances before generating the jig STLs above - not
photos of a printed/fitted panel. The front panel's LEDs are numbered
generically (LED1-LED8, not labeled to any signal) since this repo's
`PIN_MAP.md` has no LED driver circuit to reference.
