# Henry Utility Board Stack-Up and Layout Setup

The imported Henry Utility board is already a four-copper-layer, 1.6 mm KiCad
board.  This document fixes the intended layer roles before the LiPo, power,
and motor circuit is placed.  It is a layout contract, not a fabrication
release: confirm the final copper weights, dielectric stack-up, and minimum
features with the selected fabricator before releasing Gerbers.

## Four-layer allocation

| Layer | Intended role | Routing rules |
| --- | --- | --- |
| `F.Cu` (L1) | Components, short regulator loops, TB6612FNG, motor-current paths | Keep `BAT+`, `SYS_RAW`, `VMOTOR`, and motor outputs short and wide. Place their local capacitors on this layer beside the relevant pins. |
| `In1.Cu` (L2) | Continuous system ground plane | No splits. Keep this plane intact below the buck-boost, 5 V converter, TB6612FNG, and their decoupling capacitors. |
| `In2.Cu` (L3) | Partitioned power distribution | Use separate pours or wide routes for `V5P0`, `SYS_RAW`, `V3P3`, and `VMOTOR`; do not route ordinary signals here. Keep `VMOTOR` separate from logic rails. |
| `B.Cu` (L4) | VOL00/VOL01-facing connector escape, low-current signals, secondary ground fill | Put the baseboard-facing headers here where mechanics permit. Do not carry motor current through a long bottom-layer detour. |

The target construction is nominal 1.6 mm FR-4, with 1 oz outer copper and
at least 0.5 oz inner copper.  That is a planning assumption only; replace it
with the fabricator's offered stack-up in **Board Setup → Stackup** before
layout approval.

## Power placement order

1. Put the LiPo connector, protection/fuse position, and BQ24074 at one board
   edge. Keep the `IN`, `BAT`, and `SYS_RAW` capacitor loops compact.
2. Put the 3.3 V buck-boost immediately beside its inductor and input/output
   capacitors. Keep its switching node local; do not pour it across the board.
3. Put the battery-mode 5 V regulator/mux close to the `V5P0` entry point and
   its capacitors. Its exact part remains pending the VOL01 load budget.
4. Put the TB6612FNG beside the two on-board motor headers, with its `VMOTOR`
   decoupling and bulk capacitance adjacent to the driver.
5. Put the two level translators on the logic-facing side, between the VOL00
   connector and TB6612FNG. Keep the 1.8 V and 3.3 V domains visibly separate.

Keep battery and motor-current loops away from the J1 logic/power interface.
Join return paths through the continuous L2 ground plane, with a dense local
ground-via field at each switching regulator and the motor driver.

## Provisional KiCad net classes

The project defines these routing classes.  They are conservative starting
values, not verified current ratings.  Recalculate them once the cell,
motor-stall current, VOL01 5 V requirement, and chosen fabricator copper
weights are known.

| Class | Width / clearance | Applies to |
| --- | --- | --- |
| `LOGIC` | 0.20 / 0.20 mm | GPIO, control, status, and translator signals |
| `POWER_3V3` | 0.50 / 0.25 mm | `V3P3`, `V3P3_LOCAL`, `V3P3_J1` |
| `POWER_5V` | 0.75 / 0.25 mm | `V5P0`, `V5P0_IN`, `SYS_RAW` |
| `BATTERY` | 1.00 / 0.30 mm | `BAT+`, `VMOTOR` |
| `MOTOR` | 1.00 / 0.30 mm | `MOUTH_M1`, `MOUTH_M2`, `EYES_M1`, `EYES_M2` |

The class assignments intentionally use named-net patterns that match the
first schematic proposal.  Assign the actual net names during schematic
capture; do not rely on a class name alone to establish a safe current path.

## Layout gates

- Do not use a split ground plane or route a signal across an L2 gap.
- Keep all regulator input and output capacitors in the same local power loop
  as their IC pins, with direct ground vias into L2.
- Keep `VMOTOR` and motor outputs out of the VOL00 connector escape area.
- Fit J3/J4 as vertical on-board 2.54 mm headers, with pin 1 and motor name
  marked in silkscreen.
- The 3.3 V feed to VOL01 `J1` pin 3 must include the selected reverse-current
  blocking implementation; do not merge it directly with an unknown external
  3.3 V rail.
- Before fabrication, run ERC and DRC in KiCad and record the clean results,
  then validate regulator heat/current capacity against measured motor stall
  and VOL01/VOL00 loads.
