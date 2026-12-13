# L2 Oracle Harness

> Differential execution and regression harness for the L2 JIT compiler: the same probes run on the host JDK and on live JNode force-compiled by L2, with census and boot gates that must stay red-proofed.

## Overview

The L2 compiler is validated by evidence, not by "it compiled". The harness under `tests/l2oracle/` gives every suspected L2 defect the same lifecycle: reproduce it in the cheapest harness that shows it, measure it before fixing, choose a guard from a fixed strength table, validate cheapest-first, and never ship a fix that cannot fail when reverted.

The central mechanism is an **execution oracle**. `Probes.java` defines a corpus of pure static methods over `int`, `long`, `double`, arrays and references. The same source is compiled and run twice:

- on the **host JDK**, giving the reference values;
- on **live JNode**, with the probe methods force-compiled by L2.

`OracleDriver` writes one result row per invocation (`method|args|value-or-EX:Class`) and `compare.sh` diffs the two files. Any diff outside a recorded, retired pre-existing divergence is an L2 codegen bug.

Two more gates surround the value oracle:

- **Census** (`L2Census`) runs the backend over the whole corpus and reports structural lints (SSA verifier, label census, `NOYIELDPOINT`, `FISTPMISMATCH`, `REGSPANSCALL`, …) with `FAILED == 0` as the pass condition.
- **Pure L2/L2 boot** (`boot-l2.sh`) builds an image whose compilers are *both* L2 (no L1A fallback), boots it to an agent shell, runs GC rounds, and fails on any exception or compilation error in the serial log.

Every fix is expected to ship with a guard that fails on the pre-fix tree and is recorded in `tests/l2oracle/ANCHORS.md`.

## Key Components

| File | Role |
|------|------|
| `Probes.java` | Probe corpus: pure static methods over int/long/double/arrays/references, plus magic-probe rows that need the host vmmagic stubs. |
| `OracleDriver.java` | Harness. Forces L2 via `VmType.compileRuntime(..., 0, true)`, invokes cases reflectively, writes result lines. The same source runs on the host, where forcing auto-skips. |
| `compare.sh` | Scoreboard. Strips serial CR, reduces `EX:Class:msg` to `EX:Class`, verifies per-method forcedness and repeat stability, and exits 1 for a value diff, 2 for a proof failure. |
| `regress.sh` | The gate driver. Phases: `build`, `anchors`, `t0`, `t3`, `t1`, `alljunit`, `census`, `boot`, `bootl2`, `isobuild`, `oracle`, `aotoracle`, `mauve`. |
| `run_oracle.sh` | One-command end-to-end oracle run over the serial mux client. |
| `boot-l2.sh` | Pure L2/L2 boot-to-shell plus GC gate; scans the serial log and can also run the AOT probe leg. |
| `census-wide.sh` | Chunked wide-classlib census; a single sweep truncates the corpus. |
| `mk-ox-iso.sh` | Oracle ISO builder. Drops the stale bootimage and kernel blobs, rebuilds the default L1A image, stages `ox/` sources on the CD, and re-masters the ISO. |
| `gen_anchors.py` | Regenerates `ANCHORS.md` from `ANCHOR-L2-XXX` code comments; the table is generated, not hand-edited. |
| `mauve-phase.sh`, `mauve_diff.sh`, `one-testlet.sh` | Mauve subset runs, noforce/force diffing, and single-testlet isolation. |
| `serial_cmd.py` | Thin client over the repo's `jnode-serial` mux (lives in the skill, invoked from the scripts). |
| `kdb_mux.py` | KDB-over-pipe mux for diagnosing a hung guest. |

The tracked harness is the source of truth. Per-machine paths (JDK, VM name, serial instance) belong in the gitignored `tests/l2oracle/env.sh`; `env.sh.example` documents the knobs.

## How It Works

### 1. Host reference

`run_oracle.sh` compiles `Probes.java` and `OracleDriver.java` with the host `javac`, then runs:

