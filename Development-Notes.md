# Development Notes

Engineering lessons from building SynapseOS, kept because **almost all of them
were silent failures** — something kept reporting success while doing nothing.
Each entry ends with the generalisable rule.

This page is for people working *on* the system. If something is broken on a
machine you are *using*, start at [Troubleshooting](Troubleshooting).

**The meta-rule: never trust a status command. Go and look at the running
process.**

---

## Diagnostic reflexes

| Question | Don't ask | Ask |
|---|---|---|
| Is my module the one I just built? | `dkms status` | `modinfo <mod> \| grep vermagic` vs `uname -r` |
| Is this process using the library I built? | the config file | `grep <lib> /proc/<pid>/maps` |
| Is systemd running the unit I edited? | the file you edited | `systemctl show -p FragmentPath <unit>` |
| Is the daemon on the GPU? | the log line | `grep -c nvidia /proc/$(pidof synapd)/maps` |
| Did my child inherit a broken signal state? | assume it didn't | `/proc/<pid>/status` → `SigIgn`, `SigBlk` |
| Did my fix ship? | the commit | `pacman -Q <pkg>`, then run the binary |

---

## A commit is not a release, and a `pkgrel` bump is not an install

The most expensive class of wasted time in this project: fixing something,
committing it, bumping `pkgrel`, and testing against the *old* binary.

None of those three steps puts code on a machine. Only `makepkg` + `pacman -U`
does — and the **source tarball has to be regenerated in between**, because most
PKGBUILDs here consume a tarball rather than your working tree. Forget that and
`makepkg` packages the old code and exits 0.

```bash
pacman -Q synui                 # is the pkgrel you built the one installed?
pacman -Qo /usr/bin/synui-sound # does this file belong to that package?
```

