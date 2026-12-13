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

*   **Window paint clipping** — an occluded `JInternalFrame` still repaints its full bounds (there is no damage tracking), so `SwingToolkit.getWindowPaintRegions(JInternalFrame)` computes the visible regions from the `JDesktopPane` z-order and `SwingComponentPeer.getGraphics()` installs them via `SurfaceGraphics2D.setPaintClip(List<Rectangle>)`. `null` means unrestricted; an empty list means fully covered. Since 2026-12 the window helper treats **popups** as occlusion-only (it no longer clips against non-popup windows; ordinary window clipping moved into desktop-frame paint regions), and `getDesktopFramePaintRegions` computes the desktop pass as screen minus popups. The peer layer repaints visible popups back-to-front on top afterwards. See [[JNode-Graphics2D]].
*   **Popup-aware desktop painting** — `DesktopFramePeer` gives direct component repaints a paint region of screen-minus-popups; the desktop pass clears those regions and repaints the visible popups in z-order. This keeps menus above the taskbar border and child submenus above their parents. Popups also paint a few pixels outside their bounds, so `DesktopFramePeer` expands its paint clip by 8 px and `SwingWindowPeer` repaints the desktop area expanded by 8 px when a popup hides.
*   **Activation and taskbar stacking** — because a JNode window *is* a `JInternalFrame`, `isSelected()` is not a reliable "frontmost" test. `SwingToolkit.activateWindow` only calls `setSelected(true)` behind an `!f.isSelected()` guard, `Desktop.DesktopManagerImpl` overrides `dragFrame` but **not** `activateFrame`, and `WindowBar` iconifies on plain `isSelected()`. A full fix (explicit `toFront()`, an `activateFrame` override, and a `WindowBar.isTopFrame` z-order gate) landed on 2026-09-26 and was **reverted** on 2026-10-01, so "taskbar click iconifies the wrong window" and "a background window does not come forward" are pre-existing behaviour. See [[AWT-Peer-Implementation]] and [[DesktopFrame]].

Swing's z-order is index-based with **lower index on top**, so "in front of me" is `otherZ < myZ`.

## Desktop Background and Look & Feel

Nimbus is the default look & feel (2026-12). `SwingToolkit.onInitialize` installs Nimbus and only falls back to Metal if installing Nimbus itself fails; a failure in the best-effort warming step no longer falls back. Settings > Look & Feel lists Nimbus once even when a newer classlib has already registered it.

The desktop background now comes from the **active L&F**:

- `Desktop.background` is a `ColorUIResource`, replaced by `BasicDesktopPaneUI.installDefaults` on every L&F switch. A saved user colour still wins, as a plain `Color`.
- The hardcoded Metal brown was removed from `DesktopFrame`/`Desktop`, and `SetLFAction` no longer pins the startup colour across switches.
- The desktop and the framebuffer console are no longer required to share one brown constant. `GradientBackground` (`gui/src/driver/org/jnode/driver/textscreen/fb/`) remains a black-to-brown vertical gradient for the framebuffer console (`base = new Color(0x45, 0x36, 0x30)`, step `1.0f/height`, black at `shade <= 0`), while the Swing desktop follows the active theme.
- The framebuffer console gradient is still not a flat fill; reusing one colour for it gives a different visual result.

## Input and Synthesized Events

The keyboard path is no longer tied to the real keyboard's modifier state:

- `KeyboardInterpreter.interpretKeycode(int keycode, int modifiers)` resolves a virtual keycode plus modifier state through the active layout and returns the character and virtual keycode a real keypress would produce. It never reads or writes the interpreter's own modifier state.
- `KeyboardHandler` exposes the active layout interpreter so the Robot can use it.
- `JNodeRobotPeer` builds key events from its own modifier bookkeeping and translates AWT button masks (`BUTTON1_MASK` etc.) to the `PointerEvent` bits `MouseHandler` expects. It also emits correct button press/release events.
- `MouseHandler` keeps reporting drags to the component that received the press, rather than suppressing `MOUSE_DRAGGED` when the pointer moves over another component.

The `robotawt` shell command drives this from the serial shell, one action per invocation (see [[Shell-Commands]]).

## AWT Dialog and Text Peers

- `SwingFileDialogPeer` implements AWT `FileDialog` with a `JFileChooser` hosted **inside the FileDialog's own peer window**. `setVisible(true)` returns immediately; running a separate modal chooser from inside the peer call started a nested modal pump while `Dialog.conditionalShow` held the tree lock, freezing mouse, robot and dump threads for as long as the chooser was open.
- Heavyweight AWT `TextField`/`TextArea` now let Swing process the event first and request focus on mouse press, so typing reaches the Swing editor. `filterEvents` returns the requested mask instead of `0`.
- Echo masking is implemented in a `PlainDocument` subclass: views paint the mask (including the `Segment` form) while the peer's `getText()` still returns the real text.

## Double Buffering

`SwingRepaintManager.getOffscreenBuffer()` keeps one weakly held offscreen buffer **per component**, capped by `getDoubleBufferMaximumSize()` and only grown, never shrunk. The previous shared buffer let a nested paint (the start menu's heavyweight popup, which lives in an AWT window outside the Swing tree) stage in the top-left corner and leave pixels that the enclosing paint copied to the screen, producing a ghost duplicate of the submenu. Components without their own buffer fall back to the AWT root's peer.

The default for offscreen tiles is now `swing.volatileImageBufferEnabled=false` in `VmSystem`, so tiles are `BufferedImage` and blit through the fast raster copy rather than the per-pixel volatile blend path.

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

`gui/src/test/org/jnode/awt/swingpeers/GuiTestSuite.java` is a `@RunWith(Suite.class)` over `KeyboardHandlerTest` and `SwingToolkitClippingTest`. The tests run in a **forked host JVM** (`<junit fork="on" haltonfailure="on">`, classpath `refid="cp-test"`, reports to `gui/build/reports/junit`), compiled by the host JDK against the JNode core jar via the `jnode.compile.test` preset. They are headless-safe: the fixture uses a plain `JInternalFrame("source")` on an 800×600 `JDesktopPane`, not a real `java.awt.Frame`. `SwingToolkitClippingTest` lives in the same package as `SwingToolkit` so it can call the package-private paint-region helpers, and covers `null` when fully visible, one uncovered band for a single occluder, region collapse for two occluders (`subtract` chain 1 → 2 → 1), the empty-list "paint nothing" contract, desktop-frame popup regions and the expanded popup damage area.

Everything else under `gui/src/test/org/jnode/test/gui/*.java` (`JInternalFrameTest`, `JDPTest`, `SwingTest`, `AWTFrameTest`, …) is a manual `main()` demo app, not part of any suite. See [[Testing]].

## Gotchas

- The framebuffer console gradient is **not** a uniform brown; it ramps from black at the top. Do not use it as the model for the Swing desktop, whose background now follows the active L&F.
- The desktop background is theme-owned. Writing a hardcoded colour into `DesktopFrame`/`Desktop` breaks the L&F switch and produces the old Metal-brown first paint.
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
