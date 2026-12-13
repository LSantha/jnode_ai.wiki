# Class Library Integration

> Integration mechanisms connecting GNU Classpath and OpenJDK with JNode's VM, classloader, and Java API extensions.

## Overview

Class Library Integration is the architectural layer that enables JNode to run standard Java applications by bridging the gap between standard Java class libraries (GNU Classpath and OpenJDK) and JNode's custom JVM implementation. Unlike hosted Java environments that rely on the underlying operating system for native method implementations, JNode must provide all native functionality directly through VM-specific implementations.

The integration operates across three bridge areas: the JVM (native method implementations), the classloader (class loading and resolution), and the Java API (extensions beyond standard classes). This allows JNode to maintain Java API compatibility while adding OS-specific capabilities.

## Key Components

| Class / File | Role |
|---|---|
| `core/src/classpath/vm/` | VM-specific implementations of GNU Classpath VM classes |
| `core/src/classpath/ext/` | JNode extensions to standard GNU Classpath classes |
| `core/src/openjdk/vm/` | VM-specific implementations of OpenJDK VM classes |
| `all/lib/classlib.jar` | Downloaded base class library from build system |
| `org/jnode/vm/classmgr/` | Class loading and type management |

## How It Works

### Integration Architecture

The class library integration works through a layered approach:

```
[Standard Java Classes] → [JNode VM Overrides] → [JNode VM Core]
       (classlib.jar)        (vm/ packages)       (core/)
```

1. **Base Library Loading**: During build, the system downloads standard GNU Classpath and/or OpenJDK jars to `all/lib/classlib.jar`.

2. **VM Override Resolution**: When the BootImageBuilder creates the boot image, classes in `core/src/classpath/vm/` and `core/src/openjdk/vm/` replace standard implementations. For example, `gnu.classpath.SystemProperties` is replaced by JNode's `NativeSystemProperties`.

3. **Native Method Binding**: Standard Java classes that declare `native` methods are bound to JNode's VM implementations rather than host OS calls. This uses `@MagicPermission` annotations and `VmMagic` to access VM internals without JNI.

### JVM Bridge

The JVM bridge provides native method implementations that interface directly with JNode's kernel:

- **Thread Management**: `VMThread` implementation connects to JNode's scheduler
- **System Properties**: `SystemProperties` hooks into JNode's configuration
- **I/O Primitives**: File and network operations use JNode's native drivers
- **Reflection**: Stack walking and class introspection use VM internals

### Classloader Bridge

The classloader bridge manages how classes are loaded and resolved:

- Classes from `classlib.jar` are resolved first
- JNode's VM implementations take precedence over standard implementations
- Custom classloaders can intercept and modify the loading process

### Java API Extension

Beyond compatibility, JNode extends the standard Java API:

- **JNode-Specific Packages**: `org.jnode.*` packages provide OS features
- **Extended Classes**: `javax.jnode.*` adds capabilities not in standard Java
- **Security**: JNode's security manager integrates with the VM

## Gotchas & Non-Obvious Behavior

- **CORBA is gone.** The CORBA APIs (`org.omg.*`, `javax.rmi.CORBA`, `com.sun.corba.*`, `com.sun.org.omg.*`, `sun.corba.*`, rmic-IIOP and the CosNaming JNDI provider) were removed from the classlib on 2026-10-13 (`580117cc2`). The now-empty `org.classpath.ext.corba` plugin descriptor and its `default-plugin-list.xml` entry were deleted, and 72 dangling package exports were removed from `core/descriptors/org.classpath.ext.core.xml`. A descriptor that still names one of those packages is a build error.

- **The java.io file classes are now OpenJDK's.** Classlib `2026.11.22_01` replaced the GNU Classpath `java.io` file classes with the OpenJDK ones (`FileInputStream`, `FileOutputStream`, `RandomAccessFile`, solaris `FileDescriptor`). Their native methods are provided by JNode's `Native*` replacements in `core/src/openjdk/vm/java/io/`; see [[OpenJDK-Patches]]. The classlib coordinates live in `all/lib/classlib.properties`.
- **The java.nio buffers are now OpenJDK's too.** Classlib `2026.11.24_01` replaced the GNU Classpath `java.nio` buffers, so `MemoryRawData` implements `sun.nio.ch.DirectBuffer` and the VM provides `NativeBits`/`NativeMappedByteBuffer`; the GNU charset package is no longer shipped. `java.nio.Bits` and the heap buffers must stay AOT-compiled (a runtime recompile recurses). See [[OpenJDK-Patches]].
- **The thread class is now OpenJDK's.** Classlib `2026.11.27_01` replaced GNU Classpath `Thread` with the OpenJDK one (OpenJDK 6 at the time), implemented by `core/src/openjdk/vm/java/lang/NativeThread.java` (16 natives). The classlib has since moved to the OpenJDK 7 level, and `NativeThread` still satisfies the 7 signature set. `VmThread` is created eagerly from `Thread#init` via `setPriority0`; see [[Core-Thread-Scheduling]].

- **The classlib moved through five 2026-12 markers.** `2026.12.10_01` fixed the version marker and the classlib gate; `2026.12.10_02` fixed the Java 7 seed-entropy path (`SeedGenerator` uses `File.list()` instead of the NIO.2 default filesystem) and completed the `sun.management` native surface; `2026.12.12_01` made `sun.font.FontManager` skip the fontconfig path when the `GraphicsEnvironment` is not a Sun graphics environment; `2026.12.12_02` retired the JDK 6 `com.sun.java.swing` Nimbus carriers and took `sun.security.pkcs11.Secmod` to the 7 level; `2026.12.13_01` brought the JDK 8 `java.lang.invoke` implementation (b132) plus JDK 7 `ClassValue` and `BootstrapMethodError`. The version is recorded in `all/lib/classlib.properties` and is also the freshness key for the build's classlib gate.

- **`java.lang.invoke` is stubbed, not implemented.** JNode provides the native entry points the JDK 8 invoke classes need (`NativeMethodHandle`, `NativeMethodHandleNatives`, `NativeAnonymousClassLoader`, the no-arg `NativeReflection.getCallerClass()`, and `NativeUnsafe.shouldBeInitialized`) and exports `java.lang.invoke.*` and `sun.invoke.*`. Handle resolution, adapter generation and call-site linking are still unimplemented and throw `UnsupportedOperationException`; class initialization and registration work. See [[OpenJDK-Patches]].

- **Dead exports are removed, live ones stay.** The unused `javax.activity` export was dropped (81 exports remain, all satisfied). The `com.sun.java.swing.Painter` and `com.sun.java.swing.plaf.nimbus.*` exports were dropped with the retired carriers, but `SwingUtilities3`, `plaf.windows.DesktopProperty` and the motif L&F stay because Swing itself reaches them.

- **No JNI**: Standard JNI is not available. All "native" methods must have JNode-specific implementations.
- **Boot Image Order**: Class resolution order matters - JNode VM classes must be resolved before standard classes in the boot image.
- **Package Visibility**: Some JNode VM classes are in `gnu.classpath` or `sun.*` packages to maintain compatibility with code that expects those namespaces.
- **Patch Markers**: Look for comments like `// @classpath-bugfix` in source to identify JNode-specific fixes.

## Related Pages

- [[Class-Library]] - Basic class library documentation
- [[VM-Magic]] - Magic annotations for VM integration
- [[Build-System]] - Build process and classlib.jar management
- [[Architecture]] - System architecture overview
- [[Type-System-Internals]] - Class loading and type management