```bash
java -cp "$MAGIC_CP:$REFDIR" OracleDriver "$REFDIR/out-host.txt" noforce
```

`MAGIC_CP` defaults to `/tmp/mghost/classes`, the host support set for `org.vmmagic.unboxed.{Word,Address,Offset}`. The run aborts rather than silently degrading if the support set is missing.

### 2. Guest run

The oracle sources are staged on the CD by `mk-ox-iso.sh`, so the guest compiles them in place instead of receiving a multi-hundred-line echo push that OOMs the guest heap:

```bash
mkdir /jnode/tmp/ox
javac -d /jnode/tmp/ox /devices/sg0/ox/Probes.java /devices/sg0/ox/OracleDriver.java
cd /jnode/tmp/ox
java OracleDriver out-l1.txt noforce   # L1 baseline
java OracleDriver out-l2.txt           # force L2
```

The L1 baseline is compared too, so a diff that already exists without L2 is not mistaken for an L2 bug.

### 3. Driver modes

`OracleDriver` supports several modes:

| Mode | Behaviour |
|------|-----------|
| default / `batch` | Force L2 for every case, invoke, write rows. |
| `noforce` | Do not force; read the values the current image already produces (L1 baseline). |
| `one` | Run a single named case. |
| `forceonly` | Force compilation without invoking the corpus. |
| `forceall` | Force every corpus method. |
| `disasm` | Dump the generated code for inspection. |
| `direct` | Invoke through the direct call path. |
| `aot` | Do **not** force at all; read values back from the code the boot image already carries. |

`aot` is the ANCHOR-L2-234 mode: it validates AOT-compiled L2 code rather than runtime-forced code.

### 4. Scoring and proof checks

`compare.sh` does more than a textual diff:

- strips CR from serial captures;
- normalises `EX:Class:msg` to `EX:Class`;
- **forcedness proof** (ANCHOR-L2-233): every `caseset|` name must carry a `forceone|name|n` with `n >= 1`, and every `nestedset|` class a `forcetype|class|n` with `n >= 1`;
- **repeat stability**: every `repeat|i|<row>` must equal pass 1, and a batch with zero repeat rows is a failure.

A gap prints `forceproof|...` or `repeatcheck|...` and exits 2. A case-row diff exits 1 and is then judged against the retired set by `regress.sh`.

This matters because a value diff that looks clean can still be meaningless: the "forced" method may silently not have been compiled, leaving the correct L1 values in place. The `d3red` end-to-end proof deliberately left one method uncompiled and produced `forceproof|ZERO:add_iii:0` with a clean value diff.

### 5. Census

`L2Census` runs as its own process, not as JUnit. The default **core** corpus is `core/build/classes`: 11,607 methods, with `FAILED == 0` as the pass condition. Each method is also run through `SSAVerifier.verifyPreDessA` and `verifyPostDessA`, so a structural SSA defect appears in `FAILED` instead of only showing up later as wrong values.

The **wide** classlib corpus must be chunked with `census-wide.sh`. A single sweep hits a cumulative `0x20000` bound (`ArrayIndexOutOfBoundsException: 131072`) and silently truncates methods; chunked, the same corpus reports `OK=67,836 FAILED=3` instead of `OK=59,085 FAILED=22`.

A missing dependency is `SKIP_MISSING_DEP`, and a harness limitation is `SKIP_ENV`; neither is a failure. A wall of environmental noise in `FAILED` is how an earlier 169-entry baseline hid a real defect.

### 6. Pure L2/L2 boot

`boot-l2.sh` is the gate that catches a class of failure the value oracle cannot: JNode has no interpreter, so one `CompileError` during plugin startup leaves the shell unstartable while the serial pipe stays quiet. The phase:

1. builds an ISO with `-Djnode.compiler=L2 -Djnode.jit.compiler=L2`;
2. boots it to an agent shell;
3. runs four GC rounds, each of which must print collection stats;
4. scores the serial log against `Exception|CompileError|Error in compilation|panic|FATAL` — zero hits passes.

Three guards run before any boot:

