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
| `core/src/openjdk/vm/java/lang/*.java` | Java language runtime patches (String, Process, Throwable, `NativeThread`, etc.) |
| `core/src/openjdk/vm/java/io/*.java` | I/O system patches (File, Console, Object streams, adopted OpenJDK streams and their `Native*` implementations) |
| `core/src/openjdk/vm/java/nio/*.java` | Adopted OpenJDK NIO native hooks (`NativeBits`, `NativeMappedByteBuffer`) |
| `core/src/openjdk/vm/sun/misc/NativeUnsafe.java` | `sun.misc.Unsafe` natives, including direct memory backed by `MemoryBlockManager` |
| `core/src/openjdk/vm/sun/misc/NativeVM.java` | VM thread-state and process natives |
| `core/src/openjdk/vm/java/net/*.java` | Network API patches (Socket, Datagram, InetAddress) |
| `core/src/openjdk/vm/java/awt/*.java` | AWT native peer implementations |
| `core/src/openjdk/vm/sun/misc/*.java` | Sun internal classes (Unsafe, Signal, VM support) |
| `core/src/openjdk/vm/java/lang/invoke/*.java` | JDK 8 `java.lang.invoke` native stubs (`NativeMethodHandle`, `NativeMethodHandleNatives`, `NativeAnonymousClassLoader`) |
| `core/src/openjdk/vm/sun/management/*.java` | Management and diagnostic interfaces, including `NativeVMManagementImpl` |
| `core/src/openjdk/vm/sun/font/*.java` | Font rendering native implementations (`NativeFreetypeFontScaler`) |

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

### Example: Adopted java.io Streams and Their `Native*` Replacements

Since classlib `2026.11.22_01` the class library ships the OpenJDK `java.io` file classes (`FileInputStream`, `FileOutputStream`, `RandomAccessFile` and the solaris `FileDescriptor`) in place of the GNU Classpath ones. Their native methods must be provided by the VM, through the same `Native*` replacement mechanism:

| Class | Native methods implemented |
|---|---|
| `NativeFileInputStream` | `open`, `read`, `readBytes`, `skip`, `available`, `close0`, `initIDs` |
| `NativeFileOutputStream` | `open`, `openAppend`, `write`, `writeBytes`, `close0`, `initIDs` |
| `NativeRandomAccessFile` | `open`, `read`, `readBytes`, `write`, `writeBytes`, `seek`, `getFilePointer`, `length`, `setLength`, `close0`, `initIDs` |
| `NativeFileDescriptor` | `sync`, `initIDs` |

The stream classes stay byte-identical to upstream: they have no field for the open handle. `java.io.VMIOUtils` keeps the `FileDescriptor → VMFileHandle` association, so a descriptor shared by several streams also shares the handle. Every implementation works against the JNode VFS (`VMFileSystemAPI` / `VMFileHandle`):

- `open` normalises through `VMFile.getNormalizedPath` and opens with `VMOpenMode.READ`, `WRITE` or `READ_WRITE`; `NativeRandomAccessFile` mirrors the private `O_RDONLY = 1` / `O_RDWR = 2` constants.
- **Append is emulated.** `VMOpenMode` has no append mode, so `openAppend` opens `WRITE` and seeks to the end of the file — the same limitation the GNU Classpath channel implementation had.
- `setValid` mirrors the descriptor's validity in the solaris `FileDescriptor`'s `int fd` through `sun.misc.SharedSecrets.getJavaIOFileDescriptorAccess()` (`1` valid, `-1` invalid), so `getFD().valid()` reports correctly without a handle field.
- `FileInputStream.skip` caps the position at the file length; reads past EOF return `-1`.
- `FileDescriptor.sync()` calls `VMFileHandle.flush()`. The missing primitive was added to the interface and `FileHandleImpl.flush()` delegates to `FSFile.flush()`, so `sync()` has the same durability guarantee as `close()` (ext2 writes the inode/superblock, jfat the FAT and directory entries, jifs its metadata). A flush failure becomes `SyncFailedException`; standard streams and unconnected descriptors have no handle and are ignored.
- `initIDs()` is a no-op: the JNode VM has no JNI field offsets to cache.

### Example: Adopted OpenJDK `java.nio` Buffers

Classlib `2026.11.24_01` replaced the GNU Classpath `java.nio` buffers with the OpenJDK ones. The VM-side overlay had to follow:

| Class / File | Change |
|---|---|
| `core/src/classpath/vm/java/nio/MemoryRawData.java` | Now implements `sun.nio.ch.DirectBuffer`; `wrap()` builds the buffer through the viewed-buffer constructor so the `viewedBuffer` chain keeps the `MemoryRawData`, its `MemoryResource` and the resource owner alive for the buffer and all duplicates/slices. The constructor that claimed a memory resource itself is gone. |
| `core/src/openjdk/vm/java/nio/NativeBits.java` | New `Bits.copyFrom*`/`copyTo*` natives over `Unsafe`/`MemoryBlockManager`. |
| `core/src/openjdk/vm/java/nio/NativeMappedByteBuffer.java` | New `isLoaded0`/`load0`/`force0`, inert because JNode has no mapped-file support yet. |
| `core/src/classpath/vm/java/nio/NativeVMDirectByteBuffer.java` | Deleted; it was the replacement for the deleted `java.nio.VMDirectByteBuffer`. |
| `core/descriptors/org.classpath.core.xml` | Exports `sun.nio.ch.DirectBuffer` and drops the `gnu.java.nio.charset.*` export the classlib no longer ships. |
| `all/conf/core-classes.txt` | Precompiles `java.nio.Bits` and `java.nio.HeapByteBuffer*`. |

The precompile list is load-bearing. `java.nio.Bits.<clinit>` calls `Unsafe.getUnsafe()` and the JIT itself uses `ByteBuffer.wrap`, so a runtime recompile of `Bits` (or a heap buffer) from inside another compile recurses without bound. The reported symptom was an `int 0x31` stack overflow right after `Initialize BootLog`.

### Example: NativeUnsafe — Direct Memory via MemoryBlockManager

`sun.misc.Unsafe`'s raw-memory natives are no longer `UnsatisfiedLinkError` stubs. They are implemented on top of the VM's memory block allocator:

- `org.jnode.vm.Unsafe` gains `allocateMemoryBlock`/`freeMemoryBlock`, bridged to `MemoryBlockManager` — real 64 KiB-granular RAM blocks from the same pool the heap grows from.
- `NativeUnsafe.allocateMemory` claims a block and returns `base + 8`, storing the requested size in the 8-byte header. `freeMemory` returns the block to the allocator; `reallocateMemory` copies `min(old, new)` using the stored old size, so no global bookkeeping map is needed. (A `Map<Long,MemoryResource>` instead crashed the boot: touching it from `Bits.<clinit>` initialized `NativeUnsafe` mid-JIT and re-entered the compiler.)
- `setMemory`/`copyMemory` use 4-byte words with byte tails; an early-boot fallback keeps the `Bits` byte-order probe working before the block manager exists.
- `pageSize()` uses `BaseVmArchitecture.getNativePageSize()` (`VmX86Architecture.NATIVE_PAGE_SIZE = 0x1000`), deliberately not `getPageSize(region)` — that is the VM's 4 MiB mapping granularity and would make every direct buffer allocate `cap + 4 MiB`.
- `sun.misc.Unsafe`, `sun.misc.NativeUnsafe` and `sun.reflect.Reflection` are precompiled in `core-classes.txt`: `Unsafe` must be AOT-compiled for `Bits.<clinit>`, and `Reflection` because `Unsafe.getUnsafe()` calls `Reflection.getCallerClass`.

### Example: NativeThread — the OpenJDK `java.lang.Thread`

`2026.11.27_01` replaces the GNU Classpath `Thread` with the OpenJDK one (OpenJDK 6 at that release; the classlib later moved to the OpenJDK 7 level). The VM-side overlay is `core/src/openjdk/vm/java/lang/NativeThread.java` (16 native methods), replacing the old `classpath/vm` implementation. The scheduler-side design is covered in [[Core-Thread-Scheduling]]; the native-method contract is:

