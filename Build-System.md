# Build System

> JNode uses Apache Ant for builds, with a custom `BootImageBuilder` that compiles Java classes and assembles them into a bootable ISO image.

## Overview

The build system compiles ~3,300 Java files, assembles x86 native code with JNasm (a custom Java assembler), links everything into a boot image, and wraps it in a bootable ISO. The entire process runs on a host JVM (Java 1.7–1.8; CI uses Zulu 8).

## Quick Reference

| Action | Command |
|--------|---------|
| Build x86 lite ISO | `sh build.sh cd-x86-lite` |
| Build x86_64 lite ISO | `sh build.sh cd-x86_64-lite` |
| Build combined 32+64-bit ISO | `sh build.sh cd-x86-combined-lite` |
| Build bootable USB disk | `sh build.sh disk` |
| Assemble only | `sh build.sh assemble` |
| Run all tests | `sh build.sh tests` |
| Per-subproject tests | `cd <subproject> && ant test` |

**Output**: `all/build/cdroms/jnode-x86-lite.iso` (or `x86_64` / `x86-combined-lite`)

## Build Pipeline

```
  Source Code          Compile            Assemble           Package
┌─────────┐     ┌──────────────┐    ┌───────────────┐   ┌──────────┐
│ Java    │────▶│ javac (1.7)  │───▶│BootImageBuilder│──▶│ ISO      │
│ files   │     │ per subprj   │    │ + JNasm        │   │ (GRUB +  │
│         │     └──────────────┘    │ + initjar      │   │  image)  │
├─────────┤                         └───────────────┘   └──────────┘
│ .asm    │─────────────────────────────────▲
│ files   │     JNasm assembler             │
├─────────┤                                 │
│ plugin  │     Descriptor processing       │
│ XMLs    │─────────────────────────────────┘
└─────────┘
```

## Key Build Components

### build.sh / all/build.xml

- `build.sh` is a thin wrapper that invokes `ant` with the specified target in `all/build.xml`
- The builder runs under `java -Xmx${JNODE_MAXHEAP:-2G} -Xms256M`; `build.bat` defaults `JNODE_MAXHEAP` to `2G` when unset, so an unset variable cannot expand to a bare `-Xmx`
- `all/build.xml` is the master build file that orchestrates all sub-project builds
- Each sub-project has its own `build.xml` and `build-tests.xml`

### BootImageBuilder

| File | `builder/src/builder/org/jnode/build/x86/BootImageBuilder.java` |
|------|---------------------------------------------------------------|

The BootImageBuilder is the heart of the build:
1. Loads all compiled classes
2. Pre-compiles selected methods using the L1 JIT compiler (running on the host JVM)
3. Lays out objects in memory (class metadata, vtables, static fields)
4. Assembles native code via JNasm
5. Writes the boot image binary
6. Packages it with GRUB into a bootable ISO

### JNasm

| Directory | `builder/src/builder/org/jnode/jnasm/` |
|-----------|----------------------------------------|

A custom x86 assembler written in Java. Assembles the `.asm` files in `core/src/native/x86/` into native code that gets linked into the boot image.

### Classlib

- Downloaded during build to `all/lib/classlib.jar`
- Provides the GNU Classpath / OpenJDK standard library classes
- Source also available as `classlib-src.jar`
- Coordinates and MD5s live in `all/lib/classlib.properties`; the current release is `classlib-2026.11.27_01`. The 2026-11 series removed CORBA and replaced the GNU Classpath `java.io` file streams with OpenJDK's (`2026.11.22_01`), then the `java.nio` buffers and GNU charset package (`2026.11.24_01`), then `java.lang.Thread` (`2026.11.27_01`). Local builds (`jnode.local.classlib=true`) keep using `all/lib/classlib.jar`.
- The `bootimage` task's up-to-date check includes `all/conf/core-classes.txt`, the arch class list and the nano-kernel sources/include directories, so editing any of them rebuilds the image. See [[Build---BootImageBuilder-Internals]].

## Plugin Descriptors

Each plugin has an XML descriptor in `<subproject>/descriptors/`:

```xml
<plugin id="org.jnode.driver.video.vga"
        name="JNode Video Standard VGA driver"
        version="@VERSION@"
        provider-name="JNode.org">
  <requires>
    <import plugin="org.jnode.driver.bus.pci"/>
    <import plugin="org.jnode.driver.video.vgahw"/>
  </requires>
  <runtime>
    <library name="jnode-gui.jar">
      <export name="org.jnode.driver.video.vga.*"/>
    </library>
  </runtime>
  <extension point="org.jnode.driver.bus.pci.device-factories">
    <device-factory class="..." />
  </extension>
</plugin>
```

The build system processes these descriptors to:
- Resolve plugin dependencies
- Build the init-jar with all required plugins
- Set up the classloader hierarchy

## Plugin Lists

