# VM Class Manager

> JNode's class management system distributed across VmType, ClassDecoder, and VmClassLoader — handles bytecode decoding, type loading, linking pipeline, TIB construction, and JIT compilation orchestration.

## Overview

JNode does not have a single "VmClassManager" or "VmTypeManager" class. Instead, class management functionality is distributed across three core components:

1. **VmType** (2508 lines) — The central type representation. An abstract class that manages the entire class lifecycle: loading, verification, preparation, compilation, linking, and initialization. It holds all type metadata including the constant pool, method table, field table, interface tables, and state flags.

2. **ClassDecoder** (1503 lines) — The bytecode parser that decodes `.class` files into `VmType` instances. It parses the JVM class file format (magic number, constant pool, fields, methods, attributes) and creates `VmNormalClass`, `VmInterfaceClass`, `VmArrayClass`, or `VmPrimitiveClass` instances.

3. **VmClassLoader** (150 lines) — The abstract classloader contract defining `loadClass()`, `defineClass()`, `findLoadedClass()`, and JIT compilation hooks. Concrete implementations (`VmSystemClassLoader`, `VmJavaClassLoader`, `PluginClassLoaderImpl`) provide the actual class loading logic.

Together, these three components implement the full JVM class loading pipeline: bytecode decoding → type creation → linking (prepare, verify, compile) → initialization.

## Key Components

| Class / File | Role |
|---|---|
| `core/src/core/org/jnode/vm/classmgr/VmType.java` | Central type representation (2508 lines): lifecycle management, constant pool, method/field tables, state machine |
| `core/src/core/org/jnode/vm/classmgr/ClassDecoder.java` | Bytecode parser (1503 lines): decodes .class files into VmType instances |
| `core/src/core/org/jnode/vm/classmgr/VmClassLoader.java` | Abstract classloader contract (150 lines): loadClass, defineClass, JIT hooks |
| `core/src/core/org/jnode/vm/classmgr/VmClassType.java` | Abstract base for TIB-bearing types (277 lines): prepareTIB(), prepareIMT() |
| `core/src/core/org/jnode/vm/classmgr/VmNormalClass.java` | Regular class representation (168 lines): object size, reference offsets for GC |
| `core/src/core/org/jnode/vm/classmgr/VmArrayClass.java` | Array type metadata (182 lines): component type, total/maxLength |
| `core/src/core/org/jnode/vm/classmgr/VmInterfaceClass.java` | Interface representation (96 lines): no TIB, no IMT |
| `core/src/core/org/jnode/vm/classmgr/VmPrimitiveClass.java` | Primitive type representation (92 lines): jvmType, floatingPoint, wide |
| `core/src/core/org/jnode/vm/classmgr/VmTypeState.java` | State flag bitmasks: LOADED, PREPARED, VERIFIED, COMPILED, LINKED, INITIALIZED |
| `core/src/core/org/jnode/vm/classmgr/TIBBuilder.java` | Vtable builder (180 lines): inheritance-copy, method append/override |
| `core/src/core/org/jnode/vm/classmgr/IMTBuilder.java` | Interface Method Table builder (148 lines): 64-slot hash table with collision chaining |
| `core/src/core/org/jnode/vm/classmgr/ObjectLayout.java` | Object memory layout constants: FLAGS_SLOT=-2, TIB_SLOT=-1, IMT_LENGTH=64 |
| `core/src/core/org/jnode/vm/classmgr/TIBLayout.java` | TIB array index constants: VMTYPE_INDEX=0, IMT_INDEX=1, FIRST_METHOD_INDEX=5 |
| `core/src/core/org/jnode/vm/classmgr/VmCP.java` | Runtime constant pool representation: JVM CP entry types, now including MethodHandle, MethodType and InvokeDynamic |
| `core/src/core/org/jnode/vm/classmgr/VmConstMethodHandle.java` | Java 7 `CONSTANT_MethodHandle` (tag 15): reference kind 1-9 plus reference index |
| `core/src/core/org/jnode/vm/classmgr/VmConstMethodType.java` | Java 7 `CONSTANT_MethodType` (tag 16): method descriptor index |
| `core/src/core/org/jnode/vm/classmgr/VmConstInvokeDynamic.java` | Java 7 `CONSTANT_InvokeDynamic` (tag 18): bootstrap-method index + name-and-type |