| Area | Behaviour |
|---|---|
| `setPriority0` | The hook the Classpath `Thread` used in its constructor; JNode creates the `VmThread` there, so `vmThread` is never null |
| `start0` | Rebinds isolate statics before the thread starts (`switchToIsolate` only touches the current thread's processor) |
| `isAlive`, `getThreadState` | Read the mirrored `Thread.threadStatus` |
| `stop0` | Calls `VmThread.stop`, which now works because `resume0` tolerates a non-suspended thread |
| `park`/`unpark` | Keep a `WeakHashMap`; a parked thread is strongly reachable via `VmThread.javaThread`, so the key cannot be collected |
| `createJavaThread` | Replaces `createVmThread`; seeds the context class loader with the system loader so VM-created threads no longer return null |

### Example: NativeUnsafe (thread park/unpark)

The same `NativeUnsafe.java` patch also provides:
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

### Example: `java.lang.invoke` — JDK 8 Stub Surface

Classlib `2026.12.13_01` switched to the OpenJDK 8 (jdk8-b132) `java.lang.invoke` implementation. JNode does not implement method-handle linking, so the VM side is a deliberate stub surface:

- `NativeMethodHandleNatives` registers the 8 natives (`resolve`, `getMembers`, the field-offset/base natives, `setCallSiteTargetNormal`/`Volatile`, `init`/`expand`) so class initialization succeeds. `resolve` returns a `MemberName` type but the linking paths throw `UnsupportedOperationException`.
- `NativeMethodHandle` declares `invokeExact`/`invoke`/`invokeBasic` and `linkToVirtual`/`Static`/`Special`/`Interface` with the polymorphic `(Object[])Object` signature.
- `NativeReflection` gains the no-arg `getCallerClass()` that Java 8's `MethodHandles.lookup()` needs.
- `NativeUnsafe.shouldBeInitialized` backs the invoke initialization barriers.
- `NativeAnonymousClassLoader` matches the JDK 8 `AnonymousClassLoader` native.
- The core descriptors export `java.lang.invoke.*`, `sun.invoke.*` and the VM overlay packages.

Handle creation still fails with a clear `UnsupportedOperationException`. The stubs exist so the class library can initialize and the rest of the VM can boot; they are not a working invoke implementation.

### Example: `sun.management` Native Surface

`NativeVMManagementImpl` was missing two natives declared by the 7-level `VMManagementImpl`, so the class failed to link. `isThreadAllocatedMemoryEnabled` reports `false` (JNode has no thread-allocated-memory accounting) and `getUptime0` returns the time since the current isolate came up. `getVmArguments0`'s helper declared `String` where the native is `String[]`, leaving it unmarshalled and breaking `RuntimeMXBean.getInputArguments()` with an NPE; it now returns an empty array, which is correct for a CD-booted VM with no `java` command line.

Together with the `2026.12.10_02` classlib these took `OperatingSystemMXBeanTest`, `RuntimeMXBeanTest` and `ClassLoadingMXBeanTest` from red to passing.

### Example: `sun.font` — Fontconfig Fallback and Scaler Signature

Classlib `2026.12.12_01` makes `sun.font.FontManager` skip the fontconfig path when the `GraphicsEnvironment` is not a `SunGraphicsEnvironment`. JNode's is `org.jnode.awt.JNodeGraphicsEnvironment`, so `getFontConfigFUIR()` used to reach fontconfig machinery without the Sun GE natives and now returns a plain logical font early.

Separately, `NativeFreetypeFontScaler.createScalerContextNative` declared an extra boolean parameter that the classlib declaration does not have, so native replacement lookup failed with `ClassFormatError`. `sun.font` is exported from `rt.vm` so the `sun.font.Native*` replacements are included in `jnode-core.jar` and the system RtJar.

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
- **The adopted java.io streams hold no handle field.** The descriptor→handle map in `VMIOUtils` is the single association; a descriptor shared by two streams shares one `VMFileHandle`.
- **Append is not a real open mode.** `openAppend` is `WRITE` plus seek-to-end; a concurrent writer can still interleave after the seek.
- **`FileDescriptor.sync()` is only as durable as `FSFile.flush()`.** It shares the close-time flush path and does not force a FAT copy beyond that.
- **`java.lang.invoke` is a boot-enabling stub, not an implementation.** Do not treat a successful class initialization as working method handles; creation still throws `UnsupportedOperationException`.
- **The `sun.management` helper signatures must match the natives exactly.** A `String` helper for a `String[]` native returns unmarshalled garbage and breaks `RuntimeMXBean.getInputArguments()` with an NPE.
- **`classlib.jar` version sensitivity now includes the `java.io`, `java.nio`, `java.lang.Thread` and `java.lang.invoke` classes.** `2026.11.22_01` replaced the GNU Classpath file streams with OpenJDK's, `2026.11.24_01` replaced the `java.nio` buffers (and dropped the GNU charset package), and `2026.11.27_01` replaced `java.lang.Thread`. The `Native*` classes must track the native method signatures of the shipped classlib.
- **`java.nio.Bits` and the heap buffers must be AOT-compiled.** `Bits.<clinit>` calls `Unsafe.getUnsafe()` and the JIT uses `ByteBuffer.wrap`; a runtime recompile from inside another compile recurses until the stack overflows. Keep `Bits`/`HeapByteBuffer*` in `core-classes.txt`.
- **Direct memory needs no side map.** The requested size lives in the 8-byte header of the block; a `Map<Long,MemoryResource>` initialized mid-JIT re-entered the compiler and crashed the boot.
- **`Unsafe.pageSize()` is the native page size (4 KiB), not the VM mapping granularity (4 MiB).** Using the latter would make every direct buffer allocate `cap + 4 MiB`.
- **The `java.nio` overlays preserve the `viewedBuffer` chain.** A duplicate or slice must keep the `MemoryRawData` and its resource alive; do not reintroduce a constructor that claims the resource without linking it.

## Related Pages

- [[Class-Library-Integration]] - Full integration architecture
- [[Class-Library]] - Basic class library documentation
- [[VM-Magic]] - Magic annotations for VM integration
- [[OpenJDK]] - OpenJDK project context
- [[Java-API]] - Java API coverage in JNode
- [[X87-FPU-Support]] - The x87 control word and JLS float→int conversion the patched library depends on
- [[Core-Test-Suite]] - Host-runnable `StrictMathTest` mirror for the patched math functions
- [[VM-Class-Manager]] - Java 7 class-file read support used by patched library classes
- [[FileHandle-Implementation]] - The `VMFileHandle`/`FileHandleImpl` implementation behind the adopted streams and `FileDescriptor.sync()`