- a `stop_qemu` self-test against a process whose comm name is `qemu-system-x86` (not `qemu-system-x86_64`);
- a pre-boot scan that names any persistent holder of `/tmp/jnode.serial2`;
- a runtime check that resolves a foreign client on the serial endpoint to its PID through the `ss -xp` peer inode.

If QEMU reports `KVM: entry failed`, the gate restarts the boot once under `-accel tcg`. It also exports `JNODE_AGENT_OUTPUT_TIMEOUT`, because a TCG GC can be silent longer than the agent's default and an empty result is indistinguishable from a no-op.

`--scan LOG` scores an already-captured log. The red proof is `--scan baselines/l2202-compile-error.txt`, which exits 1.

### 7. ISO construction

`mk-ox-iso.sh` exists to prevent two expensive false results:

- **Stale bootimage.** `-Djnode.compiler` changes do not invalidate the boot image in Ant, so a fresh build can silently ship a stale image. The script drops `all/build/x86/32bits/bootimage` and both `jnode32.gz` / `jnode64.gz` kernel blobs, then verifies the embedded version string in the new blob.
- **Stub clobber.** If an IDE language server replaced `cli/build/classes` with ECJ stubs, the ISO is meaningless. The script aborts if any class contains `Unresolved compilation problem`.

It also drops a stale `all/build/x86/cdrom-lite/ox` staging directory (a leftover `ox/` trips a `jiic-iso` large-tree NPE), and stages the probe sources under `ox/` on the CD. For the `aotoracle` leg, `OX_COMPILER_FLAGS` builds a pure L2/L2 image, but it refuses to write the live oracle ISO path unless `OX_ISO_OUT` is also set. That guard prevents the reverse of the stale-image bug: a live leg silently booting an L2 image.

## Regression Methodology

The harness enforces a fixed order because skipping a step has produced wrong conclusions:

1. **Reproduce before theorising.** Get the defect to fail on demand in the cheapest harness that shows it, and record the exact command.
2. **Measure before fixing.** Count the occurrences across the corpus. A suspected C2 coalescing bug had 4,352 sites and zero occurrences of the hazard; the fix was reverted. A suspected `FREM` bug matched the host bit-for-bit in 14 probe rows; it was closed as not reproducible.
3. **Choose the guard from the strength table.** Strongest first: whole-corpus census lint, SSA/deSSA verifier, synthetic emitter or pipeline test, value probe plus recorded host reference, label/emit invariant. "It compiled" is not a guard.
4. **Validate cheapest-first:** probe rows, then `regress.sh ... host`, then `oracle`/`bootl2`, then Mauve.
5. **Red-proof structural instruments.** A lint that examines zero phis, fires on known-good methods, or misses the cases it was written for is worse than no lint.
6. **Revert rather than ship an unprovable fix.** After two failed attempts on a blocker, record the evidence and move on.

The minimum bar differs by scope:

- **corpus-wide fix:** one whole-corpus lint or verifier, not a synthetic test alone;
- **single-shape fix:** one synthetic test plus a value probe when the shape is value-visible.

## Gates and Commands

```bash
cd tests/l2oracle

./regress.sh host                 # fast pre-commit gate: build, anchors, t0/t3/t1, all-junit, census
./regress.sh                      # host + bootl2 + live legs
./regress.sh all                  # same as bare regress.sh; `boot` stays opt-in
./regress.sh boot --boots 3       # opt-in panic poll
./regress.sh oracle               # force-vs-host value diff in its own boot
./regress.sh aotoracle            # pure L2/L2 AOT value leg (opt-in)
./boot-l2.sh --scan LOG           # score a captured serial log
```

Phase groups:

| Group | Phases |
|-------|--------|
| `host` | `build anchors t0 t3 t1 alljunit census` |
| `live` | `bootl2 isobuild oracle mauve` |
| `all` | default: host + live, **without** `boot` |

