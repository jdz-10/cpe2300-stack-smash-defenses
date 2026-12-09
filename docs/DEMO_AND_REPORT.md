# Verification Reference

## Expected observations

| Scenario | Expected observation |
| --- | --- |
| Normal input | `result_normal` stores 1; the modelled target remains the normal marker. |
| Oversized vulnerable-model input | `result_vulnerable` stores 2; `frame + 36` becomes `0x22222222` before reinitialization. |
| Same input with bounds check | `result_bound` stores 3; the copy loop is skipped. |
| Same input with canary check | `result_canary` stores 4 when the changed canary is detected. |

## Report evidence

The clearest evidence set consists of a result-word memory view, a view of `frame + 36` after the vulnerable-model test, the tested source revision, and a table that distinguishes expected outcomes from observed outcomes.

## Design limitations

The implementation is a deterministic emulator model. It does not accept arbitrary external input, execute an injected payload, or operate on a host program. Its purpose is to demonstrate the relationship among a bounded frame model, an oversized fixed input, control-flow state, and defensive checks.
