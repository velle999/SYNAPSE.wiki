# Troubleshooting

A catalogue of bugs this project actually hit, kept because **almost all of them
were silent** — the system kept reporting success while doing nothing. Each entry
ends with the generalisable lesson, which is usually more valuable than the fix.

**The meta-lesson: never trust a status command. Go look at the running process.**

---

## Diagnostic reflexes

| Question | Don't ask | Ask |
|---|---|---|
| Is my module the one I just built? | `dkms status` | `modinfo <mod> \| grep vermagic` vs `uname -r` |
| Is this process using the library I built? | the config file | `grep <lib> /proc/<pid>/maps` |
| Is systemd running the unit I edited? | the file you edited | `systemctl show -p FragmentPath <unit>` |
| Is synapd actually on the GPU? | the log line | `grep -c nvidia /proc/$(pidof synapd)/maps` |
| Did my child process inherit a broken signal state? | assume it didn't | `/proc/<pid>/status` → `SigIgn`, `SigBlk` |

---

## Stale DKMS modules survive kernel upgrades

**Symptom:** after a kernel upgrade, `synapse_kmod` fails to load with `ENOEXEC`,
while `dkms status` insists it's installed.

**Cause:** three failures stacked. `dkms.conf` built in `source/` — a symlink to
the shared `/usr/src` tree — so stale `.o` files were reused across kernels. The
rebuild hook trusted `dkms status`, which **only checks that a `.ko` exists**, not
that it matches the running kernel. And `syn-kmod-status` never compiled at all
because its build was suffixed `|| true`.

**Lesson:** `dkms status` is not a health check. Compare vermagic to `uname -r`.
And never let a build step end in `|| true`.

*(Fixed 2026-07-12, `927cd93`, synapse_kmod pkgrel 4.)*

---

## Hand-copied `.so` files in `/usr/lib` shadow the packaged ones

**Symptom:** you rebuild a library, install it, and the running program keeps the
old behaviour. Nothing errors.

**Cause:** a `.so` that was once `cp`'d into `/usr/lib` by hand is owned by **no
package**, so pacman will never remove or replace it — and it silently wins in
the `ld.so` cache over the properly packaged one.

**The tell:** `ldconfig` spam along the lines of `ldconfig: /usr/lib/libfoo.so is
not a symbolic link`.

**Lesson:** check `/proc/<pid>/maps` to see what the process actually mapped, not
the config or the build log. `pacman -Qo /usr/lib/libfoo.so` should always name an
owner; "No package owns" is the bug.