synui's PKGBUILD now **refuses to build if the tarball is older than `src/`** —
run `./mktarball.sh` first. And never `rm -rf src/` inside a component directory;
see [the src collision hazard](Building-and-Packaging#the-src-collision-hazard).

**Rule:** the question is never "did I fix it", it is "is the fixed thing the
thing that is running".

---

## Stale DKMS modules survive kernel upgrades

**Symptom:** after a kernel upgrade the module fails to load with `ENOEXEC`,
while `dkms status` insists it is installed.

**Cause:** three failures stacked. `dkms.conf` built in `source/` — a symlink to
the shared `/usr/src` tree — so stale `.o` files were reused across kernels. The
rebuild hook trusted `dkms status`, which **only checks that a `.ko` exists**,
not that it matches the running kernel. And the status helper never compiled at
all, because its build step ended in `|| true`.

**Rule:** `dkms status` is not a health check — compare vermagic to `uname -r`.
And never let a build step end in `|| true`.

---

## Hand-copied `.so` files shadow the packaged ones

**Symptom:** you rebuild a library, install it, and the running program keeps the
old behaviour. Nothing errors.

**Cause:** a `.so` that was once `cp`'d into `/usr/lib` by hand is owned by **no
package**, so pacman will never remove or replace it — and it silently wins in
the `ld.so` cache over the properly packaged one.

**The tell:** `ldconfig` complaining that `/usr/lib/libfoo.so` is not a symbolic
link.

**Rule:** check `/proc/<pid>/maps` for what the process actually mapped.
`pacman -Qo` on a library should always name an owner; "No package owns" is the
bug.

> There is no pacman hook running `ldconfig` for arbitrary paths — packaged
> libraries belong in `/usr/lib`, not somewhere under `/opt` that nothing
> searches.

---

## `/etc` units silently shadow `/usr/lib` ones

**Symptom:** you ship hardened unit files in a package, install it, and none of
the hardening takes effect.

**Cause:** a stale copy in `/etc/systemd/system/` overrides the packaged unit.
systemd is doing exactly what it documents; the surprise is that you forgot the
`/etc` copy existed.

**Rule:** `systemctl show -p FragmentPath <unit>` tells you which file is in
force. Never trust the file you just edited.

### Two more systemd traps

- **There are no inline comments.** A trailing `# comment` on a directive parses
  *into the value*. The directive is not commented out — it is silently wrong,
  with no warning.
- **Never order a service `Before=` a `.socket` it depends on.** That is an
  ordering cycle, and systemd resolves a cycle by dropping a job — so something
  you asked for simply never runs.
- **Hardening can silently break the thing being hardened.**
  `ProtectControlGroups` defeats cgroup-based containment while leaving the
  service looking healthy.

---

## Inherited signal dispositions — this burned us three times

`SIG_IGN` **and the blocked signal mask** survive `exec()`. A child inherits both
from whoever spawned it and has no idea.

1. **Xwayland aborted itself.** The compositor had `SIGCHLD` set to `SIG_IGN`;
   that leaked into Xwayland, whose `wait4()` then never reaped.
2. **An idle-inhibit died quietly for 21 hours.** systemd's `IgnoreSIGPIPE=yes`
   (the default) meant a `SIGPIPE` that should have killed a dead pipe write was
   ignored instead.
3. **Every app the compositor spawned was immune to `SIGTERM`**, because the
   `signalfd` blocked mask was inherited by every child.

**Rule:** reset all signal dispositions and unblock the full mask in the child,
between `fork()` and `exec()`.

```bash
grep -E 'SigIgn|SigBlk' /proc/<pid>/status
```

---

## Check the exit status of everything you shell out to

A swallowed non-zero status is how a hard failure becomes a silent one. Two
instances: a text-to-speech path ignored `aplay`'s status, so a broken audio
route was a silent mute rather than an error; and a build step suffixed
`|| true` never compiled at all.

---

## Tighten a check and you must handle the existing invalid values

When the sound-theme picker learned that a directory needs `index.theme`,
`stereo/` or `mono/` to be a theme, filtering alone would have left anyone
already sitting on an invalid selection silent and none the wiser.

So the invalid value is also **named**, in the CLI and in the panel:

```
  theme            alsa  <-- NOT a sound theme, nothing will play
```

**Rule:** a filter fixes new choices and abandons existing ones. Report the state
you are now rejecting.

---

## One flat namespace means every key must be distinct

A state file had `volume` as both the master level and an event name. Reading the
level picked up the event's line (`off`) and silenced everything.

The fix renamed the event, and the per-event sample override is keyed
`<event>_sound` and matched by **building the exact key**, never by prefix — an
event added later whose name extends another's would otherwise steal its line.

---

## Duplicate keybinds are not conflicts, they are deletions

`handle_keybinding` takes the **first** match, so a second bind on a combo is not
something anyone notices — it is the older feature silently going dead. The
compositor now logs `DUPLICATE default bind` at startup, because one such
collision only turned up when the table happened to get grepped.

---

## Two copies of everything

Several things exist in more than one place and drift silently. The full list is
in [Building and Packaging](Building-and-Packaging#two-copies-of-everything); the
worst offender is worth repeating:

`create_source_tarball` existed in **two** collectors, and every fix to it landed
in one and not the other — **four times out of four**. Both now delegate to the
component's own `<pkg>/mktarball.sh`. When a package needs particular files,
write it a `mktarball.sh` rather than teaching two collectors about it.

---

## Compositor errors do not go to the journal

Anything the compositor prints — and anything it spawns that fails — lands on
**tty1**, not in `journalctl`. A GUI component failing with "no message" almost
always means the message went to a stream you aren't reading.

Two that cost time this way: a QML shell missing `pragma UseQApplication` (which
kills menus and the system tray entirely), and Nerd Font glyphs silently reducing
to the empty string, which made an icon-only bar module collapse to zero width
and vanish. The glyph fix was to store every icon as a `\u` escape and verify the
codepoints **mechanically** — `fc-query --format %{charset}` against the font —
rather than by eye.

---

## A running process is not a working one

A helper daemon can hold every resource it needs, report healthy, and paint
nothing. The wallpaper renderer did exactly that after a suspend: still running,
**0% CPU, blocked in `poll()` forever**, because it had lost its Wayland surfaces
and had no code path that rebuilds one. Its output-removal handler was a literal
`// todo`, and the only caller of its surface setup ran once at init.

Two lessons, both general:

- **When a client cannot recover its own state, restart it — from the event you
  actually have.** synui re-runs the control script on logind's
  `PrepareForSleep(false)` *and* on an output arriving after one was lost,
  coalesced into one delayed timer. Both triggers are armed because it was never
  proven which one fires; a delay is also required, since the restore path drops
  any saved entry naming an output the compositor can't currently see, and firing
  mid-reprobe would persist a partial layout.
- **`ps %cpu` is a lifetime average.** It read 20% for a process that had done
  nothing for hours. Sample `/proc/PID/stat` fields 14+15 over a few seconds, or
  `top -b -n2`. When `strace` is blocked by `kernel.yama.ptrace_scope`,
  `/proc/PID/task/*/wchan` still works unprivileged and names the exact sleep.

And when the evidence lives in a log the fix truncates on restart (`>"$LOG"`),
**copy it before running the fix.** That one was lost.

---

## An `flock` belongs to the open file description, not the fd

A control script serialised itself with `flock -w 30` on fd 9 and then launched a
**daemon**, which inherited that fd. The lock therefore lived as long as the
daemon did: every later invocation sat out the full 30-second timeout, printed
its "continuing anyway" warning, and then ran unserialised — the exact race the
lock existed to prevent, now with a 30-second stall attached.

Close the lock fd explicitly in anything long-lived you spawn (`9>&-`).
Short-lived children that finish while you still hold the lock are harmless.

---

## Testing the compositor without a real seat

The nested-headless rig is how most rendering work gets verified. Four rules that
are not optional:

1. **scenefx's `fx_renderer` ignores `WLR_RENDERER`** — it is GLES2-only.
   `WLR_RENDERER_FORCE_SOFTWARE=1` **plus** `WLR_RENDERER_ALLOW_SOFTWARE=1` is
   the only headless path, and the only one `grim` can capture from.
2. **Stub `synui-apply-theme` on `PATH` first.** It hardcodes `$HOME`, so a
   nested session with a scratch `XDG_CONFIG_HOME` will still re-theme the live
   desktop. `gsettings` is worse: it reaches dconf over the **session bus**, so
   even a faked `$HOME` does not contain it. Stub `gsettings` and
   `kwriteconfig5/6` too.
3. **Confirm which compositor you are talking to.** A nested instance takes the
   next free Wayland name, and `SYNUI_SOCKET` beats `WAYLAND_DISPLAY` — check
   that `synctl outputs` reports the headless output before trusting a result, or
   a dispatched action opens a panel on the live desktop.
4. **Drive it with `wtype`, never uinput.** uinput events go to the real seat.

**`wtype` gives a false negative against Qt/quickshell clients** — they need a
real keypress, so zero key events in a headless `wtype` test proves nothing about
a QML panel.

### Shell traps that made good fixes look broken

- **`pkill -f <pattern>` kills the shell that ran it** when the pattern matches
  its own argv (exit 144), and the rest of a compound command silently never
  runs. That is how a `cp` restoring a config got skipped, making a working
  config knob read as broken. **Kill by PID.**
- **`SIGHUP` is not a clean A/B.** Reloading config in place leaves other state
  moving between screenshots, so a whole-image pixel diff is worthless. Restart
  per arm and compare only the region you care about.
- **A corrupt tail passes a prefix check.** Verifying a USB write by comparing
  the first N MB proves nothing about the rest — `cmp -n` the full length, or
  compare the written medium's own package list.
- **Unmounting a loop device is not detaching it.** Set `Loop.Autoclear` or
  detach explicitly.

---

See also: [Building and Packaging](Building-and-Packaging),
[Cutting an ISO Release](Cutting-an-ISO-Release), [synui](synui),
[Troubleshooting](Troubleshooting).
