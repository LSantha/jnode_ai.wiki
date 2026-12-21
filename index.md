# JNode Wiki Index

> Master index of all wiki entities. LLMs: read this file first to locate relevant pages for your task.

## Pages

| Page | Covers | Key Source Paths |
|------|--------|-----------------|
| [[AC97-Audio-Driver]] | Intel ICH AC'97 audio driver in the `sound` subproject: PCI/NAM/NABM setup, format-aware BDL DMA memory, playback and capture engines, `PcmFormat`, WAV I/O, `SampleRateConverter`, software mixer, mixer volumes, six shell commands, 2026-10 hardening (semaphore/RCS, alignment and 4 GB bounds, clean stop, diagnostics) | `sound/src/driver/org/jnode/driver/sound/ac97/`, `sound/src/test/org/jnode/driver/sound/ac97/`, `sound/descriptors/org.jnode.driver.sound.ac97*.xml` |
| [[Agent-Factory-Controls]] | Role → model routing (`coding`=`mimo-v2.6-flash-free` with no variant, review/triage=`deepseek-v4.1-flash-free` at `max`), capability-based compare route, base-currency merge refusal, squash-subject normalisation | `.github/scripts/model-config.js`, `.github/scripts/orchestrator-helpers.js` |
| [[Agent-Issue-Pipeline]] | Agent issue automation: trusted-author gate, receptionist triage, triage-gate exemption, rate-limit preflight and `agent/blocked`, per-ticket DEV/REVIEW loop, `/oc approve`, CI-gated merge safety, lost-state recovery, stall watchdog, model attribution, evidence-gated labels, CI heal | `.github/workflows/`, `.github/scripts/`, `.github/AGENTS.md`, `opencode.json` |
| [[Architecture]] | System layers, package structure, subsystem interactions | `core/src/core/`, `core/src/driver/` |
| [[ARP]] | IPv4-to-MAC resolution, ARP cache, ARP/RARP packet processing | `net/src/net/org/jnode/net/arp/` |
| [[Assembly-Files]] | Role of each x86 assembly file | `core/src/native/x86/*.asm` |
| [[Async-Serial-Console-Writer]] | Bounded async serial console output: 8 KiB queue, daemon drain thread, drop accounting, truncation marker, bounded close, failed-port latch; 7 host tests | `core/src/driver/org/jnode/driver/serial/console/AsyncSerialConsoleWriter.java`, `core/src/test/org/jnode/driver/serial/console/AsyncSerialConsoleWriterTest.java` |
| [[AWT-Peer-Implementation]] | AWT peers using Swing, DesktopFrame, window activation and rate-limited failure logging, taskbar stacking (2026-09-26 fix reverted 2026-10-01), stateless Robot key events, drag ownership, FileDialog/text peers, per-component double buffers, popup-aware desktop painting | `gui/src/awt/org/jnode/awt/`, `gui/src/awt/org/jnode/awt/swingpeers/`, `gui/src/desktop/org/jnode/desktop/classic/` |
| [[BJorne-Arithmetic-Evaluator]] | Arithmetic expression evaluator for shell $((expr)) syntax | `shell/src/shell/org/jnode/shell/bjorne/` |
| [[Block-Device-Layer]] | Block I/O APIs, partition mapping, alignment wrappers, device hierarchy | `fs/src/driver/org/jnode/driver/block/` |
| [[Boot-CD-ROM-Builder]] | Bootable CD-ROM ISO assembly, El Torito, GRUB integration, combined 32+64-bit, VESA mode entries, enabled `JNode Install` entries (`CommandShell boot` + ext plugins) | `all/build-x86.xml`, `builder/lib/` |
| [[Boot-Floppy-Builder]] | GRUB-bootable FAT disk image creation, BootDiskBuilder, USB disk target, multi-arch | `builder/src/builder/org/jnode/build/BootFloppyBuilder.java`, `builder/src/builder/org/jnode/build/BootDiskBuilder.java` |
| [[Boot-Log]] | Logging system: pre-log4j boot logging, kernel-uptime timestamps, Log4j runtime config, serial debug output, unconditional UART1 log4j mirror, `kdb`/`lkd` flags | `core/src/core/org/jnode/bootlog/`, `core/src/core/org/jnode/log4j/config/`, `core/src/native/x86/kdb.asm` |
| [[Boot-Sequence]] | Full boot chain: BIOS → El Torito → GRUB → assembly → VM init → plugins | `core/src/native/x86/kernel.asm`, `core/src/native/x86/jnode.asm`, `core/src/native/x86/vm.asm`, `org/jnode/boot/`, `all/conf/x86/menu-cdrom.lst` |
| [[Build---BootImageBuilder-Internals]] | Boot image binary layout, class pre-resolution, kernel entry-pointing, up-to-date input invalidation, static-field no-copy list | `builder/src/builder/org/jnode/build/x86/BootImageBuilder.java`, `builder/src/builder/org/jnode/build/AbstractBootImageBuilder.java` |
| [[Build-System]] | Ant build (2G builder heap via `JNODE_MAXHEAP`), Java 1.7 target and host guard (1.7-1.11), BootImageBuilder (incl. input invalidation), JNasm, plugin descriptors (default/full/install lists), ISO/disk creation, multi-arch, classlib coordinates | `all/build.xml`, `builder/src/`, `build.sh`, `build.bat`, `all/conf/*-plugin-list.xml`, `all/lib/classlib.properties` |
| [[Builder-Packager]] | Plugin packaging from JARs/resources, descriptor/script generation | `builder/src/builder/org/jnode/build/packager/` |
| [[Bus-Drivers]] | Bus drivers (PCI, USB, PCMCIA, SMBus) for device enumeration and resource management | `core/src/driver/org/jnode/driver/bus/` |
| [[CardBus]] | PCMCIA CardBus support for 32-bit PCMCIA cards, bridging PCI and PCMCIA bus | `core/src/driver/org/jnode/driver/bus/pcmcia/` |
| [[Class-Library]] | Integration with GNU Classpath and OpenJDK | `core/src/classpath/`, `core/src/openjdk/` |
| [[Class-Library-Integration]] | JVM, classloader, Java API integration mechanisms; CORBA/classpath-extension removal; OpenJDK `java.io`, `java.nio`, `Thread` and `java.lang.invoke` adoption; 2026.12 classlib markers 2026.12.10_01 through 2026.12.13_01 | `core/src/classpath/`, `core/src/openjdk/`, `all/lib/classlib.properties` |
| [[Code-Conventions]] | Java 1.7 rules, annotations, naming, patterns, anti-patterns | (project-wide) |
| [[CompiledIMT]] | Architecture-specific compiled IMT, JIT-optimized interface dispatch | `core/src/core/org/jnode/vm/compiler/` |
| [[Compiler-IR]] | IR representation, SSA form, control flow graph, constant/compare folding, SCCP-lite branch folding and unreachable sweep | `core/src/core/org/jnode/vm/compiler/ir/` |
| [[Core-Thread-Scheduling]] | Thread scheduler, yieldpoints, TSI, preemptive/cooperative hybrid, scheduler-pump, OpenJDK `Thread` integration and `threadStatus` mirroring | `core/src/core/org/jnode/vm/scheduler/`, `core/src/openjdk/vm/java/lang/NativeThread.java` |
| [[Core-Test-Suite]] | `core`'s single JUnit suite (31 classes / 326 runnable): host-runnable conversions, `Assume` guest split, scheduler state matrix, async serial writer, OOM/plugin tests, stateless keyboard interpreter, per-visitor `ItemFactory` balance, `VmTypeStateTest` class-init invariants, `X86BinaryAssembler` regression tests, latent `NumberUtils` bugs | `core/src/test/org/jnode/test/CoreTestSuite.java`, `core/src/test/org/jnode/test/` |
| [[DesktopFrame]] | Desktop window manager with task bar and application launching; Nimbus default L&F, L&F-owned background, hidden-on-iconify, window cascading, launchers surviving L&F switches | `gui/src/awt/org/jnode/awt/swingpeers/DesktopFrame.java`, `gui/src/desktop/org/jnode/desktop/classic/` |
| [[Device-Manager]] | Device tree, driver binding, DeviceAPI pattern, lifecycle management | `core/src/driver/org/jnode/driver/DeviceManager.java` |
| [[DeviceAlreadyConnectedException]] | Exception for device already connected to driver error | `core/src/driver/org/jnode/driver/DeviceAlreadyConnectedException.java` |
| [[DeviceAPI]] | Interface-based device API pattern, API registration and discovery | `core/src/driver/org/jnode/driver/DeviceAPI.java`, `core/src/driver/org/jnode/driver/DeviceInfoAPI.java`, `core/src/driver/org/jnode/driver/Device.java` |
| [[DeviceException-DriverException]] | Exception hierarchy for device and driver framework errors | `core/src/driver/org/jnode/driver/DeviceException.java`, `core/src/driver/org/jnode/driver/DriverException.java` |
| [[DeviceFinder]] | Discovery mechanism for finding devices on buses, plugin-based enumeration | `core/src/driver/org/jnode/driver/DeviceFinder.java`, `core/src/driver/org/jnode/driver/DeviceFinderPlugin.java` |
| [[DeviceManagerListener]] | Observer interface for device discovery and binding events | `core/src/driver/org/jnode/driver/DeviceManagerListener.java`, `core/src/driver/org/jnode/driver/AbstractDeviceManager.java` |
| [[DeviceToDriverMapper]] | Strategy pattern for mapping devices to drivers during discovery | `core/src/driver/org/jnode/driver/DeviceToDriverMapper.java`, `core/src/driver/org/jnode/driver/bus/pci/PCIDeviceToDriverMapper.java` |
| [[DMA]] | x86 ISA DMA controller abstraction, channel allocation, transfer setup, memory constraints | `core/src/core/org/jnode/system/x86/DMA*.java`, `core/src/core/org/jnode/system/resource/DMA*.java` |
| [[DNS-Resolver]] | DNS resolver for hostname-to-address lookups, DHCP integration | `net/src/net/org/jnode/net/`, `net/src/net/org/jnode/net/ipv4/util/` |
| [[Driver-Framework]] | Device manager, bus drivers, resource management | `core/src/driver/org/jnode/driver/` |
| [[DriverPermission]] | Security permission class for driver resource access | `core/src/driver/org/jnode/driver/DriverPermission.java` |
| [[EarlyMount-Plugin]] | Synchronous early partition mount: device polling, `EarlyMountClaims` mounter skip, JFAT creation, legacy-FAT replacement, config (cmdline/properties) | `fs/src/fs/org/jnode/fs/earlymount/`, `fs/src/fs/org/jnode/fs/service/def/EarlyMountClaims.java`, `fs/descriptors/org.jnode.fs.earlymount.xml` |
| [[Ethernet-Driver]] | Ethernet network driver with MAC address handling; LANCE/PCnet TX-ring scan and `CSR0_IDON` initialization; native packet-buffer hand-off | `net/src/net/org/jnode/net/ethernet/`, `net/src/driver/org/jnode/driver/net/ethernet/` |
| [[Exception-Handler-Table]] | Bytecode exception table to native handlers, stack unwinding | `core/src/core/org/jnode/vm/classmgr/` |
| [[Exceptions-Implementation]] | Bytecode exception table to native code, stack unwinding, @Uninterruptible restrictions | `core/src/core/org/jnode/vm/classmgr/` |
| [[ExFAT-Filesystem]] | ExFAT filesystem for flash drives with large file support | `fs/src/fs/org/jnode/fs/exfat/` |
| [[Ext2-Ext3-Filesystem]] | ext2/ext3 with block groups, inodes, bitmaps, journaling | `fs/src/fs/org/jnode/fs/ext2/`, `fs/src/fs/org/jnode/fs/ext3/` |
| [[FAT-Boot-Sector]] | BPB decode/validation, FAT32 detection, 512-byte-sector guard, FSInfo policy, active FAT copy, formatter geometry | `fs/src/fs/org/jnode/fs/jfat/BootSector.java`, `fs/src/fs/org/jnode/fs/jfat/FatFormatter.java` |
| [[FAT-Filesystem]] | FAT12/FAT16/FAT32 with LFN support; strict BPB validation, active FAT, directory index, lazy entry decode, batched directory writes, volume-sized FAT cache, chunked mount scan/bulk free count, rename, typed chain errors, O(1) chain size, write-back durability | `fs/src/fs/org/jnode/fs/fat/`, `fs/src/fs/org/jnode/fs/jfat/` |
| [[Field-Offset-Calculation]] | Runtime field offset calculation for objects and TIB | `core/src/core/org/jnode/vm/classmgr/ObjectLayout.java`, `core/src/core/org/jnode/vm/classmgr/TIBLayout.java`, `core/src/core/org/jnode/vm/classmgr/VmInstanceField.java` |
| [[FileHandle-Implementation]] | File handles with position tracking and access mode management; unsupported `FileChannel.map()` throws instead of returning null | `fs/src/fs/org/jnode/fs/service/def/` |
| [[Filesystem-Layer]] | VFS, partition tables, filesystem drivers; JIFS in-memory view and timestamps | `fs/src/fs/`, `fs/src/driver/`, `fs/src/partitions/` |
| [[FileSystemType]] | Interface for filesystem driver plugins with mount/detection | `fs/src/fs/org/jnode/fs/FileSystemType.java` |
| [[Font-Rendering]] | BDF and TrueType font rendering, anti-aliased DejaVu BDF selection, fixed TTF cmap/metrics/raster path, CP437 box glyphs, per-glyph alpha-raster cache | `gui/src/font/`, `gui/src/awt/org/jnode/awt/font/` |
| [[FSEntry-Cache]] | Caching layer for FSEntry objects with invalidation | `fs/src/fs/org/jnode/fs/service/def/` |
| [[FSEntry-Table]] | Per-directory FSEntry data structure with lazy loading, case sensitivity, free-slot management | `fs/src/fs/org/jnode/fs/spi/FSEntryTable.java`, `fs/src/fs/org/jnode/fs/FSEntryTableIgnoreCase.java` |
| [[GDB-Debugging-Support]] | In-kernel debugger with keyboard interface, state machine, thread inspection | `core/src/core/org/jnode/debugger/` |
| [[GitHub-Actions-Workflows]] | CI/CD automation: build, test, 32/64-bit boot, pure L2/L2 boot (`boot32-L2`), Mauve halt detection/heartbeat, agent-driven issue resolution, rate-limit preflight, pinned OpenCode action, stall watchdog, wiki maintenance | `.github/workflows/`, `.github/scripts/` |
| [[Glossary]] | Project-specific terminology definitions | — |
| [[GUI-AWT]] | Video drivers, AWT, stateless synthesized input, Robot/robotawt, FileDialog/text peers, per-component double buffering, Nimbus default L&F and theme-owned desktop background, AWT event-queue permission | `gui/src/`, `core/src/core/org/jnode/security/` |
| [[HFS+-Filesystem]] | HFS+ (MacOS) implementation: volume header, catalog B-Tree, extent overflow, hard links | `fs/src/fs/org/jnode/fs/hfsplus/` |
| [[IDEDisk-Driver]] | ATA/IDE disk driver: PIO, LBA, partitions, event-driven completion, write-back default, FUA, DRQ/error mapping | `fs/src/driver/org/jnode/driver/block/ide/`, `fs/src/driver/org/jnode/driver/bus/ide/` |
| [[IMT]] | Interface method table, hash-based interface dispatch, collision handling | `core/src/core/org/jnode/vm/classmgr/IMTBuilder.java`, `core/src/core/org/jnode/vm/classmgr/VmClassType.java` |
| [[InitialNaming-Service-Registry]] | Type-keyed singleton service registry, bind/lookup pattern, listener notifications | `core/src/core/org/jnode/naming/` |
| [[Input-Drivers]] | Keyboard and mouse input: scancode interpretation, keyboard layouts, mouse protocol handlers | `core/src/driver/org/jnode/driver/input/` |
| [[Interrupt-Handling]] | IDT setup, CPU exceptions, hardware IRQ dispatch, PIC/APIC, IRQ threads, IDE EOI | `core/src/core/org/jnode/vm/scheduler/`, `core/src/native/x86/` |
| [[IPv4-Protocol]] | IPv4 packet processing with fragment reassembly; outbound route selection through LPM and next-hop ARP | `net/src/net/org/jnode/net/ipv4/` |
| [[IPv4-Routing]] | Route identity, longest-prefix match, connected routes on re-addressing, prefix parsing, BSD `route` grammar | `net/src/net/org/jnode/net/ipv4/`, `net/src/net/org/jnode/net/syntax/`, `cli/src/commands/org/jnode/command/net/` |
| [[ISO9660]] | CD-ROM filesystem standard, volume descriptors, directory structure, ECMA-119 recording-date offset, Joliet name truncation | `fs/src/fs/org/jnode/fs/iso9660/` |
| [[Isolate-Implementation]] | Process isolation, dual-statics architecture, @SharedStatics | `core/src/core/org/jnode/vm/isolate/` |
| [[IsolateThread]] | Thread wrapper for isolates, isolate I/O binding, statics table wiring | `core/src/core/org/jnode/vm/isolate/` |
| [[JDWP-Debugging]] | Java Debug Wire Protocol remote debugging backend, JDWP test suite | `core/src/classpath/ext/gnu/classpath/jdwp/`, `tests/jdwp/` |
| [[JFAT-FatChain]] | Cluster-chain allocation/traversal/truncate, O(1) size/tail cache, contiguous-run coalescing, mount-time bulk FAT reads, free hint, typed chain errors, dirty-set flush, deferred hole zeroing, concurrency | `fs/src/fs/org/jnode/fs/jfat/FatChain.java`, `fs/src/fs/org/jnode/fs/jfat/Fat.java`, `fs/src/fs/org/jnode/fs/jfat/FatCache.java` |
| [[JIT-Compiler-IR]] | IR representation, SSA form, optimization, code generation | `core/src/core/org/jnode/vm/compiler/ir/` |
| [[JIT-Compilers]] | JIT compiler pipeline, L1/L2 compilation paths, compare folding, SCCP-lite branch folding, IR, register allocation | `org/jnode/vm/compiler/`, `org/jnode/vm/x86/compiler/` |
| [[JNasm-Assembler-Design]] | JNode's custom x86 assembler design: two-pass assembly, macro preprocessing, instruction encoding | `builder/src/builder/org/jnode/jnasm/` |
| [[JNAsm-Dual-Assembler]] | Dual assembler: text listing + binary output via proxy factory, NASM compatibility | `builder/src/builder/org/jnode/jnasm/util/X86DualAssemblerFactory.java` |
| [[JNAsm-Instruction-Encoding]] | Instruction encoding: emit methods, addressing modes, ModRM, operand size | `builder/src/builder/org/jnode/jnasm/assembler/x86/`, `core/src/core/org/jnode/assembler/x86/` |
| [[JNode-Graphics2D]] | Graphics2D implementations (SurfaceGraphics2D/JNodeSurfaceGraphics2D), device-coordinate paint clips, popup-aware paint regions, bulk pixel/raster paths, filler cache, Surface integration | `gui/src/awt/org/jnode/awt/`, `gui/src/awt/org/jnode/awt/util/` |
| [[JNode-Serial-Skill]] | OpenCode skill for the JNode serial transport: agent console, boot log, KDB over serial for QEMU/VirtualBox, instance-namespaced paths, persistent mux | `.opencode/skills/jnode-serial/` |
| [[Kernel-Entry-Point]] | Assembly-to-Java transition, GRUB jump to Main.vmMain() | `core/src/native/x86/kernel.asm`, `core/src/core/org/jnode/boot/Main.java` |
| [[Keyboard-Layouts]] | Locale-specific scancode-to-character mapping with dead key support; stateless `interpretKeycode(keycode, modifiers)` for synthesized input and null-skipping reverse lookup | `core/src/driver/org/jnode/driver/input/`, `core/src/driver/org/jnode/driver/input/l10n/` |
| [[L1-Compiler]] | Register allocation, VirtualStack, delayed emission, item state machine, per-visitor `ItemFactory`, compilation recovery | `core/src/core/org/jnode/vm/x86/compiler/l1a/` |
| [[L1-Compiler-Deep-Dive]] | VirtualStack, delayed emission, register pools, item state machine, optimization limits | `core/src/core/org/jnode/vm/x86/compiler/l1a/` |
| [[L2-Compiler-Deep-Dive]] | SSA IR, linear-scan register allocator, optimization pipeline, compare folding, SCCP-lite branch folding/unreachable sweep, spilled-shift/long-divide/array-store fixes | `core/src/core/org/jnode/vm/x86/compiler/l2/`, `core/src/core/org/jnode/vm/compiler/ir/` |
| [[L2-Oracle-Harness]] | Differential host-vs-guest L2 oracle, probe corpus, forcedness/repeat proofs, census, pure L2/L2 boot gate, ISO construction, regression guard methodology, CI `boot32-L2` | `tests/l2oracle/`, `.github/workflows/ant.yml` |
| [[LoadStatics-Annotation]] | @LoadStatics annotation for statics register reload on method entry | `core/src/classlib/org/jnode/annotation/LoadStatics.java` |
| [[MarkSweep-GC]] | Mark-sweep garbage collector via MMTk, GC phases, object colors | `core/src/mmtk-vm/org/jnode/vm/memmgr/mmtk/ms/`, `core/src/core/org/jnode/vm/memmgr/def/` |
| [[Memory-Management]] | Paging, GC (MMTk), address spaces, heap | `org/jnode/vm/memmgr/`, `core/src/mmtk-vm/` |
| [[MMTk-Bindings]] | MMTk VM interface, Plan/Space bindings, GC strategies | `core/src/mmtk-vm/` |
| [[MethodHandles]] | VM-side `java.lang.invoke`: transplanted stubs, erased signatures, LambdaForm interpreter, species classes, invokedynamic trampolines, signature-polymorphic site linking | `core/src/openjdk/vm/java/lang/invoke/`, `core/src/core/org/jnode/vm/InvokeDynamicSupport.java`, `vm/PolyInvokeSupport.java`, `vm/compiler/SignaturePolymorphic.java` |
| [[Mouse-Protocol-Handlers]] | PS/2 mouse protocol handlers, packet decoding, PointerEvent generation | `core/src/driver/org/jnode/driver/input/` |
| [[NanoCode-Agent]] | nanocode: agentic coding CLI for JNode — Anthropic-compatible `ApiClient`, six tools (`read`/`write`/`edit`/`glob`/`grep`/`bash`), `JNodeShellTool` pipeline runner over `CommandShell`, `Config`/`Platform`/`Json` support classes | `distr/src/apps/org/jnode/apps/nanocode/`, `distr/descriptors/org.jnode.apps.nanocode.xml` |
| [[NetAPI-Implementation]] | Network API for applications, device enumeration, address resolution, DNS | `net/src/net/org/jnode/net/service/` |
| [[NetPermission]] | Security permission class for network operations (DHCP, BOOTP) | `net/src/net/org/jnode/net/NetPermission.java` |
| [[Network Device Plugin]] | Plugin interface for network device drivers, NetPlugin lifecycle, device abstraction | `net/src/net/org/jnode/net/service/` |
| [[Network-Layer-Manager]] | Central registry for network protocol layers, packet routing by protocol ID | `net/src/net/org/jnode/net/NetworkLayerManager.java`, `net/src/net/org/jnode/net/service/DefaultNetworkLayerManager.java` |
| [[Network-Layers]] | Protocol layering: LinkLayer, NetworkLayer, TransportLayer, SocketBuffer | `net/src/net/org/jnode/net/` |
| [[Network-Stack]] | Protocols, sockets, network device drivers | `net/src/net/`, `net/src/driver/` |
| [[NFS2-Client]] | NFSv2 client implementation using ONC/RPC, mount protocol, XDR encoding | `net/src/net/org/jnode/net/nfs/nfs2/` |
| [[NoCloseInputStream]] | Decorator InputStream that prevents close() from propagating to wrapped stream | `core/src/core/org/jnode/boot/NoCloseInputStream.java` |
| [[NTFS-Filesystem]] | NTFS filesystem with MFT, B+-tree indexes, data runs, non-resident attributes | `fs/src/fs/org/jnode/fs/ntfs/` |
| [[Object-Layout]] | Object header, TIB, field layout, alignment | `core/src/core/org/jnode/vm/classmgr/ObjectLayout.java` |
| [[OpenJDK-Patches]] | VM-specific implementations of OpenJDK classes for JNode compatibility; adopted `java.io` streams, `java.nio` buffers, `NativeUnsafe` direct memory, `NativeThread`, `sun.management` natives, `sun.font` fallback, and JDK 8 `java.lang.invoke` stubs | `core/src/openjdk/vm/` |
| [[Paging-Implementation]] | x86 paging setup, 4GB identity mapping, page fault handling | `core/src/native/x86/mm32.asm`, `core/src/native/x86/mm64.asm` |
| [[Partition-Tables]] | Partition table parsing for IBM MBR, GPT, APM formats | `fs/src/partitions/org/jnode/partitions/` |
| [[PCI-Capability-Structure]] | Optional extended features (MSI, Power Management, Hot-swap) via capability chains in PCI config space | `core/src/driver/org/jnode/driver/bus/pci/` |
| [[Plugin-Dependency-Checker]] | Ant task validating plugin dependencies against bytecode | `builder/src/builder/org/jnode/build/dependencies/` |
| [[Plugin-Descriptor-Schema]] | XML schema for plugin descriptors | `*/descriptors/*.xml` |
| [[Plugin-Documentation-Task]] | Ant task generating HTML documentation for JNode plugins | `builder/src/builder/org/jnode/build/documentation/` |
| [[Plugin-System]] | Descriptors, extensions, classloaders, lifecycle | `org/jnode/plugin/`, `*/descriptors/*.xml` |
| [[RamDisk-Driver]] | Virtual block device using RAM as backing store, testing, initrd | `fs/src/driver/org/jnode/driver/block/ramdisk/` |
| [[Resource-Management]] | Hardware resource allocation (IRQ/IO/DMA/memory), X86 DMA, IRQ threads | `core/src/core/org/jnode/system/resource/`, `core/src/core/org/jnode/system/x86/`, `core/src/core/org/jnode/vm/scheduler/` |
| [[SCSI-Driver]] | SCSI disk and CDROM driver with CDB, sense data, and block device integration | `fs/src/driver/org/jnode/driver/block/scsi/`, `fs/src/driver/org/jnode/driver/bus/scsi/` |
| [[Serial-Port-Driver]] | Serial port driver for COM1-4 with UART register access, RS-232 communication, device API integration; bounded async console writer for non-blocking output | `core/src/driver/org/jnode/driver/serial/` |
| [[Shell-Commands]] | Command framework, built-in commands, boot-only `cmd=`, `mkdir -p`, `echo -n`, `route` argument orders, the `base64` codec, the `ant` command override, `robotawt`, install plugin list, open-error causes, black-box test harness | `shell/src/shell/`, `cli/src/`, `distr/src/install/`, `all/conf/install-plugin-list.xml` |
| [[Shell-Interpreter]] | Command sequences (`&&`/`\|\|`/`;`), pipelines, redirection, shared tokenizer, pathname glob expansion, `escapeWord` round-trip | `shell/src/shell/org/jnode/shell/DefaultInterpreter.java`, `RedirectingInterpreter.java` |
| [[Shell-Syntax]] | MuParser-based command parsing, syntax trees, argument registration | `shell/src/shell/org/jnode/shell/syntax/` |
| [[SMBus-DIMM]] | SMBus driver for accessing DIMM SPD data | `core/src/driver/org/jnode/driver/bus/smbus/` |
| [[Socket-Buffer]] | Buffer for network packet data with read/write pointers, header management | `net/src/net/org/jnode/net/SocketBuffer.java` |
| [[Sockets-Implementation]] | Bridge between `java.net` API and JNode's native TCP stack | `net/src/net/org/jnode/net/ipv4/tcp/` |
| [[Syntax]] | Shell argument parsing, MuParser, Argument subclasses | `shell/src/shell/org/jnode/shell/syntax/` |
| [[TCP-Protocol]] | TCP state machine, connection lifecycle, reliable data transfer | `net/src/net/org/jnode/net/ipv4/tcp/` |
| [[TCP-Socket-Impl]] | Bridge between `java.net.SocketImpl` and native TCP stack, lazy streams, socket options | `net/src/net/org/jnode/net/ipv4/tcp/` |
| [[Testing]] | JUnit tests (seven `build-tests.xml`, compile-before-test), per-subproject suite topology, 31-class core suite, GUI suite, black-box command tests, guest test programs, boot testing, QEMU, L2 gate | `*/src/test/`, `*/build-tests.xml`, `tests/l2oracle/` |
| [[Thinlet]] | Lightweight pure-Java GUI toolkit with XML markup UI definition, custom AWT rendering | `gui/src/thinlet/` |
| [[TIB]] | Per-class metadata array: vtable, IMT, TIB construction, method dispatch | `core/src/core/org/jnode/vm/classmgr/TIBBuilder.java`, `core/src/core/org/jnode/vm/classmgr/TIBLayout.java`, `core/src/core/org/jnode/vm/classmgr/VmClassType.java` |
| [[TSI]] | Per-processor atomic flags word, thread switch coordination, assembly TSI manipulation | `core/src/core/org/jnode/vm/scheduler/VmProcessor.java`, `core/src/native/x86/vm-ints.asm`, `core/src/native/x86/unsafe.asm` |
| [[Type-System-Internals]] | VmType hierarchy, class loading, field layout, TIB | `core/src/core/org/jnode/vm/classmgr/` |
| [[UDP-Datagram-Socket]] | Bridge between `java.net.DatagramSocket` and native UDP stack: socket options, port binding, datagram send/receive | `net/src/net/org/jnode/net/ipv4/udp/UDPDatagramSocketImpl.java`, `net/src/net/util/AbstractDatagramSocketImpl.java` |
| [[UDP-Protocol]] | UDP datagram protocol, port bindings, checksum handling | `net/src/net/org/jnode/net/ipv4/udp/` |
| [[Unboxed-Types-and-VM-Magic]] | Address, Word, Offset, Extent, unboxed types, JIT intrinsics, compiler treatment | `core/src/vmmagic/`, `core/src/core/org/jnode/vm/compiler/` |
| [[VFS-Layer]] | In-memory virtual filesystem, mount mechanism, path resolution, FileSystemType interface | `fs/src/fs/org/jnode/fs/service/`, `fs/src/fs/org/jnode/fs/spi/` |
| [[Video-Driver-Architecture]] | Surface and FrameBuffer abstractions, bulk RGB pixel rows, hardware acceleration plugin model, software cursor, bitmap rendering paths, tolerant ownership release | `gui/src/driver/org/jnode/driver/video/`, `gui/src/awt/org/jnode/awt/util/AbstractBitmapGraphics.java` |
| [[Virtual-Methods-Dispatch]] | Virtual methods dispatch, vtable, IMT, CompiledIMT, static method dispatch | `core/src/core/org/jnode/vm/classmgr/` |
| [[VirtualDevices]] | Software-only devices not backed by hardware, virtual block devices, testing devices | `core/src/driver/org/jnode/driver/virtual/` |
| [[VM-Class-Manager]] | Distributed class management subsystem: loading, linking, TIB/IMT, statics, pragma flags, blocking `<clinit>`, the `SST_INITIALIZING` bit, and read-only Java 7 class-file support (tags 15/16/18, `BootstrapMethods`) | `core/src/core/org/jnode/vm/classmgr/`, `core/src/core/org/jnode/vm/VmSystemClassLoader.java` |
| [[VM-Classloader]] | JVM classloader implementation with plugin delegation | `core/src/core/org/jnode/vm/classmgr/`, `core/src/core/org/jnode/vm/` |
| [[VM-Magic]] | Magic annotations, Unsafe, unboxed types | `core/src/vmmagic/`, `org/jnode/annotation/` |
| [[VM-Unsafe]] | Direct memory access (memory blocks via `MemoryBlockManager`), hardware I/O, VM introspection without JNI | `core/src/core/org/jnode/vm/Unsafe.java`, `core/src/core/org/jnode/vm/x86/UnsafeX86.java` |
| [[VMMagic-Annotations]] | @Uninterruptible, @Inline, @MagicPermission, compiler hints, thread guarantees | `core/src/classlib/org/jnode/annotation/` |
| [[VMProcessClassLoader]] | Classloader for VM processes, process isolation via classloader hierarchy | `core/src/core/org/jnode/vm/VmProcessClassLoader.java` |
| [[VmType-Hierarchy]] | VmType class hierarchy (VmClassType, VmArrayClass, VmPrimitiveClass), type state machine, TIB construction | `core/src/core/org/jnode/vm/classmgr/` |
| [[vtable]] | Virtual method table, TIB slot assignment, override vs. append rules | `core/src/core/org/jnode/vm/classmgr/TIBBuilder.java`, `core/src/core/org/jnode/vm/classmgr/VmClassType.java` |
| [[X87-FPU-Support]] | x87 control word (strictfp), JLS float→int conversion in the JIT, `StrictMath` argument reduction | `core/src/native/x86/cpu.asm`, `core/src/core/org/jnode/vm/x86/compiler/X86CompilerHelper.java`, `core/src/openjdk/vm/java/lang/NativeStrictMath.java` |
| [[Yieldpoint]] | Compiler-injected checkpoint triggering `INT 0x30`, cooperative scheduling mechanism | `core/src/core/org/jnode/vm/scheduler/`, `core/src/native/x86/vm-ints.asm` |

