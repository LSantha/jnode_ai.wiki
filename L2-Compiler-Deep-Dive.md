# L2 Compiler Deep Dive

> The L2 compiler is JNode's SSA-based, optimizing JIT compiler for x86. It translates bytecode to a quad-based IR, applies optimization passes, performs linear-scan register allocation, and emits native x86 code.

## Overview

The L2 compiler (`org.jnode.vm.x86.compiler.l2`) is the tier-2, optimizing compiler in JNode's JIT pipeline. While the L1 compiler translates bytecodes directly to native code with a virtual stack, the L2 compiler builds a full Intermediate Representation (IR), converts it to Static Single Assignment (SSA) form, runs multiple optimization passes, allocates registers via linear scan, and finally emits optimized x86 machine code. It is used for hot, performance-critical methods.

The pipeline lives entirely under `core/src/core/org/jnode/vm/`:

| Package | Role |
|---------|------|
| `org.jnode.vm.compiler.ir` | Architecture-independent IR (quads, CFG, SSA) |
| `org.jnode.vm.x86.compiler.l2` | x86-specific code generation and register pool |
| `org.jnode.assembler.x86` | Low-level x86 byte encoder |

## IR Structure

### Control Flow Graph

`IRControlFlowGraph<T>` (`core/src/core/org/jnode/vm/compiler/ir/IRControlFlowGraph.java`) is the top-level IR container. It holds an array of `IRBasicBlock` objects representing the method's control flow graph. It manages SSA construction/destruction, dominance computation, liveness analysis, and the optimization loop.

`IRBasicBlock<T>` represents a single basic block — a straight-line sequence of quads with no internal branches. It maintains:
- List of `Quad` instructions
- Predecessor and successor block references
- Immediate dominator (`idominator`)
- Dominance frontier and set of dominated blocks

### Quads

Quads are JNode's three-address IR instructions. Each quad carries an address (its quad index within the block), a bytecode address, and a flag for dead-code elimination.

| Quad Class | Purpose |
|-----------|---------|
| `BinaryQuad<T>` | Binary ops: IADD, ISUB, IMUL, IDIV, FADD, etc. |
| `UnaryQuad<T>` | Unary ops: INEG, I2L, F2I, etc. |
| `ConstantRefAssignQuad<T>` | Load a constant literal |
| `VariableRefAssignQuad<T>` | Copy between variables |
| `PhiAssignQuad<T>` | Phi function (SSA merge) |
| `ConditionalBranchQuad<T>` | If-goto |
| `UnconditionalBranchQuad<T>` | Goto |
| `TableswitchQuad<T>` | TABLESWITCH bytecode |
| `LookupswitchQuad<T>` | LOOKUPSWITCH bytecode |
| `CallQuad`, `StaticCallQuad`, `VirtualCallQuad` | Method calls |
| `ReturnQuad` | Method return |

### SSA Construction

The SSA form is constructed by `IRControlFlowGraph.constructSSA()`, which calls:

1. **`computeDominance()`** — Computes dominators, immediate dominators, dominance frontiers, and dominated-blocks sets for all basic blocks.
2. **`placePhiFunctions()`** — Iterates variables defined in blocks with multiple predecessors; inserts `PhiAssignQuad` at the dominance frontier of those blocks.
3. **`renameVariables(startBlock)`** — Depth-first traversal that renames each variable use to the current top of the SSA renaming stack, pushing a new SSA version on each assignment. Each variable thus gets a unique SSA version at each program point.

### SSA Deconstruction

`deconstrucSSA()` removes phi functions and replaces each `PhiAssignQuad` with a sequence of `VariableRefAssignQuad` moves — one from each control flow predecessor. The move from the earliest block is selected as the canonical assignment for the phi LHS.

## Optimization Pipeline

The full optimization sequence in `X86Level2Compiler.doCompile()` (`X86Level2Compiler.java:486-518`) is:

```
1. cfg.constructSSA()
2. cfg.optimize()                 // per-quad constant folding + copy propagation
3. cfg.removeUnusedVars()         // drop variables with zero uses
4. cfg.deconstrucSSA()            // convert phi functions to moves
5. cfg.foldConstantCompares(cfg)  // rewrite cmp(branch, const) shapes
6. cfg.removeUnusedVars()         // the compare fold can expose new dead defs
7. cfg.removeDefUseChains()       // copy propagation for single-use variables
8. cfg.foldConstantBranchesAndSweepUnreachable()  // SCCP-lite, jnode.l2.branchfold
9. cfg.fixupAddresses()           // renumber after the unreachable sweep
```

The order of steps 5-9 is load-bearing. `foldConstantCompares` must run between deSSA and `removeUnusedVars`, and the SCCP-lite sweep must run **after** deSSA but **before** `fixupAddresses`, because the dense quad addresses consumed by range analysis have to be renumbered once dead blocks are removed.

### Constant Folding

`BinaryQuad.doPass2()` checks if both operands are `Constant`. If so, it computes the result at compile time and replaces the quad with a `ConstantRefAssignQuad`. This runs on every binary op (add, sub, mul, div, and, or, xor, etc.).

The L2 pipeline adds two later folds:

- **Compare fold (ANCHOR-L2-242):** `foldConstantCompares` rewrites a binary conditional branch whose comparison operand is a constant into the equivalent branch shape. It must run before `removeUnusedVars` so the original def is still visible.
- **SCCP-lite (ANCHOR-L2-255):** `foldConstantBranchesAndSweepUnreachable` folds a conditional branch whose condition has become a compile-time constant into an unconditional goto (constant true) or a plain fall-through (constant false), then deletes the now-unreachable blocks. Exception-handler entries are always kept. The fold follows short copy chains and folds reference conditions only when they are provably null or identical constants. It is gated by `jnode.l2.branchfold` (default **on**) so a suspected regression can be bisected.

### Copy Propagation

`Variable.simplify()` is called on each referenced operand. It propagates copy assignments so that later quads use the original source instead of a chain of copies.

### Dead Code Elimination

`Quad.computeLiveness()` performs a backward dataflow pass computing live variables at each quad. After SSA deconstruction, `cfg.optimize(liveVariables)` marks assignments dead if the LHS variable is not in the live set. Dead quads are skipped during code generation.

## Register Allocation

### Live Ranges

`LiveRange` (`core/src/core/org/jnode/vm/compiler/ir/LiveRange.java`) contains:
- The `Variable` being allocated
- `assignAddress` — quad index where the variable is first defined
- `lastUseAddress` — quad index of the last use

Live ranges are built by iterating over quads in program order and tracking variable definitions and uses from the liveness analysis.

### Linear Scan Algorithm

`LinearScanAllocator.allocate()` executes the classic linear-scan algorithm:

1. **Sort** all live ranges by `assignAddress` (ascending).
2. **For each range** in order:
   - Call `expireOldRanges()` — release registers for active ranges whose `lastUseAddress` is before the current `assignAddress`.
   - Call `request(type)` to get an available register from `X86RegisterPool`.
   - If a register is available: assign it as a `RegisterLocation`, add the range to the active list sorted by end address.
   - If no register: call `spillRange()`.

### Spilling Strategy

`spillRange()` uses an "spill the longest-lived" heuristic:

- LONG and DOUBLE types are always spilled (they require consecutive register pairs in 32-bit mode).
- If the active list is empty, spill the current range to the stack.
- Otherwise, find the active range with the latest `lastUseAddress` (longest-lived).
  - If it ends *after* the current range: swap their locations (the current range gets the register, the longest-lived range is spilled).
  - If it ends *before or at* the current range: spill the current range.

### Locations

- `RegisterLocation<T>` — holds an x86 register (EAX, EBX, ECX, EDX, ESI, EDI, ESP, EBP, or XMM registers for floats).
- `StackLocation<T>` — holds a stack frame displacement `[EBP + offset]`.
- `TopStackLocation<T>` — for values at the JVM operand stack top.

## Code Generation

