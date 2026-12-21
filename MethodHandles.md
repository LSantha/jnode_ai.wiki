# MethodHandles

> How JNode implements `java.lang.invoke`: transplanted native stubs, erased signatures, LambdaForm interpreter, species-class generation, and `invokedynamic` linkage.

## Overview

The classlib is upstream OpenJDK `java.lang.invoke`, and it is kept as close to upstream as possible (`CallSite`, `MethodHandle`, `BoundMethodHandle` are byte-identical). The VM supplies:

1. **Runtime dispatch** — `java.lang.invoke` natives, implemented in `core/src/openjdk/vm/java/lang/invoke/` (transplant model, below).
2. **Linkage** — `invokedynamic` compiled by L1A/L1B to a per-site trampoline call; signature-polymorphic call sites in the classlib itself linked via box + erased call + unbox (`PolyInvokeSupport`).
3. **Class support** — `CONSTANT_MethodHandle`/`MethodType`/`InvokeDynamic` parsing (see [[VM-Class-Manager]]) and `Unsafe.defineClass` for species classes.

## Key Components

| Class / File | Role |
|---|---|
| `core/src/openjdk/vm/java/lang/invoke/NativeMethodHandle.java` | Stub for `MethodHandle.{invokeExact,invoke,invokeBasic,...}`; transplanted into `java.lang.invoke.MethodHandle` |
| `.../NativeMethodHandleNatives.java` | Stub for `MethodHandleNatives`; member resolution, name/type info, species lookup; no-op `registerNatives` (binding is by `Native*` naming convention) |
| `.../NativeMethodHandleSupport.java` | All real logic — dispatch, MemberName construction, `MethodType` adaptation, species generation hooks |
| `core/src/core/org/jnode/vm/InvokeDynamicSupport.java` | indy linkage: builds/caches per-call-site `CallSite` from the caller's constant pool; called by the JIT-emitted trampoline |
| `core/src/core/org/jnode/vm/PolyInvokeSupport.java` | Boxing helpers for signature-polymorphic call sites compiled to erased native calls |
| `core/src/core/org/jnode/vm/compiler/SignaturePolymorphic.java` | Recognition of signature-polymorphic call-site shape for L1A/L1B |
| `core/src/openjdk/vm/sun/misc/NativeUnsafe.java` | `defineClass` (JDK 8-compatible subset), `defineAnonymousClass` (unsupported) |

## The transplant model (critical)

JNode's native binding transplants the stub class's bytecode into the target native method; a call from that frame into another member of the *same* stub class faults with `NPE at address 00000000`. Therefore:

- **Stubs are one- to two-line delegates.** All real work lives in a separate plain class (`NativeMethodHandleSupport`); the stubs never call their own class.
- `registerNatives()` is a no-op everywhere: binding is purely by the `Native*`-sibling-class naming convention.

## MemberName and MethodType construction (HotSpot-compatible fakery)

