# Stack Smash to Defenses

This repository contains a controlled RISC-V classroom model of a memory-safety failure and its defenses. A fixed oversized input crosses a logical buffer boundary in a labelled frame model, changes a harmless control-flow marker, and is then compared with a bounds-check and stack-canary defense.

The project is restricted to an isolated emulator model. It is not intended for use against real programs, systems, or data.

## Implementation summary

| Component | Role |
| --- | --- |
| Logical buffer | Eight 32-bit words in frame slots 0-7. |
| Modelled target | Frame slot 9 stores either the normal marker or the harmless `win()` marker. |
| Required defense | `with_bound` rejects a requested count greater than eight before copying. |
| Stretch defense | `with_canary` detects a changed marker after the modelled copy. |
| Test evidence | Four saved result words retain the outcomes of the fixed test suite. |

## Fixed test suite

| Case | Routine and input | Expected saved value |
| --- | --- | ---: |
| Normal baseline | `vulnerable_model(frame, normal_input, 8)` | 1 |
| Controlled vulnerable model | `vulnerable_model(frame, oversized_lab_input, 10)` | 2 |
| Bounds-check defense | `with_bound(frame, oversized_lab_input, 10)` | 3 |
| Canary stretch path | `with_canary(frame, oversized_lab_input, 10)` | 4 |

The values above are project status values, not operating-system exit codes. See [Results Reference](docs/RESULTS_AND_DEMO.md) for the exact outcome mapping and debugger observations.

## Repository contents

| File | Description |
| --- | --- |
| [`stack_smash.s`](stack_smash.s) | RISC-V implementation of the frame model, test driver, and defenses. |
| [`reference_model.c`](reference_model.c) | Deterministic C model describing the logical frame and fixed tests. |
| [`stack-smash-control-flow.svg`](stack-smash-control-flow.svg) | Control-flow diagram for the model. |
| [`docs/BEGINNER_GUIDE.md`](docs/BEGINNER_GUIDE.md) | Technical introduction to the concepts used by the model. |
| [`docs/TRANSLATION_PLAN.md`](docs/TRANSLATION_PLAN.md) | Implementation reference mapping the model to the RISC-V source. |
| [`docs/RESULTS_AND_DEMO.md`](docs/RESULTS_AND_DEMO.md) | Result mapping and debugger evidence reference. |
| [`docs/DEMO_AND_REPORT.md`](docs/DEMO_AND_REPORT.md) | Verification and reporting reference. |

## AI-use disclosure

AI assistance was used for high-level project planning, concept explanations, test-plan organization, documentation drafting, and code-review/debugging explanations. AI was not used to generate the submitted RISC-V assembly. The project authors remain responsible for understanding, explaining, and modifying every submitted assembly routine.
