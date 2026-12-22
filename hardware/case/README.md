# TS-Pico v3 case (proto3 and proto3.1)

Designed by **Joe VandeZande**. A 3D-printable case for the TS-Pico v3.

**It does not fit proto4**, the current board: see below.

| File | Print | What it is | Size (mm) |
|---|---|---|---|
| [`TSpico_V3_Front.stl`](TSpico_V3_Front.stl) | 1 | Front shell, over the component side | 136.0 × 60.5 × 12.6 |
| [`TSpico_V3_Back.stl`](TSpico_V3_Back.stl) | 1 | Back plate | 134.3 × 58.5 × 2.5 |
| [`TSpico_V3_Button.stl`](TSpico_V3_Button.stl) | 4 | Button cap | 4.3 × 4.3 × 10.0 |
| [`TSpico_V3_Hood.stl`](TSpico_V3_Hood.stl) | 1 | Hood with a 42 × 23 mm window, apparently for the OLED module on J3 | 59.3 × 58.3 × 7.5 |

## Which board it fits

| Board | Fits? | Why |
|---|---|---|
| proto3, proto3.1 | Yes | The four screw holes, the 2 × 2 button block and the USB-C opening on the left line up. |
| proto1, proto2 | No | The four buttons are in one row, and the DE-9 is 11 mm higher. |
| proto4 | No | USB-C is on the right edge, and the top-left screw hole (H1) is at (18, 5) mm, not (5, 5). |

This was checked by comparing measurements of the STL files with the board files, not with a
test print.

## Licence

CERN-OHL-S-2.0, like the board: see [LICENSE](../../LICENSE).