`MethodHandleNatives.init` fills `clazz`/`name`/`type`/`flags` via direct `Unsafe` field-offset writes into `MemberName` (layout matches HotSpot's expectations). `getMembers` **must** return MemberNames whose `resolution` field is set to `null`, or anything built from them (`DirectMethodHandle.make`) throws `InternalError`. This is deliberately VM-private: the classlib's `MethodHandleNatives` consumes the values without ever materializing real MemberName fields elsewhere.

## Dispatch model

- **JNode's reflective dispatch is static.** `Method.invoke` jumps to the compiled code of the *declaring class* even for virtual methods, so direct method handle (DMH) dispatch re-resolves against the receiver's runtime class per call site, cached per `MemberName`.
- Two-tier invocation:
  1. **Direct handles** dispatch straight to the referenced member — the common case; no LambdaForm interpretation at all.
  2. **Everything else** (bound handles, `asType` adapters, guards, species instances) falls back to the OpenJDK LambdaForm interpreter (`LambdaForm.interpretWithArguments`-style entry points), which terminates at (1) for its embedded direct handles.
- **The LambdaForm convention**: the invoked MethodHandle itself is argument 0 (`a0:L`); `NativeMethodHandleSupport.dispatch` prepends it, matching the generated interpreter entry points.
- **Invocation is not signature-exact.** The polymorphic descriptor a HotSpot call site would carry is invisible from Java, so `invokeExact` behaves like `invoke` (silently coerces). The erasure also means source-level `invokeExact(0, "x")` boxes the int — matching the only source-level erasure expressible at `-source 7`.

## Signature-polymorphic call sites

Classlib and user code (`MH.invokeExact(aArg)`) compile with the true descriptor. L1A/L1B recognize the shape — owner `java.lang.invoke.MethodHandle`, name `invokeExact`/`invoke`/`invokeBasic`/`linkTo*` — and emit box + call to the erased native (`PolyInvokeSupport`) + unbox per the descriptor. Exact-type equality is **not** enforced at the site, consistent with the rest of the VM's erased dispatch. `CallSite.java`, `MethodHandle.java`, `BoundMethodHandle.java` therefore stay byte-identical to upstream.

## invokedynamic

L1A/L1B lower `invokedynamic` to a call to a per-site trampoline class (generated in the **caller's** loader so constant-pool resolution sees the caller's classes; statically linked so its statics slot is armed before first use). At first execution the trampoline calls `InvokeDynamicSupport.link(caller, cpIndex)`, which:

1. reads the `CONSTANT_InvokeDynamic` entry and its `BootstrapMethods` row from the caller's constant pool,
2. invokes the bootstrap method with a full-power `Lookup` (`IMPL_LOOKUP.in(caller)`),
3. caches the resulting `CallSite` in the trampoline for subsequent calls.

L2 still rejects the opcode.

## Species classes and ASM

`LambdaForm` species classes are generated at runtime via `sun.misc.Unsafe.defineClass` (the JDK 8 `defineAnonymousClass` is **not** supported and throws). The VM maps `defineClass` with a `null` loader onto the VM system class loader. ASM (`jdk.internal.org.objectweb.asm.*`) is exported from the rt plugin (`core/descriptors/org.classpath.core.xml`) so species classes can be generated at runtime.

The JDK 8 `@CallerSensitive` machinery uses heap-stored templates that do not exist on JNode (`getResource(...).getContentLength()` is `-1`), so `bindCaller` uses a direct argument-adapt binding instead of the injected-invoker template; `Unsafe.defineAnonymousClass` is consequently unused.

## Gotchas

- **Never add real logic to a transplanted stub class** — it NPEs at address 0. Put it in `NativeMethodHandleSupport`.
- **Do not "fix" the erased call sites** in the classlib by rewriting `invokeExact` into helper classes; that forks upstream for no gain.
- **No exact-type checks** at signature-polymorphic sites — do not rely on `WrongMethodTypeException` for safety anywhere in JNode.
- **MethodInliner depth calibration**: the JIT recognizes `getRealClassContext` as a depth reader (the VM stack walker); frame-depth changes anywhere along `getCallerClass()`'s chain silently shift `@CallerSensitive` resolution. Boot-time symptom: `UnsupportedCharsetException: UTF-8` / `SoftCache.<init>` compile NPEs.
- **bootstrap failure visibility**: a `<clinit>` throwing during `vmSystem.initialize` is reported via `BootLogInstance` because `printStackTrace()` crashes on the not-yet-initialized `System.err`.

## Related Pages

- [[VM-Class-Manager]] — Java 7 class-file reading, constant pool, indy in the link pipeline
- [[JIT-Compilers]] / [[L1-Compiler]] / [[JIT-Compiler-IR]] — trampoline and signature-polymorphic lowering
- [[OpenJDK-Patches]] — classlib-side patches kept on the OpenJDK 7 baseline
- [[VM-Unsafe]] — `defineClass`/`defineAnonymousClass` support matrix