## How It Works

### Class Loading Pipeline

The complete class loading and linking pipeline:

```
1. ClassDecoder.decodeClass(byte[]) 
   → parses .class file format
   → creates VmNormalClass, VmInterfaceClass, or VmArrayClass
   → populates constant pool, fields, methods, interfaces

2. VmType.link()
   → doPrepare()   — build TIB (vtable), IMT, superclasses array, fix field offsets
   → doVerify()    — verify superclass chain (TODO: full bytecode verification)
   → doCompile()   — compile all methods via L1/L2 JIT compilers
   → sets ST_LINKED state flag

3. VmType.initialize()
   → invokes <clinit> via doInitialize()
   → sets SST_INITIALIZED / IST_INITIALIZED state flag
```

### VmType State Machine

VmType tracks class state through bit flags in `VmTypeState`:

```
ST_LOADED (0x0001)     → Class bytes have been loaded
ST_DEFINED (0x0002)    → Type has been defined in the VM
ST_PREPARING (0x0010)  → TIB/IMT construction in progress
ST_PREPARED (0x0020)   → TIB/IMT construction complete
ST_VERIFYING (0x0004)  → Bytecode verification in progress
ST_VERIFIED (0x0008)   → Bytecode verification complete
ST_COMPILING (0x0080)  → JIT compilation in progress
ST_COMPILED (0x0040)   → JIT compilation complete
ST_INVALID (0x8000)    → Class loading failed
ST_LINKED (0x2000)     → prepare + verify + compile all done
ST_ALWAYS_INITIALIZED (0x0100) → Class has no initializer (always ready)

Isolate-specific:
IST_INITIALIZED (0x0100)   → isolate <clinit> execution complete
IST_INITIALIZING (0x0200)  → isolate <clinit> execution in progress

Shared-statics-specific:
SST_INITIALIZED (0x0100)   → shared <clinit> execution complete
SST_INITIALIZING (0x0400)  → shared <clinit> execution in progress
```

State transitions are enforced by `doPrepare()`, `doVerify()`, `doCompile()`, and `doInitialize()` methods, each of which checks preconditions and sets the appropriate flags.

### Class Initialization and the `SST_INITIALIZING` Bit

`initialize()` follows JVMS §5.5: a thread that requests initialization of a class being initialized by **another** thread must block until that initialization completes.

```java
@Inline
public final void initialize() {
    if (!isInitialized()) {
        if (!isInitializing()) {
            linkAndInitialize();
        } else {
            doInitialize();   // synchronized on this type; blocks for the whole of <clinit>
        }
    }
}
```

Two bugs motivated this shape:

- `initialize()` used to **return** when the `INITIALIZING` bit was already set, so the caller read static fields while `<clinit>` was still writing them. A class literal is not a constant expression (javac emits no `ConstantValue` attribute for it), so the slot really is `null` until `<clinit>` runs — this is how `ConsoleManager.NAME` came back `null` and `TextScreenConsolePlugin` failed with *"bind: name must not be null"*, leaving the VM with no bound `ConsoleManager` and breaking the shell.
- `SST_INITIALIZING` aliased `ST_ALWAYS_INITIALIZED` (both `0x0100`), so a **shared-statics** type looked initialized while its `<clinit>` was running. `isInitialized()` masks `ST_ALWAYS_INITIALIZED | SST_INITIALIZED`, so a second thread returned at the outer guard instead of blocking, and the same bit gates `isAlwaysInitialized()`, so the JIT emitted class-init-free code for any method compiled inside that window. `SST_INITIALIZING` now has its own free bit (`0x0400`).

**Side effect to know:** `doPrepare`, `doVerify`, `doCompile` and `doInitialize` are all `synchronized` on the same `VmType`, so routing the `INITIALIZING` case through `doInitialize` also serializes `initialize()` behind them. Two threads running mutually referencing `<clinit>`s on two types can therefore deadlock (a silent hang) where they previously raced.

`VmTypeStateTest` (8 tests, host-runnable) reads the constants **reflectively** — they are compile-time constants, so a direct reference could never observe a later change — and replays the `initialize()`/`doInitialize()` guard with them.

