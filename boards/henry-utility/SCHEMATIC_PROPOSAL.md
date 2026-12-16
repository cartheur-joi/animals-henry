# Henry Utility Rev A — starting schematic proposal

**Status:** proposed first capture for KiCad.  It defines connectivity and
safe starting values, not a released BOM or a board safe to connect to a cell.

Use three hierarchical sheets: `POWER`, `MOTOR`, and `INTERFACE`.  The net
labels below are the contract between them.

## 1. POWER sheet

### J1 rail completion on the VOL01-based power board

Modify the VOL01-side J1 connector so all four pins are driven before the
normal, pin-for-pin cable reaches VOL00:

| VOL01 J1 pin | Net | Source |
| --- | --- | --- |
| 1 | `GND` | Common system return. |
| 2 | `V1P8` | Existing VOL01 1.8 V buck output. |
| 3 | `V3P3_J1` | Henry 3.3 V regulator through reverse-current blocking. |
| 4 | `V5P0` | Selected protected 5 V source. |

`V3P3_J1` and `V3P3_LOCAL` may be joined only after the reverse-current design
has been selected.  Do not connect an external 3.3 V source directly to this
net.  Add test points `TP_V5P0`, `TP_V1P8`, `TP_V3P3`, and `TP_GND` at J1.

### LiPo charge and system path

| Ref. | Part / starting value | Connections | Notes |
| --- | --- | --- | --- |
| J2 | Keyed 3-pin LiPo connector | 1=`BAT+`, 2=`GND`, 3=`BAT_NTC` | Use a protected 1S cell with a 10 kOhm NTC; a two-pin cell requires a separate validated protection and temperature strategy. |
| F1 | Input fuse, **TBD** | `V5P0_IN` to `CHG_IN` | Size from the confirmed upstream 5 V capability. |
| D1 | 5 V TVS, **TBD** | `CHG_IN` to `GND` | Select after the physical external-power connector is known. |
| U1 | BQ24074RGT | `IN=CHG_IN`; `BAT=BAT+`; `OUT=SYS_RAW`; `VSS=GND` | Keep its exposed pad and VSS on ground copper as required by the data sheet. |
| C1 | 1 uF, X7R | `CHG_IN` to `GND`, at U1 `IN` | Datasheet starting value; do not increase blindly if the source is USB-compliance constrained. |
| C2 | 10 uF, X7R, 6.3 V minimum | `BAT+` to `GND`, at U1 `BAT` | The data sheet permits 4.7–47 uF; start with 10 uF. |
| C3 | 10 uF, X7R, 6.3 V minimum | `SYS_RAW` to `GND`, at U1 `OUT` | The data sheet permits 4.7–47 uF; start with 10 uF. |
| R1 | 1.78 kOhm, 1% | U1 `ISET` to `GND` | Provisional 500 mA fast-charge setting (`890 AOhm / 0.5 A`). |
| R2 | 3.09 kOhm, 1% | U1 `ILIM` to `GND` | Provisional 500 mA input limit (`1550 AOhm / 0.5 A`); change only after the 5 V source is rated. |
| R3 | 3.00 kOhm, 1% | U1 `ITERM` to `GND` | Provisional 50 mA termination current with R1; verify against the chosen cell maker's termination requirement. |
| R4 | 46.4 kOhm, 1% | U1 `TMR` to `GND` | 6.25-hour timer starting value. |
| U1 `TS` | Direct | `BAT_NTC` | Use the cell's 10 kOhm NTC. Do not replace it by a fixed resistor on a battery-powered release. |
| U1 `CE` | Direct | `GND` | Charge enabled. |
| U1 `EN1` | Direct | `GND` | Selects programmable input limit with `EN2` high. |
| U1 `EN2` | 100 kOhm pull-up | `SYS_RAW` | Selects programmable input limit; confirm logic-level sequencing in ERC review. |
| U1 `CHG`, `PGOOD` | 10 kOhm pull-ups, optional LEDs | Pull to `SYS_RAW`; named `CHG_N`, `PGOOD_N` | Open-drain status signals; expose as test points, not a runtime dependency. |

`SYS_RAW` is the BQ24074 `OUT` rail: approximately 4.4 V from a valid input
and battery-backed when input is absent.  It is the input to the regulated 3.3
V branch, not a direct logic rail.

### 3.3 V rail to VOL00 J1 pin 3

| Ref. | Part / starting value | Connections | Notes |
| --- | --- | --- | --- |
| U2 | TPS63031DSK | `VIN`/`VINA=SYS_RAW`; `VOUT=V3P3_LOCAL`; `FB=VOUT`; `EN=SYS_RAW`; `PS/SYNC=GND`; `GND`/`PGND=GND` | Fixed 3.3 V option.  Its available current must be compared with measured VOL00 plus peripheral load before release. |
| L1 | 1.5 uH shielded power inductor, saturation current **TBD** | U2 `L1` to `L2` | Start from the data-sheet application footprint; select saturation current with at least 20% margin over calculated peak current. |
| C4 | 10 uF, X7R, 6.3 V minimum | `SYS_RAW` to `GND`, at U2 | Input bulk. |
| C5 | 100 nF, X7R | U2 `VINA` to `GND` | Bypass. |
| C6, C7 | 10 uF, X7R, 6.3 V minimum each | `V3P3_LOCAL` to `GND`, at U2 | Output bulk. |
| U3 | Reverse-current-blocking load switch / ideal-diode stage, **TBD** | `V3P3_LOCAL` to `V3P3_J1` | Required if `V3P3_J1` can ever be driven by another source.  If it cannot, populate a 0-Ohm link here only after review. |