`X86CodeGenerator` extends `GenericX86CodeGenerator<X86Register>` and dispatches each quad to an x86 instruction sequence via addressing-mode selection. Key classes:

| Class | Role |
|-------|------|
| `X86Level2Compiler` | Entry point — orchestrates CFG building, SSA, optimization, allocation, codegen |
| `X86CodeGenerator` | x86-specific quad-to-bytes translation |
| `GenericX86CodeGenerator<X86Register>` | Architecture-generic codegen with register/displacement addressing |
| `FPX86CodeGenerator` | Floating-point instruction generation |
| `X86StackFrame` | Manages prologue/epilogue, local variable offsets |
| `X86RegisterPool` | x86 register availability tracking |

The stack frame layout follows the standard x86 convention: `[EBP + offset]` for locals, `[EBP]` for saved EBP, `[EBP + 4]` for return address, and `[EBP - offset]` for spilled locals.

## Float-to-Int Quad Handling

`GenericX86CodeGenerator<X86Register>` dispatches conversion quads in a `switch` on the operation. The `F2I` cases (`:433, :512, :592, :676`, covering reg→reg, mem→reg, mem→mem and mem→mem with different displacements) all delegate to `X86CompilerHelper.emitF2I(os, destReg, destDisp)`:

```java
case F2I:
    os.writePUSH((GPR) rhsReg);
    os.writeFLD32(X86Register.ESP, 0);
    X86CompilerHelper.emitF2I(os, X86Register.ESP, 0);
    os.writePOP((GPR) lhsReg);
```

That call exercises the helper's **SP-relative destination fixup**: because the helper does `lea sp,[sp-reserve]`, an `ESP`-relative destination is re-based to `sp+reserve` internally (both `ESP` and `RSP` have `nr == 4` in `X86Register`). Without the fixup the `FISTP` would store over the helper's own saved-double scratch and the pushed source value.

The `F2L`, `D2I` and `D2L` cases in the same switch still `throw new IllegalArgumentException("Unknown operation: …")` — `D2I`/`D2L` reach the JLS-correct conversion through `IntItem.popFromFPU` / `LongItem.popFromFPU` instead of through these switch arms.

See [[X87-FPU-Support]] for the emitted byte sequence, the sentinel classification, and why a raw `FISTP` is not enough.

## Shift Emission — Staging the Count in ECX

`GenericX86CodeGenerator.generateBinaryOP` has several addressing-mode arms for shifts. Any arm with a **spilled count** must go through `writeShiftCountInCL(dst, count, kind)` or its displacement form `writeShiftCountInCL(dst, countBase, countDisp, kind)` (`GenericX86CodeGenerator.java:7184, :7211`), which stages the count into `CL` without destroying the destination.

ANCHOR-L2-254 fixed the two int-shift arms where the destination itself was homed in `ECX`: the old inline `push/mov/shift/pop` sequence shifted the count and restored the unshifted value, making `x <<= n` a silent no-op. Guest evidence was `FDBigInt.lshiftMe` doing nothing, which broke `big5pow` and `FDBigInt.mult`, made `Double.parseDouble("1e137")` spin in `FloatingDecimal`'s correction loop, and made `Double.toString(1e-9)` print `5.0E-10`. The guard is `L2ModeMatrixTest#testShiftWithDestinationEcxAndSpilledCountKeepsTheValue`.

## Long Divide and Remainder Are Real Calls

`IRControlFlowGraph.isTrapOnly` (`IRControlFlowGraph.java:3820`) classifies quads that only trap and therefore do not need a call-preserving register model. `LDIV`/`LREM` were incorrectly included, but their emission calls `MathSupport.ldiv`/`lrem`; values spanning a long divide could therefore stay in pooled caller-saved registers and be clobbered. Pure L2/L2 could not mount the CD because `SCSICDROMDriver.read` divided by a clobbered `blockLength`.

Only `IDIV`/`IREM` are trap-only now (ANCHOR-L2-253). Guards: `PrimitiveTest#localAcrossLongDiv` / `localAcrossLongRem` and `L2PipelineTest#testAnchorL2_253_longDivideIsRealCall`.

