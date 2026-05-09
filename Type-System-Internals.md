# Type System Internals

> VmType is the VM's internal representation of a Java class, holding method tables, field layouts, and the TIB.

## Overview

JNode's type system is built around `VmType<T>`, the abstract base class that represents every Java type at runtime — classes, arrays, interfaces, and primitives. It lives in `org.jnode.vm.classmgr` alongside supporting classes that handle bytecode decoding, field layout, and the Type Information Block (TIB). The type system bridges the gap between the JVM's classloading pipeline and the memory layout that the JIT compilers and GC depend on.

The class hierarchy is:

```
VmType<T>
├── VmClassType<T>
│   ├── VmNormalClass<T>         (regular classes)
│   │   └── VmPrimitiveClass<T> (boolean, int, long, etc.)
│   └── VmArrayClass<T>         (array types)
└── VmInterfaceClass<T>         (interfaces)
```

## Key Components

| Class / File | Role |
|---|---|
| `org/jnode/vm/classmgr/VmType.java` | Abstract base; name, superclass, method/field tables, state, linking |
| `org/jnode/vm/classmgr/VmClassType.java` | Adds TIB and abstract method tracking |
| `org/jnode/vm/classmgr/VmNormalClass.java` | Regular classes; field layout, object size, reference offsets |
| `org/jnode/vm/classmgr/VmArrayClass.java` | Array types; component type tracking |
| `org/jnode/vm/classmgr/VmPrimitiveClass.java` | Primitives; JVM type code, floating/width flags |
| `org/jnode/vm/classmgr/VmInterfaceClass.java` | Interfaces; TIB returns null |
| `org/jnode/vm/classmgr/VmMethod.java` | Method metadata; concrete methods |
| `org/jnode/vm/classmgr/VmInstanceMethod.java` | Virtual/instance methods |
| `org/jnode/vm/classmgr/VmStaticMethod.java` | Static methods |
| `org/jnode/vm/classmgr/VmSpecialMethod.java` | `<init>`, private, super calls |
| `org/jnode/vm/classmgr/VmField.java` | Field metadata |
| `org/jnode/vm/classmgr/VmInstanceField.java` | Instance fields; computed offset |
| `org/jnode/vm/classmgr/VmStaticField.java` | Static fields; statics table offset |
| `org/jnode/vm/classmgr/VmCP.java` | Constant pool; symbolic references |
| `org/jnode/vm/classmgr/ClassDecoder.java` | Parses `.class` bytecodes into VmType instances |
| `org/jnode/vm/classmgr/TIBBuilder.java` | Constructs the Type Information Block |
| `org/jnode/vm/classmgr/IMTBuilder.java` | Builds the Interface Method Table |
| `org/jnode/vm/classmgr/VmClassLoader.java` | Class loading and resolution |
| `org/jnode/vm/classmgr/ObjectLayout.java` | Alignment constants, IMT size |
| `org/jnode/vm/classmgr/VmTypeState.java` | State enum (ST_LOADED through ST_LINKED) |
| `org/jnode/vm/compiler/codegen/ObjectLayoutCompiler.java` | Generates `__objectSize`, `__referenceOffsets` at build time |

## How It Works

### Class Loading

`VmClassLoader.loadClass(name, resolve)` loads a class by name. If not cached, it calls `defineClass(data)` which delegates to `ClassDecoder.decode()`. The decoder:

1. Reads the constant pool (`VmCP`) — symbolic method/field references, class references, strings, primitives
2. Creates the appropriate VmType subclass (`VmNormalClass`, `VmArrayClass`, `VmInterfaceClass`, or `VmPrimitiveClass`)
3. Populates method and field tables (`VmMethod[]`, `VmField[]`)
4. Records implemented interfaces

Loading does NOT resolve symbolic references — that's deferred to the resolve phase.

### Linking: prepare, verify, compile

`VmType.link()` is the main linking entry point, called with `resolve=true`:

```java
public final VmType link() {
    prepare();
    verify();
    compile();
    notifyAll();
    setState(ST_LINKED);
    return this;
}
```

**Preparation** (`doPrepare()`) is the most important step:

1. **Load superclass**: recursively call `loader.loadClass(superClassName, false)` if not already loaded
2. **Resolve interfaces**: call `interfaceTable[i].resolve(loader)` for all implemented interfaces
3. **Build allInterfaceTable**: transitive closure of all interfaces (via `HashSet<VmInterfaceClass<?>>`)
4. **prepareForInstantiation()**: compute field offsets and object size
5. **prepareTIB()**: build the virtual method table array
6. **prepareIMT()**: build the Interface Method Table
7. **Build superClassesArray**: array of all superclasses + interfaces for `instanceof` / `checkcast`
8. **Check for finalizer**: set a flag if `void finalize()` exists
9. **Set ST_ALWAYS_INITIALIZED** if no `<clinit>` method

Resolution of constant pool symbolic references happens in `resolveCpRefs()`, called from the classloader after `link()`. It resolves field types, method types, and `VmConstClass` entries by traversing the class hierarchy.