This regulator's output and the VOL01/VOL00 ground must be common.  Its load
budget must include VOL00 `V3P3`, the translators, TB6612 `VCC`, and every
planned peripheral, with startup/transient margin.

### 5 V battery operation

Place a distinct `U4` 5 V boost regulator and `U5` source-selection/reverse
current stage as **TBD blocks** between `SYS_RAW` and `V5P0`.  Their current
rating cannot be selected until the VOL01 `V5P0` load is measured.  Keep the
external charge input net (`CHG_IN`) separate from `V5P0`; no path may backfeed
the charger input.

### Motor battery branch

`BAT+ -> F2 -> Q1/load-switch -> VMOTOR`.  Leave F2 and Q1 as **TBD** until
the two motors' combined stall current and battery discharge rating are
measured.  Add `TP_BAT`, `TP_VMOTOR`, and a `VMOTOR_EN` control/test point.

## 2. MOTOR sheet

| Ref. | Starting connections |
| --- | --- |
| U10 TB6612FNG | `VCC=V3P3_LOCAL`; all `VM1/VM2/VM3=VMOTOR`; all `PGND1/PGND2` and `GND=GND`.  Tie each duplicated output pin pair together: `AO1` pins 1/2, `AO2` pins 5/6, `BO1` pins 11/12, and `BO2` pins 7/8. |
| C10 | 100 nF X7R from U10 `VCC` to `GND`, at the pins. |
| C11 | 10 uF X7R from U10 `VCC` to `GND`, at the pins. |
| C12 | 100 nF X7R from `VMOTOR` to `PGND`, at U10. |
| C13 | 10 uF X7R from `VMOTOR` to `PGND`, at U10. |
| C14 | 100 uF low-ESR bulk, DNP initially | `VMOTOR` to `PGND`, close to U10.  Populate after motor transient measurement. |
| J3 | On-board `PinHeader_1x02_P2.54mm_Vertical` mouth header | 1=`MOUTH_M1`/`AO1`, 2=`MOUTH_M2`/`AO2`. |
| J4 | On-board `PinHeader_1x02_P2.54mm_Vertical` eyes header | 1=`EYES_M1`/`BO1`, 2=`EYES_M2`/`BO2`. |
| R10–R14 | 100 kOhm | One pull-down each on `MOUTH_IN1_3V3`, `MOUTH_IN2_3V3`, `EYES_IN1_3V3`, `EYES_IN2_3V3`, and `TB_STBY_3V3`. |
| R15, R16 | 0 Ohm option links | `V3P3_LOCAL` to `PWMA` and `PWMB`; do not leave PWM pins floating. |

The TB6612FNG data sheet's nominal 1 A output rating applies at motor supply
voltage at or above 4.5 V; its lower-voltage operating table is more limited.
The existing Henry/Fred profile is useful behavioral evidence, but the final
fuse, bridge thermal area, and pulse limits still require measured current.

J3 and J4 are deliberately on-board 2.54 mm through-hole headers, not edge
connectors.  Place them where the existing motor jumpers can reach without
pulling across the board edge, mark pin 1 and the motor name on silkscreen, and
keep their high-current traces short to U10.  The header pin order is a first
pass; confirm motor direction against the established controller wiring before
fabrication.

## 3. INTERFACE sheet

Use six as-yet-unassigned VOL00 1.8 V GPIO nets:

`GPIO_MOUTH_IN1_1V8`, `GPIO_MOUTH_IN2_1V8`, `GPIO_EYES_IN1_1V8`,
`GPIO_EYES_IN2_1V8`, `GPIO_STBY_1V8`, and `MOTOR_OE_N`.

| Ref. | Starting connections |
| --- | --- |
| U20 SN74AVC4T245 | `VCCA=V1P8`, `VCCB=V3P3_LOCAL`; use both two-bit banks for the four direction signals. Tie `1DIR` and `2DIR` high to `V1P8` for A-to-B translation; tie both OEs to `MOTOR_OE_N`. |
| U21 SN74AVC4T245 | Same supplies; use one two-bit bank for `GPIO_STBY_1V8` to `TB_STBY_3V3`; reserve the other bank. Tie direction high and OE to `MOTOR_OE_N`. |
| R20 | 100 kOhm | `MOTOR_OE_N` to `V1P8`, disabling all translators by default. |
| R21–R26 | 100 kOhm | Pull the six 1.8 V controller-side inputs low, so no translator input floats before VOL00 configures its GPIO. |
| C20–C23 | 100 nF X7R | One at each translator supply rail pair, placed at the IC. |

On this translator, high `DIR` and low `OE` send A-port data to B-port data.
`MOTOR_OE_N` must remain high until the polyForth safety/watchdog primitive has
started; `TB_STBY_3V3` must remain low except during an authorised pulse.

## Capture order and ERC rules

1. Create `POWER` and wire its J1 pin-3 `V3P3_J1` addition before routing any
   VOL00 cable.
2. Add U1/U2 with the values above and label all rails; do not populate U3–U5,
   F1, F2, or Q1 until their ratings are approved.
3. Add U10 and the two motor connectors, but retain the old wiring images as
   the polarity source of truth.
4. Add U20/U21 and no-connect markers on unused translator channels.
5. ERC must report no floating TB6612 inputs, translator control pins, charger
   configuration pins, or J1 pin 3.  DRC and thermal/current review are
   required before any fabrication output.

The detailed source documents are indexed in [../../datasheets/README.md](../../datasheets/README.md).
