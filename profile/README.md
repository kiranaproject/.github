# Kirana Project

*What is this? I actually have absolutely no idea what I am doing. Previously, I was thinking of creating a DE with Free Pascal (called [Kirana](https://github.com/kirana-a2district/)). I thought it would be easier than using Qt, but that turned out to be way harder than expected, so I decided to build everything from scratch to make my life even more miserable. There's nothing interesting here, just another AI slop thingy or whatever. Treat it as a giant Object Pascal code snippet or whatever lol.*

---

## Overview & System Architecture

The **Kirana Project** is an end-to-end desktop software stack engineered in **Object Pascal** (compiled with Free Pascal and the Blaise Compiler) targeting native Linux over **X11/XCB**.

The stack consists of three interconnected subsystems:
1. **The Floria Foundations & Toolkit** — A foundational 12-module reactor library (`florialib`) containing raw 2D vector geometry, an analytic scanline rasterizer, an EGL/GLES2 GPU vector pipeline, a W3C CSS Level 3 styling engine, XCB protocols, an Object Pascal widget library, a declarative FTML runtime backed by a custom JavaScript bytecode virtual machine (`floriajs`), and a standalone C ABI shared library (`libft.so`).
2. **The Samarinda Desktop Environment** — A cohesive desktop suite including an X11 reparenting compositing window manager (`wmsama`), a desktop shell and dock (`shellsama`), a control center (`configsama`), a file manager (`filesama`), a terminal emulator (`consolesama`), a notification daemon (`notifysama`), power management dialogs (`exitsama`), a Polkit authentication agent (`authsama`), a session coordinator (`sessionsama`), and a display manager (`dmsama`).
3. **Distribution, System Software & Tooling** — An OS installation wizard (`bawana`), a compiler bootstrapper (`blaise-updater`), distro packaging and Live ISO tooling (`kirana-distro`), and desktop architectural standards (`desktop-design-philosophy`).

```mermaid
graph TD
    subgraph Floria["The Floria Project Family (Foundations & Toolkit)"]
        FloriaLib["florialib<br/><b>12-Module Reactor Substrate</b><br/><i>CSS L3, 2D vector canvas, GPU, XCB, widgets & FTML</i>"]
        FloriaJS["floriajs<br/><b>JavaScript VM & Interop Engine</b><br/><i>Bytecode VM & reactive scripting</i>"]
        Ft["floria-toolkit (libft.so)<br/><b>Standalone C ABI</b><br/><i>Foreign function interface (C, C++, Rust, Zig, Go)</i>"]

        FloriaJS -->|Reactive bindings| FloriaLib
        FloriaLib -->|C-ABI export| Ft
    end

    subgraph Samarinda["The Samarinda DE Project Family (Desktop Environment)"]
        Dmsama["dmsama<br/><b>Display Manager</b><br/><i>Xorg, VT & PAM session auth</i>"]
        Sessionsama["sessionsama<br/><b>Session Coordinator</b><br/><i>Process supervisor & autostart</i>"]
        Wmsama["wmsama<br/><b>Compositing Window Manager</b><br/><i>SSD, built-in compositor, outer-margin resize & tiling</i>"]
        Shellsama["shellsama<br/><b>Desktop Shell</b><br/><i>Panels, dock, launcher, system tray & lockscreen</i>"]
        Configsama["configsama<br/><b>Control Center</b><br/><i>Network, displays, appearance, dock & sound</i>"]
        Filesama["filesama<br/><b>File Manager</b><br/><i>Pathbar, table views & background ops daemon</i>"]
        Consolesama["consolesama<br/><b>Terminal Emulator</b><br/><i>VT100/220/xterm, PTY & monospace canvas</i>"]
        Notifysama["notifysama<br/><b>Notification Daemon</b><br/><i>FreeDesktop D-Bus notification stack</i>"]
        Exitsama["exitsama<br/><b>Session Exit Dialog</b><br/><i>Power actions & countdown timer</i>"]
        Authsama["authsama<br/><b>PolicyKit Agent</b><br/><i>Polkit authentication dialog</i>"]

        Dmsama --> Sessionsama
        Sessionsama --> Wmsama
        Sessionsama --> Shellsama
        Sessionsama --> Notifysama
        Sessionsama --> Authsama
        FloriaLib --> Wmsama
        FloriaLib --> Shellsama
        FloriaLib --> Configsama
        FloriaLib --> Filesama
        FloriaLib --> Consolesama
        FloriaLib --> Notifysama
        FloriaLib --> Exitsama
        FloriaLib --> Authsama
    end

    subgraph Distro["Distribution, System Software & Tooling"]
        Bawana["bawana<br/><b>System Installer</b><br/><i>FTML wizard & live disk installation</i>"]
        BlaiseUpdater["blaise-updater<br/><b>Compiler Bootstrapper</b><br/><i>Blaise compiler build & sync pipeline</i>"]
        KiranaDistro["kirana-distro<br/><b>Distro & ISO Builder</b><br/><i>Debian packaging, APT repository & Live ISO</i>"]
        DesignDoc["desktop-design-philosophy<br/><b>Architectural Standards</b><br/><i>SSD invariants, input safety & protocol specs</i>"]

        FloriaLib --> Bawana
        FloriaLib --> BlaiseUpdater
    end
```

---

## The Floria Project Family

The Floria family provides the foundational substrate for the desktop stack, encompassing 2D vector mathematics, font rasterization, CSS layout parsing, window manager framing, an Object Pascal widget library, and a declarative component runtime.

### 1. [`florialib`](https://github.com/kiranaproject/florialib) — Foundational Subsystems, 2D Vector Engine & GUI Toolkit

Organized as a 12-module PasBuild reactor (`florialib`) plus the `tools/ftml-embed` companion CLI. Object Pascal applications link statically against `florialib`'s `floria-toolkit` and optional `floria-ftml` modules.

#### Reactor Module Architecture

| Module Directory | Target Name | Subsystem Scope |
|---|---|---|
| `core/` | `floria-core` | Errors, geometric primitives (`Floria.Geometry`), blend operators (`Floria.Blend`), physical color spaces (`Floria.ColorSpace`), compression codecs (Deflate, Gzip, Zlib), hashing algorithms, and Unicode BiDi (`Floria.Unicode.BiDi`). |
| `path/` | `floria-path` | First-party boolean path operations (`Union`, `Difference`, `Intersect`, `XorOp`), path offsetting, stroke expansion, Douglas-Peucker simplification, and SVG path syntax adapters (`Floria.Path.*`). |
| `image/` | `floria-image` | 32-bit BGRA pixel surface (`TFloriaImage`), pure Pascal PNG, BMP, JPEG, GIF, and WebP codecs, bilinear resampling, and multi-pass Gaussian and Kawase blur filters. |
| `dom/` | `floria-dom` | W3C CSS Syntax Level 3 streaming push tokenizer and parser, 70+ properties, specificity `(A, B, C)`, cascade resolver, XML 1.0 parser, and HTML DOM. |
| `text/` | `floria-text` | Dynamic FreeType loader (`Floria.Font.FreeType`), HarfBuzz OpenType shaping (`Floria.Text.HarfBuzz`), color emoji glyph rendering, and UAX #14 rich paragraph layout (`Floria.Text.Paragraph`). |
| `canvas/` | `floria-canvas` | Analytic 24.8 scanline CPU vector rasterizer (`Floria.Canvas.CPU`), 29 W3C/Skia blend modes, composable filter graphs (`Floria.Raster.Filter`), and retained display lists with 2D R-Tree spatial acceleration and picture tile caching (`Floria.DisplayList.*`). |
| `svg/` | `floria-svg` | SVG 1.1 DOM scene graph, affine transform stack, linear and radial gradient fills, and vector-to-canvas rasterization (`Floria.SVG.*`). |
| `gpu/` | `floria-gpu` | Dynamic OpenGL / GLES2 loader (`Floria.GL`), native X11 EGL 1.4/1.5 context driver (`Floria.GPU.Context`), dynamic vertex batching, AOT precompiled SDF mega-shaders, GPU path tessellator, and `Floria.Canvas.GL`. |
| `bindings/` | `floria-bindings` | Native C-header bindings for `libxcb`, `xcb-icccm`, `xcb-ewmh`, `xcb-randr`, `xcb-render`, `xcb-shm`, `xcb-shape`, `xcb-xfixes`, `xcb-composite`, `xcb-damage`, `xcb-cursor`, `xcb-keysyms`, and `x11-keysymdef`. |
| `xcb/` | `floria-xcb` | First-party XCB window management helpers, reparenting window manager frame layer (`Floria.XCB.WM`), and compositing supervisor (`Floria.XCB.WM.Compositor`). |
| `toolkit/` | `floria-toolkit` | Native Object Pascal GUI toolkit (`Floria.Toolkit.*`): X11/EGL windows, comprehensive widget hierarchy, layout containers, CSS theme engine, SVG icons, clipboard, and XDnD drag-and-drop. |
| `ftml/` | `floria-ftml` | Declarative FTML host, component tree instantiator backed by `floriajs`, reactive signal and JavaScript expression bindings, `TFtFTMLWindow`, and `TFtFTMLForm`. |

- **Companion Resource Compiler (`tools/ftml-embed`)**: Compiles `.ftml` declarations and `.js` scripts into FPC `RT_RCDATA` binary resource files (`.res`) or Pascal units (`.res.pas`) for zero-IO embedded distribution.

### 2. [`floriajs`](https://github.com/kiranaproject/floriajs) — JavaScript Runtime & FTML Scripting Engine

A standalone Object Pascal JavaScript bytecode compiler and stack-based virtual machine designed for the Floria desktop stack.
- **Bytecode Virtual Machine (`TFloriaJSVM`)**: Compiles JavaScript source into compact bytecode via a Pratt expression parser and executes it on a stack-based VM.
- **Standard Library Implementation**: Built-in support for `Array`, `String`, `Object`, `JSON`, `Math`, `Promise`, `Map`, `Set`, `Date`, `Symbol`, `RegExp`, `URI`, and event-loop timers.
- **Declarative FTML Bridge**: Powers the reactive state bindings, anchor evaluations, and signal dispatch mechanisms for FTML components.

### 3. [`floria-toolkit` (`ft` / `libft.so`)](https://github.com/kiranaproject/ft) — Standalone C ABI Shared Library

The foreign function interface (FFI) shared object (`libft.so`) and C header (`include/ft.h`) exposing the Floria widget engine to foreign programming languages (C, C++, Python, Rust, Zig, Go).
- **Scope Distinction**: Pascal applications link statically against `florialib`'s `floria-toolkit` module. `libft.so` is dedicated to non-Pascal application developers.

### 4. [`ftpas`](https://github.com/kiranaproject/ftpas) — Object Pascal OOP Bindings (Retired)

The legacy `ftpas` repository has been retired. All Object Pascal widget definitions and FTML integration layers previously residing in `ftpas` have been consolidated directly into `florialib` under the `toolkit/` (`floria-toolkit`) and `ftml/` (`floria-ftml`) modules.

---

## The Samarinda DE Project Family

The **Samarinda Desktop Environment** is an integrated desktop suite built exclusively for Linux on native **X11/XCB**, emphasizing Server-Side Decorations, single-responsibility layers, and deterministic input handling.

![Samarinda Desktop Environment](../asset/samarinda_de.png)

### Desktop Environment Showcase

![Samarinda Desktop Environment Showcase](../asset/samarinda_showcase.gif)

### 1. [`wmsama`](https://github.com/kiranaproject/wmsama) — Samarinda Compositing Window Manager
An X11 reparenting compositing window manager written in Free Pascal, built on `florialib` (`Floria.XCB`, `Floria.Canvas.CPU`, `Floria.Toolkit`).
- **Server-Side Vector Decorations (SSD)**: Antialiased rounded corners rendered via CPU vector rasterization (no pre-rendered bitmaps) with configurable radii.
- **Integrated Compositor**: Real-time Gaussian drop shadows, XDamage client damage tracking, optional backdrop blur, and override-redirect window compositing (popups, dropdowns, and tooltips).
- **Outer-Margin 8-Directional Resizing**: Hit testing is strictly constrained to the outer frame margin. The entire client area remains unhindered, preserving column-0 terminal text selection and editor gutter interaction.
- **Contextual Cursor Engine**: Pointer shape morphs based on border hit targets (`top_side`, `bottom_left_corner`, `fleur`).
- **Edge Snapping & Smart Tiling**: Dragging windows to screen edges triggers 50% split tiling, with dividing-edge resize constraints and cursor-centered untile on titlebar drag.
- **Extended Client Area Protocol**: Implements `_NET_WM_EXTENDED_CLIENT_AREA` to allow client applications to host custom controls inside an inset reserved area while retaining server-side button event handling and frame safety.
- **Alt+Tab HUD**: Visual window switcher ordered by most-recently-used focus state.

### 2. [`shellsama`](https://github.com/kiranaproject/shellsama) — Samarinda Desktop Shell
The central native desktop shell and dock for Samarinda DE, engineered with `florialib`.
- **Integrated Bottom Dock/Panel**: Unified application dock with active task indicators, pinned launchers, workspace switching, and live window thumbnail previews on hover (`shellsama.previewpopup.pas`).
- **Top Panel**: System bar providing workspace indicators, clock, and system tray integration.
- **Application Launcher**: Distraction-free launcher indexing desktop applications from `/usr/share/applications` and local XDG directories.
- **System Tray & Indicators**: Native tray supporting FreeDesktop system tray specifications, volume control, network status, battery level, and power actions.
- **Desktop Surface**: Root canvas managing multi-monitor wallpapers and desktop shortcut items.
- **Integrated Lock Screen & Greeter**: Lockscreen interface and display manager greeter with PAM authentication (`shellsama.lockscreen.pas`, `shellsama.greeter.pas`).

### 3. [`configsama`](https://github.com/kiranaproject/configsama) — Samarinda Control Center & System Settings
The native desktop configuration center for Samarinda DE, constructed using declarative modular FTML pages and `florialib`.
- **Network Management Subsystem**: Dynamic WLAN network scanning, live signal strength indicators, active connection status with IPv4 and gateway inspection, modal connection authentication dialogs, and hardware radio control backed by NetworkManager.
- **Wired Network & Bluetooth Controls**: Ethernet interface configuration and Bluetooth device discovery, pairing, and connection management.
- **Display & Appearance Controls**: RandR multi-monitor configuration, resolution and refresh rate controls, scaling, system-wide theme switching (Dark and Light modes), accent color palettes, and wallpaper gallery.
- **Desktop & Dock Configuration**: Dock placement (Left, Bottom, Right), icon size scaling, auto-hide behaviors, edge margins, and clock format settings.
- **Audio & Power Settings**: Input and output volume levels, audio sinks, sleep timeouts, and battery metrics.

### 4. [`filesama`](https://github.com/kiranaproject/filesama) — Samarinda File Manager
A lightweight native file manager built with declarative FTML, `florialib`, and compiled with Blaise / FPC.
- **Interactive Navigation**: Clickable breadcrumb path bar (`TFtPathBar`) with inline path text editing and directory completion.
- **Sidebar Shortcuts**: Direct access to user home, standard XDG directories (Documents, Downloads, Music, Pictures, Videos), trash, and mounted storage partitions.
- **Multi-View Presentation**: Detailed table listings (name, size, MIME type, modification timestamp) with sortable columns, and icon grid views.
- **Asynchronous File Operations Engine**: Background daemon (`filesama.ops.engine.pas`, `filesama.ops.ipc.pas`) executing copy, move, trash, and delete jobs asynchronously with progress events.
- **Properties & Metadata Inspector**: Multi-tab property dialog calculating recursive folder sizes and displaying POSIX permissions and MIME attributes.
- **Thumbnail Service**: XDG thumbnail standard compliance with background image preview caching.
- **Directory Monitoring**: Real-time filesystem observation via inotify (`filesama.watch.pas`).

### 5. [`consolesama`](https://github.com/kiranaproject/consolesama) — Samarinda Terminal Emulator
A native terminal emulator pairing declarative FTML window chrome with a vector-rendered terminal canvas.
- **Hybrid Architecture**: Menu bar, tab notebook strip, and status bar defined in FTML, while terminal grids render on a native `TFtDrawingArea` vector canvas.
- **VT100 / VT220 / xterm Emulation**: ANSI and SGR formatting (bold, italic, underline, reverse video, 16 ANSI colors, 256 colors, and 24-bit TrueColor RGB), alternate screen buffer support (`vim`, `htop`, `tmux`), and prompt stabilization across buffer reflow.
- **PTY Process Supervision**: POSIX pseudoterminal allocation via `forkpty` with asynchronous I/O and process lifecycle monitoring.
- **Monospace Typography**: Crisp subpixel anti-aliased character glyph rendering via dynamic FreeType loading and HarfBuzz text shaping.
- **Tabbed Sessions**: Multi-tab session management with keyboard shortcuts (`Ctrl+Shift+T`, `Ctrl+Shift+W`), close actions, title text truncation, and tab strip scroll navigation.

### 6. [`notifysama`](https://github.com/kiranaproject/notifysama) — FreeDesktop Notification Daemon
Native notification server implementing the `org.freedesktop.Notifications` v1.2 D-Bus specification.
- **Notification Presentation**: Floating transient cards rendered through `Floria.Toolkit` / FTML with application icons, bold summaries, wrapped body text, progress meters, and interactive action buttons.
- **Stack Coordinator**: Top-right vertical stacking positioned below the panel, with maximum visible card limits and overflow queue scheduling.
- **Zero Idle Overhead**: Event-driven execution responding to D-Bus method invocations with 0% idle CPU usage.

### 7. [`exitsama`](https://github.com/kiranaproject/exitsama) — Session Termination & Power Management Dialog
Interactive session exit dialog providing direct session state transitions.
- **Supported Operations**: Lock Screen, Switch User, Suspend, Log Out, Restart, and Shut Down.
- **Interaction Model**: Configurable countdown timer (default: 60s) with automatic pause upon mouse motion, button hover, tab navigation, or key press. Includes single-key keyboard accelerators.

### 8. [`authsama`](https://github.com/kiranaproject/authsama) — PolicyKit Authentication Agent
A dedicated PolicyKit authentication listener for administrative privilege escalation.
- **Polkit Protocol Integration**: Registers as `org.freedesktop.PolicyKit1.AuthenticationAgent` via dynamic GLib and Polkit library loader bindings.
- **Authentication Dialog**: Modal credential prompt rendered via FTML and `Floria.Toolkit` for password authentication.

### 9. [`sessionsama`](https://github.com/kiranaproject/sessionsama) — Samarinda Session Manager
Session coordinator supervising desktop processes and environment states.
- **Process Supervision**: Launches and monitors essential desktop components (`wmsama`, `shellsama`, `notifysama`, `authsama`), automatically restarting non-responsive or crashed services.
- **XDG Autostart Engine**: Parses `/etc/xdg/autostart` and `~/.config/autostart` `.desktop` files, applying `OnlyShowIn` and `NotShowIn` filters.
- **Graceful Shutdown IPC**: Manages session runtime state and processes logout signals (`sessionsama --logout`).

### 10. [`dmsama`](https://github.com/kiranaproject/dmsama) — Samarinda Display Manager
Display manager daemon governing Xorg server lifecycle and user authentication.
- **Display Server Lifecycle**: Allocates virtual terminals (VTs), spawns Xorg servers, and generates binary `~/.Xauthority` files (`MIT-MAGIC-COOKIE-1`).
- **PAM Integration**: Manages PAM authentication transactions, environment provisioning, and `logind` seat registration.
- **Session Dispatch**: Enumerates sessions in `/usr/share/xsessions`, launches user greeters, drops privileges, and supports direct autologin.

---

## Distribution, System Software & Tooling

### 1. [`bawana`](https://github.com/kiranaproject/bawana) — Kirana System Installer
System installation wizard for deploying the Kirana operating system.
- **Wizard Architecture**: 8-stage setup sequence (Welcome, Location/Timezone, Keyboard, Partitioning, User Configuration, Summary, Live Installation, Completion) built with FTML and ECA.
- **Installation Engine (`TBawanaInstallWorker`)**: Hardware discovery, disk partitioning (ext4, btrfs), squashfs extraction, chroot configuration, locale generation, and bootloader installation. Supports non-destructive dry-run testing.

### 2. [`blaise-updater`](https://github.com/kiranaproject/blaise-updater) — Blaise Compiler Bootstrapper & Updater
A dedicated GUI maintenance utility for the Blaise Compiler toolchain.
- **Pipeline Stages**: Repository sync, seed compiler downloading, multi-stage rolling bootstrap, fixpoint verification, and symlink staging.
- **FTML Interface**: Status indicators, log streaming, and metric reporting cards.

### 3. [`kirana-distro`](https://github.com/kiranaproject/kirana-distro) — Packaging & Live ISO Builder
Coordinator workspace for packaging Kirana components and producing bootable distributions.
- **Debian Packaging**: Scripts for assembling `.deb` binaries via `dpkg-deb` and staging them into a local APT repository for Ubuntu 24.04 (`noble`).
- **Live ISO Generation**: Assembles hybrid BIOS/UEFI Live ISOs (`kirana-24.04-amd64.iso`) using `debootstrap`, `casper`, `Xlibre`, `mksquashfs`, and `xorriso`.
- **Release Automation**: Release engineering script (`scripts/kirana-release.py`) handling version bumps, release branches, and GitHub release artifacts.

### 4. [`desktop-design-philosophy`](https://github.com/kiranaproject/desktop-design-philosophy) — Architectural Specifications
The canonical design and interaction standard governing the Samarinda Desktop Environment.
- **Key Specifications**:
  - **Single Responsibility Principle**: Applications own rectangular client content; the window manager owns framing, corners, and drop shadows.
  - **Server-Side Decorations (SSD)**: Rejection of Client-Side Decorations (CSD) to eliminate visual inconsistencies and border clipping bugs.
  - **Centrally Managed Surfaces**: Popups, dropdowns, and menus render as flat rectangular plates; shadows and corner clipping are applied centrally by the compositor.
  - **Input Safety Invariants**: "Release-Within-Bounds" primary button lifecycle and outer-margin resizing (zero client interference).
  - **Extended Client Area Protocol**: Specification for titlebarless windows with server-managed overlay controls.

### 5. [`kirana_website`](https://github.com/kiranaproject/kirana_website) — Project Presentation Website
Long-form editorial and technical documentation website for the Kirana Project and Samarinda Desktop Environment.

---

## Build System & Technology Stack

- **Compilers**: Object Pascal compiled with [Free Pascal (FPC 3.2+)](https://www.freepascal.org/) and the [Blaise Compiler (0.16.0+)](https://github.com/kiranaproject/blaise-updater).
- **Build System**: All projects are declared and built with [Pasbuild](https://github.com/graemeg/pasbuild) using standard `project.xml` descriptors.
- **Display Server Architecture**: Strictly native Linux **X11/XCB** (`libxcb`, EWMH, ICCCM).
- **License**: Mozilla Public License 2.0 ([MPL-2.0](https://opensource.org/licenses/MPL-2.0)).
