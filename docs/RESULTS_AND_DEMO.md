# Results and Debugger Demo Guide

`stack_smash.s` runs four fixed class-model test cases in sequence. The program reinitializes the frame before every case, converts each raw routine outcome into a project status value, and stores that value in a separate word in `.data`.

## Expected saved results

| Test | Routine and input | Raw outcome | Saved status word | Expected value |
| --- | --- | ---: | --- | ---: |
| 1. Normal baseline | `vulnerable_model(frame, normal_input, 8)` | 0 | `result_normal` | 1 |
| 2. Controlled vulnerable model | `vulnerable_model(frame, oversized_lab_input, 10)` | 1 | `result_vulnerable` | 2 |
| 3. Preventive defense | `with_bound(frame, oversized_lab_input, 10)` | 2 | `result_bound` | 3 |
| 4. Stretch detection | `with_canary(frame, oversized_lab_input, 10)` | 3 | `result_canary` | 4 |

These are project outcome/status values. They are not host operating-system exit codes.

## How to inspect the results

1. Set a breakpoint at the `halt` label, before the `ecall` exit instruction.
2. Run the program. At that point, the final canary test has finished and `a0` should contain `4`.
3. The final `la t0, result_canary` leaves `t0` holding the address of `result_canary`.
4. In the Playground memory view, inspect the four consecutive words ending at the address in `t0`:

| Address relative to final `t0` | Result word | Expected contents |
| --- | --- | ---: |
| `t0 - 12` | `result_normal` | 1 |
| `t0 - 8` | `result_vulnerable` | 2 |
| `t0 - 4` | `result_bound` | 3 |
| `t0` | `result_canary` | 4 |

The values may appear in decimal or in zero-padded hexadecimal form such as `00000001`.

## Evidence for the vulnerable-model case

Set a second breakpoint immediately before Test 3 reinitializes the frame. At that point, Test 2 has completed but the model frame has not yet been cleared again. Inspect the word at `frame + 36`; the fixed oversized input should have changed it to `0x22222222`. This is a harmless marker in the isolated class model, not a host return address.

## What to capture for the report

- One screenshot of the result words showing `1, 2, 3, 4`.
- One screenshot of `frame + 36` holding `0x22222222` after the controlled vulnerable-model test.
- The commit hash of the tested `stack_smash.s` version.
- A short note stating the Playground version and the date/time of the run.

If the canary test is not verified, state that it is an unverified stretch feature; do not report a successful status `4` without evidence.