## Concepts → Pages

| Concept | Defined In | Related |
|---------|-----------|---------|
| **AC'97** | [[AC97-Audio-Driver]] | [[Driver-Framework]], [[Bus-Drivers]], [[Resource-Management]] |
| AC'97 audio | [[AC97-Audio-Driver]] | [[Driver-Framework]], [[Bus-Drivers]], [[Resource-Management]] |
| NAM (Native Audio Mixer) | [[AC97-Audio-Driver]] | [[Bus-Drivers]], [[Resource-Management]] |
| NABM (Native Audio Bus Master) | [[AC97-Audio-Driver]] | [[Bus-Drivers]], [[DMA]] |
| BDL (Buffer Descriptor List) | [[AC97-Audio-Driver]] | [[DMA]], [[Memory-Management]] |
| BD_IOC / BD_BUP | [[AC97-Audio-Driver]] | [[AC97-Audio-Driver]] |
| VRA (Variable Rate Audio) | [[AC97-Audio-Driver]] | [[AC97-Audio-Driver]] |
| GLOB_CNT / GLOB_STA | [[AC97-Audio-Driver]] | [[Bus-Drivers]] |
| PCM out engine (PCM_OUT_*) | [[AC97-Audio-Driver]] | [[AC97-Audio-Driver]], [[DMA]] |
| PcmFormat | [[AC97-Audio-Driver]] | [[AC97-Audio-Driver]] |
| AC'97 capture engine (PCM in box) | [[AC97-Audio-Driver]] | [[AC97-Audio-Driver]], [[DMA]] |
| NAM / NABM register access (`ac97reg`) | [[AC97-Audio-Driver]] | [[Bus-Drivers]] |
| DMA engine stall recovery | [[AC97-Audio-Driver]] | [[DMA]], [[Interrupt-Handling]] |
| SampleRateConverter | [[AC97-Audio-Driver]] | [[AC97-Audio-Driver]] |
| AC97Mixer / MixerVoice / PcmQueue | [[AC97-Audio-Driver]] | [[AC97-Audio-Driver]] |
| NAM_PCM_OUT_DEFAULT / NAM_VOLUME_0DB | [[AC97-Audio-Driver]] | [[AC97-Audio-Driver]] |
| ACC_SEMA / RCS / codecErrors | [[AC97-Audio-Driver]] | [[AC97-Audio-Driver]] |
| CIV / PICB position snapshot | [[AC97-Audio-Driver]] | [[AC97-Audio-Driver]], [[DMA]] |
| MixerVolume (5-bit per channel, 1.5 dB steps) | [[AC97-Audio-Driver]] | [[AC97-Audio-Driver]] |
| WavFile (RIFF/WAVE) | [[AC97-Audio-Driver]] | [[AC97-Audio-Driver]] |
| Address (unboxed) | [[Unboxed-Types-and-VM-Magic]] | [[VM-Magic]], [[JIT-Compilers]] |
| **ARP** | [[ARP]] | [[Network-Stack]], [[Sockets-Implementation]] |
| ARP cache | [[ARP]] | [[Network-Stack]] |
| MAC address | [[Ethernet-Driver]] | [[Network-Stack]], [[ARP]] |
| MAC resolution | [[ARP]] | [[Network-Stack]] |
| **Agent Factory Controls** | [[Agent-Factory-Controls]] | [[Agent-Issue-Pipeline]], [[GitHub-Actions-Workflows]] |
| **Agent Issue Pipeline** | [[Agent-Issue-Pipeline]] | [[GitHub-Actions-Workflows]], [[Testing]], [[Build-System]], [[Code-Conventions]] |
| base-currency guard | [[Agent-Factory-Controls]] | [[Agent-Issue-Pipeline]], [[GitHub-Actions-Workflows]] |
| capability-based compare route | [[Agent-Factory-Controls]] | [[Agent-Issue-Pipeline]] |
| beam-free coding model (former) | [[Agent-Factory-Controls]] | [[Agent-Issue-Pipeline]], [[GitHub-Actions-Workflows]] |
| mimo-v2.6-flash-free coding model | [[Agent-Factory-Controls]] | [[Agent-Issue-Pipeline]], [[GitHub-Actions-Workflows]] |
| model variant (empty = send none) | [[Agent-Factory-Controls]] | [[Agent-Issue-Pipeline]] |
| Assisted-by model resolution | [[Agent-Issue-Pipeline]] | [[Agent-Factory-Controls]], [[Code-Conventions]] |
| session_v2 | [[Agent-Issue-Pipeline]] | [[Agent-Factory-Controls]] |
| JNODE_MAXHEAP | [[Build-System]] | [[GitHub-Actions-Workflows]] |
| triage-gate exemption | [[Agent-Issue-Pipeline]] | [[GitHub-Actions-Workflows]] |
| rate-limit preflight | [[Agent-Issue-Pipeline]] | [[GitHub-Actions-Workflows]] |
| agent/blocked | [[Agent-Issue-Pipeline]] | [[GitHub-Actions-Workflows]] |
| mergeSubject | [[Agent-Factory-Controls]] | [[Agent-Issue-Pipeline]], [[Code-Conventions]] |
| ticket-runner | [[Agent-Issue-Pipeline]] | [[GitHub-Actions-Workflows]] |
| orchestrator | [[Agent-Issue-Pipeline]] | [[GitHub-Actions-Workflows]] |
| auto-triage | [[Agent-Issue-Pipeline]] | [[GitHub-Actions-Workflows]] |
| CI heal | [[Agent-Issue-Pipeline]] | [[GitHub-Actions-Workflows]], [[Testing]] |
| evidence-gated closure | [[Agent-Issue-Pipeline]] | [[GitHub-Actions-Workflows]] |
| trusted-author gate | [[Agent-Issue-Pipeline]] | [[GitHub-Actions-Workflows]] |
| `/oc approve` | [[Agent-Issue-Pipeline]] | [[GitHub-Actions-Workflows]] |
| CANCELLED phase | [[Agent-Issue-Pipeline]] | [[GitHub-Actions-Workflows]] |
| stall watchdog | [[Agent-Issue-Pipeline]] | [[GitHub-Actions-Workflows]] |
| Assisted-by / Reviewed-by trailers | [[Agent-Issue-Pipeline]] | [[Code-Conventions]] |
| **Unboxed-Types** | [[Unboxed-Types-and-VM-Magic]] | [[VM-Magic]], [[JIT-Compilers]], [[Object-Layout]] |
| **Unboxed-Types-and-VM-Magic** | [[Unboxed-Types-and-VM-Magic]] | [[VM-Magic]], [[JIT-Compilers]], [[Object-Layout]] |
| **AWT-Peer-Implementation** | [[AWT-Peer-Implementation]] | [[GUI-AWT]], [[Video-Driver-Architecture]], [[Plugin-System]] |
| **Block-Device-Layer** | [[Block-Device-Layer]] | [[Filesystem-Layer]], [[Driver-Framework]], [[VFS-Layer]] |
| **BlockDeviceLayer** | [[Block-Device-Layer]] | [[Filesystem-Layer]], [[Driver-Framework]], [[VFS-Layer]] |
| **BJorne Arithmetic Evaluator** | [[BJorne-Arithmetic-Evaluator]] | [[Shell-Commands]], [[Syntax]] |
| **Bus Drivers** | [[Bus-Drivers]] | [[Device-Manager]], [[Driver-Framework]], [[Resource-Management]] |
| Boot image | [[Build-System]] | [[Boot-Sequence]] |
| BootImageBuilder | [[Build---BootImageBuilder-Internals]] | [[Build-System]], [[Boot-Sequence]], [[Plugin-System]] |
| **Boot-CD-ROM-Builder** | [[Boot-CD-ROM-Builder]] | [[Build-System]], [[Boot-Sequence]], [[ISO9660]] |
| Boot log | [[Boot-Log]] | [[Boot-Sequence]], [[InitialNaming-Service-Registry]], [[Architecture]] |
| UART1 log4j mirror | [[Boot-Log]] | [[JNode-Serial-Skill]], [[AWT-Peer-Implementation]] |
| ISO9660 recording-date offset | [[ISO9660]] | [[Boot-CD-ROM-Builder]] |
| boot-only `cmd=` | [[Shell-Commands]] | [[Boot-Sequence]], [[Shell-Interpreter]] |
| open-error cause chain | [[Shell-Commands]] | [[Shell-Interpreter]], [[VFS-Layer]] |
| **CardBus** | [[CardBus]] | [[Bus-Drivers]], [[Driver-Framework]] |
| **Builder-Packager** | [[Builder-Packager]] | [[Build-System]], [[Plugin-System]], [[Boot-CD-ROM-Builder]] |
| Default exception handler | [[Exceptions-Implementation]] | [[JIT-Compilers]], [[Architecture]] |
| **DeviceAlreadyConnectedException** | [[DeviceAlreadyConnectedException]] | [[Driver-Framework]], [[DeviceException-DriverException]] |
| **DeviceException** | [[DeviceException-DriverException]] | [[Driver-Framework]], [[Device-Manager]], [[DeviceAPI]] |
| **DeviceManager** | [[Device-Manager]] | [[Driver-Framework]], [[Plugin-System]], [[Resource-Management]] |
| DeviceManagerListener | [[DeviceManagerListener]] | [[Driver-Framework]], [[Device-Manager]] |
| Device-to-driver mapping | [[DeviceToDriverMapper]] | [[Device-Manager]], [[Driver-Framework]], [[Plugin-System]] |
| **DriverException** | [[DeviceException-DriverException]] | [[Driver-Framework]], [[Device-Manager]], [[Resource-Management]] |
| **DriverPermission** | [[DriverPermission]] | [[Driver-Framework]], [[Security]] |
| **DeviceToDriverMapper** | [[DeviceToDriverMapper]] | [[Device-Manager]], [[Driver-Framework]], [[Plugin-System]] |
| **DeviceFinder** | [[DeviceFinder]] | [[Device-Manager]], [[Driver-Framework]], [[Plugin-System]], [[Bus-Drivers]] |
| Mapper match level | [[DeviceToDriverMapper]] | [[Device-Manager]], [[Driver-Framework]] |
| DMA | [[DMA]] | [[Resource-Management]], [[Driver-Framework]], [[Interrupt-Handling]] |
| DMA channel | [[DMA]] | [[Resource-Management]], [[Driver-Framework]] |
| DMAManager | [[DMA]] | [[Resource-Management]], [[InitialNaming-Service-Registry]], [[Plugin-System]] |
| DMAResource | [[DMA]] | [[Resource-Management]], [[Driver-Framework]] |
| **DesktopFrame** | [[DesktopFrame]] | [[GUI-AWT]], [[AWT-Peer-Implementation]] |
| ControlBar | [[DesktopFrame]] | [[GUI-AWT]] |
| ApplicationBar | [[DesktopFrame]] | [[GUI-AWT]] |
| WindowBar | [[DesktopFrame]] | [[GUI-AWT]], [[AWT-Peer-Implementation]] |
| isTopFrame (reverted) | [[AWT-Peer-Implementation]] | [[GUI-AWT]], [[DesktopFrame]] |
| taskbar stacking | [[AWT-Peer-Implementation]] | [[GUI-AWT]], [[DesktopFrame]] |
| Exception handler table | [[Exception-Handler-Table]] | [[JIT-Compilers]], [[Architecture]] |
| **Ethernet Driver** | [[Ethernet-Driver]] | [[Network-Stack]], [[Network-Layers]], [[Driver-Framework]] |
| **Ext2-Ext3-Filesystem** | [[Ext2-Ext3-Filesystem]] | [[Filesystem-Layer]], [[Block-Device-Layer]], [[VFS-Layer]] |
| **ExFAT Filesystem** | [[ExFAT-Filesystem]] | [[Filesystem-Layer]], [[VFS-Layer]] |
| **File handle** | [[FileHandle-Implementation]] | [[VFS-Layer]], [[Filesystem-Layer]] |
| **FAT-Boot-Sector** | [[FAT-Boot-Sector]] | [[FAT-Filesystem]], [[JFAT-FatChain]], [[Block-Device-Layer]] |
| **FAT-Filesystem** | [[FAT-Filesystem]] | [[Filesystem-Layer]], [[Block-Device-Layer]], [[VFS-Layer]] |
| FAT12 | [[FAT-Filesystem]] | [[Filesystem-Layer]] |
| FAT16 | [[FAT-Filesystem]] | [[Filesystem-Layer]] |
| FAT32 | [[FAT-Filesystem]] | [[Filesystem-Layer]] |
| JFAT free-hint / FAT flush durability | [[FAT-Filesystem]] | [[Block-Device-Layer]], [[VFS-Layer]] |
| **JFAT-FatChain** | [[JFAT-FatChain]] | [[FAT-Filesystem]], [[FAT-Boot-Sector]], [[Block-Device-Layer]] |
| active FAT | [[FAT-Boot-Sector]] | [[FAT-Filesystem]], [[JFAT-FatChain]] |
| BPB validation | [[FAT-Boot-Sector]] | [[FAT-Filesystem]] |
| chain size/tail cache | [[JFAT-FatChain]] | [[FAT-Filesystem]] |
| deferred hole zeroing | [[JFAT-FatChain]] | [[FAT-Filesystem]], [[Block-Device-Layer]] |
| hole range | [[JFAT-FatChain]] | [[FAT-Filesystem]] |
| contiguous cluster run | [[JFAT-FatChain]] | [[FAT-Filesystem]], [[Block-Device-Layer]] |
| cluster-run coalescing | [[JFAT-FatChain]] | [[FAT-Filesystem]], [[Block-Device-Layer]] |
| `readClusterData` scratch | [[JFAT-FatChain]] | [[FAT-Filesystem]] |
| FAT cache sizing | [[FAT-Filesystem]] | [[JFAT-FatChain]] |
| `jnode.fat.cacheSize` | [[FAT-Filesystem]] | [[JFAT-FatChain]] |
| lazy directory-entry decode | [[FAT-Filesystem]] | [[JFAT-FatChain]] |
| batched directory-entry write | [[FAT-Filesystem]] | [[JFAT-FatChain]] |
| typed chain error | [[JFAT-FatChain]] | [[FAT-Filesystem]] |
| FSInfo | [[FAT-Boot-Sector]] | [[FAT-Filesystem]], [[JFAT-FatChain]] |
| bulk FAT scan | [[JFAT-FatChain]] | [[FAT-Filesystem]], [[Block-Device-Layer]] |
| `getFromBuffer` | [[JFAT-FatChain]] | [[FAT-Filesystem]] |
| chunked FAT-copy comparison | [[JFAT-FatChain]] | [[FAT-Filesystem]] |
| **EarlyMount-Plugin** | [[EarlyMount-Plugin]] | [[FAT-Filesystem]], [[Filesystem-Layer]], [[Plugin-System]] |
| earlymount | [[EarlyMount-Plugin]] | [[FAT-Filesystem]], [[VFS-Layer]] |
| EarlyMountClaims | [[EarlyMount-Plugin]] | [[FAT-Filesystem]], [[VFS-Layer]] |
| early-mount device claim | [[EarlyMount-Plugin]] | [[EarlyMount-Plugin]] |
| **FSEntry-Cache** | [[FSEntry-Cache]] | [[VFS-Layer]], [[Filesystem-Layer]], [[FileHandle-Implementation]] |
| FSEntry cache | [[FSEntry-Cache]] | [[VFS-Layer]], [[Filesystem-Layer]] |
| **FSEntry Table** | [[FSEntry-Table]] | [[VFS-Layer]], [[Filesystem-Layer]], [[FSEntry-Cache]] |
| FSEntryTableIgnoreCase | [[FSEntry-Table]] | [[VFS-Layer]], [[Filesystem-Layer]] |
| **Field Offset Calculation** | [[Field-Offset-Calculation]] | [[Object-Layout]], [[JIT-Compilers]], [[Type-System-Internals]] |
| Field offset | [[Field-Offset-Calculation]] | [[Object-Layout]] |
| block bitmap | [[Ext2-Ext3-Filesystem]] | [[Filesystem-Layer]] |
| block group | [[Ext2-Ext3-Filesystem]] | [[Filesystem-Layer]] |
| extent | [[Ext2-Ext3-Filesystem]] | [[Filesystem-Layer]] |
| group descriptor | [[Ext2-Ext3-Filesystem]] | [[Filesystem-Layer]] |
| inode | [[Ext2-Ext3-Filesystem]] | [[Filesystem-Layer]] |
| inode bitmap | [[Ext2-Ext3-Filesystem]] | [[Filesystem-Layer]] |
| journaling | [[Ext2-Ext3-Filesystem]] | [[Filesystem-Layer]] |
| sparse_super | [[Ext2-Ext3-Filesystem]] | [[Filesystem-Layer]] |
| superblock | [[Ext2-Ext3-Filesystem]] | [[Filesystem-Layer]] |
| Classlib | [[Build-System]] | [[Architecture]] |
| **Class manager (VM)** | [[VM-Class-Manager]] | [[Type-System-Internals]], [[VM-Classloader]], [[VmType-Hierarchy]], [[TIB]], [[IMT]] |
| ClassDecoder | [[VM-Class-Manager]] | [[VM-Classloader]], [[Type-System-Internals]] |
| **Class Library Integration** | [[Class-Library-Integration]] | [[Class-Library]], [[VM-Magic]], [[Type-System-Internals]] |
| 2026.12 classlib markers | [[Class-Library-Integration]] | [[Build-System]], [[OpenJDK-Patches]] |
| JDK 8 `java.lang.invoke` stubs | [[OpenJDK-Patches]] | [[Class-Library-Integration]], [[VM-Class-Manager]] |
| `sun.management` natives | [[OpenJDK-Patches]] | [[Class-Library-Integration]] |
| fontconfig fallback | [[OpenJDK-Patches]] | [[Font-Rendering]], [[Class-Library-Integration]] |
| CompiledIMT | [[Virtual-Methods-Dispatch]], [[Virtual-Methods-Dispatch]] | [[JIT-Compilers]], [[Object-Layout]] |
| **CommandLineInstaller** | [[Shell-Commands]] | [[Boot-Sequence]], [[Plugin-System]] |
| CoreThreadScheduling | [[Core-Thread-Scheduling]] | [[TSI]], [[Yieldpoint]], [[Core-Thread-Scheduling]], [[Architecture]] |
| **CoreTestSuite** | [[Core-Test-Suite]] | [[Testing]], [[Agent-Issue-Pipeline]] |
| JUnit suite wiring | [[Core-Test-Suite]] | [[Testing]] |
| host-runnable test | [[Core-Test-Suite]] | [[Testing]], [[Core-Test-Suite]] |
| `No runnable methods` | [[Core-Test-Suite]] | [[Testing]] |
| X86BinaryAssembler | [[Core-Test-Suite]] | [[JNAsm-Instruction-Encoding]], [[JNasm-Assembler-Design]] |
| NumberUtils | [[Core-Test-Suite]] | [[JNAsm-Dual-Assembler]], [[Network-Layer-Manager]] |
| SizeUnit | [[Core-Test-Suite]] | — |
| test-only diff allowance | [[Agent-Issue-Pipeline]] | [[Core-Test-Suite]] |
| per-category diff budget | [[Agent-Issue-Pipeline]] | [[Agent-Issue-Pipeline]] |
| review_pending_ci | [[Agent-Issue-Pipeline]] | [[Agent-Issue-Pipeline]] |
| MAX_HISTORY_ENTRIES (200) | [[Agent-Issue-Pipeline]] | [[Agent-Issue-Pipeline]] |
| recoverLostState | [[Agent-Issue-Pipeline]] | [[Agent-Issue-Pipeline]] |
| report-signals.js | [[Agent-Issue-Pipeline]] | [[Agent-Issue-Pipeline]] |
| touchesForbiddenPath | [[Agent-Issue-Pipeline]] | [[Agent-Issue-Pipeline]] |
| S8 anti-pattern (locking a bug into a test) | [[Agent-Issue-Pipeline]] | [[Agent-Issue-Pipeline]], [[Shell-Syntax]] |
| guarded_send / Abandon (serial mux) | [[JNode-Serial-Skill]] | [[JNode-Serial-Skill]] |
| MAX_RESENDS_PER_CMD | [[JNode-Serial-Skill]] | [[JNode-Serial-Skill]] |
| unwrapBytecodeVisitor | [[L1-Compiler]] | [[JIT-Compilers]], [[L1-Compiler-Deep-Dive]] |
| doComplete vs complete (unbound helper Argument) | [[Shell-Syntax]] | [[L1-Compiler]] |
| untracked 🟡 finding | [[Agent-Issue-Pipeline]] | [[Core-Test-Suite]] |
| opencode.json | [[Agent-Issue-Pipeline]] | — |
| Scheduler-Pump | [[Core-Thread-Scheduling]] | [[IDEDisk-Driver]], [[Isolate-Implementation]], [[Interrupt-Handling]] |
| **DNS Resolver** | [[DNS-Resolver]] | [[Network-Stack]], [[NetAPI-Implementation]], [[IPv4-Protocol]] |
| DNS | [[DNS-Resolver]] | [[Network-Stack]] |
| **Yieldpoint** | [[Yieldpoint]] | [[Core-Thread-Scheduling]], [[JIT-Compilers]], [[Assembly-Files]] |
| Descriptor (plugin XML) | [[Plugin-Descriptor-Schema]] | [[Build-System]], [[Driver-Framework]] |
| Extension / Extension point | [[Plugin-System]] | [[Driver-Framework]] |
| **Font-Rendering** | [[Font-Rendering]] | [[GUI-AWT]], [[AWT-Peer-Implementation]], [[Video-Driver-Architecture]] |
| anti-aliased BDF | [[Font-Rendering]] | [[GUI-AWT]] |
| CP437 box glyph | [[Font-Rendering]] | [[GUI-AWT]] |
| Font provider | [[Font-Rendering]] | [[GUI-AWT]] |
| BDF (Bitmap Distribution Format) | [[Font-Rendering]] | [[GUI-AWT]] |
| TrueType | [[Font-Rendering]] | [[GUI-AWT]] |
| **GDB Debugging Support** | [[GDB-Debugging-Support]] | [[Architecture]], [[Testing]], [[Core-Thread-Scheduling]] |
| **JNode Graphics2D** | [[JNode-Graphics2D]] | [[GUI-AWT]], [[AWT-Peer-Implementation]], [[Video-Driver-Architecture]], [[Font-Rendering]] |
| paint clip | [[JNode-Graphics2D]] | [[AWT-Peer-Implementation]], [[GUI-AWT]], [[DesktopFrame]] |
| device-coordinate clip | [[JNode-Graphics2D]] | [[AWT-Peer-Implementation]], [[GUI-AWT]] |
| popup paint region | [[JNode-Graphics2D]] | [[AWT-Peer-Implementation]], [[GUI-AWT]], [[DesktopFrame]] |
| per-component offscreen buffer | [[AWT-Peer-Implementation]] | [[GUI-AWT]], [[JNode-Graphics2D]] |
| double buffering | [[JNode-Graphics2D]] | [[GUI-AWT]], [[Video-Driver-Architecture]] |
| replacement glyph raster cache | [[Font-Rendering]] | [[GUI-AWT]], [[Font-Rendering]] |
| stateless keycode lookup | [[Keyboard-Layouts]] | [[AWT-Peer-Implementation]], [[GUI-AWT]] |
| robotawt | [[Shell-Commands]] | [[GUI-AWT]], [[AWT-Peer-Implementation]], [[Keyboard-Layouts]] |
| Nimbus default L&F | [[GUI-AWT]] | [[DesktopFrame]] |
| theme-owned desktop background | [[DesktopFrame]] | [[GUI-AWT]] |
| hidden-on-iconify | [[DesktopFrame]] | [[AWT-Peer-Implementation]], [[GUI-AWT]] |
| window cascading | [[DesktopFrame]] | [[AWT-Peer-Implementation]] |
| **JNode Serial Skill** | [[JNode-Serial-Skill]] | [[Serial-Port-Driver]], [[GitHub-Actions-Workflows]], [[Testing]] |
| **Async Serial Console Writer** | [[Async-Serial-Console-Writer]] | [[Serial-Port-Driver]], [[Core-Test-Suite]], [[JNode-Serial-Skill]] |
| truncation marker | [[Async-Serial-Console-Writer]] | [[Serial-Port-Driver]], [[Core-Test-Suite]] |
| bounded console queue | [[Async-Serial-Console-Writer]] | [[Serial-Port-Driver]] |
| **FileSystemType** | [[FileSystemType]] | [[VFS-Layer]], [[Filesystem-Layer]], [[Plugin-System]] |
| FSEntry | [[VFS-Layer]] | [[Filesystem-Layer]] |
| GNU Classpath | [[Class-Library]] | [[Architecture]], [[Build-System]] |
| **GitHub Actions Workflows** | [[GitHub-Actions-Workflows]] | [[Build-System]], [[Testing]], [[Agent-Issue-Pipeline]] |
| Init-jar | [[Boot-Sequence]] | [[Build-System]], [[Plugin-System]] |
| **HFS+-Filesystem** | [[HFS+-Filesystem]] | [[Filesystem-Layer]], [[VFS-Layer]], [[Block-Device-Layer]] |
| **ISO9660** | [[ISO9660]] | [[Boot-CD-ROM-Builder]], [[Filesystem-Layer]] |
| **Input Drivers** | [[Input-Drivers]] | [[Driver-Framework]], [[GUI-AWT]], [[Bus-Drivers]] |
| Isolate | [[Isolate-Implementation]] | [[Architecture]], [[Memory-Management]] |
| **IsolateThread** | [[IsolateThread]] | [[Isolate-Implementation]], [[Core-Thread-Scheduling]], [[Memory-Management]] |
| Interrupt-Handling | [[Interrupt-Handling]] | [[Architecture]], [[Core-Thread-Scheduling]], [[Driver-Framework]] |
| IMT | [[IMT]], [[Virtual-Methods-Dispatch]] | [[Object-Layout]], [[JIT-Compilers]], [[Virtual-Methods-Dispatch]] |
| **IPv4 Protocol** | [[IPv4-Protocol]] | [[Network-Stack]], [[Network-Layers]], [[TCP-Protocol]], [[UDP-Protocol]], [[ARP]] |
| IP | [[IPv4-Protocol]] | [[Network-Stack]], [[Network-Layers]] |
| Fragmentation | [[IPv4-Protocol]] | [[Network-Stack]] |
| Reassembly | [[IPv4-Protocol]] | [[Network-Stack]] |
| Routing | [[IPv4-Protocol]] | [[Network-Stack]], [[Network-Layers]] |
| **IPv4 Routing** | [[IPv4-Routing]] | [[IPv4-Protocol]], [[Network-Stack]], [[ARP]] |
| longest-prefix match | [[IPv4-Routing]] | [[IPv4-Protocol]] |
| connected route | [[IPv4-Routing]] | [[IPv4-Protocol]], [[Network-Layers]] |
| route prefix (`/N` or dotted mask) | [[IPv4-Routing]] | [[IPv4-Protocol]], [[Shell-Commands]] |
| route argument order | [[IPv4-Routing]] | [[Shell-Commands]] |
| **IDEDisk-Driver** | [[IDEDisk-Driver]] | [[Block-Device-Layer]], [[Driver-Framework]], [[Filesystem-Layer]] |
| write-back / FUA | [[IDEDisk-Driver]] | [[Block-Device-Layer]], [[FAT-Filesystem]] |
| DRQ polling | [[IDEDisk-Driver]] | [[Block-Device-Layer]] |
| Full-Polling Mode | [[IDEDisk-Driver]] | [[Interrupt-Handling]], [[Core-Thread-Scheduling]] |
| | **Input Drivers** | [[Input-Drivers]] | [[Driver-Framework]], [[GUI-AWT]], [[Bus-Drivers]] |
| | Keyboard | [[Input-Drivers]] | [[GUI-AWT]] |
| | Keyboard layout | [[Keyboard-Layouts]] | [[Driver-Framework]], [[Input-Drivers]] |
| | **Mouse Protocol Handlers** | [[Mouse-Protocol-Handlers]] | [[Input-Drivers]], [[Driver-Framework]] |
| | Mouse | [[Input-Drivers]] | [[GUI-AWT]] |
| | Mouse protocol | [[Mouse-Protocol-Handlers]] | [[Driver-Framework]] |
| | InitialNaming | [[InitialNaming-Service-Registry]] | [[Architecture]], [[Plugin-System]], [[Boot-Sequence]] |
| **L1-Compiler-Deep-Dive** | [[L1-Compiler-Deep-Dive]] | [[JIT-Compilers]], [[Stack-Frame-Layout]], [[VM-Magic]] |
| **Shell Interpreter** | [[Shell-Interpreter]] | [[Shell-Commands]], [[Shell-Syntax]], [[Syntax]], [[BJorne-Arithmetic-Evaluator]] |
| DefaultInterpreter | [[Shell-Interpreter]] | [[Shell-Commands]], [[JNode-Serial-Skill]] |
| RedirectingInterpreter | [[Shell-Interpreter]] | [[Shell-Commands]], [[JNode-Serial-Skill]] |
| command sequence | [[Shell-Interpreter]] | [[Shell-Commands]] |
| escapeWord | [[Shell-Interpreter]] | [[Shell-Commands]], [[Syntax]] |
| pathname glob expansion | [[Shell-Interpreter]] | [[Shell-Commands]], [[VFS-Layer]] |
| base64 command | [[Shell-Commands]] | [[Testing]] |
| LinkLayer | [[Network-Layers]] | [[Network-Stack]], [[Driver-Framework]] |
| **Network-Layer-Manager** | [[Network-Layer-Manager]] | [[Network-Stack]], [[Network-Layers]], [[NetAPI-Implementation]], [[Driver-Framework]] |
| **Network-Layers** | [[Network-Layers]] | [[Network-Stack]], [[Sockets-Implementation]], [[ARP]], [[Driver-Framework]] |
| **nanocode** | [[NanoCode-Agent]] | [[Shell-Commands]], [[Shell-Interpreter]], [[Plugin-System]] |
| tool_use / tool_result | [[NanoCode-Agent]] | [[NanoCode-Agent]] |
| serial-mux framing marker (`__JSM_B_` / `__JSM_E_`) | [[NanoCode-Agent]] | [[JNode-Serial-Skill]] |
| JNodeShellTool | [[NanoCode-Agent]] | [[Shell-Commands]], [[Shell-Interpreter]] |
| bash on JNode (no process model) | [[NanoCode-Agent]] | [[Shell-Commands]], [[Code-Conventions]] |
| **NetAPI-Implementation** | [[NetAPI-Implementation]] | [[Network-Stack]], [[Sockets-Implementation]], [[Network-Layers]] |
| **NFS2-Client** | [[NFS2-Client]] | [[Network-Stack]], [[VFS-Layer]], [[Filesystem-Layer]] |
| **NoCloseInputStream** | [[NoCloseInputStream]] | [[Boot-Sequence]], [[InitialNaming-Service-Registry]], [[Boot-Log]] |
| **NetworkLayerManager** | [[Network-Layer-Manager]] | [[Network-Stack]], [[Network-Layers]], [[NetAPI-Implementation]] |
| Resource-Management | [[Resource-Management]] | [[Driver-Framework]], [[Architecture]] |
| IsolateThread | [[Isolate-Implementation]] | [[Architecture]], [[Boot-Sequence]] |
| **LoadStatics Annotation** | [[LoadStatics-Annotation]] | [[VM-Magic]], [[Isolate-Implementation]], [[L1-Compiler]], [[Kernel-Entry-Point]] |
| **JNasm Assembler** | [[JNasm-Assembler-Design]] | [[Build-System]], [[Assembly-Files]] |
| Assembler | [[JNasm-Assembler-Design]] | [[Build-System]], [[Assembly-Files]] |
| Macro | [[JNasm-Assembler-Design]] | [[Build-System]], [[Assembly-Files]] |
| **JNasm Instruction Encoding** | [[JNAsm-Instruction-Encoding]] | [[JNasm-Assembler-Design]], [[Build-System]] |
| Addressing mode | [[JNAsm-Instruction-Encoding]] | [[JNasm-Assembler-Design]] |
| **JNAsm Dual Assembler** | [[JNAsm-Dual-Assembler]] | [[JNasm-Assembler-Design]], [[JNAsm-Instruction-Encoding]], [[Build-System]] |
| **Instruction encoding** | [[JNAsm-Instruction-Encoding]] | [[JNasm-Assembler-Design]], [[Build-System]], [[Assembly-Files]] |
| **JNode Graphics2D** | [[JNode-Graphics2D]] | [[GUI-AWT]], [[AWT-Peer-Implementation]], [[Video-Driver-Architecture]], [[Font-Rendering]] |
| **L1 Compiler** | [[L1-Compiler]] | [[JIT-Compilers]], [[Stack-Frame-Layout]], [[VM-Magic]] |
| **L1-Compiler-Deep-Dive** | [[L1-Compiler-Deep-Dive]] | [[JIT-Compilers]], [[Stack-Frame-Layout]], [[VM-Magic]] |
| L2 compiler | [[L2-Compiler-Deep-Dive]] | [[JIT-Compilers]] |
| SCCP-lite / constant branch folding | [[L2-Compiler-Deep-Dive]] | [[Compiler-IR]], [[L2-Oracle-Harness]] |
| unreachable-block sweep | [[L2-Compiler-Deep-Dive]] | [[Compiler-IR]] |
| spilled shift-count staging (`writeShiftCountInCL`) | [[L2-Compiler-Deep-Dive]] | [[JIT-Compilers]] |
| long-divide call preservation | [[L2-Compiler-Deep-Dive]] | [[JIT-Compilers]] |
| array-store temp disjointness | [[L2-Compiler-Deep-Dive]] | [[JIT-Compilers]] |
| **L2 Oracle Harness** | [[L2-Oracle-Harness]] | [[L2-Compiler-Deep-Dive]], [[Testing]], [[GitHub-Actions-Workflows]] |
| differential execution oracle | [[L2-Oracle-Harness]] | [[L2-Compiler-Deep-Dive]] |
| forcedness proof | [[L2-Oracle-Harness]] | [[L2-Compiler-Deep-Dive]], [[Core-Test-Suite]] |
| L2 census | [[L2-Oracle-Harness]] | [[L2-Compiler-Deep-Dive]], [[Testing]] |
| pure L2/L2 boot | [[L2-Oracle-Harness]] | [[L2-Compiler-Deep-Dive]], [[GitHub-Actions-Workflows]] |
| ANCHOR-L2 | [[L2-Oracle-Harness]] | [[L2-Compiler-Deep-Dive]] |
| **Compiler IR** | [[Compiler-IR]] | [[JIT-Compilers]], [[L2-Compiler-Deep-Dive]], [[JIT-Compiler-IR]] |
| IR | [[JIT-Compiler-IR]] | [[JIT-Compilers]], [[L2-Compiler-Deep-Dive]] |
| Register allocation | [[L1-Compiler-Deep-Dive]] | [[JIT-Compilers]], [[L1-Compiler]] | [[L2-Compiler-Deep-Dive]] | [[JIT-Compilers]] |
| LFN | [[FAT-Filesystem]] | [[Filesystem-Layer]] |
| LBA | [[IDEDisk-Driver]] | [[Block-Device-Layer]] |
| @LoadStatics | [[LoadStatics-Annotation]] | [[VM-Magic]], [[Isolate-Implementation]], [[L1-Compiler]] |
| **MarkSweep GC** | [[MarkSweep-GC]] | [[Memory-Management]], [[Architecture]] |
| MarkSweep | [[MarkSweep-GC]] | [[Memory-Management]], [[MMTk-Bindings]] |
| MMTk | [[MMTk-Bindings]] | [[Memory-Management]], [[Boot-Sequence]] |
| **NTFS Filesystem** | [[NTFS-Filesystem]] | [[Filesystem-Layer]], [[VFS-Layer]], [[Block-Device-Layer]] |
| MFT | [[NTFS-Filesystem]] | [[Filesystem-Layer]] |
| Master File Table | [[NTFS-Filesystem]] | [[Filesystem-Layer]] |
| Plan (GC) | [[MMTk-Bindings]] | [[Memory-Management]] |
| GenRC | [[MMTk-Bindings]] | [[Memory-Management]] |
| Multiboot | [[Boot-Sequence]] | [[Assembly-Files]] |
| **Kernel Entry Point** | [[Kernel-Entry-Point]] | [[Boot-Sequence]], [[Assembly-Files]], [[Build---BootImageBuilder-Internals]] |
| NetworkLayer | [[Network-Layers]] | [[Network-Stack]], [[Driver-Framework]] |
| **Network Device Plugin** | [[Network Device Plugin]] | [[Network-Stack]], [[Plugin-System]], [[Driver-Framework]] |
| NetworkLayerManager | [[Network-Layer-Manager]] | [[Network-Stack]], [[Plugin-System]] |
| **NetPermission** | [[NetPermission]] | [[Network-Stack]], [[NetAPI-Implementation]] |
| Object layout | [[Object-Layout]] | [[Memory-Management]], [[JIT-Compilers]] |
| OpenJDK | [[Class-Library]] | [[Architecture]], [[Build-System]] |
| **OpenJDK Patches** | [[OpenJDK-Patches]] | [[Class-Library-Integration]], [[VM-Magic]], [[Class-Library]] |
| NativeFileInputStream / NativeFileOutputStream | [[OpenJDK-Patches]] | [[Class-Library-Integration]], [[FileHandle-Implementation]] |
| NativeRandomAccessFile | [[OpenJDK-Patches]] | [[Class-Library-Integration]], [[FileHandle-Implementation]] |
| NativeFileDescriptor / `FileDescriptor.sync()` | [[OpenJDK-Patches]] | [[FileHandle-Implementation]], [[Block-Device-Layer]] |
| `VMFileHandle.flush()` | [[FileHandle-Implementation]] | [[OpenJDK-Patches]], [[Block-Device-Layer]] |
| adopted OpenJDK java.io streams | [[OpenJDK-Patches]] | [[Class-Library-Integration]], [[Class-Library]] |
| adopted OpenJDK java.nio buffers | [[OpenJDK-Patches]] | [[Class-Library-Integration]], [[Class-Library]] |
| `MemoryRawData` / `DirectBuffer` | [[OpenJDK-Patches]] | [[OpenJDK-Patches]] |
| `NativeBits` / `NativeMappedByteBuffer` | [[OpenJDK-Patches]] | [[Class-Library-Integration]] |
| `MemoryBlockManager` direct memory | [[VM-Unsafe]] | [[OpenJDK-Patches]], [[Memory-Management]] |
| `NativeUnsafe.allocateMemory` header | [[OpenJDK-Patches]] | [[VM-Unsafe]] |
| `Unsafe.pageSize()` (`NATIVE_PAGE_SIZE`) | [[VM-Unsafe]] | [[OpenJDK-Patches]] |
| OpenJDK `Thread` integration | [[Core-Thread-Scheduling]] | [[OpenJDK-Patches]], [[Isolate-Implementation]] |
| `NativeThread` | [[Core-Thread-Scheduling]] | [[OpenJDK-Patches]] |
| `threadStatus` mirroring | [[Core-Thread-Scheduling]] | [[OpenJDK-Patches]] |
| `ThreadHelper.onExit` vs `onStopRequest` | [[Core-Thread-Scheduling]] | [[Core-Thread-Scheduling]] |
| per-visitor `ItemFactory` | [[L1-Compiler]] | [[L1-Compiler-Deep-Dive]], [[JIT-Compilers]] |
| boot image input invalidation | [[Build---BootImageBuilder-Internals]] | [[Build-System]] |
| boot image no-copy statics | [[Build---BootImageBuilder-Internals]] | [[OpenJDK-Patches]] |
| JIFS timestamps | [[Filesystem-Layer]] | [[Filesystem-Layer]] |
| `mapImpl` throws (no mmap) | [[FileHandle-Implementation]] | [[OpenJDK-Patches]] |
| Paging | [[Paging-Implementation]] | [[Memory-Management]], [[Boot-Sequence]] |
| **PCI Capability Structure** | [[PCI-Capability-Structure]] | [[Bus-Drivers]], [[Interrupt-Handling]], [[Resource-Management]] |
| **RamDisk-Driver** | [[RamDisk-Driver]] | [[Block-Device-Layer]], [[VirtualDevices]], [[Driver-Framework]], [[Testing]] |
| RAM disk | [[RamDisk-Driver]] | [[VirtualDevices]], [[Block-Device-Layer]], [[Filesystem-Layer]], [[Boot-Sequence]] |
| Capability chain | [[PCI-Capability-Structure]] | [[Bus-Drivers]] |
| MSI (Message Signaled Interrupts) | [[PCI-Capability-Structure]] | [[Interrupt-Handling]], [[Bus-Drivers]] |
| Power Management capability | [[PCI-Capability-Structure]] | [[Bus-Drivers]] |
| **Partition Tables** | [[Partition-Tables]] | [[Filesystem-Layer]], [[BlockDeviceLayer]], [[Boot-Sequence]] |
| **PIO** | [[IDEDisk-Driver]] | [[Block-Device-Layer]] |
| **Plugin** | [[Plugin-System]] | [[Architecture]], [[Build-System]] |
| **Plugin Dependency Checker** | [[Plugin-Dependency-Checker]] | [[Build-System]], [[Plugin-System]] |
| **Plugin Documentation Task** | [[Plugin-Documentation-Task]] | [[Build-System]], [[Plugin-System]] |
| PluginClassLoader | [[Plugin-System]] | [[Architecture]] |
| PluginManager | [[Plugin-System]] | [[Boot-Sequence]] |
| PluginRegistry | [[Plugin-System]] | [[Boot-Sequence]], [[Build-System]] |
| Shell Syntax | [[Shell-Syntax]] | [[Shell-Commands]], [[Syntax]], [[Plugin-System]] |
| **SMBus** | [[SMBus-DIMM]] | [[Bus-Drivers]], [[Driver-Framework]] |
| SPD | [[SMBus-DIMM]] | [[Memory-Management]], [[SMBus-DIMM]] |
| Sockets-Implementation | [[Sockets-Implementation]] | [[Network-Stack]], [[Driver-Framework]] |
| **Socket Buffer** | [[Socket-Buffer]] | [[Network-Stack]], [[Network-Layers]], [[TCP-Protocol]], [[UDP-Protocol]] |
| **Serial Port Driver** | [[Serial-Port-Driver]] | [[Driver-Framework]], [[Device-Manager]], [[Resource-Management]] |
| **SCSI Command** | [[SCSI-Driver]] | [[Block-Device-Layer]], [[Driver-Framework]] |
| **TCP Socket Impl** | [[TCP-Socket-Impl]] | [[Sockets-Implementation]], [[TCP-Protocol]], [[Network-Stack]] |
| **TCP Protocol** | [[TCP-Protocol]] | [[Network-Stack]], [[Sockets-Implementation]], [[Network-Layers]] |
| TCPInputStream | [[TCP-Socket-Impl]] | [[Sockets-Implementation]], [[TCP-Protocol]] |
| TCPOutputStream | [[TCP-Socket-Impl]] | [[Sockets-Implementation]], [[TCP-Protocol]] |
| **UDP Protocol** | [[UDP-Protocol]] | [[Network-Stack]], [[Network-Layers]], [[Sockets-Implementation]] |
| **UDP Datagram Socket** | [[UDP-Datagram-Socket]] | [[UDP-Protocol]], [[Sockets-Implementation]], [[Network-Stack]] |
| datagram | [[UDP-Datagram-Socket]] | [[UDP-Protocol]], [[Network-Layers]] |
| Stack Frame Layout | [[Stack-Frame-Layout]] | [[JIT-Compilers]], [[Exceptions-Implementation]] |
| invokedynamic linkage | [[MethodHandles]] | [[VM-Class-Manager]], [[JIT-Compilers]] |
| signature-polymorphic call sites | [[MethodHandles]] | [[JIT-Compilers]] |
| Surface | [[Video-Driver-Architecture]] | [[GUI-AWT]], [[Driver-Framework]] |
| Superclass chain | [[TIB]] | [[Type-System-Internals]], [[Memory-Management]] |
| **TIB** | [[TIB]] | [[JIT-Compilers]], [[Memory-Management]], [[Type-System-Internals]], [[Object-Layout]], [[vtable]], [[IMT]] |
| TIBBuilder | [[TIB]] | [[vtable]], [[Type-System-Internals]] |
| TIBLayout | [[TIB]] | [[Object-Layout]] |
| TransportLayer | [[Network-Layers]] | [[Network-Stack]], [[Sockets-Implementation]] |
| **Thinlet** | [[Thinlet]] | [[GUI-AWT]], [[AWT-Peer-Implementation]], [[Video-Driver-Architecture]] |
| **VMMagic-Annotations** | [[VMMagic-Annotations]] | [[VM-Magic]], [[Code-Conventions]], [[Core-Thread-Scheduling]] |
| @Uninterruptible | [[VMMagic-Annotations]] | [[VM-Magic]], [[Core-Thread-Scheduling]], [[Core-Thread-Scheduling]] |
| @Inline | [[VMMagic-Annotations]] | [[VM-Magic]], [[JIT-Compilers]] |
| @MagicPermission | [[VMMagic-Annotations]] | [[VM-Magic]], [[VM-Unsafe]] |
| **VM Unsafe** | [[VM-Unsafe]] | [[VM-Magic]], [[VMMagic-Annotations]], [[Unboxed-Types]], [[JIT-Compilers]], [[Resource-Management]] |
| **VM-Class-Manager** | [[VM-Class-Manager]] | [[Type-System-Internals]], [[VM-Classloader]], [[VmType-Hierarchy]], [[TIB]], [[IMT]], [[Object-Layout]] |
| **VirtualDevices** | [[VirtualDevices]] | [[Driver-Framework]], [[Device-Manager]], [[Block-Device-Layer]] |
| Virtual device | [[VirtualDevices]] | [[Driver-Framework]] |
| RAM disk | [[VirtualDevices]] | [[Block-Device-Layer]], [[Filesystem-Layer]] |
| **Type-System-Internals** | [[Type-System-Internals]] | [[JIT-Compilers]], [[Object-Layout]], [[Architecture]] |
| **VmType** | [[VmType-Hierarchy]] | [[JIT-Compilers]], [[Object-Layout]], [[VM-Class-Manager]] |
| VM Classloader | [[VM-Classloader]] | [[Plugin-System]], [[Type-System-Internals]], [[Class-Library-Integration]], [[VM-Class-Manager]] |
| VMProcessClassLoader | [[VMProcessClassLoader]] | [[VmClassLoader]], [[Class-Library-Integration]] |
| SelectorMap | [[VM-Class-Manager]] | [[IMT]], [[Virtual-Methods-Dispatch]], [[VM-Classloader]] |
| VmTypeState | [[VM-Class-Manager]] | [[VmType-Hierarchy]], [[Type-System-Internals]] |
| SST_INITIALIZING / blocking `<clinit>` | [[VM-Class-Manager]] | [[Type-System-Internals]], [[JIT-Compilers]] |
| VmProcess | [[VMProcessClassLoader]] | [[Architecture]], [[Isolate-Implementation]] |
| Process isolation | [[VMProcessClassLoader]] | [[Isolate-Implementation]], [[Architecture]] |
| **X87 FPU** | [[X87-FPU-Support]] | [[JIT-Compilers]], [[L1-Compiler-Deep-Dive]], [[L2-Compiler-Deep-Dive]], [[OpenJDK-Patches]], [[Assembly-Files]] |
| x87 control word | [[X87-FPU-Support]] | [[Assembly-Files]], [[OpenJDK-Patches]] |
| strictfp | [[X87-FPU-Support]] | [[JIT-Compilers]], [[OpenJDK-Patches]] |
| FISTP | [[X87-FPU-Support]] | [[JNAsm-Instruction-Encoding]], [[L2-Compiler-Deep-Dive]] |
| **vtable** | [[vtable]], [[Virtual-Methods-Dispatch]] | [[Object-Layout]], [[JIT-Compilers]] |

