# JFAT FatChain

> JFAT's cluster-chain engine: allocation, traversal, truncation, caching and durability for FAT12/16/32.

## Overview

`FatChain` (`fs/src/fs/org/jnode/fs/jfat/FatChain.java`, ~1600 lines) is the layer between a FAT directory entry's `startCluster` and the bytes of a file. It walks and mutates the on-disk FAT through `Fat`/`FatCache`, allocates and frees clusters, and exposes `read`/`write`/`seek`/`size`/`getLength` to `FatFile`.

The 2026-11 JFAT hardening round changed the class substantially. It now keeps an incremental cluster-count/tail cache, validates chain structure with typed exceptions, serialises allocator and free walks on the `Fat` monitor, and separates a cheap dirty-set flush from the durability boundary in `Fat.flush()`.

## Key Components

| Class / File | Role |
|---|---|
| `fs/src/fs/org/jnode/fs/jfat/FatChain.java` | Chain traversal, allocation, free, read/write, hints and caches |
| `fs/src/fs/org/jnode/fs/jfat/Fat.java` | FAT metadata, free count, allocator hint, dirty-set entry points |
| `fs/src/fs/org/jnode/fs/jfat/FatCache.java` | 8192-entry FAT cache; dirty deque; active-FAT copy selection |
| `fs/src/fs/org/jnode/fs/jfat/ChainException.java` | Base typed chain failure (`extends IOException`) |
| `fs/src/fs/org/jnode/fs/jfat/ChainBeyondEndException.java` | Seek/read past end-of-chain |
| `fs/src/fs/org/jnode/fs/jfat/ChainCorruptException.java` | Cycle, free entry, reserved/bad entry, out-of-range link |
| `fs/src/fs/org/jnode/fs/jfat/FatFile.java` | Caller: uses `FatChain` for file I/O and truncation |

## How It Works

### Chain positions and iteration

`FatChain` holds a `head` cluster, a dirty flag, a `modificationStamp`, per-end read/write `ChainHint`s, and the two cached values:

```java
private volatile int head;
private volatile long modificationStamp;
private volatile ChainHint readHint;
private volatile ChainHint writeHint;
private volatile int cachedClusterCount = -1;
private volatile int cachedTailCluster = -1;
```

Every read and write gets its own `ChainPosition`/`ChainIterator`. They are **not** shared mutable state between calls, so concurrent reads of one chain cannot corrupt each other's cursor.

`ChainIterator.next()` rejects structurally invalid links:

- a cycle detected once the cursor reaches `fat.size()`
- a free entry in the middle of a chain
- reserved or bad-cluster markers
- a link outside the valid cluster range

These throw `ChainCorruptException`, while seeking/reading past the last cluster throws `ChainBeyondEndException`. Callers can distinguish "file shorter than the requested offset" from "the FAT is corrupt", which the old generic `IOException` could not express.

### O(1) size and tail

`size()` and `getEndCluster()` normally serve `cachedClusterCount`/`cachedTailCluster`. The cache is maintained incrementally:

- `noteAppendedClusters(n, segmentTail, chainWasEmpty)` advances the count (when it was already known, or when the chain was empty) and always records the exact tail from the allocated segment
- `freeCounted(n, count)` subtracts on truncation
- `setStartCluster(0)` resets both values
- rollback and flush-failure paths invalidate both

A freshly opened chain has no cache, so the first `size()`/`getEndCluster()` walks once. The cache trusts only mutations performed by *this* `FatChain`; direct FAT edits behind its back are invisible. Tests enable `FatChain.debugSizeCacheCheck`, which forces a walk and throws `IllegalStateException` on a cache mismatch.

### Allocation and the free hint

`Fat.getLastFree()` is a **lower bound**, not an exact next-free pointer. `FatChain.moveFreeHintPast(last)` may raise it only after those clusters are provably consumed by an allocation. Any free transition lowers it via `Fat.noteFreeTransition(index, oldValue, newValue)`.

