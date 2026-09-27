# AWT Peer Implementation

> JNode implements AWT peers using Swing components as a lightweight simulation of a desktop operating system, bypassing the need for a host OS windowing system.

## Overview

Unlike traditional JVMs that delegate UI rendering to the host OS (X11, Windows), JNode implements the entire peer layer from scratch. The peer implementation uses Swing components as an internal rendering backend, creating a simulated desktop environment that draws directly to the framebuffer.

## Key Components

| Class | Location | Purpose |
|-------|----------|---------|
| `JNodeToolkit` | `gui/src/awt/org/jnode/awt/JNodeToolkit.java` | Base toolkit, bridges AWT to framebuffer |
| `SwingToolkit` | `gui/src/awt/org/jnode/awt/swingpeers/SwingToolkit.java` | Creates all peer instances using Swing |
| `JNodeGraphicsEnvironment` | `gui/src/awt/org/jnode/awt/JNodeGraphicsEnvironment.java` | Manages screen devices and fonts |
| `AWTPlugin` | `gui/src/awt/org/jnode/awt/AWTPlugin.java` | Plugin lifecycle management |
| `DesktopFrame` | `gui/src/awt/org/jnode/awt/swingpeers/DesktopFrame.java` | Root window (the desktop) |
| `DesktopFramePeer` | `gui/src/awt/org/jnode/awt/swingpeers/DesktopFramePeer.java` | Peer for desktop |
| `JNodeEventQueue` | `gui/src/awt/org/jnode/awt/JNodeEventQueue.java` | Event dispatch |
| `KeyboardHandler` | `gui/src/awt/org/jnode/awt/KeyboardHandler.java` | Raw keyboard to AWT events |
| `MouseHandler` | `gui/src/awt/org/jnode/awt/MouseHandler.java` | Mouse input handling |

## Architecture

### Initialization Flow

```
Boot → AWTPlugin.startPlugin()
     → VMImageUtils.setAPI(new VMImageAPIImpl())
     → Application calls Toolkit.getDefaultToolkit()
     → JNodeToolkit.incRefCount() initializes graphics mode
     → JNodeToolkit.onInitialize() (abstract, implemented by SwingToolkit)
     → SwingToolkit creates DesktopFrame
```

### Toolkit Hierarchy

```
java.awt.Toolkit
    └── gnu.java.awt.ClasspathToolkit (GNU Classpath)
            └── org.jnode.awt.JNodeToolkit (abstract base)
                    └── org.jnode.awt.swingpeers.SwingToolkit
```

### Peer Creation Pattern

When an AWT component is created, the toolkit creates a peer:

```java
// Example from SwingToolkit.java
protected ButtonPeer createButton(Button target) {
    return new SwingButtonPeer(this, target);
}
```

Each peer wraps a Swing component that handles rendering. The peer maps between AWT and Swing coordinate systems and event models.

## How It Works

### Framebuffer Integration

JNode connects to video hardware through the [[Video-Driver-Architecture]]:

1. `JNodeToolkit` queries `DeviceManager` for `FrameBufferAPI` implementations
2. Requests ownership of the framebuffer via `api.requestOwnership(this)`
3. Opens a `Surface` for drawing: `api.open(config.getConfig())`
4. All painting operations write directly to video memory

### Desktop Frame

The `DesktopFrame` is the root of the component hierarchy:

```java
// From SwingToolkit.onInitialize()
desktopFrame = new DesktopFrame(getScreenSize());
desktopFrame.show();
desktopFrame.getContentPane().repaint();
```

All other AWT `Frame`s are rendered as `JInternalFrame`s inside this desktop's `JDesktopPane`.

### Event Handling

```
Input Hardware → KeyboardHandler/MouseHandler
              → JNodeEventQueue
              → EventQueue.dispatchEvent()
              → AWT Component event listeners
```

The `KeyboardHandler` and `MouseHandler` convert hardware interrupts into AWT events:

- Keyboard scancodes → `KeyEvent` (KEY_PRESSED, KEY_RELEASED, KEY_TYPED)
- Mouse movement/clicks → `MouseEvent` (MOUSE_MOVED, MOUSE_DRAGGED, MOUSE_CLICKED, etc.)

### Peer Interfaces

Swing peers implement standard AWT peer interfaces:

| Peer Interface | Implementation |
|---------------|----------------|
| `ButtonPeer` | `SwingButtonPeer` |
| `LabelPeer` | `SwingLabelPeer` |
| `FramePeer` | `SwingFramePeer` / `DesktopFramePeer` |
| `WindowPeer` | `SwingWindowPeer` |
| `ContainerPeer` | `SwingContainerPeer` |
| `LightweightPeer` | `SwingLightweightPeer` |
| ... | ... |

Each implementation wraps the corresponding `JComponent` and delegates painting, event handling, and layout.

### Font Rendering

JNode includes a TrueType font subsystem:

- `TTFFontPeer` — wraps a TrueType font file
- `FontManager` — service managing available fonts
- `TextRenderer` — renders glyphs to graphics context

Font rendering flows through the graphics pipeline to the framebuffer.

### SwingFramePeer and DesktopFrame

The `SwingFramePeer` (lines 54-167 in `SwingFramePeer.java`) implements `FramePeer` and `ISwingContainerPeer`. It wraps a `SwingFrame` (an internal `JInternalFrame` subclass) and manages:

- Window state (iconified, maximized, normal)
- Menu bar integration via `setMenuBar()`
- Addition to the desktop via `addToDesktop()`

The `DesktopFrame` (lines 45-165 in `DesktopFrame.java`) extends `JFrame` and implements `JNodeAwtContext`. It serves as:

- The root window containing all other AWT windows
- A `JDesktopPane` that manages internal frames
- Background color persistence via `Preferences`
- Size adjustment through `adjustDesktopSize()`

### Threading Model

The peer implementation uses `SwingToolkit.invokeNowOrLater()` to ensure thread-safe operations:

```java
// From SwingFramePeer.java
public void setMenuBar(final MenuBar mb) {
    SwingToolkit.invokeNowOrLater(new Runnable() {
        public void run() { /* ... */ }
    });
}
```

This ensures AWT operations execute on the Event Dispatch Thread (EDT) while handling cases where peers may be created from different AppContext instances.

## Window Activation and Taskbar Stacking

JNode's `SwingBaseWindow` **is** a `JInternalFrame` (`SwingBaseWindow.java:52-53`), so `isSelected()` is frequently `true` for windows that are not actually on top. A cluster of bugs followed from treating `isSelected()` as "frontmost".

### `SwingToolkit.activateWindow`

`gui/src/awt/org/jnode/awt/swingpeers/SwingToolkit.java:585-621`:

```java
if (f.isShowing()) {                       // was: f.isShowing() && !f.isSelected()
    try {
        f.setSelected(true);
        f.getDesktopPane().setSelectedFrame(f);
        f.toFront();
        f.getDesktopPane().repaint();
        if (f.getDesktopPane().getParent() != null) { f.getDesktopPane().getParent().repaint(); }
        activationWarningCount = 0;
    } catch (PropertyVetoException e) { ... } catch (RuntimeException e) { ... }
}
```

Dropping the `!f.isSelected()` guard is what makes clicking a background window raise it; the explicit `toFront()` + `setSelectedFrame()` + repaint chain is what actually changes the z-order and repaints the stack.

### Rate-Limited Activation Failure Logging

A `JInternalFrame`'s `setSelected(true)` can throw a plain `RuntimeException` when the frame's UI/peer state is inconsistent. Previously that propagated out of the activation path and aborted the rest of AWT event handling. Now it is logged and swallowed, at most a few times:

- `private static final int MAX_ACTIVATION_WARNINGS = 3;` and `private int activationWarningCount;` (`:118-120`)
- `PropertyVetoException` → `log.debug("Internal frame refused selection", e)` (`:604-607`)
- `RuntimeException` → up to 2 `log.warn("Unable to activate internal frame", e)`, then one `log.warn("Further internal-frame activation failures suppressed", e)`, then silence (only `log.debug` afterwards) (`:608-618`)
- A successful activation resets the counter to 0 (`:603`)

### `Desktop.DesktopManagerImpl` Overrides

`gui/src/desktop/org/jnode/desktop/classic/Desktop.java:267-314`. `DefaultDesktopManager.dragFrame` is a no-op, so dragging a window used to do nothing visible.

