# JNAsm Dual Assembler

> A proxy assembler that simultaneously produces text assembly listings and binary output, with optional NASM compatibility for build system flexibility.

## Overview

The JNAsm Dual Assembler is a Java-based proxy pattern implementation (`X86DualAssemblerFactory`) that dispatches assembly operations to both a `X86TextAssembler` (human-readable text output) and a `X86BinaryAssembler` (machine code). This dual-mode design serves two purposes: generating readable assembly listings alongside binary output, and providing an abstraction layer that allows the build system to switch between JNasm and external assemblers like NASM or GAS with minimal changes.

The factory uses CGLIB's `Enhancer` to create a dynamic proxy implementing the `X86Assembler` interface. All method calls are intercepted by the `InvocationHandler`, which forwards writes to both the binary and text assemblers simultaneously, while non-write operations (reads, flushes) go only to the text assembler.

## Key Components

| Class / File | Role |
|---|---|
| `builder/src/builder/org/jnode/jnasm/util/X86DualAssemblerFactory.java` | Proxy factory implementing `InvocationHandler`; dispatches write operations to both assemblers |
| `core/src/core/org/jnode/assembler/x86/X86BinaryAssembler` | Produces raw x86 machine code bytes into a `NativeStream` |
| `core/src/core/org/jnode/assembler/x86/X86TextAssembler` | Produces human-readable assembly text (hex bytes + mnemonics) to a `Writer` |
| `builder/src/builder/org/jnode/build/x86/BootImageBuilder.java` | Uses the dual assembler for boot image assembly with optional listing output |
| `builder/src/builder/org/jnode/linker/Elf.java` | ELF object format support via `X86BinaryAssembler` stream |
| `builder/src/test/org/jnode/jnasm/DualAssemblerTest.java` | Validates that JNasm binary output matches the dual-assembler output |

## How It Works

### Proxy Creation

The factory creates a dynamic proxy that implements `X86Assembler`:

```java
public static X86Assembler create(X86TextAssembler textAssembler, X86BinaryAssembler binaryAssembler) {
    return (X86Assembler) Enhancer.create(X86Assembler.class,
        new X86DualAssemblerFactory(textAssembler, binaryAssembler));
}
```

### Write Dispatch

On every `write*` method invocation, the handler captures the binary position before the call, invokes the binary assembler, then captures the position after. The byte difference drives the text assembler output:

```java
if (method.getName().startsWith("write")) {
    int pos1 = binaryAssembler.getLength();
    ret = method.invoke(binaryAssembler, args);
    int pos2 = binaryAssembler.getLength();
    if (listing) {
        textAssembler.print(NumberUtils.hex(pos1));
    }
    textAssembler.print("  ");
    int ln = pos2 - pos1;
    // Print hex bytes (up to 8 on first line, remainder on continuation)
    // Then print the mnemonic via textAssembler
    method.invoke(textAssembler, args);
} else {
    method.invoke(textAssembler, args);
    ret = method.invoke(binaryAssembler, args);
}
```

### Listing Format

When listing mode is enabled, each instruction produces output like:

```
00000010  B8 34 12 00 00    mov eax, 0x1234
00000015  89 C3              mov ebx, eax
00000017  03 58 04           - 0x04[eax]  ; continuation for longer encodings
```

### Non-Write Operations

Non-write operations (e.g., `flush()`, `getBytes()`) are forwarded to both assemblers. The `flush()` call is critical for the text assembler since it buffers output to avoid excessive I/O.

## External Assembler Integration

The build system Ant task (`Asm`) supports both JNasm and NASM via the `enableJNasm` flag:

```java
asm.setEnableJNasm(false);        // Use external assembler instead
asm.setJnasmCompatibilityEnabled(true);  // NASM output must match JNasm
```

The `DualAssemblerTest` validates this by:
1. Assembling via JNasm + dual assembler → binary output (`jnode1.out`)
2. Generating a text assembly file via the dual assembler
3. Feeding that text file to NASM (external assembler)
4. Comparing the NASM output against the JNasm binary

This ensures JNasm and NASM produce identical binaries, confirming assembler compatibility.

## Usage in BootImageBuilder

`BootImageBuilder` creates a dual assembler when verbose assembly output is requested:

```java
X86BinaryAssembler x86BinaryAssembler = new X86BinaryAssembler(getCPUID(), mode, LOAD_ADDR, ...);
if (verboseAsm) {
    X86TextAssembler x86TextAssembler = new X86TextAssembler(new BufferedWriter(...), cpuId, mode);
    nativeStream = X86DualAssemblerFactory.create(x86TextAssembler, x86BinaryAssembler);
} else {
    nativeStream = x86BinaryAssembler;
}
```

## Gotchas & Non-Obvious Behavior

1. **Proxy overhead**: The CGLIB proxy adds reflection overhead per method call. For performance-critical hot paths, direct `X86BinaryAssembler` usage is preferred.

2. **Listing mode off by default**: The `listing` field is private and defaults to `false`. Currently there is no public API to enable it from outside the factory, limiting its use to internal build tooling.

3. **Binary-first dispatch order**: Write operations invoke the binary assembler first (to get the byte count), then the text assembler. This ordering is important because `X86TextAssembler.writeXXX()` needs to print the mnemonic after the hex bytes.

4. **Position tracking**: The text assembler tracks its own position independently from the binary assembler. The hex offset printed is always the binary position, allowing cross-referencing between listing and binary.

5. **CGLIB dependency**: The factory requires `net.sf.cglib:cglib` for proxy generation, pulled in as a builder tool dependency.

6. **No external assembler fallback in production**: The dual assembler itself does not switch between JNasm and external tools. That is handled at the Ant task level (`Asm` task) outside this factory.

## Related Pages

- [[JNasm-Assembler-Design]] - JNode's custom x86 assembler architecture and two-pass assembly
- [[JNAsm-Instruction-Encoding]] - Instruction encoding details (emit methods, addressing modes)
- [[Build-System]] - How JNasm integrates into the Ant build pipeline
- [[Assembly-Files]] - Kernel assembly files assembled during boot image build
