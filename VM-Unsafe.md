# VM Unsafe

> Low-level operations for direct memory access, hardware I/O, and VM introspection in JNode.

## Overview

`org.jnode.vm.Unsafe` (often called "VM Unsafe" to distinguish from `sun.misc.Unsafe`) provides a constrained set of low-level operations unavailable in standard Java. Unlike `sun.misc.Unsafe`, it is restricted to classes annotated with `@MagicPermission` and exposes only a carefully curated API. The class is complemented by `UnsafeX86` for x86-specific operations like MSR read/write and CPUID.

VM Unsafe is a bridge between Java and the native world without JNI—the JIT compiler recognizes `Unsafe` calls and emits direct machine instructions.

## Key Components

| Class / File | Role |
|---|---|
| `core/src/core/org/jnode/vm/Unsafe.java` | Main API: memory access, memory blocks, debug output, CPU operations, port I/O |
| `core/src/core/org/jnode/vm/BaseVmArchitecture.java` | `getNativePageSize()` — the 4 KiB page size exposed to `sun.misc.Unsafe.pageSize()` |
| `core/src/core/org/jnode/vm/x86/VmX86Architecture.java` | `NATIVE_PAGE_SIZE = 0x1000` |
| `core/src/core/org/jnode/vm/x86/UnsafeX86.java` | x86-specific: GDT/TSS, MSR, CPUID, VBE, AP boot code |
| `core/src/core/org/jnode/vm/compiler/BaseMagicHelper.java` | Base helper recognizing Unsafe calls during compilation |
| `core/src/core/org/jnode/vm/x86/compiler/l1a/MagicHelper.java` | L1 compiler intrinsic generation for Unsafe operations |
| `core/src/core/org/jnode/vm/x86/compiler/l2/MagicHelper.java` | L2 compiler intrinsic generation for Unsafe operations |
| `core/src/native/x86/unsafe.asm` | Assembly helpers (e.g., `Unsafe.yieldPoint` via `INT 0x30`) |

## How It Works

### Security Model

`@MagicPermission` annotation marks classes allowed to use `Unsafe`. Any class using `Unsafe` or `VmMagic` methods must carry this annotation. The JIT compiler checks this at compile time and refuses to compile calls from unmarked classes.

```java
@MagicPermission
public final class Unsafe {
    // All public methods are accessible from @MagicPermission classes
}
```

### Memory Operations

`Unsafe` provides typed bulk memory operations that map directly to native `memset`/`memcpy` equivalents:

```java
Unsafe.setInts(addr, value, count);   // memset to int
Unsafe.setLongs(addr, value, count);  // memset to long
Unsafe.setObjects(addr, object, count); // set object references
Unsafe.clear(memPtr, size);           // zero memory (SLOT_SIZE aligned)
Unsafe.copy(src, dest, size);         // memcpy (non-overlapping)
```

Each typed variant includes bitwise AND/OR/XOR operations for atomic modifications without a loop.

### Direct Memory Blocks

Since 2026-11 `Unsafe` exposes the VM's raw memory block allocator, which is what backs `sun.misc.Unsafe.allocateMemory`/`freeMemory` (see [[OpenJDK-Patches]]):

```java
Unsafe.allocateMemoryBlock(size);   // claim a 64 KiB-granular RAM block, returns its base
Unsafe.freeMemoryBlock(base);       // return the block to MemoryBlockManager
```

`MemoryBlockManager` hands out real RAM blocks from the same pool the heap grows from. `sun.misc.NativeUnsafe` returns `base + 8` to Java and stores the requested size in the 8-byte header, so `reallocateMemory` can copy `min(old, new)` without a side table. `Unsafe.pageSize()` is `BaseVmArchitecture.getNativePageSize()` (`0x1000`), **not** `getPageSize(region)` — the latter is the VM's 4 MiB mapping granularity and would make every direct buffer allocate `cap + 4 MiB`.

### Debug Output

`Unsafe.debug(...)` is the only logging mechanism available before the class library is initialized. Unlike `System.out.println`, it requires no object allocation or synchronization.

```java
Unsafe.debug("boot: ");
Unsafe.debug(42);
Unsafe.debug(new Address(0x1000));
Unsafe.debugStackTrace(); // print current stack to debug console
```

### CPU Operations

x86-specific operations via `UnsafeX86`:

```java
UnsafeX86.getCR3();           // Read CR3 register (page directory pointer)
UnsafeX86.getCPUID(input, result); // CPU identification
UnsafeX86.readMSR(index);      // Read Model Specific Register
UnsafeX86.writeMSR(index, value); // Write Model Specific Register
UnsafeX86.getMultibootMMap(); // Get GRUB memory map
```

### Port I/O

Direct x86 port access for hardware communication:

```java
Unsafe.inPortByte(portNr);
Unsafe.inPortWord(portNr);
Unsafe.inPortDword(portNr);
Unsafe.outPortByte(portNr, value);
Unsafe.outPortWord(portNr, value);
Unsafe.outPortDword(portNr, value);
```

Used by drivers (IDE, serial) to communicate with hardware via standard I/O port ranges.

### Address Information

System memory layout queries:

```java
Unsafe.getMemoryStart()/getMemoryEnd()     // Available physical memory
Unsafe.getKernelStart()/getKernelEnd()     // Kernel image bounds
Unsafe.getBootHeapStart()/getBootHeapEnd() // Boot-time heap
Unsafe.getInitJarStart()/getInitJarEnd()   // Embedded plugin JAR
```

### Jump Table

`Unsafe.getJumpTable()` and `Unsafe.getJumpTableEntry(index)` provide access to the native method dispatch jump table. This requires `JNodePermission("getJumpTable")` and is used by the JIT to resolve native method addresses.

## Gotchas

- **No JNI**: Unsafe methods are not native in the traditional sense—they have no JNI overhead. The JIT compiler recognizes the class name and emits inline assembly directly.
- **`@MagicPermission` required**: Any class calling Unsafe methods must be annotated. The compiler enforces this.
- **32-bit vs 64-bit**: Some methods (e.g., `getJumpTableEntry`) use architecture-specific `ReferenceSize` to compute offsets.
- **Alignment for clear**: `Unsafe.clear()` requires `memPtr` to be `VmObject.SLOT_SIZE` aligned and `size` to be a multiple of `SLOT_SIZE`.
- **VBE is deprecated**: `Unsafe.callVbeFunction` is explicitly marked bogus and untested—avoid it.
- **`UnsafeObjectResolver`**: Inner class extending `ObjectResolver` for object-to-address mapping during boot image assembly.
- **Memory blocks are not the heap.** `allocateMemoryBlock` returns raw RAM from `MemoryBlockManager`; nothing tracks it for GC, so a missing `freeMemoryBlock` leaks until reboot.
- **`pageSize()` is the native page size.** Do not substitute `getPageSize(region)`; it reports the 4 MiB mapping granularity and is the wrong unit for `Unsafe`/direct-buffer accounting.

## Related Pages

- [[VM-Magic]] - Parent framework containing Unsafe, VmMagic, and magic annotations
- [[Code-Conventions]] - `@MagicPermission` usage guidelines
- [[Memory-Management]] - How Unsafe fits into the memory subsystem
- [[Unboxed-Types-and-VM-Magic]] - Address, Word, Offset types used by Unsafe APIs
- [[JIT-Compilers]] - How MagicHelper generates code for Unsafe calls
- [[Resource-Management]] - Port I/O used by drivers