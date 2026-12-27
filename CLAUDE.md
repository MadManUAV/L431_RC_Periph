# L431_RC_Periph: project and CI guide

STM32L431 CAN node for ArduPilot AP_Periph. KiCad 9 design at the repo root;
`mad_lib/` is a git submodule (shared symbols, footprints and 3D models).

## Working on the board

- After cloning, fetch submodules: `git submodule update --init --recursive`.
- **Stay on KiCad 9.** CI runs KiCad 9 and cannot open files saved by KiCad 10.
- ERC and DRC run in CI on every push to `master` and fail on errors. Run them
  locally first:

```sh
kicad-cli sch erc --severity-all L431_RC_Periph.kicad_sch
kicad-cli pcb drc --severity-all --schematic-parity L431_RC_Periph.kicad_pcb
```

- Expected result: no errors, nothing unconnected, no parity issues. The
  remaining warnings say that footprints differ from the KiCad library copy.
  Pad positions and sizes were checked against the library and match.

## CI

Board builds use the `Cimos/kibot-config` GitHub Action.

| Workflow | Trigger | Purpose |
|---|---|---|
| `build-datapacks.yaml` | PR, push to `master` | Fab files, 3D model, renders, panel |
| `build-diff-action.yaml` | PR | Visual board diff |
| `build-video-action.yaml` | push to `master` | Rotating board video |
| `design-review.yaml` | PR, push to `master` | ERC/DRC. Report only on PRs, fails on errors on `master` |
| `kicad-happy.yml`, `kicad-happy-comment.yml` | PR | Automated design checks |
| `release.yaml` | tag `v*` | Build everything and publish a release |

`release.yaml` pins `kibot-config` to a commit so old tags rebuild the same way.
`kicad-happy` is pinned too; re-check it before moving the pin.

## Design notes

- U3 needs 5 V on VCC and 3.3 V on VIO. Only the `V` variant (TCAN1057AV) has VIO.
- U3 is the DRB package: 3x3 mm, 0.65 mm pitch.
- J3 holes sit 0.8 mm from the board edge, under JLCPCB's 1 mm guideline.
- The CAN termination is always fitted. Leave out R13, R14 and C12 for mid-bus use.