## Source Path → Pages

| Path Pattern | Relevant Pages |
|-------------|---------------|
| `*/descriptors/*.xml` | [[Plugin-System]], [[Plugin-Descriptor-Schema]], [[Build-System]], [[Shell-Commands]] |
| `core/descriptors/org.classpath.ext.*.xml` | [[Class-Library-Integration]], [[Plugin-System]] |
| `*/src/test/` | [[Testing]], [[Core-Test-Suite]] |
| `core/src/test/org/jnode/vm/classmgr/VmTypeStateTest.java` | [[VM-Class-Manager]], [[Core-Test-Suite]] |
| `*/build-tests.xml` | [[Testing]] |
| `core/src/test/org/jnode/test/CoreTestSuite.java` | [[Core-Test-Suite]] |
| `core/src/test/org/jnode/test/{ResourceTest,X86StreamTest,WaitTest,ViewMethodTest,DoubleTest,ForEachTest}.java` | [[Core-Test-Suite]] |
| `core/src/test/org/jnode/test/util/NumberUtilsTest.java` | [[Core-Test-Suite]] |
| `core/src/core/org/jnode/util/NumberUtils.java`, `core/src/core/org/jnode/util/SizeUnit.java` | [[Core-Test-Suite]] |
| `core/src/core/org/jnode/assembler/x86/X86BinaryAssembler.java` | [[Core-Test-Suite]], [[JNAsm-Instruction-Encoding]] |
| `opencode.json` | [[Agent-Issue-Pipeline]] |
| `all/build.xml` | [[Build-System]] |
| `build.sh`, `build.bat` | [[Build-System]], [[GitHub-Actions-Workflows]] |
| `all/build-x86.xml` | [[Boot-CD-ROM-Builder]], [[Build-System]] |
| `all/conf/*.xml` | [[Build-System]], [[Plugin-System]] |
| `all/conf/install-plugin-list.xml`, `all/conf/x86/menu*.lst` | [[Boot-CD-ROM-Builder]], [[Build-System]], [[Boot-Sequence]] |
| `builder/src/` | [[Build-System]], [[Build---BootImageBuilder-Internals]] |
| `builder/src/builder/org/jnode/build/` | [[Build---BootImageBuilder-Internals]], [[Plugin-Dependency-Checker]], [[Plugin-Documentation-Task]], [[Boot-Floppy-Builder]] |
| `builder/src/builder/org/jnode/build/packager/` | [[Builder-Packager]], [[Plugin-System]] |
| `builder/src/builder/org/jnode/jnasm/assembler/` | [[JNasm-Instruction-Encoding]], [[JNasm-Assembler-Design]] |
| `builder/src/builder/org/jnode/jnasm/` | [[JNasm-Assembler-Design]] |
| `builder/src/builder/org/jnode/jnasm/util/` | [[JNAsm-Dual-Assembler]] |
| `builder/src/test/org/jnode/jnasm/jnode32.asm` | [[JNasm-Assembler-Design]], [[TSI]] |
| `cli/src/` | [[Shell-Commands]] |
| `cli/src/commands/org/jnode/command/system/Base64Command.java` | [[Shell-Commands]], [[Testing]] |
| `shell/src/shell/org/jnode/shell/PathnamePattern.java` | [[Shell-Interpreter]] |
| `core/src/core/org/jnode/vm/classmgr/VmType.java`, `VmTypeState.java` | [[VM-Class-Manager]] |
| `.github/scripts/trusted-author.js`, `.github/scripts/watchdog.js` | [[Agent-Issue-Pipeline]], [[GitHub-Actions-Workflows]] |
| `.github/scripts/opencode-trigger.js`, `.github/scripts/triage-trigger.js` | [[Agent-Issue-Pipeline]], [[GitHub-Actions-Workflows]] |
| `.github/hooks/prepare-commit-msg` | [[Agent-Issue-Pipeline]], [[Agent-Factory-Controls]], [[Code-Conventions]] |
| `core/src/classpath/` | [[Class-Library]], [[Class-Library-Integration]] |
| `core/src/classlib/org/jnode/java/io/VMFileHandle.java` | [[OpenJDK-Patches]], [[FileHandle-Implementation]] |
| `all/lib/classlib.properties` | [[Build-System]], [[Class-Library-Integration]], [[Class-Library]] |
| `core/src/core/org/jnode/boot/` | [[Boot-Sequence]], [[Kernel-Entry-Point]], [[NoCloseInputStream]] |
| `core/src/core/org/jnode/bootlog/` | [[Boot-Log]], [[Boot-Sequence]] |
| `core/src/core/org/jnode/naming/` | [[Architecture]], [[InitialNaming-Service-Registry]] |
| `core/src/core/org/jnode/debugger/` | [[GDB-Debugging-Support]], [[Architecture]] |
| `core/src/core/org/jnode/plugin/` | [[Plugin-System]] |
| `core/src/core/org/jnode/system/resource/` | [[Resource-Management]], [[DMA]], [[Driver-Framework]], [[Architecture]] |
| `core/src/core/org/jnode/system/x86/` | [[Resource-Management]], [[DMA]], [[Architecture]] |
| `core/src/core/org/jnode/vm/scheduler/` | [[Core-Thread-Scheduling]], [[Interrupt-Handling]], [[Resource-Management]], [[Architecture]], [[TSI]] |
| `core/src/core/org/jnode/vm/` | [[Architecture]] |
| `core/src/core/org/jnode/vm/VmProcessClassLoader.java` | [[VMProcessClassLoader]], [[Architecture]] |
| `core/src/core/org/jnode/vm/VmProcess.java` | [[VMProcessClassLoader]], [[Architecture]] |
| `core/src/core/org/jnode/vm/VmSystemClassLoader.java` | [[VM-Class-Manager]], [[VM-Classloader]] |
| `core/src/core/org/jnode/vm/bytecode/` | [[JIT-Compilers]] |
| `core/src/core/org/jnode/vm/classmgr/` | [[Architecture]], [[JIT-Compilers]], [[Object-Layout]], [[Virtual-Methods-Dispatch]], [[Exceptions-Implementation]], [[Exception-Handler-Table]], [[vtable]], [[IMT]], [[TIB]], [[VmType-Hierarchy]], [[VM-Classloader]], [[Field-Offset-Calculation]], [[VM-Class-Manager]] |
| `core/src/openjdk/vm/java/lang/invoke/` | [[MethodHandles]], [[OpenJDK-Patches]] |
| `core/src/core/org/jnode/vm/InvokeDynamicSupport.java`, `vm/PolyInvokeSupport.java`, `vm/compiler/SignaturePolymorphic.java` | [[MethodHandles]], [[VM-Class-Manager]], [[JIT-Compilers]] |
| `core/src/core/org/jnode/vm/memmgr/` | [[Memory-Management]], [[Paging-Implementation]], [[MarkSweep-GC]] |
| `core/src/core/org/jnode/vm/compiler/` | [[JIT-Compilers]], [[JIT-Compiler-IR]], [[L2-Compiler-Deep-Dive]] |
| `core/src/core/org/jnode/vm/compiler/ir/` | [[Compiler-IR]], [[JIT-Compiler-IR]], [[L2-Compiler-Deep-Dive]] |
| `core/src/core/org/jnode/vm/x86/compiler/l1a/X86Level1ACompiler.java` | [[L1-Compiler]], [[JIT-Compilers]] |

