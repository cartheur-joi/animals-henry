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

Henry is moving toward a hybrid architecture: a VOL00-01b running
polyForth will become the real-time actuator controller, while a Linux
companion initially continues to provide the web interface, text-to-speech,
and audio playback.

### Responsibilities

| Function | polyForth / VOL00-01b | Linux companion |
| --- | --- | --- |
| Eye and mouth motor direction | Owns four bounded, interlocked outputs | Sends commands only |
| Eye blinking | Runs autonomously in a dedicated F18 node | None |
| Safety and watchdog behavior | Stops outputs on timeout, reset, or lost heartbeat | Sends heartbeat and requests safe stop |
| Speech mouth movement | Receives mouth events or a low-rate envelope | Derives events/envelope while playing audio |
| Text-to-speech, WAV playback, web UI | None initially | Owns these functions |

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

VOL00 GPIO is 1.8 V. Henry's existing motor drivers and level-shifting circuit
must be retained or replaced with a verified interface; motors must not connect
directly to VOL00 GPIO. Confirm logic thresholds, power rails, shared ground,
and the H-bridge input behavior before connecting the bear.

### Migration sequence

1. Commission the VOL00-01b and prove a single harmless GPIO/LED program.
2. Add a separate `forth/henry/` source area; do not modify the historical
   `forth-notes/` image while bringing up the new controller.
3. Implement and bench-test `all-off`, `safe-close`, eye, and mouth pulse
   primitives using a logic analyser or LEDs before connecting motors.
4. Move autonomous blinking into a dedicated F18 node.
5. Define a small serial protocol for the Linux companion, for example bounded
   eye/mouth pulses, `SAFE`, and a periodic `PING` heartbeat.
6. Replace Python GPIO ownership with that protocol, retaining its TTS, audio,
   and web responsibilities.
7. Produce and test a watchdog-safe standalone boot image only after the
   controller has passed bench and connected-motor tests.

`forth-code/pcm-loader.f` is a Gforth-oriented file/heap loader. It is an
algorithm reference, not a directly portable polyForth runtime component.