This one was a component of the [synapd GPU](synapd#gpu-offload) saga.

---

## `/etc` systemd units silently shadow `/usr/lib` ones

**Symptom:** you ship hardened unit files in a package, install it, and none of
the hardening takes effect.

**Cause:** a stale copy of the unit in `/etc/systemd/system/` overrides the
packaged one in `/usr/lib/systemd/system/`. systemd is doing exactly what it's
documented to do; the surprise is that you forgot the `/etc` copy existed.

**Lesson:** `systemctl show -p FragmentPath <unit>` tells you which file is
actually in force. Never trust the file you just edited.

*(This bit the SynapseOS daemon-hardening pass: the fixes were committed in
`3b6a03f` but were **not live** until `0420cba` removed the shadowing copies.)*

---

## Inherited signal dispositions — this burned us three times

`SIG_IGN` **and the blocked signal mask** survive `exec()`. A child process
inherits both from whoever spawned it, and it has no idea.

1. **Xwayland self-abort.** synui had `SIGCHLD` set to `SIG_IGN`; that leaked
   into Xwayland, whose `wait4()` then never reaped, and it aborted itself.
2. **Idle-inhibit silently dead for 21 hours.** systemd's `IgnoreSIGPIPE=yes`
   (the default!) meant a `SIGPIPE` that should have killed a dead pipe write
   was ignored instead, and the media idle-inhibit quietly stopped working.
3. **Every app synui spawned was immune to `SIGTERM`.** synui used a `signalfd`
   and left the corresponding signals blocked; the blocked mask was inherited by
   every child, so nothing synui launched could be terminated normally.

**Lesson:** **reset all signal dispositions and unblock the full mask in the
child, between `fork()` and `exec()`.** To check a running process:

```bash
grep -E 'SigIgn|SigBlk' /proc/<pid>/status
```

---

## A 404 during `pacman -S` means partial upgrade, not a bad mirror

**Symptom:** installing a package 404s while fetching one of its *dependencies*.

**Cause:** your local package DB is stale relative to the mirror. The dependency
version your DB wants has already been superseded and deleted from the mirror.
It is not a broken mirror and switching mirrors won't help.

**Fix:** a full `pacman -Syu`. But **check for a kernel / nvidia / dkms bump
first** — if one is in the upgrade set, expect to rebuild DKMS modules and don't
do it five minutes before you need the machine.

---

## `makepkg` will happily package stale code

Two traps, both silent:

1. **Always regenerate the source tarball before `makepkg`.** Most PKGBUILDs here
   `source=("<pkg>-0.1.0.tar.gz")` literally. If you edit source and forget to
   regenerate that tarball, makepkg packages the **old** code and exits 0.
2. **Never `rm -rf src/` inside a component directory.** See
   [Building and Packaging](Building-and-Packaging#the-src-collision-hazard).

---

## Unity games: blank screen at a correct-looking window size

**Symptom:** a Unity game (this was Akane) opens a correctly-sized window that
renders nothing — a black or 1×1 viewport. Looks exactly like a compositor bug.

**Cause:** it wasn't the compositor. Unity persists a screen resolution **index**
(`screenResIndex`), not a resolution. The saved index (30) was out of range for
the selected monitor's 28-mode list, so Unity resolved it to a 1×1 viewport
inside a properly sized window.

**Fix:** delete or fix the game's prefs entry. **Generalises to any Unity game**
that has been moved between monitors with different mode lists.

**Lesson:** a blank window at the right size is a *client* resolution bug far more
often than a compositor bug.

---

## Games open on the wrong monitor / render at the wrong scale

- **Wrong monitor.** Xwayland marked **no primary output**, so SDL fell back to
  connector order and games opened on the portrait HDMI panel. synui now sets a
  primary (`outputs.conf primary=1`, or `Super`+`D` → `p`).
  - *Gotcha:* `SetOutputPrimary` requires `xcb_randr_query_version` to be called
    first, or the X server **silently discards** the request.
  - *Gotcha:* the first fix **deadlocked the compositor at login** — a blocking
    xcb round-trip made from the wl event loop, against a lazily-started Xwayland
    that is itself a client of that loop. **Rule: never block the `wl_event_loop`
    on X.** Fixed with a ready-flag plus a worker thread.
- **Borderless ≠ fullscreen.** Doom KEX's `v_windowmode=1` is *borderless
  windowed* and never sends `_NET_WM_STATE_FULLSCREEN`, so synui tiled it. Use
  `v_windowmode=2`. `Super`+`Shift`+`F` also force-fullscreens a window.
- **1080p on a 1440p panel.** synui now upscales sub-native fullscreen X11
  clients, and `gamescope` ships on the ISO.

---

## Audio: silent TTS, and PipeWire clients killed by the kernel

- **Silent TTS (chibi).** ALSA's `default` device was unrouted — `pipewire-alsa`
  wasn't installed, and HDMI card 0 has no device 0. Worse, the code **ignored
  `aplay`'s exit status**, so the failure was a silent mute rather than an error.
- **PipeWire clients `SIGKILL`ed.** `xdg-desktop-portal` outlived rtkit's
  installation, so it held a cached `RTTimeUSecMax=0`. Clients were granted
  realtime priority with a **zero** time budget, and the kernel duly killed them.
  **Restart the portal after installing rtkit.**

**Lesson:** check the exit status of every external command you shell out to. A
swallowed non-zero status is how a hard failure becomes a silent one.

---

## Root GUI apps do nothing when launched from the menu

**Symptom:** clicking e.g. gparted in the menu produces no window and no error.

**Cause:** two independent missing pieces, both silent from a menu launch:
1. **No polkit authentication agent** running — `pkexec --disable-internal-agent`
   has no way to prompt you.
2. **No `xorg-xhost`** — root can't open the Xwayland display, which is
   cookie-authenticated against your user.

**Lesson:** anything launched from a `.desktop` file has no terminal to print to.
Reproduce it from a shell before concluding it "does nothing".

---

## KDE apps show an empty "Open With" list

**Cause:** no `/etc/xdg/menus/applications.menu` existed, so `ksycoca`'s
application index was empty and Dolphin fell back to the chooser dialog for every
file. synui now ships the file.

**Gotcha:** a `--` inside an XML comment makes the whole menu file fail **with no
error message**.

---

## The fix is committed, the pkgrel is bumped, and nothing changed

**Symptom:** you fixed it, you committed it, you bumped `pkgrel`, and the bug is
still there.

**Cause:** none of those three things installs anything. A commit ships nothing.
A `pkgrel` bump ships nothing. Only `makepkg` + `pacman -U` puts code on the
machine, and the *source tarball* has to be regenerated in between or makepkg
packages the old code and exits 0.

**Verify the package, not the commit:**

```bash
pacman -Q synui                     # is the pkgrel you built actually installed?
pacman -Qo /usr/bin/synui-sound     # does the file belong to that package?
strings /usr/bin/synui | grep …     # or just run the binary and look
```

For synui specifically, `makepkg` now **refuses to build if the tarball is older
than `src/`** — run `./mktarball.sh` first. And **never `rm -rf src/`** inside a
component directory; see
[the src collision hazard](Building-and-Packaging#the-src-collision-hazard).

**Lesson:** the question is never "did I fix it", it is "is the fixed thing the
thing that is running".

---

## A sound theme that silences the whole desktop

**Symptom:** every event sound is switched on, the volume is up, and the desktop
is completely silent.

**Cause:** the selected theme was `alsa`. `/usr/share/sounds/alsa` is nine
channel-test `.wav` files dropped there by `alsa-utils` — no `index.theme`, no
`stereo/`, **not one XDG sample id**. The picker offered it because it listed any
directory under `share/sounds`, and selecting it means every lookup misses.

**Why it stayed hidden:** libcanberra answering "no such sample" is
indistinguishable from a broken toggle. The switches all said `on`, and they
were.

**Fix:** a theme is now `index.theme` **or** `stereo/` **or** `mono/`, and
anything else is both filtered out *and* named:

```
  theme            alsa  <-- NOT a sound theme, nothing will play
```

**Lesson:** when you tighten a validity check, **handle the people already
sitting on the invalid value**. Filtering fixes new choices and abandons existing
ones. See [Sound Themes](Sound-Themes#usrsharesoundsalsa-is-a-ghost-theme).

---

## A nested synui re-themes the live desktop

**Symptom:** you start a nested headless synui for testing with a scratch
`XDG_CONFIG_HOME`, and your *real* desktop changes theme.

**Cause:** `synui-apply-theme` hardcodes `$HOME`. It does not consult
`XDG_CONFIG_HOME`, and it reaches GTK and KDE through the **session bus**, so
even a faked `$HOME` does not contain it — `gsettings` talks to dconf over D-Bus
and rewrites your real settings regardless.

**Fix:** stub `synui-apply-theme` (and `gsettings`, `kwriteconfig5/6`) as no-ops
early on `PATH` before launching anything nested.

**Related:** `SYNUI_SOCKET` beats `WAYLAND_DISPLAY`. If it is set in your
environment, `synctl` talks to whatever it names — which is usually the live
compositor. **Confirm `synctl outputs` says `HEADLESS-1` before trusting any
result from a nested rig**, and dispatch actions with care: `synctl dispatch
start_menu` aimed at the wrong socket opens the menu on the live desktop.

**And never drive a test session with uinput.** uinput events go to the real
seat — synthetic clicks meant for a nested compositor landed in a live browser.
Use `wtype`, which is the virtual-keyboard *protocol* and cannot reach another
seat.

---

## quickshell: the entire bar is dead, and the only error is on tty1

**Symptom:** the tray (or the whole bar) silently does nothing. Nothing in the
journal.

**Two causes, both silent from a normal session:**

1. **No `pragma UseQApplication`.** Without it, menus and the system tray do not
   work at all — and the error goes to the compositor's stderr, which is **tty1,
   not the journal**. When debugging anything synui spawns, look at tty1.
2. **A `parent` property on a `PopupWindow`** breaks it.

**Also:** `qmltestrunner` on `PATH` is the **Qt5** one. It fails with **zero
output** against Qt6 QML. Use `/usr/lib/qt6/bin/qmltestrunner`, and run it under
a pty or you get nothing either way.

**Lesson:** when a GUI component fails with no message, the message exists — you
are not looking at the stream it went to.

---

## Nerd Font glyphs silently become the empty string

**Symptom:** a bar module renders a bare percentage with no icon. An icon-only
module (Bluetooth) **collapses to zero width and vanishes entirely**.

**Cause:** Nerd Font icons are private-use-area codepoints, and they do not
survive being written as literal characters through every transport that touches
a source file. Two rounds of modules shipped with the glyph reduced to `""`.

**Fix:** every glyph is a `\u` escape (plain ASCII, survives anything), held in
one `Icons.qml`. Verified **mechanically, not by eye** — all 20 codepoints
checked to exist in the font with `fc-query --format %{charset}`, and each
checked byte-for-byte against the old waybar config.

**Gotcha:** U+F0200 is outside the BMP, so QML needs the surrogate pair.

---

## systemd has no inline comments

A trailing `# comment` on a systemd directive **parses into the value**. The
directive is not commented — it is silently wrong. There is no warning.

Related, and the same shape: **never order a service `Before=` a `.socket` it
depends on** — that is a boot-time ordering cycle, and systemd resolves a cycle
by dropping a job, which means something you asked for simply does not run.

---

## Shell traps that made a good fix look broken

- **`pkill -f wayland-1` kills the running shell command itself** (the pattern
  matches the shell's own argv), exit 144 — and the rest of a compound command
  silently never runs. That is how a `cp` restoring a config file got skipped and
  a perfectly good config knob read as broken. **Kill by PID.**
- **`SIGHUP` is not a clean A/B.** Reloading config in place left other state
  moving between two screenshots, so a whole-image pixel diff was worthless.
  Restart per arm.
- **A corrupt tail passes a prefix check.** Verifying a USB write by comparing
  the first N MB proves nothing about the rest — `cmp -n` the full length, or
  compare the stick's own package list.