### VmType Hierarchy

```
VmAnnotatedElement
  └── VmType<T> (abstract, 2508 lines)
        ├── VmClassType<T> (abstract, 277 lines) — has TIB/vtable
        │     ├── VmNormalClass<T> (168 lines) — regular classes
        │     │     └── VmPrimitiveClass<T> (92 lines) — primitives
        │     └── VmArrayClass<T> (182 lines) — array types
        └── VmInterfaceClass<T> (96 lines) — interfaces (NO TIB)
```

See [[VmType-Hierarchy]] for detailed coverage of each class.

### ClassDecoder Bytecode Parsing

ClassDecoder parses the JVM class file format:

```
Class File Structure:
  Magic Number (0xCAFEBABE)
  Minor/Major Version
  Constant Pool (UTF8, INT, FLOAT, LONG, DOUBLE, CLASSREF, STRING,
                 FIELDREF, METHODREF, IMETHODREF, NAMEANDTYPE, and
                 Java 7 MethodHandle=15 / MethodType=16 / InvokeDynamic=18)
  Access Flags
  This Class / Super Class
  Interfaces Table
  Fields Table (with attributes: annotations, constant value)
  Methods Table (with attributes: Code, Exceptions, Annotations)
  Class Attributes (annotations, source file, signature, pragma flags)
```

Key parsing methods:

