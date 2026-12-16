# Henry Utility Rev A — power and motor-control design

**Status:** initial schematic-capture contract; not a fabrication release.

## Power architecture

```text
USB / external 5 V -> VOL01 V5P0 -> J1 pin 4 -> VOL00 V5P0
                         |
                         +-> VOL01 buck -> J1 pin 2 -> VOL00 V1P8

protected 1S LiPo -> BQ24074 BAT -> SYS_RAW -> 3.3 V buck-boost -> VOL01 J1 pin 3 -> VOL00 V3P3
                                  |
                                  +-> regulated 5 V source / power mux -> VOL01 V5P0 when battery-powered

protected 1S LiPo -> motor fuse / enable switch -> TB6612 VM
VOL00 1.8 V GPIO -> 1.8 V to 3.3 V translators -> TB6612 inputs
```

The current VOL01 board leaves J1 pin 3 unconnected, while VOL00 J1 pin 3
requires `V3P3`.  The Henry Utility VOL01-based power board must add its
regulated `V3P3` rail directly to **VOL01 J1 pin 3**.  A normal pin-for-pin
J1 cable then supplies all three required rails to VOL00.

| J1 pin | VOL01-side function | VOL00-side function | Henry Utility action |
| --- | --- | --- | --- |
| 1 | `GND` | `GND` | Pass through. |
| 2 | `V1P8` from VOL01 buck | `V1P8` | Pass through; do not drive from Henry Utility. |
| 3 | `V3P3` added by Henry Utility | `V3P3` | Drive from the Henry `V3P3` regulator only. |
| 4 | `V5P0` | `V5P0` | Pass through from the selected protected/regulated 5 V source. |

The 5 V path must be power-muxed or reverse-blocked: an external USB/5 V source
must charge the cell without being back-fed, while a battery-only system must
provide a regulated 5 V rail of adequate current to the VOL01 `V5P0` input.
The `V3P3` regulator must share system ground, meet the complete VOL00 `V3P3`
load, and have reverse-current blocking (or be the sole connected 3.3 V source)
so that its output cannot be back-powered.  Current limits remain release gates.

The interconnect evidence is the VOL01 J1 map in
`/home/cartheur/ame/aiventure/aiventure-github/ai-forth/manufacturing/migrations/VOL01-00a/kicad/vol01-00a.kicad_pcb`
and the VOL00 J1 map in
`/home/cartheur/ame/aiventure/aiventure-github/ai-forth/manufacturing/migrations/VOL00-01b/kicad/vol00-01b.kicad_pcb`.

The motor branch comes directly from the protected cell through its own fuse
and switched `VMOTOR` rail.  `SYS_RAW` supplies the regulated digital branch;
do not pass motor current through the 3.3 V regulator.

## Components and named nets

| Block | Candidate / implementation | Nets | Gate before release |
| --- | --- | --- | --- |
| J1 power interface | VOL01 board modified to route `V3P3` to J1 pin 3, then a standard pin-for-pin four-wire cable | `V5P0`, `V1P8`, `V3P3`, `GND` | Confirm connector mechanics and 5 V current limit. |
| Charger | BQ24074 one-cell charger/power path, `TS` to cell NTC or documented fixed-temperature network | `V5P0_IN`, `BAT+`, `SYS_RAW` | Set charge current from the cell specification and thermal test. |
| Cell | Keyed 2-pin connector; protected 1S LiPo required for Rev A | `BAT+`, `GND` | A bare cell needs separate protection IC/dual FET first. |
| Logic rail | TPS63031 fixed 3.3 V buck-boost routed to VOL01 J1 pin 3 and bridge logic, with output reverse-current protection | `SYS_RAW`, `V3P3` | Prove worst-case VOL00/peripheral load, source exclusivity, and regulator temperature. |
| Battery 5 V rail | Dedicated regulated 5 V boost plus source-selection/reverse-current circuit | `SYS_RAW` or `BAT+`, `V5P0` | Select only after VOL01 5 V load and battery discharge data are measured. |
| Motor power | Fuse plus load switch or high-side PFET | `BAT+`, `VMOTOR`, `MOTOR_EN` | Set from measured combined motor stall current. |
| Bridge | Native TB6612FNG | `VMOTOR`, `V3P3`, motor nets | Review thermal copper and connector polarity. |
| Translation | Two SN74AVC4T245 configured A (1.8 V) to B (3.3 V) | `V1P8`, `V3P3`, control nets | Confirm available VOL00 GPIO pins. |

## TB6612FNG capture contract

| Pin group | Henry net | Required hardware state |
| --- | --- | --- |
| `VCC` | `V3P3` | 100 nF local ceramic plus local bulk capacitance. |
| `VM` | `VMOTOR` | Battery branch; local ceramic and bulk capacitance beside the IC. |
| `GND`, `PGND` | `GND` | Short, low-impedance battery/bridge return; no motor return through VOL00 logic routing. |
| `AIN1`, `AIN2` | `MOUTH_IN1_3V3`, `MOUTH_IN2_3V3` | 100 kOhm pull-down on each bridge input. |
| `BIN1`, `BIN2` | `EYES_IN1_3V3`, `EYES_IN2_3V3` | 100 kOhm pull-down on each bridge input. |
| `PWMA`, `PWMB` | `V3P3` through 0-Ohm option links | Never floating; provide test points for later PWM. |
| `STBY` | `TB_STBY_3V3` | 100 kOhm hardware pull-down; translated control may raise it. |
| `AO1`, `AO2` | `MOUTH_M1`, `MOUTH_M2` | Polarised mouth-motor connector. |
| `BO1`, `BO2` | `EYES_M1`, `EYES_M2` | Polarised eye-motor connector. |

Use five translated control signals: four directions plus `TB_STBY`.  Keep the
translator output-enable (`MOTOR_OE_N`) high by pull-up on its 1.8 V side during
power-up, so outputs are high impedance.  Firmware may drive it low only after
its watchdog is healthy.  The bridge-input pull-downs and `STBY` pull-down
remain mandatory even when the translators are disabled.

The validated earlier arrangement uses bridge channel A for mouth and channel
B for eyes.  Do not assign open/close polarity until the new motor connector
has been continuity-tested against `../../images/controller-board.jpeg` and
`../../images/controller-wiring.jpeg`.

## Layout and measurement gates

- Keep battery, fuse/protection, and charger at the board edge; provide a
  battery-safe service disconnect.
- Keep TB6612FNG, `VMOTOR` bulk capacitance, and motor connectors together;
  make motor-current traces and returns short and wide.
- Keep the buck-boost inductor loop compact and away from motor outputs.
- Provide test pads for `V5P0`, `V1P8`, `BAT+`, `SYS_RAW`, `V3P3`, `VMOTOR`,
  `MOTOR_OE_N`, `TB_STBY_3V3`, and ground.
- Measure cell capacity/discharge rating/NTC, each motor's nominal and stall
  current, VOL01 5 V demand, total digital 3.3 V demand, the modified J1
  power-board pinout, and all VOL00 GPIO reset states before assigning values,
  fuses, trace widths, or a fabrication BOM.

## References

- [Local datasheet index](../../datasheets/README.md)
- [BQ24074 PDF](../../datasheets/BQ24074-datasheet.pdf)
- [TPS63031 PDF](../../datasheets/TPS63031-datasheet.pdf)
- [SN74AVC4T245 PDF](../../datasheets/SN74AVC4T245-datasheet.pdf)
- [TB6612FNG English PDF](../../datasheets/TB6612FNG-datasheet-en.pdf)