### Field Layout Calculation

`VmNormalClass.prepareForInstantiation()` calculates the in-memory layout of instance fields:

```java
protected void prepareForInstantiation() {
    objectSize = 0;
    int refCount = 0;

    // Inherit superclass size
    final VmNormalClass superCls = (VmNormalClass) superClass;
    if (superCls != null) {
        objectSize = superCls.getObjectSize();
        refCount = superCls.getReferenceCount();
    }

    // Layout declared instance fields on top
    for (VmField field : declaredFields) {
        if (!field.isStatic()) {
            VmInstanceField inf = (VmInstanceField) field;
            inf.resolveOffset(objectSize);       // compute in-object offset
            objectSize = inf.getOffset() + inf.getTypeSize();
            if (inf.getType().isReference()) {
                refCount++;
            }
        }
    }

    // Align to 8 bytes
    objectSize = (objectSize + (OBJECT_ALIGN - 1)) & -OBJECT_ALIGN;

    // Record reference offsets for GC
    referenceOffsets = new int[refCount];
    int idx = 0;
    for (VmField f : declaredFields) {
        if (!f.isStatic() && f.getType().isReference()) {
            referenceOffsets[idx++] = ((VmInstanceField) f).getOffset();
        }
    }
}
```

Alignment follows size groups: 1-byte, 2-byte, 4-byte, 8-byte fields are grouped and aligned to their natural size. The final object size is 8-byte aligned. Static fields are NOT included in the object layout — they live in isolate-specific or shared statics tables.

### TIB (Type Information Block)

Every `VmClassType` (classes and arrays, but not interfaces) holds a `tib` field: an `Object[]` that is the runtime vtable. It is built by `TIBBuilder`:

```
Index 0:  VMTYPE_INDEX     -> VmType reference (the class itself)
Index 1:  IMT_INDEX        -> Interface Method Table (Object[])
Index 2:  IMTCOLLISIONS_INDEX -> IMT collision flags (boolean[])
Index 3:  COMPILED_IMT_INDEX -> Architecture-specific compiled IMT
Index 4:  SUPERCLASSES_INDEX -> VmType[] of all superclasses + interfaces
Index 5+: FIRST_METHOD_INDEX -> Virtual methods (VmMethod instances)
```

The TIB is created once during `prepareTIB()` and never modified. `VmArrayClass` has its own TIB subclass. `VmInterfaceClass.getTIB()` returns null — interface methods are dispatched via the IMT, not the vtable.

Construction starts from the superclass TIB and adds/replaces methods declared in this class. Abstract classes also get synthetic abstract method entries (cloned from interface methods not yet implemented).

### Resolution

Constant pool resolution resolves symbolic references to concrete runtime entities:

- `VmConstClass` → `VmType` (the referenced class, loaded if needed)
- `VmConstFieldRef` → `VmField` (including inherited fields)
- `VmConstMethodRef` → `VmMethod` (concrete method after virtual dispatch lookup)
- `VmConstIMethodRef` → `VmMethod` (interface method, resolved at call site via IMT)

### Bootstrap

At VM boot, `VmType.initializeForBootImage()` creates the fundamental types directly without bytecode: `java.lang.Object`, `java.lang.Class`, `java.lang.Cloneable`, `java.io.Serializable`, and all 9 primitive types plus their 9 primitive array types.

## Gotchas & Non-Obvious Behavior

- **TIB is shared, not per-instance** — The TIB is stored in `VmClassType`, so every instance of a class shares one TIB. The object header contains a pointer to it. This is the vtable.
- **Interface TIB is null** — `VmInterfaceClass.getTIB()` returns null. Interface methods are dispatched through the object's actual class TIB via the IMT.
- **Field layout is computed at link time** — Field offsets are baked in during `prepareForInstantiation()`, not at JIT compile time. Changes to a superclass's fields affect all subclasses.
- **VmType is generic (`VmType<T>`)** — The type parameter `T` is the Java class this VmType represents (e.g., `VmType<MyClass>`). This enables type-safe casting in `VmMagic`.
- **Constant pool entries are not resolved at load time** — `VmCP` entries are resolved lazily during `resolveCpRefs()` after the class is linked. This follows the JVM spec for lazy resolution.
- **Array class component type is a VmType** — `VmArrayClass.getComponentType()` returns the element type's VmType, which can itself be an array (for multi-dimensional arrays).
- **prepareForInstantiation() is called once** — It sets `objectSize` and `referenceOffsets` permanently. Subsequent instantiations reuse these values.

## Related Pages

- [[Architecture]] — System layers, `org.jnode.vm.classmgr` in the package table
- [[Object-Layout]] — TIB structure, object header, alignment; relates to field layout
- [[Virtual-Methods]] — vtable and IMT dispatch mechanics
- [[JIT-Compilers]] — How VmType method tables feed into compilation
- [[Exceptions-Implementation]] — Exception handler table in VmType
- [[Glossary]] — TIB, IMT, vtable definitions