`findFreeSegment` scans forward from the hint and then wraps, bounded at `firstCluster()`, and throws `FileSystemFullException` if it cannot find the requested run. The scan-and-claim sequence holds the `Fat` monitor, so two chains cannot both decide the same clusters are free and both claim them.

Allocation paths (`allocateAndClear`, append) clear the newly claimed clusters before linking them. `Fat.clearCluster` allocates a fresh zero buffer per call; the old shared `clearbuf` was racy.

### Truncate without a walk

`FatFile` knows the old cluster count from its directory-entry length. It calls the two-argument overload:

```java
fatChain.free(n, oldClusters);
```

If `chainClusters == n`, the whole chain is freed. If the entry-derived count is larger, the chain is cut at that index. If the chain ends early, **no FAT entry is modified** and an `IOException` is thrown; truncation is all-or-nothing rather than leaving a half-freed chain.

### Dirty set versus durability

`FatChain` mutations write through `FatCache`, which records each changed cache element in a `dirtyElements` deque in change order. `Fat.flushDirty()` drains only that deque:

```java
synchronized void flushDirty() throws IOException {
    if (isDirty())
        cache.flushDirty();
}
```

`Fat.flush()` remains the durability boundary: it flushes the whole cache, writes the FAT copies, and reaches the block device. If a `flushDirty()` fails, `FatChain` invalidates its count/tail cache and `Fat` rebuilds the dirty set and recomputes the free count, because an element may have been applied to only some FAT copies.

### Active FAT copy

`FatCache` positions every element at `getFirst(getActiveFatIndex())`. On a normal (mirrored) volume reads hit FAT copy 0 and dirty elements are written to every copy. When FAT32 `BPB_ExtFlags` bit 7 is set, only the declared active copy is read and written. See [[FAT-Boot-Sector]].

### Read/write hints

`readHint` and `writeHint` cache the last `ChainPosition` for sequential I/O. A hint carries the `modificationStamp` and the chain head it was created under; any mutation invalidates both hints and bumps the stamp, so a stale hint is discarded rather than reused after a truncate, append or free.

## Worked Example: Appending One Cluster

```
FatFile.write(offset beyond current length)
  → chain = getChain()
  → chain.write(...)
      → ChainPosition position = new ChainPosition(offset)
      → find the last cluster (cachedTailCluster, or walk once)
      → findFreeSegment(1) under the Fat monitor
          → scan forward from getLastFree(), wrap at firstCluster()
          → clear the cluster, link it from the tail
          → moveFreeHintPast(last)
      → noteAppendedClusters(1, segmentTail, false)
      → write the data into the new cluster
      → invalidateHints() (modificationStamp++)
      → flushDirty() (drains the FAT dirty deque)
```

If the append fails after the cluster is linked but before the data is written, the chain still owns the cluster; the file length in the directory entry is the authority for how much of that cluster is live. A later truncate to the old length frees it again without walking the whole chain, because the caller passes the entry-derived cluster count.

## Concurrency Contract

| Operation | Lock |
|---|---|
| Allocate/free/truncate a chain | `Fat` monitor |
| `FatCache` entry read/write | `FatCache` instance monitor |
| `FatChain.size()`/`getEndCluster()` cache read | `volatile` fields; no lock |
| `FatChain` read/write cursor | per-call object; no shared state |
| Rename/create/delete in a directory | `FatDirectory` monitor |
| `FileDevice` host-file I/O | `FileDevice` instance monitor |

The lock order is directory → FAT. Code must not call back into a `FatDirectory` while holding the `Fat` monitor.

## Failure and Recovery

