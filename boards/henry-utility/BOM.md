# Henry Utility Rev A — Engineering BOM

**Status:** procurement-planning BOM.  It expresses the first schematic
proposal; it is not approved for purchase or fabrication.  Entries labelled
**TBD** are intentionally not selected because doing so requires measured
motor-stall, cell-discharge, and VOL01 5 V-load data.

All passives should be X7R (or better where noted), use voltage ratings with
adequate margin, and be sized to their selected footprints during KiCad
capture.  Do not silently substitute a two-pin LiPo connection for the listed
NTC-equipped battery arrangement.

## Selected active devices

| Qty | Ref. | Manufacturer part | Function | State |
| ---: | --- | --- | --- | --- |
| 1 | U1 | Texas Instruments `BQ24074RGT` | 1-cell LiPo charger and power-path manager | Baseline selected |
| 1 | U2 | Texas Instruments `TPS63031DSK` | Fixed 3.3 V buck-boost regulator | Baseline selected |
| 2 | U3, U4 | Texas Instruments `SN74AVC4T245PWR` | 1.8 V-to-3.3 V direction-controlled translators | Baseline selected |
| 1 | U5 | Toshiba `TB6612FNG,EL` | Dual motor bridge | Baseline selected |

The exact package suffix must be checked against the KiCad footprint and
assembly process before purchasing.  The reference data sheets are indexed in
[../../datasheets/README.md](../../datasheets/README.md).

## Connectors and test access

| Qty | Ref. | Part / footprint | Function | State |
| ---: | --- | --- | --- | --- |
| 1 | J1 | Existing VOL01/VOL00 four-pin J1 interface | `GND`, `V1P8`, `V3P3_J1`, `V5P0` cable interface | Existing base interface |
| 1 | J2 | Keyed 3-pin 1S LiPo connector, 2.54 mm or locked equivalent | `BAT+`, `GND`, 10 kOhm `BAT_NTC` | Select to match cell harness |
| 1 | J3 | `PinHeader_1x02_P2.54mm_Vertical` | Mouth motor: `MOUTH_M1`, `MOUTH_M2` | Baseline selected |
| 1 | J4 | `PinHeader_1x02_P2.54mm_Vertical` | Eyes motor: `EYES_M1`, `EYES_M2` | Baseline selected |
| 5 | TP_V5P0, TP_V1P8, TP_V3P3, TP_GND, TP_BAT | 1 mm or 1.27 mm loop/pad test points | Rail measurement | Baseline selected |
| 1 | TP_VMOTOR | 1 mm or 1.27 mm loop/pad test point | Motor supply measurement | Baseline selected |
| 1 | TP_VMOTOR_EN | 1 mm or 1.27 mm loop/pad test point | Motor-power enable measurement/control | Baseline selected |

## Baseline passives

| Qty | Ref. | Value / minimum rating | Purpose | State |
| ---: | --- | --- | --- | --- |
| 1 | L1 | 1.5 uH shielded power inductor, saturation current TBD | TPS63031 energy-storage inductor | Footprint/value selected; current rating TBD |
| 1 | C1 | 1 uF, X7R | BQ24074 input bypass | Baseline selected |
| 2 | C2, C3 | 10 uF, X7R, ≥6.3 V | BQ24074 BAT and OUT bypass | Baseline selected |
| 1 | C4 | 10 uF, X7R, ≥6.3 V | TPS63031 input bulk | Baseline selected |
| 1 | C5 | 100 nF, X7R | TPS63031 VINA bypass | Baseline selected |
| 2 | C6, C7 | 10 uF, X7R, ≥6.3 V | TPS63031 output bulk | Baseline selected |
| 1 | C10 | 100 nF, X7R | TB6612 `VCC` bypass | Baseline selected |
| 1 | C11 | 10 uF, X7R, ≥6.3 V | TB6612 `VCC` bulk | Baseline selected |
| 1 | C12 | 100 nF, X7R | TB6612 `VMOTOR` bypass | Baseline selected |
| 1 | C13 | 10 uF, X7R, ≥6.3 V | TB6612 `VMOTOR` bulk | Baseline selected |
| 1 | C14 | 100 uF low-ESR, voltage TBD | TB6612 motor-transient bulk | DNP pending test |
| 4 | C20–C23 | 100 nF, X7R | Translator supply decoupling | Baseline selected |
| 1 | R1 | 1.78 kOhm, 1% | 500 mA provisional BQ24074 fast-charge setting | Verify against cell |
| 1 | R2 | 3.09 kOhm, 1% | 500 mA provisional BQ24074 programmable input limit | Verify upstream 5 V rating |
| 1 | R3 | 3.00 kOhm, 1% | BQ24074 termination-current setting | Verify against cell |
| 1 | R4 | 46.4 kOhm, 1% | BQ24074 6.25-hour timer setting | Baseline selected |
| 1 | R5 | 100 kOhm | BQ24074 `EN2` pull-up | Baseline selected |
| 2 | R6, R7 | 10 kOhm | `CHG_N` and `PGOOD_N` pull-ups | Optional status / test access |
| 5 | R10–R14 | 100 kOhm | TB6612 direction and `STBY` pull-downs | Baseline selected |
| 2 | R15, R16 | 0 Ohm | Fixed PWM-high option links | Baseline selected |
| 1 | R20 | 100 kOhm | Translator `OE` pull-up; disables outputs by default | Baseline selected |
| 6 | R21–R26 | 100 kOhm | VOL00-side GPIO pull-downs | Baseline selected |