- `decodeClass()` — main entry point, parses the entire class file
- `readCode()` — parses the Code attribute (max stack, locals, bytecode, exception table)
- `readFields()` — parses the field table, creates `VmStaticField` or `VmInstanceField`
- `createFields()` — allocates statics space, aligns fields, calculates offsets
- `readMethods()` — parses the method table, creates `VmStaticMethod`, `VmSpecialMethod`, or `VmInstanceMethod`
- `readInterfaces()` — parses the implemented interfaces table
- `readRuntimeAnnotations()` — parses annotation attributes
- `getNativeCodeReplacement()` — finds native method replacements (JNode's native method substitution mechanism)

### Java 7 Class-File Read Support

`7868c51d0` (#804/#805) added read-side support for version-51 class files:

- Constant-pool tags **15** (`CONSTANT_MethodHandle`), **16** (`CONSTANT_MethodType`) and **18** (`CONSTANT_InvokeDynamic`) are decoded into `VmConstMethodHandle`, `VmConstMethodType` and `VmConstInvokeDynamic`. Method-handle reference kinds are validated to be `1..9`.
- The `BootstrapMethods` class attribute is parsed into `VmBootstrapMethod[]` and stored on the `VmCP`; the whole `invokedynamic` linkage path consumes it.
- **`invokedynamic` executes.** L1a/L1b lower `invokedynamic` to a call to a per-site trampoline class (`org.jnode.InvokeDynamicSupport`, defined in the *caller's* class loader, linked eagerly so its statics slot is armed before the call). On first execution the trampoline calls `InvokeDynamicSupport.link`, which resolves the bootstrap method and arguments straight from the caller's constant pool (including CONSTANT_MethodType/MethodHandle, and CONSTANT_InvokeDynamic in the BootstrapMethods attribute), invokes it through a full-power `Lookup` (`IMPL_LOOKUP.in(caller)`) and caches the resulting `CallSite` in the trampoline. Verified on a booted JNode with host-compiled lambda probes (custom SAM interfaces, capture sites, method refs, `long` sites, void SAM sites). The L2 compiler still rejects the opcode.
- **Signature-polymorphic call sites are linked by L1a/L1b.** The JIT recognizes the call-site shape — owner `java.lang.invoke.MethodHandle`, name `invokeExact`/`invoke`/`invokeBasic`/`linkTo*` — and compiles it to boxing + a call to the erased native (`PolyInvokeSupport`), unpacking the result per the descriptor. Exact-type equality is not enforced at the site. The classlib itself now compiles with unerased call sites again; `CallSite.java`, `MethodHandle.java` and `BoundMethodHandle.java` are byte-identical to upstream.
- `all/build.xml` temporarily set `java.target` to `1.7` (source stayed `1.6`) so JNode could load its own version-51 classes at boot. `d899dfc29` then set `java.target` back to `1.6`. **The classlib later moved to the OpenJDK 7 level (December 2026) and bumped both `java.source` and `java.target` to 1.7**, so the build target is **1.7** again. The class-file reader accepts any version (no version check).

The parser change is additive: a Java 6 class file decodes exactly as before, and a Java 7 class file can be loaded and used, including its `invokedynamic` sites (linked through the trampoline mechanism described above).

### TIB Construction (prepareTIB)

The vtable is built by `VmClassType.prepareTIB()` using a `TIBBuilder`:

```java
protected Object[] prepareTIB(HashSet<VmInterfaceClass<?>> allInterfaces) {
    final VmNormalClass superClass = getSuperClass();
    final TIBBuilder vmt;

    if (superClass != null) {
        // Inherit from superclass vtable
        vmt = new TIBBuilder(this, superClass.getTIB(), tc_mtable_length);
    } else {
        // Root class (e.g., Object) starts with empty table
        vmt = new TIBBuilder(this, tc_mtable_length);
    }

    // Process each declared instance method
    for (VmInstanceMethod method : declaredMethods) {
        if (!method.isStatic() && !method.isSpecial()) {
            final int index = vmt.indexOf(name, signature);
            if (index >= 0) {
                if (vmt.overrides(index, method)) {
                    vmt.set(index, method);  // Override
                } else {
                    vmt.add(method);  // Package-private: new slot
                }
            } else {
                vmt.add(method);  // New method: append
            }
        }
    }

    // Abstract classes: clone unimplemented interface methods
    if (isAbstract()) {
        for (VmInterfaceClass<?> icls : allInterfaces) {
            for (VmMethod intfMethod : icls.getDeclaredMethods()) {
                if (!intfMethod.isStatic()) {
                    final int index = vmt.indexOf(intfMethod.getName(), intfMethod.getSignature());
                    if (index < 0) {
                        vmt.add(new VmInstanceMethod(intfMethod));  // Clone
                    }
                }
            }
        }
    }

    this.tib = vmt.toArray();
    return tib;
}
```

See [[Virtual-Methods-Dispatch]] for detailed coverage of vtable/IMT dispatch.

### VmClassLoader Contract

VmClassLoader defines the abstract classloader interface:

```java
public abstract class VmClassLoader extends VmSystemObject {
    public abstract VmType<?> loadClass(String className, boolean resolve);
    public abstract VmType<?> findLoadedClass(String className);
    public abstract VmType<?> defineClass(String name, byte[] data, ...);
    public abstract VmType<?> defineClass(String name, ByteBuffer data, ...);
    public abstract VmType<?> defineClass(VmType<?> createdType);
    public abstract ClassLoader asClassLoader();
    public abstract void disassemble(VmMethod vmMethod, int optLevel, ...);
    public abstract CompiledIMT compileIMT(IMTBuilder builder);
    public abstract VmArchitecture getArchitecture();
    public abstract boolean isCompileRequired();
    public abstract boolean isSystemClassLoader();
    public abstract VmSharedStatics getSharedStatics();
    public abstract VmIsolatedStatics getIsolatedStatics();
}
```

Concrete implementations:

- **VmSystemClassLoader** — loads bootstrap classes from the boot image
- **VmJavaClassLoader** — loads application classes from the classpath
- **PluginClassLoaderImpl** — loads plugin classes with plugin-level delegation

See [[VM-Classloader]] for detailed coverage of each implementation.

### Bootstrap vs. Runtime Compilation

VmType supports two compilation modes:

- **`compileBootstrap()`** — called during boot image creation. Compiles all methods using the L1 compiler (fast, non-optimizing). Results are baked into the boot image.
- **`compileRuntime()`** — called at runtime via `LoadCompileService`. Uses the L2 compiler (optimizing, SSA-based) for hot methods.

### Primitive Class Singletons

VmType maintains static singleton references for all 9 primitive classes and their array classes:

```java
// Initialized during VM bootstrap via initializeForBootImage()
static VmPrimitiveClass BooleanClass, ByteClass, CharClass, ShortClass,
    IntClass, LongClass, FloatClass, DoubleClass, VoidClass;

// Array classes for each primitive
static VmArrayClass BooleanArrayClass, ByteArrayClass, CharArrayClass, ...;
```

These are reconstructed from the boot image via `loadFromBootClassArray()` when the VM starts.

## Gotchas & Non-Obvious Behavior

- **No single "manager" class**: The issue #75 referenced `VmTypeManager.java` and `VmClassManager.java` — these files do not exist. Class management is distributed across `VmType`, `ClassDecoder`, and `VmClassLoader`.
- **Verification is a TODO**: `VmType.doVerify()` only checks the superclass chain. Full bytecode verification is not implemented — JNode trusts the class files it loads.
- **Java 7 `invokedynamic` executes via trampolines.** L1a/L1b accept the opcode; the L2 compiler still rejects it. The bootstrap runs on first execution per site and the `CallSite` is cached in the generated trampoline class.
- **The build target is 1.7 again.** `7868c51d0` raised `java.target` to 1.7, and `d899dfc29` immediately restored 1.6; the classlib's move to the OpenJDK 7 level (December 2026) then set `java.source` and `java.target` to 1.7, where they are now. Check `all/build.xml` rather than assuming the class-file reader changed the target.
- **Method-handle reference kinds are validated.** A kind outside `1..9` raises `ClassFormatError`; do not relax that to a warning, since later dispatch assumes the kind is meaningful.
- **Array classes delegate to component type**: `VmArrayClass.prepare()`, `compile()`, and `verify()` all delegate to the component type first, ensuring the component class is fully linked before the array class.
- **`initialize()` must block, not return, on a concurrent `<clinit>`.** Returning lets the caller read half-written statics; a class literal has no `ConstantValue`, so its slot is genuinely `null` until `<clinit>` runs. This was the `ConsoleManager.NAME == null` / *"bind: name must not be null"* shell breakage.
- **`SST_INITIALIZING` must not alias `ST_ALWAYS_INITIALIZED`.** Both used to be `0x0100`; while one thread ran a shared `<clinit>`, `isInitialized()` and `isAlwaysInitialized()` reported the type ready, so another thread skipped the block and the JIT dropped the class-init guard. It now has its own bit `0x0400`.
- **Blocking `initialize()` couples to the type monitor.** `doPrepare`/`doVerify`/`doCompile`/`doInitialize` share the monitor, so mutually referencing `<clinit>`s on two types can now deadlock (silent hang) instead of racing.
- **Interfaces have no TIB**: `VmInterfaceClass.prepareTIB()` and `prepareIMT()` both return null. Interface method dispatch uses the IMT in the implementing class, not the interface itself.
- **Pragma annotations control compilation**: JNode uses custom `@Pragma` annotations to control JIT compilation behavior (e.g., `@NoInline`, `@Uninterruptible`). ClassDecoder reads these during bytecode parsing.
- **Native method replacement**: `ClassDecoder.getNativeCodeReplacement()` allows JNode to substitute native method implementations with Java code at class load time.
- **Duplicate ID detection in IMT only logs**: The IMT builder logs duplicate selectors but does not prevent them — collision chains handle the resolution.
- **isAssignableFrom uses superClassesArray**: The fast path for `isAssignableFrom()` uses the precomputed `superClassesArray` rather than walking the superclass chain at runtime.

## Related Pages

- [[Type-System-Internals]] — VmType hierarchy, class loading pipeline, TIB construction
- [[VmType-Hierarchy]] — Detailed coverage of VmType, VmClassType, VmNormalClass, VmArrayClass, VmInterfaceClass, VmPrimitiveClass
- [[VM-Classloader]] — VmClassLoader contract and concrete implementations
- [[Virtual-Methods-Dispatch]] — vtable, IMT, CompiledIMT dispatch mechanisms
- [[JIT-Compilers]] — L1/L2 compiler pipeline, register allocation
- [[MethodHandles]] — VM-side `java.lang.invoke`: transplanted stubs, dispatch, trampoline linkage
- [[OpenJDK-Patches]] — Patched library classes that ship as Java 7 class files
- [[TIB]] — Type Information Block structure and construction
- [[vtable]] — Virtual method table construction and slot assignment
- [[IMT]] — Interface Method Table with 64-element hash table
- [[Object-Layout]] — Object header structure, TIB embedding, field alignment