```java
@Override
public void dragFrame(JComponent frame, int newX, int newY) {          // :270-279
    if (frame instanceof JInternalFrame) { ((JInternalFrame) frame).toFront(); }
    setBoundsForFrame(frame, newX, newY, frame.getWidth(), frame.getHeight());
    desktopPane.repaint();
    taskBar.repaint();
    desktopFrame.getAwtRoot().repaint();
}

@Override
public void activateFrame(JInternalFrame frame) {                     // :281-291
    super.activateFrame(frame);
    frame.toFront();
    frame.getDesktopPane().setSelectedFrame(frame);
    frame.repaint(0, 0, frame.getWidth(), frame.getHeight());
    frame.getContentPane().repaint();
    desktopPane.repaint();
    taskBar.repaint();
    desktopFrame.getAwtRoot().repaint();
}
```

Fields: `taskBar` (`:69`), `desktopPane` (`:71`), `desktopFrame` (`:74`, a `JNodeAwtContext`). Neighbouring pre-existing overrides: `deiconifyFrame` `:296-302`, `iconifyFrame` `:307-313`.

### `WindowBar` Top-Frame Detection

`gui/src/desktop/org/jnode/desktop/classic/WindowBar.java`. Because `isSelected()` is true for several windows at once, clicking the taskbar button of a background-but-"selected" window **iconified** it instead of raising it.

New `private boolean isTopFrame(JInternalFrame frame)` (`:138-156`):

```java
final int frameZ = desktop.getComponentZOrder(frame);
if (frameZ < 0) return false;
for (JInternalFrame other : desktop.getAllFrames())
    if (other != frame && other.isVisible() && !other.isIcon()
        && desktop.getComponentZOrder(other) >= 0
        && desktop.getComponentZOrder(other) < frameZ) return false;
return true;
```

- `FrameWrapper`'s `ActionListener.actionPerformed` (`:168-190`) — the toggle branch changed from `else if (frame.isSelected())` to `else if (frame.isSelected() && isTopFrame(frame))` (`:175`), so iconification only fires for the genuinely topmost window. `toFront()` was added to the deiconify branch (`:174`) and the plain-raise branch (`:181`), each followed by `frame.getDesktopPane().repaint(); …getAwtRoot().repaint(); repaint();` (`:183-185`).
- `selectNextFrame(JDesktopPane)` (`:111-136`) now raises the topmost remaining frame — the one with the **lowest** non-negative `getComponentZOrder` among visible non-iconified frames (`:114-124`) — and repaints the whole stack.

See [[DesktopFrame]] for the wider window-manager picture and [[JNode-Graphics2D]] for the paint-clipping half of the same bug family.

## Gotchas

- **No native windowing**: AWT windows are simulated internally; they don't correspond to OS-level windows
- **Reference counting**: GUI mode uses `incRefCount()`/`decRefCount()` to track active users; when count reaches zero, graphics are released
- **AppContext isolation**: Peers must be created in the same `AppContext` as the desktop frame to ensure event dispatch works correctly
- **Look and feel**: `SwingToolkit` sets `MetalLookAndFeel` with `OceanTheme` as default
- **Desktop ownership**: The first `Frame` created becomes the desktop; subsequent frames become internal frames
- **`isSelected()` is not "frontmost"** — because a JNode window *is* a `JInternalFrame`, several windows report selected at once. Use `getComponentZOrder` comparisons (lowest index wins) via `isTopFrame`.
- **Swing z-order is inverted**: lower `getComponentZOrder` index is *on top*. `otherZ < frameZ` means "in front of me".
- **Occluded frames still repaint in full** — there is no damage tracking, so window paint clipping ([[JNode-Graphics2D]]) is what prevents lower windows from painting over higher ones.
- **GUI tests must be headless-safe** — constructing a real `java.awt.Frame` (or `SwingBaseWindow`, whose constructor chain is `super(title, true, true, true, true)`) requires a display that a forked test JVM does not have. Use a plain `JInternalFrame`.

## Related Pages

- [[GUI-AWT]] — High-level GUI and AWT overview
- [[Font-Rendering]] — TrueType and BDF font rendering system.
- [[Video-Driver-Architecture]] — Framebuffer and Surface abstraction
- [[JNode-Graphics2D]] — Graphics2D implementations (JNodeSurfaceGraphics2D, JNodeGraphics2D) and window paint clipping
- [[DesktopFrame]] — Desktop window manager, taskbar, application launching
- [[Driver-Framework]] — How drivers are registered and loaded
- [[Plugin-System]] — How the AWT plugin is loaded at boot
- [[Architecture]] — Overall system structure