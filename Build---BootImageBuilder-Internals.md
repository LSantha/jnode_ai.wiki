# Build - BootImageBuilder Internals

> The BootImageBuilder (JNode Linker) combines precompiled Java classes, native kernel code, and bootstrap data into a single bootable executable image.

## Overview

The **BootImageBuilder** is JNode's equivalent of a static linker. It takes the nano-kernel (pre-assembled x86 code), pre-compiled Java classes, and bootstrap data structures, and combines them into a single binary that can be booted by GRUB. The resulting image follows the Multiboot specification and contains:

1. Native kernel code (assembly-compiled functions)
2. Compiled Java bytecode (native x86 machine code)
3. Object headers and type information blocks (TIBs)
4. Static field tables
5. Initial thread stack
6. Bootstrap heap

## Key Components

| Class / File | Role |
|---|---|
| `builder/src/builder/org/jnode/build/x86/BootImageBuilder.java` | Main builder - combines kernel + classes + bootstrap data |
| `builder/src/builder/org/jnode/build/AbstractBootImageBuilder.java` | Base class - class loading, compilation, emission |
| `core/src/core/org/jnode/vm/classmgr/ObjectLayout.java` | Object header size constants |
| `core/src/core/org/jnode/vm/classmgr/VmMethodCode.java` | Compiled method representation |
| `core/src/core/org/jnode/vm/classmgr/VmSharedStatics.java` | Static fields table |
| `core/src/core/org/jnode/boot/Main.java` | Entry point called by boot image |
| `core/src/native/x86/kernel.asm` | Nano-kernel source |
| `core/src/native/x86/vm.asm` | VM support routines |

## How It Works

### Binary Layout

The boot image follows this memory layout (low to high addresses):

```
+------------------+ <- LOAD_ADDR (1MB)
| Multiboot Header |
+------------------+
| Native Kernel    | <- Copied from ELF kernel.asm
| (vm.asm, etc.)   |
+------------------+ <- JUMP_MAIN_OFFSET
| Bootstrap Code   | <- Intro code, jumps to Main.vmMain
+------------------+
| VmSystemObject   | <- Initial stack (VmThread.STACK_OVERFLOW_LIMIT)
+------------------+ <- bootHeapStart
| Boot Heap        | <- Pre-allocated objects, class data, compiled code
+------------------+ <- bootHeapEnd, imageEnd
| Page Alignment   | <- Aligned to 4KB
+------------------+
```

The **Multiboot Header** (lines 596-640 in BootImageBuilder.java) marks the image as Multiboot-compliant for GRUB loading.

### Class Pre-Resolution

Classes are pre-loaded and pre-resolved before being written to the image:

1. **VmType.initializeForBootImage()** - Creates core system classes (line 482)
2. **vmClass.link()** - Resolves constant pool references (AbstractBootImageBuilder.java:231)
3. **vmClass.resolveCpRefs()** - Fully resolves class hierarchy and method references
4. **vmClass.compileBootstrap()** - Compiles to native x86 code

The **BuildObjectResolver** (builder/src/builder/org/jnode/build/BuildObjectResolver.java) resolves all Java object references to their final memory offsets during the build, rather than at runtime.

```java
// From AbstractBootImageBuilder.java:217-268
private final void compileClasses(NativeStream os, BaseVmArchitecture arch) {
    for (VmType<?> vmClass : clsMgr.getLoadedClasses()) {
        vmClass.link();
        if (!vmClass.isCpRefsResolved() && compHigh) {
            vmClass.resolveCpRefs(/*clsMgr*/);
        }
        vmClass.compileBootstrap(compiler, os, optLevel);
    }
}
```

### Native Kernel Entry-Pointing

The kernel entry sequence is:

1. **GRUB** loads the boot image at `LOAD_ADDR` (1MB / 0x100000)
2. **Multiboot header** tells GRUB to use the image
3. **Intro code** (line 277-280 in BootImageBuilder.java) - A jump instruction at `JUMP_MAIN_OFFSET` that transfers control to the Java bootstrap code
4. **initVm()** (line 480-497) - Sets up the VM static fields and STATICS register (EDI/RDI)
5. **initMain()** (line 507-524) - Initializes `Main.pluginRegistry` static field
6. **initVmThread()** (line 416-441) - Sets up the initial thread's stack
7. **initCallMain()** (line 395-407) - Calls `Main.vmMain()` via its native code pointer

```java
// From BootImageBuilder.java:395-407
protected void initCallMain(X86Assembler os) {
    final VmMethod mainMethod = vmMainClass.getMethod("vmMain", "()I");
    final VmInstanceField nativeCodeField = (VmInstanceField) vmMethodClass.getField("nativeCode");
    os.writeMOV_Const(aax, mainMethod);
    os.writeCALL(aax, nativeCodeField.getOffset());
    os.writeRET();
}
```

The **STATICS register** (EDI in 32-bit, RDI in 64-bit) points to the `VmSharedStatics` table, which contains all static field values at fixed offsets.

### Object Emission

Objects are emitted in a specific order (AbstractBootImageBuilder.java:546-594):

1. **VM, processor, class manager** - Core objects
2. **Compiled method list** - All compiled Java methods
3. **Boot class array** - Array of all loaded classes
4. **Statics tables** - Shared and isolated static fields

Each object consists of:
- **Object header** - TIB pointer (type information block) + flags (2 slots)
- **Instance fields** - Follow header, aligned to 8 bytes
- **Compiled code** - Stored in `VmMethodCode` objects

## Gotchas & Non-Obvious Behavior

- **JUMP_MAIN_OFFSET must equal object header size** - The bootstrap jump instruction MUST be placed at exactly the object header offset to align with how Java objects are normally laid out. This is verified at lines 268-274.

- **Emit phase runs twice** - The `emitObjects()` method is called multiple times to ensure all cross-references between objects are resolved before writing (lines 546-594).

- **Statics indices are architecture-dependent** - On 32-bit, jump table entries use index `i`. On 64-bit, they use `i * 2` due to 8-byte slot size (line 719-730).

- **ENABLE_JNASM controls kernel source** - If true, the kernel is assembled at build time from `.asm` files. If false, a pre-built ELF is copied (line 488-491).

- **Blocked objects prevent premature emission** - The `blockedObjects` set delays emission of critical objects (VM, shared statics, class manager) until all references are ready (line 458-463).

## Related Pages

- [[Build-System]] - Overview of the build system
- [[Boot-Sequence]] - GRUB → assembly → VM init → plugin startup
- [[Object-Layout]] - Object header, TIB, field layout, alignment
- [[Type-System-Internals]] - VmType hierarchy, class loading
- [[JNasm-Assembler-Design]] - JNode's custom x86 assembler
- [[Plugin-System]] - Plugin loading in boot image