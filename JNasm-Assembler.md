# JNasm Assembler

> JNode's custom x86 assembler with macro preprocessing and instruction encoding.

## Overview

JNasm is JNode's custom Java-based x86 assembler that provides a complete assembly solution integrated directly into the build system. Located in `builder/src/builder/org/jnode/jnasm/`, JNasm enables the entire JNode build to remain self-contained without external assembler dependencies like NASM or MASM. It transforms `.asm` source files into native machine code that becomes part of the boot image, supporting both 32-bit and 64-bit x86 instruction sets with a comprehensive macro preprocessing system.

The assembler plays a critical role in JNode's boot sequence by compiling kernel-level assembly code that handles critical initialization tasks: processor setup, memory management (paging), interrupt handling, and the transition from assembly to Java code execution. The two-pass architecture ensures forward label references and constant definitions are properly resolved before binary emission.

## Key Components

| Class / File | Role |
|---|---|
| `builder/src/builder/org/jnode/jnasm/JNAsm.java` | Main assembler entry point; orchestrates preprocessor and assembler |
| `builder/src/builder/org/jnode/jnasm/assembler/Assembler.java` | Two-pass assembly engine; label and constant resolution |
| `builder/src/builder/org/jnode/jnasm/preprocessor/Preprocessor.java` | Macro processing, include files, symbol substitution |
| `builder/src/builder/org/jnode/jnasm/assembler/Instruction.java` | Represents a single instruction with operands |
| `builder/src/builder/org/jnode/jnasm/assembler/x86/X86Core.java` | Core x86 instruction encoding (emitADD, emitMOV, etc.) |
| `builder/src/builder/org/jnode/jnasm/assembler/x86/X86Support.java` | Hardware support abstraction, addressing modes, instruction dispatch |
| `builder/src/builder/org/jnode/jnasm/assembler/PseudoInstructions.java` | Handles pseudo-ops like DB, DW, TIMES |

## How It Works

### Preprocessing Phase

The preprocessor runs first and handles several key operations essential for modular assembly code:

**Single-line macros** use `#define NAME value` syntax for simple text substitution. The preprocessor maintains a map of these definitions and replaces them during the tokenization phase.

**Multi-line macros** utilize `.macro` / `.endm` blocks that can accept parameters. These enable reusable code patterns like:

```asm
%define KERNEL_BASE 0x100000
%define PAGE_SIZE 4096

.macro setup_page dir
    mov eax, \dir
    or eax, 0x03
    mov [eax], \dir
.endm
```

**Include files** use `.include "file.asm"` to pull in external assembly modules. The `FileResolver` handles path resolution based on the source info's include directories.

### Two-Pass Assembly

JNasm employs a classic two-pass assembly strategy:

1. **Pass 1**: Parse all instructions, collect labels and constants, resolve forward references. The assembler builds internal data structures without emitting code.

2. **Pass 2**: Emit actual machine code using the resolved addresses and constants from pass 1. Each instruction's operands are evaluated against the final addresses.

The code in `Assembler.java` demonstrates this:
```java
public void performTwoPasses(Reader reader, NativeStream asm) throws Exception {
    String data = readToString(reader);
    // 1st pass
    ReInit(new StringReader(data));
    setPass(1);
    jnasmInput();
    assemble((int) asm.getBaseAddr());
    // 2nd pass
    setPass(2);
    instructions.clear();
    ReInit(new StringReader(data));
    jnasmInput();
    emit(asm);
}
```

### Instruction Encoding

The x86 instruction encoding happens in `X86Core`, where each mnemonics (ADD, MOV, JMP, etc.) has dedicated emit methods. The encoding follows Intel specifications with proper handling of:

- **ModR/M bytes** for addressing mode encoding
- **SIB bytes** for indexed addressing
- **Immediate values** of varying sizes (8, 16, 32, 64-bit)
- **Relative offsets** for jumps and calls
- **Prefix bytes** (REX, LOCK, REP, segment overrides)

The `X86Support` class dispatches to the appropriate module based on instruction:
```java
private void emit(String mnemonic, List<Object> operands, int operandSize, Instruction instruction) {
    for (AssemblerModule module : modules) {
        if (module.emit(mnemonic, operands, operandSize, instruction)) {
            return;
        }
    }
    throw new IllegalArgumentException("Unknown instruction: " + mnemonic);
}
```

### Build System Integration

JNasm integrates with `BootImageBuilder` during the build process. When constructing the boot image, the build system invokes:

```java
protected void compileKernel(NativeStream os, AsmSourceInfo sourceInfo) throws BuildException {
    final Map<String, String> symbols = new HashMap<String, String>();
    symbols.put("BITS" + i_bist, "");  // BITS32 or BITS64
    symbols.put("JNODE_VERSION", "'" + version + "'");

    JNAsm.assembler(os, sourceInfo, symbols);
}
```

The assembled kernel code is written directly to the `NativeStream` at the specified base address and becomes part of the final boot image binary.

## Gotchas & Non-Obvious Behavior

1. **Generated parser classes**: The actual parser (`JNAsm` in `assembler/gen/`) and preprocessor (`JNAsmPP` in `preprocessor/gen/`) are auto-generated at build time using ANTLR. They aren't checked into version control.

2. **JNasm syntax differs from standard NASM/YASM**: While similar to Intel syntax, JNasm has specific quirks. For example, the `[BITS 32]` directive uses square brackets rather than the NASM `bits 32` format.

3. **Macro expansion scoping**: Multi-line macros must be carefully scoped. The preprocessor handles parameter substitution with `\param` syntax, but nested macro definitions can create unexpected behavior.

4. **Pass-dependent label resolution**: Forward references to labels work because pass 1 collects all labels, but code that depends on label addresses during pass 1 (for calculations) will see placeholder values.

5. **Register sizing validation**: Mixing incompatible register sizes (e.g., `mov al, eax`) triggers `IllegalArgumentException` with a descriptive error message.

6. **Addressing mode restrictions**: Not all addressing modes are valid for every instruction. The assembler validates combinations and reports allowed modes on error.

7. **Hex constant formats**: Undefined constants can be written as `0xABCD`, just hex digits `ABCD`, decimal `12345`, or octal `755`.

## Related Pages

- [[Build-System]] - BootImageBuilder and build infrastructure that invokes JNasm
- [[Assembly-Files]] - Kernel assembly files (kernel.asm, vm.asm, mm32.asm, etc.)
- [[Boot-Sequence]] - How the assembled kernel code is loaded and executed
- [[Paging-Implementation]] - Assembly code for paging setup
- [[JNAsm-Dual-Assembler]] - Dual assembler for text listings and binary output, NASM compatibility