| Failure | Detection | Result |
|---|---|---|
| Seek/read beyond last cluster | `ChainIterator` exhausted, `setPosition` above length | `ChainBeyondEndException` |
| Cycle | cursor reaches `fat.size()` | `ChainCorruptException("circular chain at: …")` |
| Free entry inside a chain | entry value `0` | `ChainCorruptException("free entry in chain at: …")` |
| Reserved/bad cluster | variant-specific reserved markers | `ChainCorruptException("corrupt chain entry …")` |
| Out-of-range link | link `< firstCluster()` or `>= fat.size()` | `ChainCorruptException` |
| No free run | forward + wrap scan exhausts the FAT | `FileSystemFullException` |
| Short chain during truncate | walked count `< n` | `IOException`, no FAT entry modified |
| Dirty flush failure | `fat.flushDirty()` throws | chain cache invalidated, dirty set rebuilt |
| Stale size/tail cache | `debugSizeCacheCheck` walk mismatch | `IllegalStateException` (tests only) |

The recovery rule is fail-closed: a chain that cannot be walked or freed exactly is left alone rather than partially unlinked. A partial free would lose reachable clusters and turn a recoverable corruption into capacity loss.

## Test Coverage

The 2026-11 round added targeted regression classes under `fs/src/test/org/jnode/test/fs/jfat/`:

| Test | Focus |
|---|---|
| `FatChainSizeCacheTest` | O(1) count/tail cache and rollback invalidation |
| `FatChainReadHintTest` | read hint reuse and invalidation |
| `FatChainShrinkHintTest` | shrink/free drops stale hints |
| `FatChainFreeWithCountTest` | `free(n, chainClusters)` fast path and desync policy |
| `FatChainConcurrencyTest` | parallel reads/allocations |
| `FatAllocHintTest` | hint lower-bound and wrap behavior |
| `FatDirtyFlushTest` | dirty-set vs full flush |
| `FatSizeBoundaryTest` | 4 GiB offset/length guards |
| `FatFailurePathTest` | typed errors and short-chain truncate |

## Debugging Checklist

1. Enable `FatChain.debugSizeCacheCheck` in a focused test if a file's length or tail cluster looks wrong after a mutation.
2. Reproduce with `FatChainConcurrencyTest`/`FatDirtyFlushTest` before changing locking; a "fix" that only adds a `synchronized` method can deadlock with the `Fat` monitor.
3. Check `getLastFree()` after a free: a hint that did not move down means `noteFreeTransition` was bypassed.
4. For a short read after remount, check whether `Fat.flush()` (not just `flushDirty()`) was reached.
5. For a 4 GiB failure, inspect the caller for an `int` cast before the `long` guard in `FatFile`/`ChainPosition`.

## Gotchas & Non-Obvious Behavior

- **The size/tail cache is local knowledge.** Do not mutate FAT entries through another `Fat` handle and expect an existing `FatChain` to notice; enable `debugSizeCacheCheck` in tests.
- **`free(n)` still works but is O(n).** Prefer `free(n, chainClusters)` when the entry length is known.
- **`free` desynchronisation is fail-closed.** If the chain is shorter than the directory entry claims, the chain is not partially freed.
- **The free hint moves down on frees.** Code that treats `getLastFree()` as monotonic is wrong; it is only a lower bound and allocation may wrap.
- **Allocation is serialised on the `Fat` monitor**, not on the `FatChain`. Two chains of the same file are not a supported concurrency pattern either.
- **`flushDirty()` is not a durability barrier.** It only drains the dirty deque; use `Fat.flush()`/`BlockDeviceAPI.flush()`/`sync` for persistence.
- **4 GiB is a hard FAT32 ceiling.** `FatFile.setLength`/`write` and `ChainPosition.setPosition` reject offsets above `0xFFFFFFFFL` with an `IOException`; the directory-entry length is encoded/decoded as an unsigned 32-bit value.
- **FAT32 has no fixed root sector.** `Fat32.getClusterPosition(0)` throws `IllegalArgumentException`, and `Fat.readCluster` rejects clusters below `firstCluster()`.

## Related Pages

- [[FAT-Filesystem]] — parent FAT12/16/32 subsystem
- [[FAT-Boot-Sector]] — BPB validation, FSInfo and active-FAT selection
- [[Block-Device-Layer]] — `BlockDeviceAPI.flush()` and sector I/O
- [[Filesystem-Layer]] — filesystem/VFS integration
- [[VFS-Layer]] — mount and path resolution