| File | Purpose |
|------|---------|
| `all/conf/default-plugin-list.xml` | Default plugins for a standard build |
| `all/conf/full-plugin-list.xml` | All available plugins |
| `all/conf/install-plugin-list.xml` | Plugins in the **install** initjar; must mirror enough of the default list for the installer shell to work |

The plugin list also specifies the main class to launch after boot:
```xml
<manifest>
    <attribute key="Main-Class" value="org.jnode.shell.CommandShell"/>
    <attribute key="Main-Class-Arg" value="boot"/>
</manifest>
```

## Configuration

### jnode.properties

Build-time configuration file. Key settings include:
- Java compiler source/target level
- Platform selection (x86 / x86_64)
- Memory layout parameters
- Plugin list selection

**Note**: `jnode.properties` is gitignored. Copy from `jnode.properties.dist` and customize.

## Test Infrastructure

- **Framework**: JUnit 4.5, JMock, Mockito
- **Test source**: `<subproject>/src/test/`
- **Run all**: `sh build.sh tests`
- **Run per-subproject**: `cd <subproject> && ant test`
- **390 test files** across all sub-projects

## Gotchas & Non-Obvious Behavior

- **Java 1.7 target** — All source compiles with `-source 1.7 -target 1.7`. Java 7 features (diamond, strings in `switch`, multi-catch, try-with-resources) are available and in favour; lambdas and method references are still off-limits (Java 8). See [[Code-Conventions]].
- **The host-runtime guard accepts 1.7, 1.8 and 9-11.** `all/build.xml` previously admitted 1.6, which cannot compile `-source 1.7` anyway; a JDK 6 host passed the check and failed later with a confusing error.
- **The install plugin list is a separate list, not an inheritance.** `install-plugin-list.xml` must explicitly carry the command plugins and `driver.serial.console` / `shell.command.driver.console`; otherwise the installer shell has no commands and is VGA-only.
- **`core/build-tests.xml` defaults `jnode.vmcompat.jvmargs` to empty.** A direct `sh build.sh -f core/build-tests.xml all-junit` used to pass the literal `${env.VMCOMPAT_JVMARGS}` to the forked JVM and fail with "Could not find or load main class" unless `regress.sh` had exported it.
- **US-ASCII encoding** — Source files must be US-ASCII. No Unicode in source code.
- **Host JVM vs. target** — The build runs on a standard JVM, but the output runs on JNode's own VM. Some code has different behavior in these two contexts.
- **@LoadStatics** — Build-time static initializers run on the host JVM. Fields marked `@LoadStatics` are re-initialized on the target at boot.
- **classlib.jar** — Downloaded automatically during the first build. If the download fails, the build fails. Check network connectivity.
- **Build time** — A full build takes several minutes. Use `assemble` for code-only changes without ISO generation.
- **Ant builder heap is 2G.** Boot-image generation emits native code into buffers that grow by copying, so the builder's peak is several times one method's code size. The old hardcoded 768M ceiling made `X86BinaryAssembler.ensureSize` OOM on the 64-bit image at `all/build-x86.xml:281`; `JNODE_MAXHEAP` overrides the 2G default for machines with less room. The emitted image sizes are unchanged (62 MB 32-bit, 75 MB 64-bit).

## Multi-Architecture Builds

The build system supports building for multiple architectures from a single source tree:

- **`cd-x86-lite`**: 32-bit kernel only (`jnode32.gz`)
- **`cd-x86_64-lite`**: 64-bit kernel only (`jnode64.gz`)
- **`cd-x86-combined-lite`**: Both 32-bit and 64-bit kernels with a GRUB menu offering both options
- **`disk`**: Bootable USB disk image (`jnode.dat`) with combined 32+64-bit kernels

The combined ISO and USB disk targets use separate GRUB menu files (`menu-cdrom-combined.lst`, `menu-disk-combined.lst`) that present paired 32-bit and 64-bit entries for each boot mode.

`BootImageBuilder` debug text dump is gated to 32-bit only — the 64-bit path returns the raw assembler directly.

### USB Disk Target

The `disk` target creates a bootable USB disk image (`jnode.dat`) using `BootDiskBuilder` with `bits="combined"`:
- Combines both `jnode32.gz` and `jnode64.gz` kernels
- Uses GRUB menu with 10 entries (32/64-bit variants for default, all-plugins, shell, tests, install)
- FAT16 geometry: 128 cylinders × 63 heads × 63 sectors (~248MB)
- All plugin jars (`*.jgz`) are included

## Related Pages

- [[Architecture]] — System overview
- [[Boot-Sequence]] — What happens after the ISO boots
- [[Boot-CD-ROM-Builder]] — CD-ROM ISO assembly
- [[Boot-Floppy-Builder]] — GRUB-bootable FAT disk image creation (BootDiskBuilder)
- [[Plugin-System]] — How plugin descriptors work at runtime
- [[Testing]] — Detailed testing guide