## Intentionally unselected power and protection parts

| Qty | Ref. | Required function | Selection gate |
| ---: | --- | --- | --- |
| 1 | F1 | Charge-input fuse or eFuse | Confirm physical 5 V input and its available current. |
| 1 | D1 | Charge-input TVS | Confirm connector/cable and transient environment. |
| 1 | 3.3 V reverse-current block | From `V3P3_LOCAL` to `V3P3_J1` | Define whether another 3.3 V source can ever drive J1 pin 3. |
| 1 | 5 V boost converter | `SYS_RAW` to 5 V | Measure the maximum VOL01 `V5P0` demand, including startup. |
| 1 | 5 V source mux / reverse-current block | Isolate charge input and 5 V output | Ensure charge input cannot be back-powered in battery operation. |
| 1 | F2 | Motor-branch fuse or resettable protection | Measure combined motor stall and cell pulse-current capability. |
| 1 | Q1 | `BAT+` to `VMOTOR` load switch / MOSFET stage | Select after F2 and measured motor inrush are known. |

## Release blockers

1. Measure the Henry/Fred motors: nominal, combined stall, startup surge, and
   bridge temperature at the actual battery voltage.
2. Measure VOL01 `V5P0`, VOL00 `V3P3`, and `V1P8` rail loads at startup and
   peak operation.
3. Choose a protected 1S cell whose continuous and pulse discharge ratings
   exceed the measured system demand; obtain its NTC/harness specification.
4. Select U3–U5, F1–F2, Q1, L1 current rating, and C14 voltage/ripple rating.
5. Add manufacturer/orderable part numbers, package footprints, and approved
   alternates to the KiCad symbols, then export the assembly BOM from KiCad.

## Minimum population — battery-powered motor board

This is the minimum functional population for a Henry board that charges a
1-cell LiPo, generates 3.3 V, supplies VOL01/VOL00 through J1, and operates
both motors.  It is deliberately more complete than a bare bench-power bring-up.

| Population | References / function | Requirement |
| --- | --- | --- |
| **Mandatory** | J1, J2, J3, J4 | The baseboard/power interface, NTC-equipped battery connector, and both on-board motor headers. |
| **Mandatory** | U1, C1–C3, R1–R5 | BQ24074 charger and its input, battery, output, charge-current, input-limit, termination, timer, and `EN2` network. |
| **Mandatory** | U2, L1, C4–C7 | 3.3 V buck-boost converter and every data-sheet-required external part. |
| **Mandatory function; selected part pending** | 3.3 V reverse-current block | `V3P3_LOCAL` to `V3P3_J1`; must be fitted unless review proves J1 pin 3 can never be back-driven. A 0 Ohm link is not the default production choice. |
| **Mandatory function; selected parts pending** | 5 V boost and source-mux block | Must provide battery-mode `V5P0` and prevent back-powering `CHG_IN`. The component choices wait on measured VOL01 5 V demand. |
| **Mandatory function; selected parts pending** | F1, D1 | Input over-current/transient protection for the actual external 5 V connection. |
| **Mandatory function; selected parts pending** | F2, Q1 | Protected/switched `BAT+` to `VMOTOR` path, rated from measured combined motor stall and cell capability. |
| **Mandatory** | U5, C10–C13, R10–R16 | TB6612FNG, its logic/motor decoupling, direction/standby safe-state pull-downs, and fixed PWM option links. |
| **Mandatory** | U3, U4, C20–C23, R20–R26 | Both level translators, their decoupling, output-disable pull-up, and controller-side safe-state pull-downs. |
| **Mandatory** | `TP_V5P0`, `TP_V1P8`, `TP_V3P3`, `TP_GND`, `TP_BAT`, `TP_VMOTOR`, `TP_VMOTOR_EN` | Board validation and safe commissioning test access. |

No component whose selection is still pending may be omitted from a production
board. “Pending” means its electrical role is mandatory but the exact rated
part cannot responsibly be chosen before the listed measurements.

## Optional and DNP population

| References / function | Population status | Rationale |
| --- | --- | --- |
| C14, 100 uF low-ESR motor bulk capacitor | **DNP initially; reserve footprint is mandatory** | Populate only if motor-transient measurement shows C12/C13 are inadequate. |
| R6, R7 and CHG/PGOOD LEDs | **Optional** | Charging/status indication is useful for bench work but not required for runtime. Keep labelled test pads for `CHG_N` and `PGOOD_N`. |
| Unused U4 translator bank | **Do not populate signals** | Keep the IC fitted because its first bank controls `STBY`; mark the unused channel pins no-connect in KiCad. |
| External LEDs, switch, enclosure connector, and other UI parts | **Out of scope / optional** | They are not part of the minimum LiPo, power, level-shifting, and motor-control design. |
