# Implementation Reference

`reference_model.c` defines the same deterministic model implemented by `stack_smash.s`. The assembly source is organized as follows.

| Assembly item | Function in the model |
| --- | --- |
| `frame` | Reserves 40 bytes for ten model words. |
| `normal_input` | Supplies eight words that fit in the logical buffer. |
| `oversized_lab_input` | Supplies ten fixed words; the final word is `0x22222222`. |
| `init_frame` | Clears the model and writes the normal marker plus the canary marker. |
| `vulnerable_model` | Copies no more than ten model words and checks slot 9 for the benign marker. |
| `with_bound` | Compares count with eight before entering its copy loop. |
| `with_canary` | Calls the vulnerable model, then checks the canary at frame offset 32. |
| `status_code` | Converts raw outcomes into stored project status values. |

## Test-driver sequence

The `main` routine initializes the frame before every test, invokes a selected routine, maps its raw outcome through `status_code`, and stores the mapped value in a dedicated result word. Reinitialization prevents a previous test from affecting the next test.

## Register roles

| Register role | Use in the implementation |
| --- | --- |
| `a0` | Frame base before a call; raw outcome or status value after a call. |
| `a1` | Input-array base address. |
| `a2` | Input word count. |
| `t0` through `t4` | Loop index, offsets, temporary values, and result-word address. |
| `sp` and `ra` | Temporary stack storage and return control in `with_canary`. |

## Result storage

The result words are contiguous. At `halt`, `t0` still holds the address of `result_canary`; the preceding three words hold the normal, vulnerable-model, and bounds-check statuses. The verification details are in [Results Reference](RESULTS_AND_DEMO.md).
