## Henry development tracking

The imperative is to get away from C# and move to Forth.

### Baseline

In the most complex case of three motors, the connection diagram is:

![diagram](/images/connection-diagram-fred.png)

### Forward

In the lesser case of two motors:

![diagram](/images/connection-diagram-henry.png)

For the case of the EVB connections:

![evb](/images/connection-diagram-henry-evb.png)

## polyForth and VOL00-01b transition

Henry is moving to a standalone VOL00-01b/polyForth architecture. There is no
Linux companion: the controller, safety system, and the eventual local input
and audio interfaces belong to the embedded hardware design.

### Responsibilities

| Function | Standalone VOL00-01b/polyForth system |
| --- | --- |
| Eye and mouth motor direction | Owns four bounded, interlocked outputs |
| Eye blinking | Runs autonomously in a dedicated F18 node |
| Safety and watchdog behavior | Stops outputs on timeout, reset, or loss of internal liveness |
| Speech mouth movement | Uses an on-board envelope source or a pre-programmed motion pattern |
| Future interaction and audio | Must be implemented through local hardware, storage, and/or a dedicated peripheral module |

The present Python controller maps to four logical motor directions:

| Function | Existing pulse |
| --- | --- |
| Eyes open / close | 250 ms |
| Mouth open / close | 150 ms |

Each direction pair must be driven by a single safety primitive: switch both
outputs off, apply a dead time, energize one direction only for its bounded
duration, then return both outputs to off. A shutdown must never leave a motor
direction continuously energized.

### Electrical boundary

VOL00 GPIO is 1.8 V. Henry's motor-control board must provide a verified,
one-way 1.8 V-to-3.3 V logic interface to a native TB6612FNG dual H-bridge;
do not use a passive bidirectional I2C-style level shifter for these push-pull
control signals. The two bridge channels map naturally to eyes and mouth.

The TB6612FNG board must provide a hardware-safe default:

* `AIN1`/`AIN2` and `BIN1`/`BIN2` receive the four translated motor-direction
  signals.
* `STBY` has a hardware pull-down and is asserted only after a healthy boot;
  it is the master motor-disable signal.
* `PWMA` and `PWMB` are deliberately tied or driven according to the selected
  speed-control design, never left floating.
* All inputs are defined while the VOL00 is unpowered or resetting.

The existing Henry and Fred motor sets have already been profiled with the
TB6612FNG. The established controller wiring is therefore the source of truth
for the motor rail and bridge connections; see the controller-board and
controller-wiring diagrams below. The TB6612FNG is a dual brushed motor driver
with a 2.5--13.5 V motor-supply range; its logic-high threshold is 0.7 times
`VCC`, so a 1.8 V VOL00 signal is not a reliable direct input when the driver
logic is powered at 3.3 V.

The LiPo management board must include charging with power-path handling,
appropriate cell protection (where not integral to the cell), a fuse or other
fault protection, undervoltage lockout, and correctly sized decoupling at the
motor driver. It must generate the rails required by the VOL00 stack and the
3.3 V TB6612FNG logic supply. Verify the motor's rated and stall currents,
battery discharge rating, converter peak-current limit, thermal dissipation,
and shared-ground return before finalising the rail topology.

### Migration sequence

1. Commission the VOL00-01b and prove a single harmless GPIO/LED program.
2. Add a separate `forth/henry/` source area; do not modify the historical
   `forth-notes/` image while bringing up the new controller.
3. Design and review the LiPo charging, protection, power-path, and rail
   circuit before attaching the board to a cell, while retaining the validated
   TB6612FNG motor-supply arrangement.
4. Design the 1.8 V-to-3.3 V output stage and TB6612FNG interface, including
   `STBY` pull-down and input defaults, against the validated diagrams.
5. Implement and bench-test `all-off`, `safe-close`, eye, and mouth pulse
   primitives using a logic analyser or LEDs before connecting motors.
6. Move autonomous blinking into a dedicated F18 node and add an internal
   liveness/watchdog strategy.
7. Add the local interaction/audio subsystem separately, without weakening
   motor safety or requiring a Linux host.
8. Produce and test a watchdog-safe standalone boot image only after the
   controller has passed bench and connected-motor tests.

`forth-code/pcm-loader.f` is a Gforth-oriented file/heap loader. It is an
algorithm reference, not a directly portable polyForth runtime component.

### Validated motor-controller references

![controller board](/images/controller-board.jpeg)

![controller wiring](/images/controller-wiring.jpeg)
