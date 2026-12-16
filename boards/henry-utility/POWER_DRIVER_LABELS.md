# Power-Driver Sheet Label Map

Use this reference while wiring `power-driver.kicad_sch`. A label joins all
same-named points on the **same** sheet. A hierarchical label must also have
a matching sheet pin on the `Power-Driver` symbol in
`henry-utility.kicad_sch`.

`GND` is a global power net: use KiCad GND power symbols rather than a sheet
pin. `NC` below means place KiCad no-connect flags; it is not a net label.

## Parent/child interface labels

Add these as hierarchical labels on `Power-Driver`, with matching pins on the
parent sheet symbol:

| Direction at Power-Driver | Hierarchical label | Purpose |
| --- | --- | --- |
| In | `V5P0_IN` | Existing upstream 5 V source; feeds the protected charge-input branch. |
| In | `V1P8` | VOL01 1.8 V rail for the translator A-side supplies. |
| In | `GPIO_MOUTH_IN1_1V8` | VOL00 mouth direction input 1. |
| In | `GPIO_MOUTH_IN2_1V8` | VOL00 mouth direction input 2. |
| In | `GPIO_EYES_IN1_1V8` | VOL00 eyes direction input 1. |
| In | `GPIO_EYES_IN2_1V8` | VOL00 eyes direction input 2. |
| In | `GPIO_STBY_1V8` | VOL00 TB6612 standby control. |
| In | `MOTOR_OE_N` | Active-low translator-output enable. |
| Out | `V3P3_J1` | Reverse-current-protected 3.3 V supply for VOL01 J1 pin 3. |
| Out | `V5P0` | Selected protected 5 V source for VOL01 J1 pin 4. |

`V3P3_J1` and `V5P0` remain outputs from this sheet: do not connect either
directly to `V5P0_IN` or an unknown external supply.

## U1 — BQ24074RGT charger and power path

| U1 pin / function | Label | Wiring note |
| --- | --- | --- |
| 13 `IN` | `CHG_IN` | From `V5P0_IN` through the selected F1/D1 input-protection stage. |
| 2, 3 `BAT` | `BAT+` | To LiPo connector and BAT capacitor. |
| 10, 11 `OUT` | `SYS_RAW` | Battery-backed system rail; not a logic rail. |
| 1 `TS` | `BAT_NTC` | To the cell's 10 kOhm NTC. |
| 4 `~CE` | `GND` | Charging enabled. |
| 6 `EN1` | `GND` | With `EN2` high, selects programmable input limit. |
| 5 `EN2` | `BQ_EN2` | 100 kOhm pull-up to `SYS_RAW`. |
| 12 `ILIM` | `BQ_ILIM` | R2 to GND. |
| 16 `ISET` | `BQ_ISET` | R1 to GND. |
| 15 `ITERM` | `BQ_ITERM` | R3 to GND. |
| 14 `TMR` | `BQ_TMR` | R4 to GND. |
| 9 `~CHG` | `CHG_N` | Optional 10 kOhm pull-up / status test point. |
| 7 `~PGOOD` | `PGOOD_N` | Optional 10 kOhm pull-up / status test point. |
| 8, 17 `VSS` / exposed pad | `GND` | Ground plane and thermal-via connection. |

## U2 — TPS63031DSK 3.3 V buck-boost

| U2 pin / function | Label | Wiring note |
| --- | --- | --- |
| 5 `VIN`, 8 `VINA` | `SYS_RAW` | Input rail; C4 and C5 return to GND locally. |
| 1 `VOUT`, 10 `FB` | `V3P3_LOCAL` | Fixed 3.3 V configuration; C6/C7 to GND. |
| 6 `EN` | `SYS_RAW` | Enables while system power is present. |
| 7 `PS/SYNC` | `GND` | Fixed power-save selection. |
| 4 `L1` | `SW_L1` | Only U2-to-L1 connection. |
| 2 `L2` | `SW_L2` | Only U2-to-L1 connection. |
| 3, 11 `PGND`, 9 `GND` | `GND` | Keep a short, local ground return. |

`SW_L1` and `SW_L2` are local switch-node labels only; do not expose them at
the sheet boundary or pour them across the board.

## U3 — first SN74AVC4T245PW (motor directions)

| U3 pin / function | Label |
| --- | --- |
| 1 `VCCA` | `V1P8` |
| 16 `VCCB` | `V3P3_LOCAL` |
| 8, 9 `GND` | `GND` |
| 2 `1DIR`, 3 `2DIR` | `V1P8` |
| 15 `1~OE`, 14 `2~OE` | `MOTOR_OE_N` |
| 4 `1A1`, 5 `1A2` | `GPIO_MOUTH_IN1_1V8`, `GPIO_MOUTH_IN2_1V8` |
| 13 `1B1`, 12 `1B2` | `MOUTH_IN1_3V3`, `MOUTH_IN2_3V3` |
| 6 `2A1`, 7 `2A2` | `GPIO_EYES_IN1_1V8`, `GPIO_EYES_IN2_1V8` |
| 11 `2B1`, 10 `2B2` | `EYES_IN1_3V3`, `EYES_IN2_3V3` |

Add the specified 100 kOhm pull-downs to every 3.3 V direction net. Pull
`MOTOR_OE_N` up to `V1P8` so U3 stays disabled until firmware asserts it low.

## U4 — second SN74AVC4T245PW (TB6612 standby)

| U4 pin / function | Label |
| --- | --- |
| 1 `VCCA` | `V1P8` |
| 16 `VCCB` | `V3P3_LOCAL` |
| 8, 9 `GND` | `GND` |
| 2 `1DIR`, 3 `2DIR` | `V1P8` |
| 15 `1~OE`, 14 `2~OE` | `MOTOR_OE_N` |
| 4 `1A1` | `GPIO_STBY_1V8` |
| 13 `1B1` | `TB_STBY_3V3` |
| unused A/B channels | `NC` | Place no-connect flags on both sides of each unused channel. |

Add a 100 kOhm pull-down from `TB_STBY_3V3` to GND.

## U5 — TB6612FNG motor driver

| U5 pin / function | Label |
| --- | --- |
| 20 `VCC` | `V3P3_LOCAL` |
| 24 `VM1`, 13 `VM2`, 14 `VM3` | `VMOTOR` |
| 18 `GND`; 3, 4 `PGND1`; 9, 10 `PGND2` | `GND` |
| 21 `AIN1`, 22 `AIN2` | `MOUTH_IN1_3V3`, `MOUTH_IN2_3V3` |
| 17 `BIN1`, 16 `BIN2` | `EYES_IN1_3V3`, `EYES_IN2_3V3` |
| 19 `STBY` | `TB_STBY_3V3` |
| 23 `PWMA`, 15 `PWMB` | `PWMA_3V3`, `PWMB_3V3` |
| 1, 2 `AO1` | `MOUTH_M1` |
| 5, 6 `AO2` | `MOUTH_M2` |
| 11, 12 `BO1` | `EYES_M1` |
| 7, 8 `BO2` | `EYES_M2` |

Connect `PWMA_3V3` and `PWMB_3V3` to `V3P3_LOCAL` through separate 0 Ohm
option links. Connect `MOUTH_M1`/`MOUTH_M2` to J3 and
`EYES_M1`/`EYES_M2` to J4. Confirm the motor direction against the existing
controller wiring images before release.
