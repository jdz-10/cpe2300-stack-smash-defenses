# Stack Smash → Defenses

A two-person CPE 2300 project that demonstrates a memory-safety concept in an **isolated RISC-V course emulator**: an unchecked logical buffer write can alter stored control-flow state; a bounds check and optional stack canary prevent or detect it.

This repository is a classroom-only model. It is not a guide to testing, attacking, or modifying real programs or systems.

## Scope

| Item | Implementation |
| --- | --- |
| Required defense | Bounds check before the copy loop |
| Stretch feature | Stack-canary detection after the modelled copy |
| Evidence method | Saved status words and Playground register/memory inspection |
| Deliberately out of scope | Real targets, arbitrary inputs, payloads, and host-machine exploitation |

## Learning objectives

1. Explain stack frames, functions, calls, and returns.
2. Make frame/control-flow state observable through the Playground register and memory views.
3. Reject an oversized fixed test input before it crosses an eight-word logical buffer boundary.

## Repository map

| File | Purpose |
| --- | --- |
| [`CPE2300-Stack-Smash-Workbook.html`](CPE2300-Stack-Smash-Workbook.html) | Filled project workbook: objectives, owners, checkpoints, and test cases. Open in a browser. |
| [`Stack_Smash_Project_Report_Draft.docx`](Stack_Smash_Project_Report_Draft.docx) | Report draft with clearly marked evidence and contribution placeholders. |
| [`reference_model.c`](reference_model.c) | Deterministic C design model for hand translation. It is not a host-machine exploit. |
| [`stack-smash-control-flow.svg`](stack-smash-control-flow.svg) | Report/demo control-flow diagram. |
| [`docs/BEGINNER_GUIDE.md`](docs/BEGINNER_GUIDE.md) | Plain-language explanation of all project concepts. |
| [`docs/TRANSLATION_PLAN.md`](docs/TRANSLATION_PLAN.md) | Routine-by-routine plan for hand-written RISC-V. |
| [`docs/DEMO_AND_REPORT.md`](docs/DEMO_AND_REPORT.md) | Testing, evidence, demo, report, and viva checklist. |
| [`docs/RESULTS_AND_DEMO.md`](docs/RESULTS_AND_DEMO.md) | Exact expected memory results and debugger workflow for the completed test driver. |

## Expected demonstration

Run fixed, known class test cases only:

1. A normal input of at most eight words returns normally.
2. In the vulnerable **model**, a fixed oversized class input produces a harmless `win()` outcome.
3. The same input on the required bounds-checked path is rejected.
4. The stretch canary path detects the changed canary before accepting the result.

The test driver saves one status word per case: `result_normal`, `result_vulnerable`, `result_bound`, and `result_canary`. A successful run stores `1`, `2`, `3`, and `4`, respectively. These are project status values, not operating-system exit codes.

## Getting started

1. Add both team members as repository collaborators.
2. Open the workbook and replace every `TBD` with team names, ownership, and this repository URL.
3. Read the [beginner guide](docs/BEGINNER_GUIDE.md) and [results guide](docs/RESULTS_AND_DEMO.md).
4. Open `stack_smash.s` in the required Playground, assemble, and stop at `halt` before the exit `ecall`.
5. Use the memory and register views to record evidence for the four status words.

## Team workflow

- **Member 1:** initial assembly routines, model-frame logic, and defensive-path implementation.
- **Member 2:** four-test driver integration, saved-result verification, documentation, report evidence, and demo preparation.

Ownership is not isolation. Both students must understand the full project and be able to explain and modify their own code.

## Academic integrity

AI assistance was used for high-level project planning, concept explanations, test-plan organization, documentation drafting, and code-review/debugging explanations. AI was not used to generate the submitted RISC-V assembly. The team reviewed the material and is responsible for understanding, explaining, and modifying every submitted assembly routine. Revise this disclosure if it does not exactly match the team's actual use.

## Current status

The repository includes a four-test assembly driver. Before submission, run it in the Playground and record actual observed values for the result words. Do not claim a test passed until that evidence exists.
