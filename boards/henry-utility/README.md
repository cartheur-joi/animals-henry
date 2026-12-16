# Henry Utility Baseboard

This directory is the active, KiCad 10.0.9-compatible project for Henry's
utility/carrier hardware.  It began as a controlled copy of the VOLxx-01c
KiCad workspace.

## Provenance

Source workspace:
`/home/cartheur/ame/aiventure/aiventure-github/ai-forth/manufacturing/migrations/VOLxx-01c/kicad/`

The copy includes the schematic, PCB, project settings, imported symbol
library, and custom Samtec connector footprint library.  Keep those libraries
alongside the project: `fp-lib-table` and `sym-lib-table` use local paths.

## Intended Henry use

Use this project as the base for a Henry utility-board revision in KiCad.  The
new revision must add and review, in this order:

1. The VOL00-01b interface and its 1.8 V GPIO pin contract.
2. A protected 1-cell LiPo charge/power-path circuit.
3. A 1.8 V to 3.3 V one-way interface for the TB6612FNG logic inputs, including
   a hardware pull-down on `STBY`.
4. The already-profiled Henry/Fred motor wiring, using
   `../../images/controller-board.jpeg` and
   `../../images/controller-wiring.jpeg` as the wiring source of truth.

The first capture contract is [POWER_AND_MOTOR_DESIGN.md](POWER_AND_MOTOR_DESIGN.md).
It uses the available 5.0 V VOL01-00a `J1` rail as an input to the power path;
it does not assume or add a separate USB-C charge connector.

[SCHEMATIC_PROPOSAL.md](SCHEMATIC_PROPOSAL.md) is the component-level starting
capture, including the on-board 2.54 mm motor headers.

[STACKUP_AND_LAYOUT.md](STACKUP_AND_LAYOUT.md) establishes the four-layer
layout roles and provisional KiCad net classes for the power and motor paths.

[BOM.md](BOM.md) is the procurement-planning bill of materials.  It deliberately
keeps the current-dependent power and motor-protection selections unapproved.

[POWER_DRIVER_LABELS.md](POWER_DRIVER_LABELS.md) maps every U1–U5 pin to its
KiCad label and identifies the labels that must cross the Power-Driver sheet
boundary.

[MANDATORY_BOM.csv](MANDATORY_BOM.csv) is the single machine-readable
mandatory-population BOM. It excludes all optional and DNP items.

This imported baseboard is not a Henry fabrication release.  Do not generate
Gerbers, order boards, or change source provenance until the schematic has
been reviewed in KiCad and its ERC/DRC evidence recorded.

## Opening

Open `henry-utility.kicad_pro` with KiCad 10 or later.  The repository validated
the installed Flatpak KiCad CLI as version 10.0.9.  Once the Henry circuit is
defined, create a revisioned manufacturing release from this project; use the
VOLxx-01c source path above for baseline comparison.
