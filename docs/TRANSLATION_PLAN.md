# Translation Plan: C Model to Hand-Written RISC-V

`reference_model.c` is a design specification. Do not mechanically convert it or submit generated assembly. Each student must write, trace, and explain their own routines.

## Implemented test-driver order

1. Initialize the model frame.
2. Run the normal fixed input and save status 1.
3. Reinitialize the frame, run the controlled oversized-model comparison, and save status 2.
4. Reinitialize the frame, run the bounds-checked path with the same input, and save status 3.
5. Reinitialize the frame, run the canary stretch path, and save status 4 only after verifying it.

## Model layout

| Slot | Meaning | Requirement |
| ---: | --- | --- |
| 0–7 | Logical eight-word buffer | Required |
| 8 | Canary marker | Stretch |
| 9 | Modelled saved return target | Required for comparison |

Each word offset is `slot × 4` bytes. Decide the base address/frame layout yourselves and document it in the report.

## Routine checklist

| Model routine | Your assembly responsibility | Evidence |
| --- | --- | --- |
| `init_frame` | Clear slots and write known markers. | Initial memory observation. |
| `copy_vulnerable_model` | Controlled copy across *logical* boundary for fixed class model. | Changed marker + harmless status. |
| `copy_with_bound` | Compare requested count with 8 before any copy. | Rejection status; no `win()`. |
| `copy_with_canary` | Stretch: check marker before accepting return. | Canary-detected status. |
| `status_code` and `result_*` | Map each raw outcome to a saved status word. | Memory view shows 1, 2, 3, and 4. |

## Register plan template

| Role | Your chosen register | Preservation note |
| --- | --- | --- |
| Frame base / `sp` | TBD | Keep valid through routine. |
| Input pointer | TBD | Advances during copy. |
| Count | TBD | Compare to capacity. |
| Loop index | TBD | Computes word offset. |
| Outcome | TBD | Saved to the appropriate `result_*` word after `status_code`. |

## Frequent mistakes

- Forgetting that a word is four bytes.
- Using a temporary across a function call without preserving it.
- Not restoring saved registers or stack space before return.
- Comparing different inputs on vulnerable and protected paths.
- Starting the canary before the bounds check works.

The required version is verified when the saved result words show status 1 for the normal case, 2 for the controlled vulnerable model, and 3 for the bounds-checked path. Status 4 is verified only when the canary result is observed in memory. See the [results guide](RESULTS_AND_DEMO.md).
