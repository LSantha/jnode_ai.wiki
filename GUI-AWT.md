# GUI & AWT

> JNode implements a graphical user interface subsystem that supports the standard Java Abstract Window Toolkit (AWT), allowing many standard Java graphical applications to run unmodified.

## Overview

Because JNode does not have an underlying host OS like X11 or Wayland, it must implement the entire graphical stack from the ground up—from writing pixels directly to the video card framebuffer, up to handling mouse clicks, and finally rendering AWT components.

## Architecture

The GUI stack is divided into hardware drivers and the AWT implementation.

*Location: `gui/src/`*

### 1. Video Drivers (`org.jnode.driver.video`)
*Location: `gui/src/driver/org/jnode/driver/video/`*

Video drivers manage the physical graphics hardware through the [[Video-Driver-Architecture]] subsystem.

*   **VGA/VESA:** Standard fallback drivers that use BIOS calls (during boot) or VBE to set up a linear framebuffer.
*   **Hardware-Specific Drivers:** JNode includes rudimentary support for specific chipsets (e.g., ATI, VMware, NVIDIA) to enable hardware acceleration or better resolution switching.
*   **Framebuffer (`FrameBufferAPI`):** The driver exposes a raw chunk of memory representing the screen pixels through the Surface abstraction.

### 2. Input Drivers (`org.jnode.driver.input`)
*Location: `core/src/driver/org/jnode/driver/input/`*

Handles user interaction. See [[Input-Drivers]] for details.
*   **Keyboard:** Translates raw PS/2 or USB scancodes into Java `KeyEvent`s.
*   **Mouse:** Translates hardware motion and clicks into `MouseEvent`s.
*   Input events are queued and dispatched to the active AWT window.

### 3. AWT Implementation (`org.jnode.awt`)
*Location: `gui/src/awt/org/jnode/awt/`*

To support standard Java GUI applications, JNode provides a custom implementation of `java.awt.Toolkit` and peer classes. See [[AWT-Peer-Implementation]] for details.
*   **JNodeToolkit:** The entry point for AWT. When an application calls `Toolkit.getDefaultToolkit()`, JNode returns this instance.
*   **Peers:** In standard Java, peers bridge AWT to the native OS windowing system (e.g., `WButtonPeer` on Windows). In JNode, peers (like `JNodeButtonPeer`) render themselves using JNode's own 2D graphics primitives directly to the video driver's framebuffer.
*   **Font Rendering:** JNode has its own BDF and TrueType rasterizers; it does not use FreeType. See [[Font-Rendering]].

## Desktop Environments

JNode supports multiple presentation layers:

*   **TextScreen:** A raw 80x25 VGA text mode interface. Used during early boot and for the raw console.
*   **Swing Console:** A graphical terminal emulator that draws text onto the graphical framebuffer, allowing for higher resolutions and custom fonts while presenting a traditional CLI.
*   **[[Thinlet]]:** A lightweight GUI framework supported by JNode for simple desktop applications.

## Window Management

The `SwingToolkit` / `Desktop` layer manages window stacking, activation and repainting. Two independent mechanisms keep the framebuffer consistent:

*   **Window paint clipping** — an occluded `JInternalFrame` still repaints its full bounds (there is no damage tracking), so `SwingToolkit.getWindowPaintRegions(JInternalFrame)` computes the visible regions from the `JDesktopPane` z-order and `SwingComponentPeer.getGraphics()` installs them via `SurfaceGraphics2D.setPaintClip(List<Rectangle>)`. `null` means unrestricted; an empty list means fully covered. See [[JNode-Graphics2D]].
*   **Activation and taskbar stacking** — because a JNode window *is* a `JInternalFrame`, `isSelected()` is not a reliable "frontmost" test. `SwingToolkit.activateWindow` only calls `setSelected(true)` behind an `!f.isSelected()` guard, `Desktop.DesktopManagerImpl` overrides `dragFrame` but **not** `activateFrame`, and `WindowBar` iconifies on plain `isSelected()`. A full fix (explicit `toFront()`, an `activateFrame` override, and a `WindowBar.isTopFrame` z-order gate) landed on 2026-09-26 and was **reverted** on 2026-10-01, so "taskbar click iconifies the wrong window" and "a background window does not come forward" are pre-existing behaviour. See [[AWT-Peer-Implementation]] and [[DesktopFrame]].

Swing's z-order is index-based with **lower index on top**, so "in front of me" is `otherZ < myZ`.

## Desktop and Console Background

The desktop and the framebuffer console share a brown background palette:

- `JNodeOceanTheme.DESKTOP_BG` is `0x453630` (a public `ColorUIResource`); `getDesktopColor()` returns it and `addCustomEntriesToTable()` sets `"DesktopPane.background"` to the same value.
- `GradientBackground` (`gui/src/driver/org/jnode/driver/textscreen/fb/`) uses `base = new Color(0x45, 0x36, 0x30)`, `step = 1.0f / height`, and a shade ramp that returns black for `shade <= 0` and scales each channel by `shade` above it. The result is a black-to-brown vertical gradient, not a flat brown fill. `FbTextScreen` builds it at the buffered image's width/height; `clearScreen()` still fills black on ownership changes.
- The shared constant keeps the Swing desktop and the framebuffer console from showing two different browns at startup.

## AWT Event Queue Permission

Swing repaint scheduling submits a `Runnable` to the system event queue. During desktop start, console creation and internal-frame selection that triggered `AWTPermission("accessEventQueue")` denials.

Two changes fixed it:

1. `JNodeSecurityManager.checkAwtEventQueueAccess()` is now an empty override, unconditionally allowing the check for every caller. `checkPermission(Permission)` still delegates to `JNodeSecurityManagerSettings.checkPermission()`.
2. `core/descriptors/org.classpath.ext.xml` adds `<permission class="java.awt.AWTPermission" name="accessEventQueue"/>` to the `org.jnode.security.permissions` extension, granting it to the classpath-ext fragment domain. This is belt-and-braces: the domain walk cannot see a grant placed only in the Swing fragment descriptor.

## Surface Integrity

Because `VESACore` maps a claimed `MemoryResource` straight onto VRAM with no page flip and a stub `updateScreen()`, any unclipped or unsynchronized write is instantly visible corruption. Three layers defend the framebuffer:

*   `AbstractBitmapGraphics.drawPixels`/`fillRect` clamp `count` against the surface width — `MemoryResourceImpl` only bounds-checks the *end* of a bulk write, so an unclamped run silently overwrites the next scanline.
*   `VESACore` makes every drawing entry point `synchronized` and `fillRect` clamps all four edges before delegating.
*   `SoftwareCursor` hides the sprite around every operation with a `cursorDrawn` flag, row-wise bulk save, run-length blitting, and source *and* destination intersection checks in `copyArea`.

See [[Video-Driver-Architecture]].

## GUI Testing

`gui/build-tests.xml` is the sixth `build-tests.xml` in the tree (alongside `core`, `fs`, `net`, `shell`, `cli`) and is picked up automatically by `all/build.xml`'s `tests` target via `<subant><fileset dir="${root.dir}" includes="**/build-tests.xml"/></subant>`.

```bash
sh build.sh tests                                # runs all subprojects including gui
sh build.sh -f gui/build-tests.xml all-junit     # GUI suite only
```

`gui/src/test/org/jnode/awt/swingpeers/GuiTestSuite.java` is a `@RunWith(Suite.class)` over `SwingToolkitClippingTest`. The test runs in a **forked host JVM** (`<junit fork="on" haltonfailure="on">`, classpath `refid="cp-test"`, reports to `gui/build/reports/junit`), compiled by the host JDK against the JNode core jar via the `jnode.compile.test` preset. It is headless-safe: the fixture uses a plain `JInternalFrame("source")` on an 800×600 `JDesktopPane`, not a real `java.awt.Frame`. `SwingToolkitClippingTest` lives in the same package as `SwingToolkit` so it can call the package-private `getWindowPaintRegions`, and covers: `null` when fully visible, one uncovered band for a single occluder, region collapse for two occluders (`subtract` chain 1 → 2 → 1), and the empty-list "paint nothing" contract.

Everything else under `gui/src/test/org/jnode/test/gui/*.java` (`JInternalFrameTest`, `JDPTest`, `SwingTest`, `AWTFrameTest`, …) is a manual `main()` demo app, not part of any suite. See [[Testing]].

## Gotchas

- The framebuffer console gradient is **not** a uniform brown; it ramps from black at the top. Reusing `DESKTOP_BG` for a flat fill gives a different visual result.
- `checkAwtEventQueueAccess()` is now a blanket allow in `JNodeSecurityManager`. Do not use it as the model for other permissions.
- The event-queue permission is granted in two places; removing only the descriptor entry leaves the override in place, and vice versa.

## Related Pages

*   [[Driver-Framework]] — How video and input drivers are registered.
*   [[Font-Rendering]] — TrueType and BDF font rendering system.
*   [[Video-Driver-Architecture]] — Surface/FrameBuffer abstractions, hardware acceleration, software cursor, bitmap clipping.
*   [[JNode-Graphics2D]] — Graphics2D implementations and window paint clipping.
*   [[AWT-Peer-Implementation]] — Peer classes, window activation, taskbar stacking (including the 2026-10-01 revert).
*   [[DesktopFrame]] — Desktop window manager and application launching.
*   [[Architecture]] — Where the GUI layer sits in the overall OS structure.
