# Technical Primer

## Registers and memory

RISC-V registers hold temporary values inside the processor. Memory holds values at numbered addresses. A load reads memory into a register; a store writes a register value to memory. The project uses addresses and word offsets to represent a deterministic frame model.

## Functions and returns

A function performs one task and returns control to its caller. RISC-V conventionally uses `ra` for a return address and `sp` for the stack pointer. The canary routine saves `ra` and the model-frame address before it calls another routine, then restores them before returning.

## Logical frame model

The project does not rely on an arbitrary host compiler stack layout. It explicitly reserves ten 32-bit words:

```text
slots 0-7  logical buffer
slot 8     canary marker: 0xC0DEF00D
slot 9     modelled target: normal marker or harmless win marker
```

Each word is four bytes. The canary and modelled target therefore appear at byte offsets 32 and 36 from the frame base.

## Controlled boundary crossing

The normal input has eight words. The fixed oversized input has ten words. In the vulnerable model, the ninth and tenth writes reach the canary and modelled target slots. The final value is the harmless marker `0x22222222`, which the model recognizes as a benign `win()` result. This behavior is confined to the class model.

## Defenses

`with_bound` compares the requested count with capacity before the copy loop. A count greater than eight is rejected, so the frame model is not modified by that case.

`with_canary` is a detection mechanism. It permits the controlled model copy, then compares the stored marker with `0xC0DEF00D`. A mismatch produces the canary-detected result. Bounds checking prevents the write; a canary detects evidence that the boundary was crossed.

## Status mapping

The routines return raw outcomes from 0 through 4. `status_code` maps the four meaningful test outcomes to the saved values 1 through 4. The result words retain those values after `a0` is reused by later calls.
