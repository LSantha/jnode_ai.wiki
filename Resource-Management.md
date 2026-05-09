# Resource-Management

> How JNode drivers claim and release hardware resources (IRQ, I/O, DMA, memory) to avoid conflicts.

## Overview

JNode provides a platform-independent resource management framework under `core/src/core/org/jnode/system/resource/`. Drivers use `ResourceManager` to claim exclusive access to hardware resources before performing I/O operations. The framework prevents conflicts by tracking allocations in linked lists and throwing `ResourceNotFreeException` on duplicate claims.

The resource system covers four hardware resource types:
- **I/O ports** — ISA/PCI port ranges for device registers
- **IRQ lines** — Hardware interrupt request lines with optional sharing
- **DMA channels** — x86 DMA controller channels 0-7
- **Memory regions** — MMIO regions and buffer memory with hierarchical child resources

## Key Components

| Class / File | Role |
|---|---|
| `Resource.java` | Base interface; defines `getOwner()`, `release()`, `getParent()` |
| `ResourceOwner.java` | Identifies who owns a resource; `SYSTEM` singleton for kernel |
| `IOResource.java` | I/O port access; `getStartPort()`, `getLength()`, raw in/out methods |
| `IRQResource.java` | Interrupt handling; `getIRQ()`, `isShared()` |
| `IRQHandler.java` | Callback interface; `handleInterrupt(int irq)` |
| `DMAResource.java` | DMA channel; `setup()`, `enable()`, `MODE_READ`/`MODE_WRITE` |
| `MemoryResource.java` | Memory region access; read/write primitives, child resource support |
| `ResourceManager.java` | Main entry point; bound in `InitialNaming`; `claim*()` methods |
| `DMAManager.java` | DMA channel allocation; `claimDMAChannel()` |
| `ResourceNotFreeException.java` | Thrown when a resource is already claimed |
| `ResourcePermission.java` | Java Security permission for resource access |
| `ResourceManagerImpl.java` (`org.jnode.vm`) | Main implementation; singleton with `initialize()` |
| `IRQManager.java` (`org.jnode.vm.scheduler`) | IRQ handler registration and dispatch |
| `DMAPlugin.java` (`org.jnode.system.x86`) | x86 DMA plugin; manages channels 0-7 |

## How It Works

### Resource Allocation Lifecycle

```
1. Driver obtains ResourceManager from InitialNaming
   └─ InitialNaming.get(GLOBAL_NAME + "ResourceManager")

2. Driver claims resource
   └─ ResourceManager.claimIOResource(owner, startPort, length)
   └─ ResourceManager.claimIRQ(owner, irq, handler, shared)
   └─ ResourceManager.claimMemoryResource(owner, start, size, mode)
   └─ DMAManager.claimDMAChannel(owner, dmanr)
   └─ Throws ResourceNotFreeException if already in use

3. Driver uses resource via interface methods
   └─ IOResource: outPortByte(port, value)
   └─ IRQResource: handler invoked on interrupt
   └─ MemoryResource: setInt(offset, value), copy(src, dst, size)
   └─ DMAResource: setup(memory, len, mode), enable()

4. Driver releases resource
   └─ resource.release()
   └─ Resource removed from global tracking list
   └─ Memory child resources cascade release to parent
```

### I/O Port Resources

`IOResourceImpl` extends `Region` and maintains a static linked list of all claimed port ranges. The claim operation synchronizes access and validates port ranges with `testPort()`.

```java
ResourceManager rm = (ResourceManager) InitialNaming.get(GLOBAL_NAME + "ResourceManager");
IOResource io = rm.claimIOResource(this, 0x3F8, 8);
io.outPortByte(0, (byte) 0x55);  // Write to port 0x3F8
// ... use the port ...
io.release();
```

### IRQ Resources

`IRQManager` (in `org.jnode.vm.scheduler`) manages IRQ handler registration. Supports shared IRQs by maintaining a list of handlers per IRQ line. When an interrupt fires, `IRQManager.dispatchInterrupts()` signals the appropriate `IRQThread` which calls all registered handlers.

```java
IRQResource irq = rm.claimIRQ(this, 12, new IRQHandler() {
    public void handleInterrupt(int irq) {
        // handle the interrupt — keep this short!
    }
}, false);
int irqNum = irq.getIRQ();  // returns 12
irq.release();
```

### DMA Resources

`DMAPlugin` (x86 plugin) manages the 8 DMA channels via static `X86DMAChannel` array. Channels 4 is reserved (cascading). Channels 0-3 are 8-bit; 5-7 are 16-bit.

```java
DMAManager dmaManager = (DMAManager) InitialNaming.get(GLOBAL_NAME + "DMAManager");
DMAResource dma = dmaManager.claimDMAChannel(this, 2);
MemoryResource buf = rm.asMemoryResource(byteArray);
dma.setup(buf, 1024, DMAResource.MODE_READ);
dma.enable();
// ... DMA transfers ...
dma.release();
```

### Memory Resources

`MemoryResourceImpl` supports hierarchical parent-child relationships. Child resources are allocated from free sub-regions of the parent. Release cascades: children must be released before the parent (enforced by parent tracking).

```java
MemoryResource mmio = rm.claimMemoryResource(this, 0xFED00000L, 0x10000, ResourceManager.MEMMODE_NORMAL);
// Read a 32-bit register at offset 0x10
int val = mmio.getInt(0x10);
// Claim a sub-region (child)
MemoryResource child = mmio.claimChildResource(this, 0x1000, 0x100);
child.release();  // release child first
mmio.release();   // then release parent
```

### ResourceOwner

Every claim requires a `ResourceOwner` to identify the consumer. Use `SimpleResourceOwner` for one-off drivers or define a custom class.

```java
ResourceOwner owner = new SimpleResourceOwner("MyDeviceDriver");
IOResource io = rm.claimIOResource(owner, startPort, length);
```

`ResourceOwner.SYSTEM` is reserved for kernel-level resources.

## Gotchas & Non-Obvious Behavior

- **IRQ handler brevity**: `IRQHandler.handleInterrupt()` runs with interrupts disabled. Keep it as short as possible — signal a thread, don't process in-place.
- **Memory child release order**: Children must be released before their parent. The parent tracks children and the release will throw if children remain.
- **DMA channel 4 is reserved**: Do not claim channel 4 — it's the cascading channel for 16-bit DMA.
- **8-bit vs 16-bit DMA**: Channels 0-3 are 8-bit; channels 5-7 are 16-bit. Claiming a 16-bit operation on an 8-bit channel will fail.
- **Shared IRQ caveat**: `isShared()` only reports whether sharing was requested at claim time. Actual sharing depends on hardware and wiring.
- **SecurityManager checks**: `ResourceManagerImpl` checks `IOPORTS_PERM` and `MEMSCAN_PERM` before granting access if a `SecurityManager` is installed.
- **Static resource lists**: `IOResourceImpl` and `Region` use static linked lists to track allocations. This means resource claims persist across isolate boundaries.
- **InitialNaming binding**: `ResourceManager` is bound as `ResourceManager.class` in `InitialNaming`, not as a string key.

## Related Pages

- [[Driver-Framework]] — Parent hub page for device driver architecture
- [[Interrupt-Handling]] — How hardware IRQs are dispatched to handlers
- [[Architecture]] — System overview and subsystem interactions