`boot` is deliberately opt-in: it costs an image build plus boot attempts, and the panic it reports is not actionable while known bugs are open. `bootl2` **is** in the default flow and runs before `isobuild`, so the oracle builder always restores the default L1A bootimage afterwards (ANCHOR-L2-170).

A phase's exit status is its verdict. No phase may end on an incidental command: a trailing `grep` once turned a failing census into PASS.

## Mauve Integration

Mauve testlets run against both noforce and forced L2, and `mauve_diff.sh` cancels checks that fail on the host too. That rule matters: the Acunia `ArrayList` suite expects `trimToSize()`/`ensureCapacity()` not to bump `modCount`, but JDK 8's `ArrayList` does and throws `ConcurrentModificationException`. Patching `java.*` to satisfy an obsolete test would make JNode diverge from the JDK.

Reports must be judged per testlet. Cross-testlet state previously produced phantom `Class.*` regressions, and a "fixed" case once turned out to be a host-JDK semantic difference.

## CI Wiring

`.github/workflows/ant.yml` runs `boot32-L2` as a separate job:

- builds a 32-bit ISO with `-Djnode.compiler=L2 -Djnode.jit.compiler=L2`, dropping the bootimage and both kernel blobs so the L1A image cannot be reused;
- verifies the build log names the compiler union (`Compiling using X86-Stub and X86-L2 compilers`, `Compiler union X86-Stub X86-L2`);
- re-masters with `menu-ci-32.lst` and boots under `qemu-system-x86_64 -M pc,accel=kvm:tcg -cpu pentium -m 2048`;
- waits up to 1800 s for `System has finished` (TCG needs the ceiling; KVM finishes in about two minutes);
- fails on `CompileError|Error in compilation|panic|FATAL|Unbalanced item handling`.

The job originally invoked `mk-ox-iso.sh`, whose `ox/` probe staging compiles against the per-machine `/tmp/jars/mauve` path and died on CI runners before producing an ISO. A boot smoke test does not need the probes, so CI now builds the ISO directly with `build.sh` while keeping the stale-image guards.

## Gotchas

- **Verify the artifact, not the intention.** Assert which image is on the CD and which plugin entry is default. A host-phase build with `-Djnode.compiler=L2` can overwrite the same ISO path.
- **Verify the class, not the source.** `javap` an anchor per fix; a stale class once produced a fake red proof.
- **One workload per guest boot.** Superposition produced a phantom regression, a phantom fix and a GC loop in one evening.
- **Measure the guest's own unforced value before calling a force-only diff a bug.** That measurement retired the `classLiteral`/`getModifiers` "bug" as host semantics.
- **No fixed sleeps.** Probe, then act.
- **The census needs a naming service.** Without it, `ClassDecoder.getNativeCodeReplacement` NPEs and roughly 90 methods are misreported as missing classes.
- **A blind lint is worse than none.** It reads like a clean bill of health while proving nothing.
- **`serial_mux` wedge detection is configurable.** `JNODE_SERIAL_WEDGE_SILENCE` prevents a long guest compile from being mistaken for a wedged UART.
- **The `aotoracle` leg uses the full plugin entry.** The tests entry has an intermittent plugin-start exception spectrum (NNF/NPE/IAE) that would make the serial-log score flaky for reasons unrelated to AOT values.

## Related Pages

- [[L2-Compiler-Deep-Dive]] — the compiler pipeline, SCCP-lite, register allocation and codegen
- [[JIT-Compilers]] — L1/L2 tiering and where L2 sits
- [[Compiler-IR]] — IR, SSA and quad structure used by the oracle's forced compiles
- [[Core-Test-Suite]] — host JUnit suites that include the L2 pipeline tests
- [[Testing]] — overall JUnit and boot-test strategy
- [[GitHub-Actions-Workflows]] — `boot32-L2` and Mauve CI jobs
- [[JNode-Serial-Skill]] — serial mux transport used by `run_oracle.sh`
- [[GitHub-Actions-Workflows]] — per-instance QEMU boot used by the live gates (see also `.opencode/skills/jnode-qemu/SKILL.md`)
