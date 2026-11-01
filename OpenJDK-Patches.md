# OpenJDK Patches

> VM-specific implementations of OpenJDK classes for JNode compatibility.

## Overview

OpenJDK Patches are JNode's approach to modifying the standard Java class library for its custom JVM. Instead of using traditional patch files applied to source code, JNode provides complete VM-specific implementations of OpenJDK classes that replace the standard implementations at build time.

This approach allows JNode to:
- Connect standard Java classes to JNode's native subsystems (file I/O, network, graphics)
- Maintain API compatibility with standard Java while using JNode-specific internals
- Avoid JNI by implementing native methods directly using VM Magic annotations

## Key Components

| Class / File | Role |
|---|---|
| `core/src/openjdk/vm/java/lang/*.java` | Java language runtime patches (String, Process, Throwable, etc.) |
| `core/src/openjdk/vm/java/io/*.java` | I/O system patches (File, Console, Object streams) |
| `core/src/openjdk/vm/java/net/*.java` | Network API patches (Socket, Datagram, InetAddress) |
| `core/src/openjdk/vm/java/awt/*.java` | AWT native peer implementations |
| `core/src/openjdk/vm/sun/misc/*.java` | Sun internal classes (Unsafe, Signal, VM support) |
| `core/src/openjdk/vm/sun/management/*.java` | Management and diagnostic interfaces |
| `core/src/openjdk/vm/sun/font/*.java` | Font rendering native implementations |

## How It Works

### Patch Mechanism

1. **Build-Time Resolution**: During boot image creation, classes in `core/src/openjdk/vm/` take precedence over the same classes from `classlib.jar`.

2. **Native Method Binding**: Each patch class implements `native` methods that connect to JNode's VM using `@MagicPermission` and `VmMagic` intrinsics.

3. **Package Preservation**: Patches maintain their original package names (`java.*`, `sun.*`, `com.sun.*`) to ensure compatibility with code expecting those namespaces.

### Example: NativeFileSystem

The `NativeFileSystem.java` patch replaces `java.io.FileSystem` to provide:
- JNode-specific path resolution
- Integration with JNode's VFS layer
- Permission and attribute handling via JNode's security model

### Example: NativeUnsafe

The `NativeUnsafe.java` patch provides:
- Direct memory access without JNI
- Object field offset calculations
- Thread park/unpark using JNode's scheduler

### Example: NativeStrictMath — the `sin` Hang

`core/src/openjdk/vm/java/lang/NativeStrictMath.java` is JNode's fdlibm-derived `java.lang.StrictMath`. It is explicitly excluded from the JNode `header-fix` target (`all/build.xml:830`) because it retains its GNU Classpath headers. An identical copy lives at `core/src/test/org/jnode/test/StrictMathTest.java` so the functions can be exercised on a normal JVM.

The kernel `remPiOver2(double[] x, double[] y, int e0, int nx)` multi-precision argument-reduction loop declares a `boolean recompute` flag, sets it to `true` when the 24-bit chunk distillation of `x * 2/pi` needs more `TWO_OVER_PI` terms, and loops with `while (recompute)`. The flag was set but never cleared, so the first time the recomputation branch fired the method never returned — a pure livelock at 100% CPU with no exception and no allocation growth.

```diff
  do {
+     recompute = false;
      // Distill q[] into iq[] reversingly.
```

`remPiOver2(double, double[])` is only entered for `|x| > TWO_20 * PI/2 ≈ 1.647e6`; `sin`, `cos` and `tan` all call it, and `java.lang.Math` delegates to `StrictMath`. So a single guest `Math.sin(x)` with a triggering `x` froze the whole VM. For exact powers of two the condition holds when `e0 ∈ {23,24,25,26}` — `sin(2^46)` was the minimal reproducer. This is **not** the OpenJDK `haveTan`/`takeTan` static cache; JNode's fdlibm port has no such cache.

Because `StrictMath` is a *VM-side* class, the livelock happens in Java code inside the kernel's address space, so timer threads stop progressing and the machine appears completely dead. See [[X87-FPU-Support]] for the full control-word and conversion story that StrictMath's results depend on.

### Example: NativeStrictMath — `hypot` Overflow

`e5890f622` (#419/#425) replaced the naive `hypot` implementation with the scaled form. The old code computed `sqrt(x*x + y*y)`; for large finite inputs the two squares overflow to infinity, so a result that should be finite became `Infinity`. The current implementation:

```java
x = abs(x);
y = abs(y);
if (x == Double.POSITIVE_INFINITY || y == Double.POSITIVE_INFINITY) return Double.POSITIVE_INFINITY;
if (x != x || y != y) return Double.NaN;
if (x == 0) return y;
if (x < y) { double t = x; x = y; y = t; }
double mx = x;
int exp = (int) (Double.doubleToLongBits(mx) >> 52) - 1023;
if (exp < -20) { x *= TWO_54; y *= TWO_54; }
double r = y / x;
return mx * sqrt(1 + r * r);
```

The scale factor keeps the intermediate `r*r` near 1, and `mx * sqrt(...)` reconstructs the magnitude without squaring the original operands. The same commit removed dead debug assertions from the file.

`StrictMath` is a VM-side class (see the `sin` livelock above), so a numerical defect here is not an application exception; it silently produces wrong results in every guest calculation that calls `Math.hypot`.

## Gotchas & Non-Obvious Behavior

- **No JNI**: All native methods use VM Magic instead of JNI, requiring special compiler support.
- **Package Identity**: Patches must match the exact package of the class they replace.
- **Version Sensitivity**: Patches must track the version of OpenJDK used in classlib.jar.
- **Incomplete Coverage**: Not all OpenJDK classes are patched—some use GNU Classpath equivalents.
- **Some files are excluded from `header-fix`**: `all/build.xml:830` lists `core/src/openjdk/**/*.java` but excludes `java/lang/NativeStrictMath.java`, so editing it does not require touching license headers. Editing a non-excluded file does.
- **Patched library code is VM code**: a bug in a class like `StrictMath` is a VM livelock or crash, not an application-level exception. It cannot be caught and it starves the scheduler.
- **`X86CompilerHelper.emitF2I`/`emitF2L` fix conversions for *all* patched library code.** Every `d2i`/`f2l` inside `classlib.jar` benefits; that is why the JLS conversion fix could not be scoped to the JIT.
- **`hypot` must not square the operands directly.** `x*x + y*y` overflows for large finite inputs; the scaled `sqrt(1 + (y/x)^2)` form is the contract.
- **A dead assertion can hide a numerical bug.** The old `hypot` was accompanied by debug assertions that did not exercise overflow; removing them was part of the cleanup, not a regression risk.

## Related Pages

- [[Class-Library-Integration]] - Full integration architecture
- [[Class-Library]] - Basic class library documentation
- [[VM-Magic]] - Magic annotations for VM integration
- [[OpenJDK]] - OpenJDK project context
- [[Java-API]] - Java API coverage in JNode
- [[X87-FPU-Support]] - The x87 control word and JLS float→int conversion the patched library depends on
- [[Core-Test-Suite]] - Host-runnable `StrictMathTest` mirror for the patched math functions
- [[VM-Class-Manager]] - Java 7 class-file read support used by patched library classes