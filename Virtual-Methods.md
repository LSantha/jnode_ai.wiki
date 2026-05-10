# Virtual Methods

> How JNode implements virtual method dispatch via vtable and interface method dispatch via IMT.

## Overview

JNode uses two distinct mechanisms for method dispatch:

1. **vtable (virtual method table)** — For class inheritance method calls
2. **IMT (Interface Method Table)** — For interface method calls

Both are stored within the **TIB (Type Information Block)**, a per-class metadata array attached to every object. Understanding these structures is essential for debugging method dispatch issues, working with the JIT compilers, and comprehending JNode's runtime type system.

## Object → TIB → vtable/IMT Relationship

```
┌──────────────────────────────────────────────────────────────────┐
│                        OBJECT IN HEAP                           │
├─────────────────────┬───────────────────────────────────────────┤
│  Flags (1 slot)     │  TIB Reference (1 slot)                   │
│  @ offset -2        │  @ offset -1                              │
└─────────────────────┴───────────────────────────────────────────┘
                              │
                              │ (points to)
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                     TIB Array (Object[])                        │
├─────────┬─────────┬─────────────┬─────────────┬────────────────┤
│   VmType│   IMT   │ IMT Coll.   │ CompiledIMT │ Superclass arr │
│    [0]  │   [1]   │   [2]       │    [3]      │     [4]        │
└─────────┴─────────┴─────────────┴─────────────┴────────────────┘
                              │
         ┌────────────────────┴────────────────────┐
         │                                         │
         ▼                                         ▼
┌─────────────────────┐                ┌─────────────────────┐
│   vtable (starts    │                │   IMT (fixed 64-    │
│   at index 5)       │                │   element hash      │
│                     │                │   table)            │
│ Method pointers    │                │                     │
│ for virtual calls  │                │ Interface method    │
└─────────────────────┘                │ dispatch            │
                                      └─────────────────────┘
```

## The Virtual Method Table (vtable)

### Structure

The vtable is a contiguous array of method pointers starting at `TIBLayout.FIRST_METHOD_INDEX` (index 5). Each slot contains a reference to a `VmInstanceMethod`.

### Building the vtable

The vtable is built in `VmClassType.prepareTIB()` using a `TIBBuilder`:

```java
protected Object[] prepareTIB(HashSet<VmInterfaceClass<?>> allInterfaces) {
    final VmNormalClass superClass = getSuperClass();
    final TIBBuilder vmt;

    // Inherit from superclass or start fresh
    if (superClass != null) {
        vmt = new TIBBuilder(this, superClass.getTIB(), tc_mtable_length);
    } else {
        vmt = new TIBBuilder(this, tc_mtable_length);
    }

    // Add/override methods from this class
    for (int i = 0; i < tc_mtable_length; i++) {
        final VmMethod mts = getDeclaredMethod(i);
        if (!(mts.isStatic() || mts.isSpecial())) {
            final VmInstanceMethod method = (VmInstanceMethod) mts;
            // Check if method exists in superclass vtable
            final int index = vmt.indexOf(name, signature);
            if (index >= 0) {
                // Override existing method
                vmt.set(index, method);
            } else {
                // Add new method
                vmt.add(method);
            }
        }
    }
    return vmt.getTIB();
}
```

### Key behaviors

- **Inheritance**: Child classes inherit the parent's vtable and append new methods
- **Override resolution**: When a method with the same name+signature exists, it replaces the parent's entry
- **Abstract methods**: Abstract methods from interfaces are added to the vtable as placeholder entries
- **Static methods**: Not included in the vtable (called via class, not instance)

## The Interface Method Table (IMT)

### Purpose

The IMT enables efficient interface method dispatch. Unlike class inheritance where the vtable provides O(1) lookup, interface dispatch must find the correct implementation among all implemented interfaces.

### Hash-based structure

The IMT is a fixed-size array of 64 elements (`ObjectLayout.IMT_LENGTH`):

```java
public static final int IMT_LENGTH = 64;
```

Method lookup uses a hash: `index = selector % IMT_LENGTH`

### Collision handling

When multiple interface methods hash to the same index, JNode uses collision chaining:

```java
public void add(VmInstanceMethod method) {
    final int index = selector % getLength();
    
    if (imt[index] == null) {
        // Empty slot - simple case
        imt[index] = method;
    } else if (imtCollisions[index]) {
        // Collision exists - extend the list
        Object[] oldList = (Object[]) imt[index];
        Object[] newList = new Object[oldList.length + 1];
        System.arraycopy(oldList, 0, newList, 0, oldLength);
        newList[oldLength] = method;
        imt[index] = newList;
    } else {
        // First collision - create a list
        Object[] collisionList = new Object[2];
        collisionList[0] = imt[index];  // Existing method
        collisionList[1] = method;      // New method
        imt[index] = collisionList;
        imtCollisions[index] = true;
    }
}
```

### IMT supporting arrays

| Index | Field | Type | Purpose |
|-------|-------|------|---------|
| 1 | IMT_INDEX | `Object[]` | Main IMT (methods or collision lists) |
| 2 | IMTCOLLISIONS_INDEX | `boolean[]` | Flags which slots have collision lists |
| 3 | COMPILED_IMT_INDEX | `Object` | Architecture-specific compiled dispatch |

## CompiledIMT

For fast runtime interface dispatch, JNode compiles the IMT into an architecture-specific form:

```java
final CompiledIMT cimt = loader.compileIMT(imtBuilder);
tib[TIBLayout.COMPILED_IMT_INDEX] = cimt.getIMTAddress();
```

The `CompiledIMT` provides:
- A machine-code dispatch routine optimized for the target architecture
- Faster method resolution than walking collision lists at runtime
- Generated by the JIT compiler during class loading

## Key Components

| Class / File | Role |
|---|---|
| `core/src/core/org/jnode/vm/classmgr/VmType.java` | Coordinates TIB, vtable, and IMT creation during class preparation |
| `core/src/core/org/jnode/vm/classmgr/VmClassType.java` | Implements `prepareTIB()` for class vtable and `prepareIMT()` for interface dispatch |
| `core/src/core/org/jnode/vm/classmgr/TIBLayout.java` | Defines TIB array index constants |
| `core/src/core/org/jnode/vm/classmgr/IMTBuilder.java` | Builds the IMT with hash collision handling |
| `core/src/core/org/jnode/vm/classmgr/TIBBuilder.java` | Builds the vtable from superclass and declared methods |
| `core/src/core/org/jnode/vm/classmgr/ObjectLayout.java` | Defines `IMT_LENGTH = 64` |
| `core/src/core/org/jnode/vm/compiler/CompiledIMT.java` | Abstract base for architecture-specific compiled IMT |

## How It Works

### Class preparation sequence

1. **Step 1**: `VmType.doPrepare()` collects all implemented interfaces via `getAllInterfaces()`
2. **Step 2**: `prepareTIB()` builds the vtable by copying parent's vtable and adding/overriding methods
3. **Step 3**: `prepareIMT()` builds the IMT by hashing interface method selectors
4. **Step 4**: `loader.compileIMT()` creates the compiled version for fast dispatch

### Method dispatch flow

**Virtual call (class method)**:
1. Load TIB reference from object header (offset -1)
2. Load method pointer from vtable at known index
3. Jump to method code

**Interface call**:
1. Load TIB reference from object header
2. Compute hash: `index = selector % 64`
3. Look up method at IMT[index]
4. If collision exists, search the collision list
5. (Or use CompiledIMT for faster dispatch)

## Gotchas & Non-Obvious Behavior

- **Vtable size varies**: Grows with each subclass adding new virtual methods
- **IMT is class-specific**: Each class has its own IMT, not shared like vtable
- **Collision lists are per-class**: Two different classes may have different collision patterns
- **IMT lookup is not O(1)**: In the presence of collisions, interface dispatch requires list traversal
- **CompiledIMT is optional**: If null, the runtime uses the Java-side IMT with collision handling
- **Selector is a hash**: The method selector is a precomputed hash of name+signature, not the method reference itself

## Related Pages

- [[Object-Layout]] — Object header, TIB structure, and field layout
- [[vtable]] — Dedicated deep-dive on vtable construction, slot assignment, and override rules
- [[JIT-Compilers]] — How compilers use vtable and IMT for method dispatch
- [[Memory-Management]] — GC interaction with TIB and method tables
- [[Architecture]] — VM layer overview