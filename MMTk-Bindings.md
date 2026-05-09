# MMTk Bindings

> JNode provides a VM-specific interface to the MMTk memory management toolkit, bridging JNode's heap manager with MMTk's plan and space abstractions.

## Overview

MMTk (Memory Management Toolkit) is a generational garbage collection framework that JNode integrates as its primary memory manager. JNode does not embed MMTk as a library — instead, it provides a thin **VM interface layer** under `core/src/mmtk-vm/` that satisfies MMTk's required classes (`Plan`, `Space`, `Memory`, `Collection`, `Scanning`, etc.). At build time, these stub classes are replaced with concrete JNode implementations.

The binding has two layers:

| Layer | Location | Role |
|-------|----------|------|
| Stub interfaces | `org/mmtk/vm/` | Match MMTk's expected API (adopted from Jikes RVM) |
| JNode implementations | `org/jnode/vm/memmgr/mmtk/**/` | Concrete VM-specific code |

## Key Components

### Stub Interfaces (org.mmtk.vm)

| File | MMTk Role |
|------|-----------|
| `Plan.java` | Entry point. Stub extended by `org.jnode.vm.memmgr.mmtk.*.Plan`. Provides `getInstance()` returning the processor-local GC plan. |
| `Memory.java` | Heap address range queries (`HEAP_START/END`, `AVAILABLE_START/END`), `mmap`/`munprotect`, and zeroing helpers. |
| `Collection.java` | GC trigger constants (`EXTERNAL_GC_TRIGGER`, `RESOURCE_GC_TRIGGER`, etc.) and collection phase management. |
| `Scanning.java` | Root set enumeration and thread pre-copying. Delegates to `org.mmtk.utility.scan.Scan`. |
| `ObjectModel.java` | Object copy, size queries, GC header offset, TIB access via `VmMagic`. |
| `Lock.java` | Spinlock primitives for concurrent GC. |
| `SynchronizedCounter.java` | Global counters for atomic increments. |
| `Barriers.java` | Write barrier interface (JNode uses `null` — no barrier). |
| `ReferenceGlue.java` | Weak/soft reference handling. |
| `Options.java` | MMTk option parsing (not used in JNode). |
| `Statistics.java` | GC statistics aggregation. |
| `VMConstants.java` | VM constants (alignment, header sizes). |
| `Strings.java` | String utility helpers. |
| `Assert.java` | Assertion helpers. |

### GC Strategy Implementations

Each subdirectory under `org/jnode/vm/memmgr/mmtk/` provides a complete MMTk plan:

| Package | GC Strategy |
|---------|-------------|
| `nogc/` | NoGC — no collection |
| `ms/` | MarkSweep — mark-and-sweep |
| `genrc/` | GenRC — generational with ref counting |

Each strategy provides:
- `Plan.java` — extends MMTk's base plan class (e.g., `MarkSweep`) and implements `getInstance()` / `getHeapHelper()`
- `HeapManager.java` — extends `BaseMmtkHeapManager`, wires allocation through the plan
- `PlanConstants.java` — allocator constants for the strategy
- `*Statistics.java` — statistics reporter for the strategy

## How It Works

### Boot Sequence

```
BaseMmtkHeapManager.initialize()
  ├── LazyMmapper.boot(bootImgStart, bootImgSize)
  ├── HeapGrowthManager.boot(heapSize, heapSize)
  ├── bootPlan()    -->  Plan.boot()
  └── SynchronizedCounter.boot()
```

`bootPlan()` is abstract — each strategy (`ms.HeapManager`, `nogc.HeapManager`, etc.) implements it via `Plan.boot()`.

### Plan Instantiation (Per-Processor)

`BaseMmtkHeapManager.createProcessorHeapData()` uses reflection to instantiate the GC plan bound to each `VmProcessor`:

```java
Class cls = Class.forName("org.mmtk.vm.Plan");
Constructor cons = cls.getConstructor(HeapHelper.class);
return cons.newInstance(helper);
```

At runtime, `Plan.getInstance()` returns the processor-local plan:
```java
public static Plan getInstance() {
    return (Plan) VmProcessor.current().getHeapData();
}
```

### Allocation Path

```
allocObject(vmClass, size)
  ├── checkAllocator()   --> Plan.checkAllocator()
  ├── alloc()            --> Plan.getInstance().alloc()   [raw bytes]
  ├── Initialize header  (TIB pointer, flags)
  └── postAlloc()        --> Plan.getInstance().postAlloc()
```

### Space Management

`Space` from MMTk (`org.mmtk.policy.Space`) tracks virtual memory regions. `Memory.java` provides:
- `HEAP_START()` / `HEAP_END()` — range where objects may reside
- `AVAILABLE_START()` / `AVAILABLE_END()` — range available to MMTk for allocation
- `getVMSpace()` — `ImmortalSpace` for the boot image
- `mmap()` / `zero()` — memory mapping and zeroing backed by `HeapHelper`

`Space.isMappedAddress()` is used by `isObject()` to validate object pointers.

### Object Model

`ObjectModel.java` bridges JNode's object header to MMTk:
- `GC_HEADER_OFFSET()` — always returns `Offset.zero()` (JNode header is handled by `ObjectLayout`)
- `getObjectType()` — wraps `VmMagic.getObjectType()` in an `MMType`
- `refToAddress()` — uses `ObjectReference.toAddress()`

### Scanning

`Scanning.java` uses MMTk's `Scan` utility class. Root scanning is delegated — `computeAllRoots()` is currently a no-op stub.

## Gotchas

- **`Plan.java` stubs return `null`**: The stub implementation in `org/mmtk/vm/` is replaced at build time. Do not use the stubs directly in production code.
- **No write barrier**: JNode sets `setWriteBarrier(null)` — it does not use MMTk's write barrier infrastructure.
- **`Space` is MMTk-internal**: `org.mmtk.policy.Space` manages virtual memory regions on behalf of the GC plan. Do not confuse it with OS address spaces.
- **Build-time plan binding**: The concrete plan (NoGC, MarkSweep, GenRC) is selected at build time by the `BootImageBuilder`, not at runtime.
- **HeapHelper lifecycle**: Each `Plan` instance holds a reference to its `HeapHelper`. The helper is created once per processor and passed into the plan constructor.
- **`notifyClassResolved()`**: Called when a class is resolved. Creates an `MMType` for GC scanning and attaches it to the `VmType`.

## Related Pages

| Page | Relationship |
|------|-------------|
| [[Memory-Management]] | Parent hub — covers GC, paging, heap management |
| [[Object-Layout]] | Object header fields used by MMTk's object model |
| [[Boot-Sequence]] | Heap initialization during boot |
| [[Architecture]] | VM subsystem overview |