## Array-Store Temp Disjointness

The 4-byte array-store value staging temp must be disjoint from the base and index registers; a collision stores through the value as if it were its own base pointer (ANCHOR-L2-252). `GenericX86CodeGenerator` enforces this in the array-store arms, and `jnode.l2.arrayforce` (OPT-14 rule d) can be turned off as a kill switch. Four disjointness guards live in `L2PipelineTest`.

## Execution Oracle and Regression Harness

L2 correctness is validated by a differential execution oracle: `tests/l2oracle/Probes.java` plus `OracleDriver.java` run the same probe methods on the host JDK (reference) and on a live JNode with methods force-compiled by L2. Any diff beyond the known pre-existing set is a codegen bug. `regress.sh host` is the fast pre-commit gate (T0/T3/T1 suites, all-junit, census with `FAILED=0`); the live legs add `bootl2`, `oracle` and `mauve`.

The pure L2/L2 gate is `bootl2`: it boots an image compiled **only** by L2 (no L1A fallback) to an agent shell, runs several GC rounds, and scores the serial log for `Exception|CompileError|Error in compilation|panic|FATAL` — zero hits is the pass condition. See [[L2-Oracle-Harness]] for the full runbook and CI wiring.

## Gotchas

- **Phi function placement**: Phi functions are placed at the *dominance frontier*, not at merge points directly. This requires accurate dominance computation first.
- **LONG/DOUBLE spilling**: These types cannot share a register pair across a spill boundary, so they are always assigned to stack locations in 32-bit mode.
- **SSA deconstruction ordering**: After phi removal, the move from the *earliest* predecessor block is selected as the canonical assignment. This is intentional — it preserves the value from the entry path when control flow first reaches the phi block.
- **Dead code vs. unreachable code**: `removeUnusedVars()` removes variables (SSA versions) with zero uses, but does not remove unreachable basic blocks. The SCCP-lite pass (`foldConstantBranchesAndSweepUnreachable`, ANCHOR-L2-255) removes blocks that became unreachable after a constant branch fold, while always retaining exception-handler entries.
- **SCCP-lite must run before `fixupAddresses`.** The range analysis consumes dense quad addresses; sweeping dead blocks after `fixupAddresses` leaves stale addresses.
- **Long divide is not trap-only.** `LDIV`/`LREM` emit calls and clobber caller-saved registers; only `IDIV`/`IREM` may be classified as `isTrapOnly`.
- **A spilled shift count is staged through `CL`.** Never inline a `push/mov/shift/pop` sequence: with an `ECX` destination it silently shifts the count instead of the value.
- **Register pool constraints**: `X86RegisterPool` manages caller-saved registers only. Callee-saved registers (EBX, ESI, EDI, EBP) are handled by the stack frame prologue/epilogue.
- **`F2I` is the only conversion quad routed through `X86CompilerHelper`** on `master`. The `D2I`/`F2L`/`D2L` arms still throw; adding them requires a matching lint in `core/src/test/org/jnode/vm/x86/compiler/ir/L2Census.java` to catch any raw `FLD`+`FISTP` pair that bypasses the helper.
- **An `ESP`-relative destination is re-based by the helper.** Passing a displacement that already accounts for the helper's own `lea` will corrupt the scratch frame.

## Related Pages

- [[JIT-Compilers]] — High-level overview of the L1/L2 pipeline
- [[L1-Compiler-Deep-Dive]] — The fast, non-optimizing compiler with VirtualStack
- [[X87-FPU-Support]] — x87 control word, `emitF2I`/`emitF2L`, JLS float→int conversion
- [[Stack-Frame-Layout]] — x86 stack frame structure used during code generation
- [[L2-Oracle-Harness]] — differential oracle, census, `regress.sh`, pure L2/L2 boot gate
- [[VM-Magic]] — Compiler interaction with unboxed types
- [[Code-Conventions]] — `@Inline` and `@NoOptCompilePragma` annotations
