# Standoffs

3D-printable mounts for each board: a 4 mm base with four 6 mm posts at the board's M3 holes, so the
board sits 6 mm above the base and no solder joint can touch what it is mounted on. Stick the base down
with 1" hook-and-loop tape, or screw it down through the two slots.

| Board | Files | Base |
|---|---|---|
| [Distribution](../PCB/distribution) | [`distribution-standoff.stl`](distribution-standoff.stl), [`.step`](distribution-standoff.step) | 45.5 x 37 mm |
| [Distribution, inline](../PCB/distribution-inline) | [`distribution-inline-standoff.stl`](distribution-inline-standoff.stl), [`.step`](distribution-inline-standoff.step) | 65.5 x 24 mm (trim the 1" tape to fit) |
| [Regulator](../PCB/regulator) | [`regulator-standoff.stl`](regulator-standoff.stl), [`.step`](regulator-standoff.step) | 55.5 x 46 mm |

[`standoffs.f3d`](standoffs.f3d) is the Fusion source for all three (one body each). Every dimension
is a user parameter (Modify > Change Parameters), and all three bodies follow it.

## Hardware

| Qty per board | Item | Notes |
|---|---|---|
| 4 | M3 x 8 or M3 x 10 self-tapping screw, pan head | Board to posts. 2.5 mm pilot holes, 9 mm deep |
| 2 | M3 or #4 pan head screw | Optional: base to the droid through the 3.5 x 10 mm slots. Screw the base down before fitting the board |
| — | 1" (25 mm) hook-and-loop tape | Optional, instead of screws |

## Design notes

- **Clearance.** The posts are 6 mm tall. The longest things under the boards are the WAGO terminal
  pins (3.6 mm long in total) and, on the regulator, the Pololu module's M2 screws and nuts.
- **Posts** are 7 mm in diameter, inside the boards' 8 mm copper keep-outs, with a 1.5 mm fillet at the
  base.
- **Slots** sit in areas with no solder joints above them: the screw heads clear the WAGO pins, C1's
  leads and the M2 nuts.
- **Regulator M2 pockets.** The base has three 6 mm, 2 mm deep pockets under the module's M2 screws
  (H5-H7), so an M2 x 20 screw has room as well as the M2 x 16.

## Printing

Print each one flat on its base, posts up. The STLs keep their position from the Fusion layout, so
center them in the slicer. If the self-tapping screws are too tight or too loose in your material, change
`pilot_d` (2.5 mm) and re-export.
