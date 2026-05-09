# Changelog

> Log of wiki updates. Maintained by contributors (human and LLM) after each edit session.

## 2026-05-09

- **Added AWT-Peer-Implementation spoke page** — Created `AWT-Peer-Implementation.md` documenting JNode's AWT peer implementation using Swing components: JNodeToolkit/SwingToolkit hierarchy, DesktopFrame as root window, peer creation pattern, event handling through KeyboardHandler/MouseHandler, framebuffer integration via FrameBufferAPI, and font rendering. Updated `index.md` (Pages, Concepts, Source Path, Task Routing tables) and linked from [[GUI-AWT]].
- **Added Video-Driver-Architecture spoke page** — Created `Video-Driver-Architecture.md` documenting the Surface/FrameBuffer abstraction layer, AbstractSurface rendering engine, VESA driver, NVidia/Radeon hardware acceleration plugins, and hardware cursor support. Updated `index.md` (Pages, Concepts, Source Path, Task Routing tables) and linked from [[GUI-AWT]]. Added Surface entry to `Glossary.md`.
- **Added Sockets-Implementation spoke page** — Created `Sockets-Implementation.md` documenting the bridge between `java.net` API and JNode's native TCP stack: `TCPSocketImplFactory` registration, `TCPSocketImpl` → `TCPControlBlock` → `TCPInChannel`/`TCPOutChannel` flow, state machine, and stream wrappers. Updated `index.md` (Pages, Concepts, Source Path, Task Routing tables) and linked from [[Network-Stack]].
- **Added Block-Device-Layer spoke page** — Created `Block-Device-Layer.md` documenting the block I/O API hierarchy (BlockDeviceAPI, PartitionableBlockDeviceAPI, FSBlockDeviceAPI), alignment wrappers (BlockAlignmentSupport, FSBlockAlignmentSupport), partition mapping via MappedFSBlockDeviceSupport, and the relationship between physical block drivers and filesystems. Updated `index.md` (Pages, Concepts, Source Path, Task Routing tables) and linked from [[Filesystem-Layer]]. — Created `VFS-Layer.md` documenting the in-memory Virtual File System, mount mechanism (FileSystemMounter), the `FileSystemType` factory interface, and path resolution from Java `File` calls through `VirtualDirEntry` → `VirtualMountEntry` → physical `FSEntry`. Updated `index.md` (Pages, Concepts, Source Path tables) and linked from [[Filesystem-Layer]].
- **Added Resource-Management spoke page** — Created `Resource-Management.md` documenting the resource management framework (ResourceManager, IOResource, IRQResource, DMAResource, MemoryResource), allocation lifecycle, x86 DMA specifics, and gotchas. Updated `index.md` (Pages, Concepts, Source Path, Task Routing tables) and linked from [[Driver-Framework]].
- **Added Interrupt-Handling spoke page** — Created `Interrupt-Handling.md` documenting how JNode routes hardware interrupts through the IDT (ints.asm), PIC/APIC, IRQManager, and IRQThread dispatch to Java IRQHandler implementations. Covers CPU exception handling, hardware IRQ flow, EOI protocols, yieldpoint/timeslice interrupts (INT 0x30/0x33), and lazy FPU switching. Updated `index.md` (Pages, Concepts, Source Path, Task Routing tables) and linked from [[Architecture]].

- **Added Core-Thread-Scheduling spoke page** — Created `Core-Thread-Scheduling.md` documenting JNode's hybrid scheduling model: cooperative yieldpoints (INT 0x30 injected by JIT compilers), preemptive timer interrupts, the TSI flags word, thread state machine, and the role of `@Uninterruptible`. Updated `index.md` (Pages, Concepts, Source Path, Task Routing tables). Added TSI, VmScheduler, and Yieldpoint entries to `Glossary.md`.
- **Added Thread-Scheduling spoke page** — Created `Thread-Scheduling.md` documenting the JNode thread scheduler (VmThread, VmProcessor, VmScheduler), preemptive vs cooperative scheduling, @Uninterruptible mechanism, and Thread Switch Indicator (TSI). Added link from [[Architecture]] and updated `index.md` (Pages, Concepts, Source Path, Task Routing tables).
- **Added Object-Layout spoke page** — Created `Object-Layout.md` documenting the internal memory representation of Java objects in JNode, including header structure (TIB, Flags), 32-bit vs 64-bit differences, TIB array contents, instance field layout, and 8-byte alignment. Added link from [[Architecture]] and updated `index.md` (Pages, Concepts, Source Path, Task Routing tables).
- **Added Syntax spoke page** — Created `Syntax.md` explaining the shell argument parsing system (Argument, Syntax, MuParser, flags, built-in types, gotchas). Added link from [[Shell-Commands]] and updated `index.md` (Pages, Concepts, Source Path, Task Routing tables).
- **Initial wiki creation** — Created all Phase 2 pages:
  - Home, Architecture, Boot-Sequence, Build-System, Plugin-System, Code-Conventions
  - Glossary, Changelog, index
  - _Sidebar navigation
- **Deep dives created** — Created Phase 3 and 4 pages:
  - JIT-Compilers, Memory-Management, VM-Magic
  - Driver-Framework, Assembly-Files, Filesystem-Layer, Network-Stack, Shell-Commands
  - GUI-AWT, Testing
- **Schema** — Created `WIKI_SCHEMA.md` in main repo with page structure template and index maintenance rules
- **Main repo changes** — Updated `AGENTS.md` and `.gitignore` for wiki integration
- **Wiki refinements** — Added `Class-Library.md`, expanded task routing in `index.md`, and added meta-document links to `Home.md`.