| `core/src/core/org/jnode/vm/x86/compiler/` | [[JIT-Compilers]], [[X87-FPU-Support]], [[L1-Compiler]], [[L1-Compiler-Deep-Dive]], [[L2-Compiler-Deep-Dive]] |
| `core/src/core/org/jnode/assembler/x86/` | [[JNAsm-Instruction-Encoding]], [[X87-FPU-Support]] |
| `core/src/core/org/jnode/vm/x86/compiler/l1a/` | [[L1-Compiler]], [[L1-Compiler-Deep-Dive]], [[JIT-Compilers]], [[Stack-Frame-Layout]] |
| `core/src/core/org/jnode/vm/x86/compiler/l2/` | [[L2-Compiler-Deep-Dive]], [[JIT-Compilers]], [[Stack-Frame-Layout]] |
| `tests/l2oracle/` | [[L2-Oracle-Harness]], [[L2-Compiler-Deep-Dive]], [[Testing]] |
| `tests/l2oracle/AGENTS.md`, `ANCHORS.md` | [[L2-Oracle-Harness]], [[L2-Compiler-Deep-Dive]] |
| `tests/l2oracle/{Probes,OracleDriver}.java`, `compare.sh`, `regress.sh` | [[L2-Oracle-Harness]], [[L2-Compiler-Deep-Dive]] |
| `tests/l2oracle/mk-ox-iso.sh`, `boot-l2.sh` | [[L2-Oracle-Harness]], [[GitHub-Actions-Workflows]] |
| `core/src/core/org/jnode/vm/facade/` | [[Architecture]] |
| `core/src/core/org/jnode/vm/isolate/` | [[Isolate-Implementation]], [[IsolateThread]], [[Architecture]] |
| `core/src/core/org/jnode/vm/Unsafe.java` | [[VM-Unsafe]], [[Architecture]] |
| `core/src/core/org/jnode/vm/x86/UnsafeX86.java` | [[VM-Unsafe]], [[Architecture]] |
| `core/src/classlib/org/jnode/annotation/LoadStatics.java` | [[LoadStatics-Annotation]], [[VM-Magic]] |
| `core/src/core/org/jnode/vm/scheduler/` | [[Core-Thread-Scheduling]], [[Interrupt-Handling]], [[Architecture]], [[TSI]] |
| `core/src/core/org/jnode/vm/x86/` | [[Architecture]], [[JIT-Compilers]], [[Stack-Frame-Layout]], [[Interrupt-Handling]], [[CompiledIMT]] |
| `core/src/driver/` | [[Driver-Framework]], [[Device-Manager]], [[DeviceAPI]], [[DeviceToDriverMapper]], [[DeviceManagerListener]], [[DeviceAlreadyConnectedException]], [[DeviceException-DriverException]], [[DriverPermission]], [[DeviceFinder]] |
| `core/src/driver/org/jnode/driver/finder/` | [[DeviceFinder]], [[Driver-Framework]], [[Device-Manager]] |
| `core/src/driver/org/jnode/driver/input/l10n/` | [[Keyboard-Layouts]], [[Input-Drivers]] |
| `core/src/driver/org/jnode/driver/bus/` | [[Bus-Drivers]], [[Driver-Framework]] |
| `core/src/driver/org/jnode/driver/bus/pci/` | [[Bus-Drivers]], [[PCI-Capability-Structure]], [[Driver-Framework]] |
| `core/src/driver/org/jnode/driver/bus/pcmcia/` | [[CardBus]], [[Bus-Drivers]], [[Driver-Framework]] |
| `core/src/driver/org/jnode/driver/bus/smbus/` | [[SMBus-DIMM]], [[Bus-Drivers]], [[Driver-Framework]] |
| `core/src/driver/org/jnode/driver/virtual/` | [[VirtualDevices]], [[Driver-Framework]] |
| `core/src/driver/org/jnode/driver/serial/` | [[Serial-Port-Driver]], [[Driver-Framework]] |
| `core/src/driver/org/jnode/driver/serial/console/AsyncSerialConsoleWriter.java` | [[Async-Serial-Console-Writer]], [[Serial-Port-Driver]] |
| `core/src/test/org/jnode/driver/serial/console/AsyncSerialConsoleWriterTest.java` | [[Async-Serial-Console-Writer]], [[Core-Test-Suite]] |
| `core/src/test/org/jnode/vm/scheduler/VmThreadSchedulingTest.java` | [[Core-Test-Suite]], [[Core-Thread-Scheduling]] |
| `core/src/mmtk-vm/` | [[Memory-Management]], [[MMTk-Bindings]] |
| `core/src/mmtk-vm/org/mmtk/vm/` | [[MMTk-Bindings]] |
| `core/src/mmtk-vm/org/jnode/vm/memmgr/mmtk/` | [[MMTk-Bindings]], [[MarkSweep-GC]] |
| `core/src/mmtk-vm/org/jnode/vm/memmgr/mmtk/ms/` | [[MarkSweep-GC]], [[MMTk-Bindings]] |
| `core/src/native/x86/*.asm` | [[Assembly-Files]], [[Boot-Sequence]], [[Kernel-Entry-Point]], [[TSI]], [[Yieldpoint]], [[X87-FPU-Support]] |
| `core/src/openjdk/` | [[Class-Library]], [[Class-Library-Integration]], [[OpenJDK-Patches]] |
| `core/src/openjdk/vm/java/lang/` | [[OpenJDK-Patches]], [[X87-FPU-Support]] |
| `core/src/openjdk/vm/java/lang/invoke/` | [[OpenJDK-Patches]], [[Class-Library-Integration]], [[VM-Class-Manager]] |
| `core/src/openjdk/vm/sun/management/` | [[OpenJDK-Patches]], [[Class-Library-Integration]] |
| `core/src/openjdk/vm/sun/font/` | [[OpenJDK-Patches]], [[Font-Rendering]] |
| `core/src/openjdk/vm/java/io/Native*.java` | [[OpenJDK-Patches]], [[Class-Library-Integration]], [[FileHandle-Implementation]] |
| `core/src/openjdk/vm/java/nio/` | [[OpenJDK-Patches]], [[Class-Library-Integration]] |
| `core/src/openjdk/vm/java/lang/NativeThread.java` | [[Core-Thread-Scheduling]], [[OpenJDK-Patches]] |
| `core/src/openjdk/vm/sun/misc/NativeUnsafe.java`, `NativeVM.java` | [[OpenJDK-Patches]], [[VM-Unsafe]], [[Core-Thread-Scheduling]] |
| `core/src/classpath/vm/java/lang/ThreadHelper.java` | [[Core-Thread-Scheduling]] |
| `core/src/classpath/vm/java/nio/MemoryRawData.java` | [[OpenJDK-Patches]], [[Class-Library-Integration]] |
| `all/conf/core-classes.txt` | [[Build---BootImageBuilder-Internals]], [[OpenJDK-Patches]] |
| `builder/src/builder/org/jnode/build/AbstractBootImageBuilder.java` | [[Build---BootImageBuilder-Internals]] |
| `core/src/test/org/jnode/vm/x86/compiler/l1a/X86Level1AItemFactoryBalanceTest.java` | [[Core-Test-Suite]], [[L1-Compiler]] |
| `core/src/vmmagic/` | [[VM-Magic]], [[Unboxed-Types-and-VM-Magic]], [[VMMagic-Annotations]], [[Code-Conventions]] |
| `core/src/classlib/org/jnode/annotation/` | [[VMMagic-Annotations]], [[LoadStatics-Annotation]], [[VM-Magic]], [[Code-Conventions]] |
| `fs/src/driver/org/jnode/driver/block/` | [[Block-Device-Layer]], [[Filesystem-Layer]] |
| `fs/src/driver/org/jnode/driver/block/ramdisk/` | [[RamDisk-Driver]], [[Block-Device-Layer]] |
| `fs/src/driver/org/jnode/driver/block/ide/` | [[IDEDisk-Driver]], [[Block-Device-Layer]], [[Interrupt-Handling]] |
| `fs/src/driver/org/jnode/driver/block/scsi/` | [[SCSI-Driver]], [[Block-Device-Layer]] |
| `fs/src/driver/org/jnode/driver/bus/scsi/` | [[SCSI-Driver]], [[Driver-Framework]] |
| `fs/src/driver/org/jnode/driver/block/partition/` | [[Partition-Tables]], [[Filesystem-Layer]], [[Block-Device-Layer]] |
| `fs/src/partitions/org/jnode/partitions/` | [[Partition-Tables]], [[Filesystem-Layer]], [[Block-Device-Layer]] |
| `fs/src/fs/org/jnode/fs/service/` | [[VFS-Layer]], [[Filesystem-Layer]] |
| `fs/src/fs/org/jnode/fs/service/def/` | [[FileHandle-Implementation]], [[FSEntry-Cache]], [[VFS-Layer]], [[EarlyMount-Plugin]] |
| `fs/src/fs/org/jnode/fs/service/def/EarlyMountClaims.java` | [[EarlyMount-Plugin]], [[FAT-Filesystem]] |
| `fs/src/fs/org/jnode/fs/earlymount/` | [[EarlyMount-Plugin]], [[FAT-Filesystem]], [[Plugin-System]] |
| `fs/descriptors/org.jnode.fs.earlymount.xml` | [[EarlyMount-Plugin]], [[Plugin-Descriptor-Schema]] |
| `fs/src/fs/org/jnode/fs/jifs/` | [[Filesystem-Layer]] |
| `fs/src/fs/org/jnode/fs/spi/` | [[VFS-Layer]], [[Filesystem-Layer]], [[FSEntry-Table]] |
| `fs/src/fs/org/jnode/fs/ext2/` | [[Ext2-Ext3-Filesystem]], [[Filesystem-Layer]] |
| `fs/src/fs/org/jnode/fs/ext3/` | [[Ext2-Ext3-Filesystem]], [[Filesystem-Layer]] |
| `fs/src/fs/org/jnode/fs/exfat/` | [[ExFAT-Filesystem]], [[Filesystem-Layer]] |
| `fs/src/fs/org/jnode/fs/fat/` | [[FAT-Filesystem]], [[Filesystem-Layer]] |
| `fs/src/fs/org/jnode/fs/jfat/` | [[FAT-Filesystem]], [[Filesystem-Layer]] |
| `fs/src/fs/org/jnode/fs/jfat/BootSector.java` | [[FAT-Boot-Sector]], [[FAT-Filesystem]] |
| `fs/src/fs/org/jnode/fs/jfat/FatChain.java` | [[JFAT-FatChain]], [[FAT-Filesystem]] |
| `fs/src/fs/org/jnode/fs/jfat/Fat.java`, `FatCache.java` | [[JFAT-FatChain]], [[FAT-Filesystem]] |
| `fs/src/fs/org/jnode/fs/hfsplus/` | [[HFS+-Filesystem]], [[Filesystem-Layer]] |
| `fs/src/fs/org/jnode/fs/ntfs/` | [[NTFS-Filesystem]], [[Filesystem-Layer]] |
| `fs/src/fs/org/jnode/fs/iso9660/` | [[ISO9660]], [[Boot-CD-ROM-Builder]] |
| `fs/src/fs/org/jnode/fs/FileSystemType.java` | [[FileSystemType]], [[VFS-Layer]] |
| `sound/` | [[AC97-Audio-Driver]], [[Build-System]] |
| `sound/src/driver/org/jnode/driver/sound/ac97/` | [[AC97-Audio-Driver]] |
| `sound/src/test/org/jnode/driver/sound/ac97/` | [[AC97-Audio-Driver]], [[Testing]] |
| `sound/descriptors/` | [[AC97-Audio-Driver]], [[Plugin-Descriptor-Schema]] |
| `sound/build.xml`, `sound/build-tests.xml` | [[AC97-Audio-Driver]], [[Build-System]], [[Testing]] |
| `gui/src/driver/org/jnode/driver/sound/` | [[Driver-Framework]] (PC speaker drivers; the AC'97 driver moved to `sound/`) |
| `gui/src/` | [[GUI-AWT]], [[Video-Driver-Architecture]] |
| `gui/src/awt/org/jnode/awt/font/` | [[Font-Rendering]], [[GUI-AWT]] |
| `gui/src/font/` | [[Font-Rendering]] |
| `gui/src/awt/org/jnode/awt/` | [[AWT-Peer-Implementation]], [[GUI-AWT]], [[JNode-Graphics2D]] |
| `gui/src/awt/org/jnode/awt/util/` | [[JNode-Graphics2D]], [[GUI-AWT]], [[Video-Driver-Architecture]] |
| `gui/src/awt/org/jnode/awt/swingpeers/` | [[AWT-Peer-Implementation]], [[DesktopFrame]], [[GUI-AWT]], [[Testing]] |
| `gui/src/desktop/` | [[DesktopFrame]], [[GUI-AWT]] |
| `gui/src/driver/org/jnode/driver/video/` | [[Video-Driver-Architecture]], [[GUI-AWT]] |
| `gui/src/test/` | [[Testing]], [[GUI-AWT]] |
| `gui/build-tests.xml` | [[Testing]], [[GUI-AWT]] |
| `gui/src/thinlet/` | [[Thinlet]] |
| `.github/workflows/` | [[GitHub-Actions-Workflows]], [[Agent-Issue-Pipeline]] |
| `all/conf/install-plugin-list.xml` | [[Build-System]], [[Shell-Commands]] |
| `core/src/driver/org/jnode/driver/input/KeyboardInterpreter.java`, `Keys.java` | [[Keyboard-Layouts]], [[AWT-Peer-Implementation]] |
| `core/src/driver/org/jnode/driver/input/KeyboardInterpreterTest.java` | [[Keyboard-Layouts]], [[Core-Test-Suite]] |
| `gui/src/awt/org/jnode/awt/swingpeers/SwingRepaintManager.java` | [[AWT-Peer-Implementation]], [[JNode-Graphics2D]] |
| `gui/src/awt/org/jnode/awt/swingpeers/SwingFileDialogPeer.java` | [[AWT-Peer-Implementation]], [[GUI-AWT]] |
| `gui/src/awt/org/jnode/awt/JNodeRobotPeer.java` | [[AWT-Peer-Implementation]], [[Keyboard-Layouts]] |
| `shell/src/shell/org/jnode/shell/command/awt/RobotAwtCommand.java` | [[Shell-Commands]], [[GUI-AWT]] |
| `.github/scripts/` | [[GitHub-Actions-Workflows]], [[Agent-Issue-Pipeline]] |
| `.github/scripts/model-config.js` | [[Agent-Factory-Controls]], [[Agent-Issue-Pipeline]], [[GitHub-Actions-Workflows]] |
| `.github/scripts/orchestrator-helpers.js` | [[Agent-Factory-Controls]], [[Agent-Issue-Pipeline]] |
| `.github/scripts/report-signals.js` | [[Agent-Issue-Pipeline]] |
| `.github/scripts/tests/*.test.js` | [[Agent-Issue-Pipeline]] |
| `.github/AGENTS.md` | [[Agent-Issue-Pipeline]], [[GitHub-Actions-Workflows]] |
| `.github/qemu/` | [[GitHub-Actions-Workflows]], [[Build-System]] |
| `.opencode/skills/jnode-serial/` | [[JNode-Serial-Skill]] |
| `.opencode/skills/jnode-serial/scripts/` | [[JNode-Serial-Skill]] |

| `.opencode/skills/jnode-triage-issue/` | [[Agent-Issue-Pipeline]] |
| `.opencode/skills/jnode-issue-resolver/` | [[Agent-Issue-Pipeline]] |
| `net/src/` | [[Network-Stack]], [[Sockets-Implementation]], [[Network-Layers]] |
| `net/src/net/org/jnode/net/ipv4/` | [[IPv4-Protocol]], [[IPv4-Routing]], [[Network-Layers]], [[Network-Stack]] |
| `net/src/net/org/jnode/net/ipv4/config/` | [[IPv4-Routing]], [[IPv4-Protocol]] |
| `net/src/net/org/jnode/net/syntax/IPv4NetworkArgument.java` | [[IPv4-Routing]], [[IPv4-Protocol]] |
| `net/src/test/org/jnode/net/ipv4/config/impl/RouteTest.java` | [[IPv4-Routing]] |
| `net/src/test/org/jnode/net/syntax/IPv4NetworkArgumentTest.java` | [[IPv4-Routing]] |
| `cli/src/commands/org/jnode/command/net/` | [[IPv4-Routing]], [[Shell-Commands]] |
| `net/src/net/org/jnode/net/ipv4/util/` | [[DNS-Resolver]], [[IPv4-Protocol]] |
| `net/src/net/org/jnode/net/` | [[Network-Layers]], [[Network-Layer-Manager]], [[Network-Stack]], [[ARP]], [[DNS-Resolver]], [[NetPermission]], [[Socket-Buffer]] |
| `net/src/net/org/jnode/net/SocketBuffer.java` | [[Socket-Buffer]], [[Network-Stack]], [[Network-Layers]] |
| `net/src/net/org/jnode/net/service/` | [[NetAPI-Implementation]], [[Network-Layer-Manager]], [[Network Device Plugin]], [[Network-Layers]] |
| `net/src/net/org/jnode/net/arp/` | [[ARP]], [[Network-Stack]] |
| `net/src/net/org/jnode/net/ethernet/` | [[Ethernet-Driver]], [[Network-Stack]], [[Network-Layers]] |
| `net/src/driver/org/jnode/driver/net/ethernet/` | [[Ethernet-Driver]], [[Network Device Plugin]], [[Driver-Framework]] |
| `net/src/net/org/jnode/net/ipv4/tcp/` | [[TCP-Protocol]], [[TCP-Socket-Impl]], [[Sockets-Implementation]] |
| `net/src/net/org/jnode/net/ipv4/udp/` | [[UDP-Protocol]], [[Network-Stack]], [[Network-Layers]] |
| `net/src/net/org/jnode/net/nfs/nfs2/` | [[NFS2-Client]], [[Network-Stack]] |
| `shell/src/` | [[Shell-Commands]], [[Syntax]], [[Shell-Syntax]], [[Shell-Interpreter]] |
| `distr/src/install/` | [[Shell-Commands]] |
| `distr/src/apps/org/jnode/apps/nanocode/` | [[NanoCode-Agent]] |
| `distr/descriptors/org.jnode.apps.nanocode.xml` | [[NanoCode-Agent]], [[Plugin-Descriptor-Schema]] |
| `all/conf/full-plugin-list.xml` | [[NanoCode-Agent]], [[Plugin-System]] |
| `shell/src/shell/org/jnode/shell/` | [[Shell-Commands]], [[Shell-Interpreter]] |
| `shell/src/shell/org/jnode/shell/bjorne/` | [[BJorne-Arithmetic-Evaluator]], [[Shell-Interpreter]] |
| `shell/src/test/org/jnode/shell/harness/` | [[Shell-Commands]], [[Testing]] |
| `shell/src/test/org/jnode/test/shell/AllTests.java` | [[Testing]], [[Shell-Syntax]] |
| `shell/src/test/org/jnode/test/shell/syntax/` | [[Shell-Syntax]], [[Testing]] |
| `shell/src/test/org/jnode/test/shell/alias/` | [[Shell-Syntax]], [[Testing]] |
| `shell/src/test/org/jnode/test/shell/io/` | [[Shell-Syntax]], [[Testing]] |
| `cli/src/` | [[Shell-Commands]] |

## Task Routing

| If your task involves... | Read these pages |
|--------------------------|-----------------|
| Adding a filesystem driver | [[Filesystem-Layer]], [[Ext2-Ext3-Filesystem]], [[FAT-Filesystem]], [[HFS+-Filesystem]], [[NTFS-Filesystem]], [[Block-Device-Layer]], [[Driver-Framework]], [[Plugin-System]], [[FileSystemType]] |
| Working with file handles | [[FileHandle-Implementation]], [[VFS-Layer]], [[Filesystem-Layer]] |
| Optimizing filesystem performance | [[FSEntry-Cache]], [[FSEntry-Table]], [[VFS-Layer]], [[Filesystem-Layer]], [[Block-Device-Layer]] |
| Adding a block device driver | [[Block-Device-Layer]], [[IDEDisk-Driver]], [[SCSI-Driver]], [[Driver-Framework]], [[Resource-Management]], [[Plugin-System]] |
| Writing or debugging an audio (AC'97) driver | [[AC97-Audio-Driver]], [[Driver-Framework]], [[Resource-Management]], [[DMA]], [[Bus-Drivers]] |
| Playing sound / no sound output from the AC'97 codec | [[AC97-Audio-Driver]], [[Driver-Framework]] |
| Audio output stuck or stalled, codec silent, IRQ not firing | [[AC97-Audio-Driver]], [[Interrupt-Handling]] |
| Recording from the AC'97 codec / no input signal | [[AC97-Audio-Driver]], [[Shell-Commands]] |
| Playing a WAV file through AC'97 / resampling audio | [[AC97-Audio-Driver]] |
| AC'97 no sound after a load, DMA overrun or codec error | [[AC97-Audio-Driver]], [[Interrupt-Handling]], [[DMA]] |
| Mixing several audio streams / AC'97 volume and mute | [[AC97-Audio-Driver]] |
| Running an agentic coding assistant inside JNode | [[NanoCode-Agent]], [[Shell-Commands]], [[Shell-Interpreter]] |
| Wiring JNode shell syntax XML / debugging a command's argument parsing | [[Shell-Syntax]], [[Syntax]], [[Plugin-Descriptor-Schema]] |
| Debugging shell tab-completion or `MuParser` backtracking | [[Shell-Syntax]], [[Shell-Interpreter]] |
| Writing tests for shell syntax, arguments or pipeline streams | [[Shell-Syntax]], [[Testing]], [[Core-Test-Suite]] |
| Changing the auto-merge diff budget, the CI gate or the review flow | [[Agent-Issue-Pipeline]], [[GitHub-Actions-Workflows]] |
| Changing agent role models, compare routing or merge refusal | [[Agent-Factory-Controls]], [[Agent-Issue-Pipeline]], [[GitHub-Actions-Workflows]] |
| Debugging a missing or wrong `Assisted-by:` trailer / model attribution | [[Agent-Issue-Pipeline]], [[Agent-Factory-Controls]], [[Code-Conventions]] |
| Debugging a model variant rejection ("Variant unavailable") | [[Agent-Factory-Controls]], [[GitHub-Actions-Workflows]] |
| Changing the ant builder heap / OOM during boot-image generation | [[Build-System]], [[Build---BootImageBuilder-Internals]], [[GitHub-Actions-Workflows]] |
| Approving or forcing a merge without GitHub self-approval | [[Agent-Issue-Pipeline]], [[GitHub-Actions-Workflows]] |
| Debugging a lost workflow wakeup / stalled ticket | [[Agent-Issue-Pipeline]], [[GitHub-Actions-Workflows]] |
| Debugging the triage gate, rate-limit preflight or `agent/blocked` | [[Agent-Issue-Pipeline]], [[GitHub-Actions-Workflows]] |
| Debugging blocked or dropped serial console output | [[Async-Serial-Console-Writer]], [[Serial-Port-Driver]], [[Core-Test-Suite]] |
| Adding a shell command or decoding base64 | [[Shell-Commands]], [[Testing]] |
| Debugging glob/wildcard expansion | [[Shell-Interpreter]], [[Shell-Syntax]], [[Shell-Commands]] |
| Debugging a stuck class initialization / `<clinit>` deadlock | [[VM-Class-Manager]], [[Type-System-Internals]], [[JIT-Compilers]] |
| Reading Java 7 class files or invokedynamic | [[VM-Class-Manager]], [[MethodHandles]], [[OpenJDK-Patches]] |
| Debugging method-handle dispatch / signature-polymorphic sites / the indy trampoline | [[MethodHandles]], [[VM-Class-Manager]], [[JIT-Compilers]] |
| Debugging the adopted `java.io` streams or `FileDescriptor.sync()` | [[OpenJDK-Patches]], [[FileHandle-Implementation]], [[Class-Library-Integration]] |
| Debugging FAT corruption or lost writes | [[FAT-Filesystem]], [[Block-Device-Layer]], [[Filesystem-Layer]] |
| Debugging a FAT cluster-chain, allocation or truncate bug | [[JFAT-FatChain]], [[FAT-Filesystem]], [[Block-Device-Layer]] |
| Tuning the FAT cache, coalesced I/O or batched directory writes | [[FAT-Filesystem]], [[JFAT-FatChain]], [[Block-Device-Layer]] |
| Diagnosing a FAT mount, BPB, FSInfo or active-FAT rejection | [[FAT-Boot-Sector]], [[FAT-Filesystem]], [[JFAT-FatChain]] |
| Mounting a partition deterministically before the shell / `jnode.ini` | [[EarlyMount-Plugin]], [[FAT-Filesystem]], [[Filesystem-Layer]] |
| Debugging early mount, the mounter claim or legacy-FAT replacement | [[EarlyMount-Plugin]], [[FAT-Filesystem]], [[VFS-Layer]] |
| Speeding up FAT mount / debugging the bulk free count | [[JFAT-FatChain]], [[FAT-Filesystem]], [[Block-Device-Layer]] |
| Debugging JIFS (in-memory filesystem) timestamps | [[Filesystem-Layer]] |
| Debugging `java.nio` buffers, `Unsafe.allocateMemory` or `pageSize()` | [[OpenJDK-Patches]], [[VM-Unsafe]], [[Class-Library-Integration]] |
| Debugging thread state, `Thread.stop()` or `Unsafe.park` | [[Core-Thread-Scheduling]], [[OpenJDK-Patches]] |
| Debugging a stale boot image after editing `core-classes.txt` or an `.asm` file | [[Build---BootImageBuilder-Internals]], [[Build-System]] |
| Debugging `FileChannel.map()` / memory-mapped file support | [[FileHandle-Implementation]], [[OpenJDK-Patches]] |
| Understanding IDE write-back, FUA or flush durability | [[IDEDisk-Driver]], [[Block-Device-Layer]], [[FAT-Filesystem]] |
| Removing or pruning a classpath extension (e.g. CORBA) | [[Class-Library-Integration]], [[Plugin-System]] |
| Running or repairing the weekly wiki update workflow | [[GitHub-Actions-Workflows]], [[Agent-Issue-Pipeline]], [[Changelog]] |
| Debugging a ticket stalled in REVIEW or HUMAN_REVIEW | [[Agent-Issue-Pipeline]], [[GitHub-Actions-Workflows]] |
| Changing the serial console mux / wedged VirtualBox pipe | [[JNode-Serial-Skill]], [[Serial-Port-Driver]] |
| Debugging an L1A compile crash or visitor-pooling leak | [[L1-Compiler]], [[JIT-Compilers]], [[Core-Test-Suite]] |
| Understanding block alignment | [[Block-Device-Layer]], [[IDEDisk-Driver]], [[SCSI-Driver]] |
| Disk management and partitioning | [[Partition-Tables]], [[Block-Device-Layer]], [[IDEDisk-Driver]] |
| Boot issues related to partitions | [[Partition-Tables]], [[Boot-Sequence]], [[Block-Device-Layer]], [[Boot-Log]] |
| Adding a network protocol | [[Network-Layers]], [[Network-Layer-Manager]], [[Network-Stack]], [[ARP]], [[Sockets-Implementation]], [[Plugin-System]] |
| Network device enumeration | [[NetAPI-Implementation]], [[Network-Stack]], [[Network-Layers]], [[Driver-Framework]] |
| Adding a network device driver | [[Ethernet-Driver]], [[Network Device Plugin]], [[Network-Stack]], [[Driver-Framework]], [[Device-Manager]], [[Plugin-System]] |
| Network plugin development | [[Network Device Plugin]], [[Plugin-System]], [[Network-Layers]], [[NetAPI-Implementation]] |
| Application networking (java.net) | [[NetAPI-Implementation]], [[Sockets-Implementation]], [[Network-Stack]] |
| Network debugging | [[IPv4-Protocol]], [[Network-Layers]], [[Network-Stack]], [[TCP-Protocol]], [[UDP-Protocol]], [[ARP]], [[DNS-Resolver]] |
| DNS lookup failures | [[DNS-Resolver]], [[NetAPI-Implementation]], [[Network-Stack]] |
| Routing issues | [[IPv4-Routing]], [[IPv4-Protocol]], [[Network-Stack]], [[Network-Layers]] |
| Debugging connected routes or re-addressing an interface | [[IPv4-Routing]], [[IPv4-Protocol]], [[Shell-Commands]] |
| Parsing `route` targets, prefixes or dotted masks | [[IPv4-Routing]], [[IPv4-Protocol]], [[Shell-Commands]] |
| Packet processing | [[IPv4-Protocol]], [[Network-Layers]], [[Network-Stack]] |
| Network buffer debugging | [[Socket-Buffer]], [[Network-Stack]], [[Network-Layers]], [[TCP-Protocol]], [[UDP-Protocol]] |
| TCP connection debugging | [[TCP-Protocol]], [[TCP-Socket-Impl]], [[Sockets-Implementation]], [[Network-Stack]] |
| UDP socket debugging | [[UDP-Datagram-Socket]], [[UDP-Protocol]], [[Sockets-Implementation]], [[Network-Stack]] |
| Network performance tuning | [[TCP-Protocol]], [[UDP-Protocol]], [[Network-Stack]] |
| Network filesystem debugging | [[NFS2-Client]], [[Network-Stack]], [[Network-Layers]] |
| Adding a remote filesystem driver | [[NFS2-Client]], [[VFS-Layer]], [[Filesystem-Layer]], [[Network-Layers]], [[Plugin-System]] |
| Adding a new shell command | [[Shell-Commands]], [[Shell-Interpreter]], [[Shell-Syntax]], [[Syntax]], [[Plugin-System]] |
| Shell development | [[Shell-Commands]], [[Shell-Interpreter]], [[Shell-Syntax]], [[Syntax]], [[Plugin-System]] |
| Command parsing | [[Shell-Syntax]], [[Syntax]], [[Shell-Commands]] |
| Command sequencing, pipelines or redirection | [[Shell-Interpreter]], [[Shell-Commands]], [[JNode-Serial-Skill]] |
| Shell tab completion | [[Shell-Interpreter]], [[Syntax]], [[Shell-Syntax]] |
| Writing black-box command tests | [[Shell-Commands]], [[Testing]] |
| Writing or wiring a JUnit test class | [[Core-Test-Suite]], [[Testing]] |
| A test class exists but never runs | [[Core-Test-Suite]], [[Testing]] |
| Converting a `main()`/JUnit 3 test to JUnit 4 | [[Core-Test-Suite]], [[Testing]] |
| Writing host-runnable tests for VM-side code | [[Core-Test-Suite]], [[Testing]], [[X87-FPU-Support]] |
| Testing instruction encoding | [[Core-Test-Suite]], [[JNAsm-Instruction-Encoding]] |
| Debugging `getSize`/`toDecimalByte`/`toBinaryByte` or hex formatting | [[Core-Test-Suite]] |
| Expression evaluation | [[Shell-Syntax]], [[Syntax]], [[BJorne-Arithmetic-Evaluator]] |
| Adding a video/input driver | [[GUI-AWT]], [[Video-Driver-Architecture]], [[Input-Drivers]], [[Driver-Framework]], [[Device-Manager]], [[Plugin-System]] |
| Input device debugging | [[Input-Drivers]], [[GUI-AWT]], [[Driver-Framework]], [[Bus-Drivers]] |
| Adding a keyboard layout | [[Input-Drivers]], [[Driver-Framework]], [[Plugin-System]] |
| Device driver development | [[Device-Manager]], [[DeviceToDriverMapper]], [[Driver-Framework]], [[Plugin-System]], [[Resource-Management]], [[DeviceException-DriverException]] |
| Serial port driver development | [[Serial-Port-Driver]], [[Driver-Framework]], [[Device-Manager]], [[Resource-Management]] |
| Serial port console debugging | [[Serial-Port-Driver]], [[Device-Manager]], [[Driver-Framework]] |
| Interacting with JNode via serial console | [[JNode-Serial-Skill]], [[Serial-Port-Driver]], [[Shell-Commands]] |
| Adding a virtual device | [[VirtualDevices]], [[Device-Manager]], [[Driver-Framework]], [[DeviceAPI]] |
| Adding a RAM disk driver | [[RamDisk-Driver]], [[VirtualDevices]], [[Block-Device-Layer]], [[Driver-Framework]] |
| Testing filesystems without disk hardware | [[RamDisk-Driver]], [[Block-Device-Layer]], [[Filesystem-Layer]], [[Testing]] |
| Creating initrd for boot | [[RamDisk-Driver]], [[Boot-Sequence]], [[Filesystem-Layer]], [[VFS-Layer]] |
| Device discovery | [[Device-Manager]], [[DeviceFinder]], [[DeviceToDriverMapper]], [[DeviceManagerListener]], [[Driver-Framework]], [[Plugin-System]] |
| Adding a bus driver | [[Bus-Drivers]], [[DeviceFinder]], [[Device-Manager]], [[Driver-Framework]], [[Plugin-System]], [[Resource-Management]] |
| Adding a new device type | [[DeviceFinder]], [[Device-Manager]], [[DeviceToDriverMapper]], [[DeviceAPI]], [[Driver-Framework]] |
| Device lifecycle monitoring | [[DeviceManagerListener]], [[DeviceListener]], [[Device-Manager]], [[Driver-Framework]] |
| Deferred driver initialization | [[DeviceManagerListener]], [[Device-Manager]], [[Driver-Framework]], [[Plugin-System]] |
| Resource allocation | [[Resource-Management]], [[Device-Manager]], [[Interrupt-Handling]] |
| IRQ handler development | [[Resource-Management]], [[Interrupt-Handling]], [[Driver-Framework]] |
| DMA driver development | [[DMA]], [[Resource-Management]], [[Driver-Framework]], [[Interrupt-Handling]] |
| Debugging hardware resource conflicts | [[Resource-Management]], [[PCI-Capability-Structure]], [[Bus-Drivers]], [[Interrupt-Handling]] |
| GUI development | [[AWT-Peer-Implementation]], [[GUI-AWT]], [[Video-Driver-Architecture]], [[DesktopFrame]] |
| Debugging window overlap or painting corruption | [[JNode-Graphics2D]], [[AWT-Peer-Implementation]], [[GUI-AWT]], [[Video-Driver-Architecture]] |
| Debugging window activation or taskbar stacking | [[AWT-Peer-Implementation]], [[DesktopFrame]], [[GUI-AWT]] — the 2026-09-26 stacking fix was reverted on 2026-10-01, so the symptom is pre-existing |
| Debugging mouse cursor artifacts or framebuffer corruption | [[Video-Driver-Architecture]], [[GUI-AWT]] |
| Writing headless-safe GUI tests | [[Testing]], [[GUI-AWT]] |
| Window management | [[DesktopFrame]], [[AWT-Peer-Implementation]], [[GUI-AWT]] |
| Application launching | [[DesktopFrame]], [[Plugin-System]], [[GUI-AWT]] |
| Desktop UI customization | [[DesktopFrame]], [[GUI-AWT]], [[Video-Driver-Architecture]] |
| Thinlet GUI development | [[Thinlet]], [[GUI-AWT]], [[AWT-Peer-Implementation]], [[Video-Driver-Architecture]] |
| Adding or modifying a plugin | [[Plugin-System]], [[Plugin-Dependency-Checker]], [[Plugin-Documentation-Task]], [[Plugin-Descriptor-Schema]], [[Build-System]] |
| Adding or modifying a font renderer | [[Font-Rendering]], [[GUI-AWT]], [[AWT-Peer-Implementation]], [[Video-Driver-Architecture]] |
| Bus enumeration debugging | [[Bus-Drivers]], [[Device-Manager]], [[Driver-Framework]], [[SMBus-DIMM]] |
| Adding new bus type | [[Bus-Drivers]], [[Driver-Framework]], [[Device-Manager]] |
| Resource allocation | [[Resource-Management]], [[Bus-Drivers]], [[Device-Manager]] |
| Debugging thread issues | [[Core-Thread-Scheduling]], [[TSI]], [[Yieldpoint]], [[Core-Thread-Scheduling]], [[VM-Magic]], [[LoadStatics-Annotation]], [[Interrupt-Handling]], [[Architecture]] |
| Understanding thread scheduling | [[Core-Thread-Scheduling]], [[TSI]], [[Yieldpoint]], [[Core-Thread-Scheduling]] |
| Understanding isolate internals | [[Isolate-Implementation]], [[IsolateThread]], [[LoadStatics-Annotation]], [[Memory-Management]] |
| Adding new thread state | [[TSI]], [[Core-Thread-Scheduling]], [[Yieldpoint]], [[Core-Thread-Scheduling]] |
| Understanding interface dispatch | [[IMT]], [[CompiledIMT]], [[Virtual-Methods-Dispatch]], [[TIB]], [[Object-Layout]] |
| Optimizing interface calls in JIT | [[CompiledIMT]], [[IMT]], [[JIT-Compilers]], [[TIB]] |
| Debugging a boot crash | [[Boot-Sequence]], [[Kernel-Entry-Point]], [[Assembly-Files]], [[Architecture]], [[Boot-Log]] |
| Using in-kernel debugger | [[GDB-Debugging-Support]], [[Architecture]], [[Core-Thread-Scheduling]], [[Testing]] |
| Debugging AWT/GUI rendering | [[AWT-Peer-Implementation]], [[GUI-AWT]], [[Video-Driver-Architecture]], [[JNode-Graphics2D]] |
| Debugging memory issues | [[Memory-Management]], [[MMTk-Bindings]], [[Paging-Implementation]], [[Unboxed-Types-and-VM-Magic]], [[VM-Magic]], [[VM-Unsafe]], [[Object-Layout]], [[Field-Offset-Calculation]], [[Architecture]] |
| GC development | [[MMTk-Bindings]], [[MarkSweep-GC]], [[Memory-Management]], [[Boot-Sequence]] |
| Performance profiling (GC) | [[MMTk-Bindings]], [[Memory-Management]], [[JIT-Compilers]] |
| Performance profiling (JIT) | [[JIT-Compilers]], [[Compiler-IR]], [[JIT-Compiler-IR]], [[L1-Compiler]], [[L1-Compiler-Deep-Dive]], [[L2-Compiler-Deep-Dive]] |
| Graphics performance | [[AWT-Peer-Implementation]], [[Video-Driver-Architecture]], [[GUI-AWT]], [[JNode-Graphics2D]] |
| Debugging method dispatch | [[Virtual-Methods-Dispatch]], [[Virtual-Methods-Dispatch]], [[vtable]], [[IMT]], [[Object-Layout]], [[Field-Offset-Calculation]], [[JIT-Compilers]], [[Type-System-Internals]], [[TIB]] |
| Debugging exception handling issues | [[Exception-Handler-Table]], [[Exceptions-Implementation]], [[JIT-Compilers]], [[Stack-Frame-Layout]], [[Yieldpoint]] |
| Debugging caller-sensitivity / caller-frame bugs (e.g. bootstrap dies with `UnsupportedCharsetException: UTF-8`) | [[JIT-Compilers]], [[Stack-Frame-Layout]], [[Exception-Handler-Table]], [[VM-Class-Manager]] |
| Debugging interface call performance | [[IMT]], [[Virtual-Methods-Dispatch]], [[Virtual-Methods-Dispatch]], [[Object-Layout]], [[JIT-Compilers]] |
| Understanding VmType internals | [[Type-System-Internals]], [[VmType-Hierarchy]], [[Object-Layout]], [[Field-Offset-Calculation]], [[Virtual-Methods-Dispatch]], [[vtable]], [[IMT]], [[Architecture]], [[TIB]] |
| Understanding class loading | [[Type-System-Internals]], [[VmType-Hierarchy]], [[Build---BootImageBuilder-Internals]], [[Class-Library-Integration]], [[VM-Classloader]], [[VM-Class-Manager]] |
| Understanding VM process isolation | [[VMProcessClassLoader]], [[Isolate-Implementation]], [[Architecture]] |
| Fixing a JIT compiler bug | [[JIT-Compilers]], [[Compiler-IR]], [[JIT-Compiler-IR]], [[L1-Compiler]], [[L1-Compiler-Deep-Dive]], [[L2-Compiler-Deep-Dive]], [[Stack-Frame-Layout]], [[Exception-Handler-Table]], [[VM-Magic]], [[Code-Conventions]], [[vtable]], [[IMT]] |
| Validating an L2 codegen change or chasing an L2-only crash | [[L2-Oracle-Harness]], [[L2-Compiler-Deep-Dive]], [[Testing]] |
| Adding an L2 regression guard or anchor | [[L2-Oracle-Harness]], [[L2-Compiler-Deep-Dive]] |
| Debugging SCCP/branch folding or unreachable blocks | [[L2-Compiler-Deep-Dive]], [[Compiler-IR]], [[L2-Oracle-Harness]] |
| Driving or testing the desktop with the Robot | [[Shell-Commands]], [[GUI-AWT]], [[AWT-Peer-Implementation]], [[Keyboard-Layouts]] |
| Debugging Robot input that does nothing | [[Keyboard-Layouts]], [[AWT-Peer-Implementation]], [[Shell-Commands]] |
| Debugging painting ghosts or popup leftovers | [[JNode-Graphics2D]], [[AWT-Peer-Implementation]], [[GUI-AWT]] |
| Debugging file dialogs or text input in AWT | [[AWT-Peer-Implementation]], [[GUI-AWT]] |
| Changing the default look & feel or desktop background | [[GUI-AWT]], [[DesktopFrame]] |
| Debugging ISO directory timestamps | [[ISO9660]], [[Boot-CD-ROM-Builder]] |
| Debugging `java.lang.invoke` class initialization | [[OpenJDK-Patches]], [[Class-Library-Integration]] |
| Working with classlib version markers | [[Class-Library-Integration]], [[Build-System]] |
| Debugging the installer shell or its plugins | [[Shell-Commands]], [[Build-System]] |
| Running or debugging pure L2/L2 boot CI | [[L2-Oracle-Harness]], [[GitHub-Actions-Workflows]] |
| Fixing constant-folding or SSE compiler bugs | [[L1-Compiler]], [[L1-Compiler-Deep-Dive]], [[JIT-Compilers]], [[Stack-Frame-Layout]] |
| Fixing floating-point or NaN/Infinity behaviour | [[X87-FPU-Support]], [[JIT-Compilers]], [[L2-Compiler-Deep-Dive]], [[OpenJDK-Patches]] |
| Debugging `Math.sin`/`StrictMath` hangs or wrong FP results | [[X87-FPU-Support]], [[OpenJDK-Patches]] |
| Changing the x87 control word or rounding mode | [[X87-FPU-Support]], [[Assembly-Files]] |
| Debugging L1 compilation | [[L1-Compiler]], [[L1-Compiler-Deep-Dive]], [[JIT-Compilers]], [[Stack-Frame-Layout]] |
| Optimizing performance-critical code | [[Unboxed-Types-and-VM-Magic]], [[JIT-Compilers]], [[L2-Compiler-Deep-Dive]], [[VM-Magic]], [[Memory-Management]] |
| Patching standard Java classes | [[Class-Library]], [[Class-Library-Integration]], [[Code-Conventions]] |
| Understanding Java compatibility | [[Class-Library-Integration]], [[Class-Library]], [[VM-Magic]], [[Type-System-Internals]] |
| Extending the Java API | [[Class-Library-Integration]], [[Class-Library]], [[Plugin-System]] |
| Fixing class library issues | [[Class-Library-Integration]], [[Class-Library]], [[Build-System]] |
| Refactoring / code cleanup | [[Code-Conventions]], [[Architecture]] |
| Understanding annotations | [[VMMagic-Annotations]], [[VM-Magic]], [[Code-Conventions]] |
| Writing interrupt-safe code | [[VMMagic-Annotations]], [[Core-Thread-Scheduling]], [[Core-Thread-Scheduling]], [[Interrupt-Handling]] |
| Adding kernel intrinsics | [[VMMagic-Annotations]], [[VM-Magic]], [[JIT-Compilers]] |
| Understanding the assembly layer | [[Assembly-Files]], [[Boot-Sequence]] |
| Writing or modifying kernel assembly | [[JNasm-Assembler-Design]], [[Assembly-Files]], [[Boot-Sequence]] |
| Understanding JNasm instruction encoding | [[JNAsm-Instruction-Encoding]], [[JNAsm-Dual-Assembler]], [[JNasm-Assembler-Design]] |
| Creating JNasm macros | [[JNasm-Assembler-Design]], [[Build-System]] |
| Build integration work | [[Build-System]], [[JNasm-Assembler-Design]], [[Boot---BootImageBuilder-Internals]] |
| Creating bootable disk images | [[Boot-Floppy-Builder]], [[Build-System]], [[Boot-Sequence]], [[FAT-Filesystem]] |
| Creating bootable USB disks | [[Boot-Floppy-Builder]], [[Build-System]], [[Boot-Sequence]], [[FAT-Filesystem]] |
| Creating bootable ISO images | [[Boot-CD-ROM-Builder]], [[Build-System]], [[Boot-Sequence]] |
| Building multi-architecture ISOs | [[Build-System]], [[Boot-CD-ROM-Builder]], [[Boot-Floppy-Builder]] |
| Running the installer | [[Shell-Commands]], [[Boot-Floppy-Builder]], [[FAT-Filesystem]], [[Device-Manager]] |
| Building or booting a live install CD (`JNode Install`) | [[Boot-CD-ROM-Builder]], [[Boot-Sequence]], [[Build-System]], [[Shell-Commands]] |
| Packaging third-party JARs as plugins | [[Builder-Packager]], [[Plugin-System]], [[Build-System]] |
| Understanding the build | [[Build-System]], [[Plugin-System]] |
| Updating the LLM wiki | [WIKI_SCHEMA.md](../WIKI_SCHEMA.md), [[index]], [[Changelog]] |
| Working with CI/CD workflows | [[GitHub-Actions-Workflows]], [[Build-System]], [[Testing]] |
| Working with the agent issue pipeline or triage | [[Agent-Issue-Pipeline]], [[GitHub-Actions-Workflows]] |
| Changing the auto-merge diff limits | [[Agent-Issue-Pipeline]] — `isDiffSafe`, `TEST_PATH_RE`, plus the matching `.github/AGENTS.md` sentence and `ticket-runner.test.js` boundaries |
| Changing review finding severity rules | [[Agent-Issue-Pipeline]] — resolver skill marker table + `.github/AGENTS.md` REVIEW phase |
| Debugging a stalled or wrongly-closed issue | [[Agent-Issue-Pipeline]], [[GitHub-Actions-Workflows]] |
| Understanding or changing the merge-safety gate | [[Agent-Issue-Pipeline]], [[GitHub-Actions-Workflows]] |
| Writing automated scripts for JNode | [[Shell-Commands]] |
| Writing or running tests | [[Testing]], [[Build-System]] |
| Understanding thread scheduling | [[TSI]], [[Core-Thread-Scheduling]], [[Yieldpoint]], [[Core-Thread-Scheduling]] |
| Debugging thread issues | [[TSI]], [[Core-Thread-Scheduling]], [[Yieldpoint]], [[Core-Thread-Scheduling]] |
| Adding new thread state | [[TSI]], [[Core-Thread-Scheduling]], [[VmProcessor]] |
