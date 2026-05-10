# RamDisk Driver

> Block device driver that uses RAM as backing store, creating a virtual disk for testing and initialization.

## Overview

The RamDisk Driver provides a software-only block device backed by heap memory. It implements the `FSBlockDeviceAPI` interface, allowing filesystems to be mounted and tested without requiring physical disk hardware. RamDisks are primarily used for:

- Filesystem development and testing
- Initial RAM disk (initrd) for boot sequence
- Temporary workspace for disk operations

## Key Components

| File | Purpose |
|------|---------|
| `RamDiskDriver.java` | Main driver class implementing `FSBlockDeviceAPI` |
| `RamDiskDevice.java` | Device class holding size configuration |
| `RamDiskCommand.java` | Shell command for creating ramdisks at runtime |

**Package**: `org.jnode.driver.block.ramdisk`

**Source Path**: `fs/src/driver/org/jnode/driver/block/ramdisk/`

## How It Works

### Driver Implementation

The `RamDiskDriver` extends `Driver` and implements `FSBlockDeviceAPI`:

```java
public class RamDiskDriver extends Driver implements FSBlockDeviceAPI {
    private byte[] data;
    
    public void read(long devOffset, ByteBuffer dest) {
        dest.put(this.data, (int) devOffset, dest.remaining());
    }
    
    public void write(long devOffset, ByteBuffer src) {
        src.get(this.data, (int) devOffset, src.remaining());
    }
}
```

The driver allocates a `byte[]` array to store data. Read and write operations are simple array copies, making ramdisk I/O extremely fast compared to physical disks.

### Device Registration

On startup, the driver:
1. Creates or reuses the `byte[]` data buffer
2. Registers either `BlockDeviceAPI` or `FSBlockDeviceAPI` depending on whether data was pre-populated
3. Renames the device via the DeviceManager

### Shell Command

Users can create ramdisks via the shell:

```bash
ramdisk --create [--size <bytes>]
```

Default size is `4 * 4096` (16KB). The command creates a `RamDiskDevice` with the specified size and registers it with the DeviceManager.

### Usage in Tests

RamDisk is extensively used in JNode's test infrastructure:

- `RamDiskDriverContext` provides test fixtures for block device API tests
- `TestUtils.createRamDisk()` creates ramdisks for filesystem testing
- `InitRamdisk` uses ramdisks during boot initialization

## Gotchas

1. **Volatile Storage**: Data is lost on system shutdown or crash. RamDisk is unsuitable for persistent storage.

2. **Memory Consumption**: Large ramdisks consume heap memory. Size should be balanced against available memory.

3. **Sector Size**: Hardcoded to 512 bytes. This cannot be configured.

4. **No Partition Support**: Returns `null` for `getPartitionTableEntry()`. Cannot contain partitions.

5. **No Flush Implementation**: The `flush()` method is a no-op since RAM requires no synchronization.

## Related Pages

- [[Block-Device-Layer]] — Parent block device architecture
- [[VirtualDevices]] — Virtual device framework
- [[Driver-Framework]] — Driver model and lifecycle
- [[IDEDisk-Driver]] — Real disk driver for comparison
- [[Filesystem-Layer]] — Filesystem integration
- [[Testing]] — Test infrastructure using RamDisk