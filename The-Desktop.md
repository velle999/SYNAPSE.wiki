# The Desktop

The bar, the desktop widgets, the desktop icons and the theme manager. All of it
is drawn by SynapseOS itself — **waybar is gone**, replaced by a native
[quickshell](https://quickshell.org/) bar in synui pkgrel 154.

For the compositing side (glass, blur, shadows, CRT filters) see
[Window Effects](Window-Effects).

---

## The bar

One bar per monitor, live across hotplug (`Variants` over `Quickshell.screens`).
Modules, left to right: workspaces, window title, media, then on the right
tray · network · bluetooth · volume · CPU · memory · battery · game mode · clock.

| Do this | Get that |
|---|---|
| Tap `Super`, or click the ◢ SYNAPSE badge | Start menu |
| Right-click the bar | Bar settings — position, auto-hide, per monitor |
| Click the clock | Calendar |
| Click volume / network / bluetooth | The relevant panel |
| **Right-click volume** | **Mixer** — per-device and per-application levels |

Settings are **per monitor**. Auto-hide reveals on a dwell at the screen edge,
not instantly, so crossing the edge on the way somewhere else does not flap it
open.

### Two shells: `synapse` and `antiquity`

SynapseOS ships **two complete bars**, and `bar_shell` picks between them —
either in `~/.config/synui/synuirc` or from **Control panel ▸ Desktop ▸ Bar
shell**.

| `bar_shell` | What you get |
|---|---|
| `synapse` *(default)* | Everything described above — start menu, tray, mixer, widgets |
| `antiquity` | A radial taskbar, a sidebar, and a tarot-card power menu |

**Antiquity is a port of [linux-antiquity](https://github.com/diinki/linux-antiquity)
by [diinki](https://github.com/diinki)** — her design, her QML, and the three
wallpapers the theme was built around. It is redistributed here under the MIT
licence she released it under (© 2026 diinki), with her notice kept intact in
the tree as `LICENSE.antiquity`. She publishes the wallpapers separately too, in
[diinki/wallpapers](https://github.com/diinki/wallpapers), under the name
*Celestial Antiquity*.

The two trees are independent by design — no shared QML. They disagree about
nearly every visual decision, and a common base would only be a third thing to
keep working.

> **Changing `bar_shell` does nothing until the bar restarts**, i.e. the next
> login. synui parses the key so there is one spelling of it and so the control
> panel can persist it, but the compositor does not start the bar — `synui-bar`
> reads the setting for itself.

Antiquity keeps its settings in `~/.config/synui/antiquity/`, not beside the
shell: the shell itself lives under `/usr/share`, which you cannot write to.

Fonts bundled with it are documented in `quickshell-antiquity/FONTS.md`, which
exists partly to satisfy a licence: **Boska, Recia and Quilon are © [Indian Type
Foundry](https://www.indiantypefoundry.com/)**, and their embedded terms require
naming the faces and crediting ITF's ownership wherever they are used. Three of
the nine fonts upstream bundles were not redistributable and were removed rather
than shipped.

### Why waybar was replaced

`menu.c` — synui's in-compositor start menu — existed for one reason: **waybar's
GTK was never handed keyboard focus**, so a menu drawn by the bar could not be
arrow-navigated. That turned out to be a GTK/waybar limitation, not a layer-shell
or synui one.

Verified end to end before committing to the port: a
`PanelWindow { focusable: true }` with `WlrKeyboardFocus.Exclusive` received
**20 real key events** and arrow-navigated its list on a live session. So a QML
start menu was viable, and the start button, menu and everything else moved into
the bar. `menu.c` was moved in and then deleted (pkgrel 163).

Of the 14 Wayland protocols quickshell's module uses, synui advertises 12 —
checked with `wayland-info`, not by reading code. The two missing are
`zwp_keyboard_shortcuts_inhibit_manager_v1` (so `ShortcutInhibitor` is unusable)
and `ext_image_copy_capture_manager_v1` (screencopy v3 covers it).

### The mixer

Right-clicking the volume module opens a **native mixer** (synui pkgrel 197) —
output and input devices with a `(•)` radio that sets the default, then
per-application playback streams, then capture streams when there are any.

It is drawn by the bar itself rather than launching `pavucontrol`, which is not
installed. That is the actual history: the tooltip advertised "right-click for
mixer" while the handler ran a command that did not exist, so the right-click
did nothing, silently. The fix was to write the mixer, not to add the dependency.

> **quickshell's `Pipewire.nodes` is empty until something tracks an object** —
> the service does not open its connection until a first consumer asks. And an
> untracked node reports its name and type but an **empty `properties` map** with
> placeholder volumes, so the panel tracks its whole node set continuously
> instead of on open; otherwise every slider draws at 100% for a frame and snaps.

### Theming is live

`synui-apply-theme` writes `~/.config/synui/theme.json`, and `Theme.qml` reads it
with `FileView { watchChanges: true }`. A theme switch repaints the running bar
with **no restart** — verified by rewriting the palette under a live process.

> **QML `color` cannot parse CSS `rgba()`** — only `#RRGGBB` and SVG names. The
> bar therefore can never just read the generated waybar CSS; it would fall back
> silently and look fixed while doing nothing. The JSON carries `[r,g,b]` triples
> plus a **separate alpha**, which is why the theme script keeps `bar_base` and
> `bar_alpha` apart instead of pre-baking `rgba()` strings.

Written temp + `rename()`: `watchChanges` fires on a partial write otherwise, and
the bar repaints from half a palette.

State colours (green = charging, red = dying battery) are deliberately **not**
themed — they only switch on light/dark, because the pastels are unreadable on a
pale bar.

---

## Desktop widgets

Four optional widgets: an audio **visualiser**, a **system monitor**, a **big
clock**, and a **quick-launch** strip. They sit on the `Bottom` layer — wallpaper
under them, any window over them.

**All off by default**, and `~/.config/synui/widgets.state` does not exist until
one is switched on. Decoration must not appear on an upgrade nobody asked for.

### Turning them on

`Super`+`Shift`+`A` opens the **widget manager** — one row per widget. `Space`
from any row is a group flip: **all off if any is on**, so one key is always a
reliable "clear the desktop".

From the command line:

```
synui-widgets                     show the current state
synui-widgets sysmon on           turn one on
synui-widgets visualizer toggle   flip one
synui-widgets all off             turn everything off
synui-widgets toggle              group flip (all off if any is on, else all on)
```

Widgets: `visualizer` `sysmon` `clock` `launcher`.

The visualiser needs **cava** (an optdepend); without it the widget stays dark
however the state file is set.

### How the toggle works

`synui-widgets` is the **single writer** of `widgets.state`, and `WidgetState.qml`
watches that file with `FileView.watchChanges` — so a toggle repaints the desktop
live, with **no restart and no IPC**. The keybind, the manager panel and the
control panel row all *run the command* rather than writing the file themselves:
one format, one bug surface. Written temp + rename, because the bar is watching.

### Traps worth knowing

**Every widget needs `mask: Region {}`.** Without it a widget is an invisible
rectangle that eats every click over it — for the visualiser, a full-width strip
along the bottom of the screen. **QuickLaunch is the deliberate exception**
(it has things to click), and the price is that the desktop right-click menu is
unreachable underneath it.

**The visualiser needs cava because quickshell's PipeWire exposes a single
`peak`** — no spectrum, no FFT. cava's config is written at spawn into
`$XDG_RUNTIME_DIR/synui-cava.conf` rather than installed, so it works identically
from the packaged tree or a user copy. It repaints at 60fps for as long as it is
visible (cava emits zeros in silence, not nothing), so cava is stopped when the
widget hides.

**Widgets defer instead of duplicating.** QuickLaunch's app-menu and wallpaper
rows run `synctl dispatch menu` / `synctl dispatch wallpaper` — the exact keybind
actions, so they cannot drift. BigClock is driven by `synui-clock`, for the same
reason the bar's clock is: formatting a date in QML would strand the Date & Time
panel's toggles.

**Primary output only**, re-probed on `Quickshell.onScreensChanged` — but still
instantiated per screen, so unplugging the primary cannot strand a widget.

---

## Desktop icons

Off by default. `desktop_icons = on` in `synuirc`, or the tick in the desktop
right-click menu (which persists across sessions).

- **Drag to place.** A placement is stored as `pin_x`/`pin_y` and survives the
  session.
- **Arrange** by name, type, size or date from the right-click menu.

> **The bar reserves its strip *after* startup.** Icon layout pass 1 therefore
> saw the whole output and packed icons under where the bar was about to be. The
> layout re-runs once the exclusive zone lands.

Dropping a file onto the desktop from a file manager works, and it is a move
within your own session or a copy from another application — never a silent
delete of somebody else's data.

---

## The file manager

A folder opens in **Files** (`synfiles`), SynapseOS's own — tabs, a split view,
thumbnails from the shared cache, search, the XDG trash, undo of anything that
changed files, and a properties pane that reports image and video resolution.
It replaced Dolphin as the default in August 2026; Dolphin stays installed and
is one command away.

Both file managers read the same `kio/servicemenus`, so the Extract / Crop /
Mount ISO / Run with Wine / **Set as Wallpaper** entries `synui` installs appear
in either one. A helper written once shows up in both.

Its own page: **[Files](Files)**.

---

## Themes

`Super`+`T` opens the theme manager. Themes are a full palette applied across the
stack — synui's own chrome, the bar, GTK, Qt/KDE, `foot`, and Firefox — by
`synui-apply-theme`.

Ships with SYNAPSE, Dark, XP and 95 plus six riced themes (gruvbox and friends,
including a bubblegum pink). The 95 theme uses `SYN_CHROME_BEVEL` chrome, which
returns a shadow of 0 — a Win95 window legitimately has no drop shadow.

`Super`+`W` is the **wallpaper picker**: built-in Synapse (static) and Matrix
(animated GLES2 rain), a browser for `~/Pictures`, per-monitor scoping on `Tab`,
and Steam Workshop wallpapers when that package is installed — all of it on its
own page, **[Wallpapers](Wallpapers)**.

> **`synui-apply-theme` hardcodes `$HOME`.** A nested test compositor started
> with a scratch `XDG_CONFIG_HOME` will still re-theme the **live** desktop, so
> stub it on `PATH` before any nested-session testing. See
> [Development Notes](Development-Notes#testing-the-compositor-without-a-real-seat).

---

## Layouts

`Super`+`Tab` cycles the **current desktop** through seven layouts, in this
order, and a toast names the one you land on:

**tiling → floating → monocle → AI → niri → spiral → cascade →** back to tiling

**niri** is scrollable tiling: one endless horizontal strip of columns per
desktop and monitor, scrolled so the focused column is on screen. A new window
does not shrink the others — the strip just gets longer. `Super`+`,` pulls the
focused window into the column on its left and `Super`+`.` pushes it back out
into a column of its own; `Super`+`H` / `Super`+`Shift`+`L` set a column's
width, the same keys that size the master area on tiling.

Each of the nine desktops has its own layout, so you can keep one tiled and
another floating — **and the choice survives a restart.** It is written the
moment you change it and read back at startup, per desktop.

`Super`+`Shift`+`T` (**retile**) jumps straight back to tiling from anywhere,
which is usually what you want instead of pressing `Super`+`Tab` three more
times.

It is also in the **control panel** (`Super`+`C` ▸ Desktop ▸ **Layout**), which
is the easier way in if you have not memorised the key. The row reads the
current layout and which desktop it belongs to — `tiling · desktop 1` — and
Enter cycles it exactly as `Super`+`Tab` does.

| Layout | What it does |
|---|---|
| **Tiling** | Master/stack. The first window takes the left 60%, the rest share the right. `Super`+`H` / `Super`+`Shift`+`L` move the split. |
| **Floating** | Nothing is placed for you — windows go where you put them. |
| **Monocle** | One window at a time per monitor, filling the screen. See below. |
| **AI** | Asks `synapd` where the windows should go, based on what they are. Falls back to tiling if the AI is unavailable. |
| **niri** | Scrollable tiling: an endless horizontal strip of columns, scrolled to the focused one. A new window lengthens the strip instead of shrinking the others. See below. |
| **Spiral** | Fibonacci tiling. Each window takes half of what is left, the cut alternating and the side rotating clockwise, so the windows wind inward. Past three windows it trades area for **shape**: master-stack's slots get shorter without getting narrower, the spiral's stay roughly between 1:1 and 2:1. Its smallest window is smaller, not bigger — pick it when you want windows you can use, not when you want the last one to be roomy. |
| **Cascade** | Overlapping cards, each offset down-and-right so every titlebar stays reachable, dealt into several piles rather than one long slide off the desk. The only layout whose windows overlap on purpose. `Super`+`Shift`+`Y` goes straight there. |

Floating, maximized and fullscreen windows sit outside all of this — every
layout skips them. That is worth knowing because dragging a window to move it,
snapping it to a screen edge and maximizing it *all* mark a window floating, so
a tiling desktop can quietly end up with nothing left to tile. `Super`+`F`
clears one window; retile clears the lot.

### Monocle

Monocle shows you **one window per monitor** and hides that monitor's others.
The one you see is the one with focus, so on a three-monitor desk you get three
windows, one filling each screen — not one window and two blank screens.

- **Change which one with the normal focus keys.** `Alt`+`Tab` (most recently
  used), `Super`+`J` / `Super`+`K` (stacking order), or clicking the window in
  the dock. There is no separate monocle-only switcher.
- **Floating windows are exempt** — they stay visible, on top, at their own
  size. So `Super`+`F` is how you get a second thing on screen: float the
  dialog, the video or the terminal you want to keep an eye on, and it sits
  over the full-screen window instead of replacing it.
- **It is not fullscreen.** The bar, the dock and any panels keep their space,
  and windows keep their titlebars. For real fullscreen use
  `Super`+`Shift`+`F`.
- **Minimized windows are skipped** and never become the shown one.
- Monocle is one of the two layouts (with floating) that still honours
  **remembered per-app geometry** — see below. Tiling, niri and AI ignore it,
  because they place windows themselves.

### niri

Scrollable tiling. Instead of dividing the screen up, it lays your windows out
in **one endless horizontal strip of columns** — per desktop *and* per monitor —
and scrolls the strip so the focused column is on screen.

The point is what happens when you open something: **a new window does not
shrink the others.** It gets a fresh column beside the one you were in and the
strip simply gets longer, so a column is the same width whether you have two
windows or ten. On tiling, every new window takes space off the stack.

- **`Super`+`,` pulls the focused window into the column on its left**, and
  **`Super`+`.` pushes it back out** into a column of its own. Those two are
  the only moves that are not just walking along the strip, and they are what
  columns are for — stack a terminal under an editor, then pull them apart.
- **`Super`+`Shift`+`J` / `Super`+`Shift`+`K` walk the strip**; the normal focus
  keys move the focus and the strip scrolls to follow.
- **`Super`+`H` / `Super`+`Shift`+`L` set the focused column's width** — the
  same keys that move the master split on tiling.
- **You never see half a column.** A column that does not fit entirely on the
  monitor is not drawn at all, rather than being cut off at the edge. On a
  multi-monitor desk a partially drawn column would spill onto the screen next
  door, so it waits until the strip scrolls it fully into view.
- Like tiling and AI, niri places windows itself, so it **ignores remembered
  per-app geometry**.

---

## Animations

Two things animate, and each is its own setting — in the control panel under
**Windows ▸ Animation**, or in `synuirc`.

| Setting | Values | Default |
|---|---|---|
| `anim_window` | `off`, `fade`, `rise` (fades **and** glides up into place) | `fade` |
| `anim_window_ms` | 0–1000 ms; `0` is off. Also times the niri strip slide | 140 |
| `anim_rise_px` | how far a rising window travels | 24 |
| `anim_workspace` | `off`, `fade` (cross-fade), `slide` | `fade` |
| `anim_workspace_ms` | 0–1000 ms; a slide wants longer than a fade | 140 |
| `anim_curve` | `ease-out`, `linear`, `ease-in-out`, `ease-in` — shared by both | `ease-out` |

**Slide** sends both desks off in the direction you switched: going to a
higher-numbered desktop sends the old one off to the left, the way a pager
reads. The windows keep full opacity while they go — they are leaving, not
dissolving.

The curve is deliberately shared rather than per-event. Two easings on one
desktop read as two different desktops, and the niri strip slide is on it too.

> **A window *closing* is never animated**, and cannot be here: the client's
> buffer is gone the moment it unmaps, so there is nothing left to fade. Nothing
> resizes a window to animate it either — that would re-configure the client
> every frame — so what moves, moves at a fixed size.

`animation_ms` still works and sets both lengths at once; it is what these two
replaced.

## Per-app window geometry

`remember_geometry = on` reopens a floating window at the box it had last time,
per application.

Two bugs are baked into the current design as guard rails:

1. The geometry table was **written but never read** for two pkgrels — the
   persist path looked complete from the writing side alone.
2. The restore then asked the **new view** whether it was floating, and a view
   that has just mapped is not floating yet, so nothing ever restored. The
   floating state is persisted alongside the box (`floating=`) for exactly this
   reason.

---

See also: [Wallpapers](Wallpapers), [Window Effects](Window-Effects),
[Sound Themes](Sound-Themes), [Cursor Themes](Cursor-Themes), [synui](synui),
[Keybindings](Keybindings).
