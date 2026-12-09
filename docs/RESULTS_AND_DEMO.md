# Results Reference

`stack_smash.s` runs four fixed model tests. Every test begins with `init_frame`, then saves the mapped status value in a dedicated `.data` word.

| Test | Raw routine outcome | Saved word | Expected value |
| --- | ---: | --- | ---: |
| Normal baseline | 0 | `result_normal` | 1 |
| Controlled vulnerable model | 1 | `result_vulnerable` | 2 |
| Bounds-check defense | 2 | `result_bound` | 3 |
| Canary stretch path | 3 | `result_canary` | 4 |

## Debugger observation

At the `halt` label, execution has completed all four tests. `a0` contains the final mapped canary status, `4`. `t0` holds the address of `result_canary`, and the preceding three words contain the other saved results.

| Address relative to `t0` at `halt` | Stored item | Expected contents |
| --- | --- | ---: |
| `t0 - 12` | `result_normal` | 1 |
| `t0 - 8` | `result_vulnerable` | 2 |
| `t0 - 4` | `result_bound` | 3 |
| `t0` | `result_canary` | 4 |

After the controlled vulnerable-model test and before the next `init_frame` call, the word at `frame + 36` contains `0x22222222`. This is a modelled, harmless marker rather than a host return address.
