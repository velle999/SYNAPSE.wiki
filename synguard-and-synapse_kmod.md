# synguard and synapse_kmod

The security half of the system. **`synapse_kmod`** is a DKMS kernel module that
kprobes syscalls and exports telemetry and AI scheduling hints through sysfs.
**`synguard`** is the userspace monitor: it classifies those events, scores
threats, and publishes verdicts on a feed that `synui` subscribes to live.

```bash
lsmod | grep synapse_kmod
cat /sys/kernel/synapse/status
systemctl status synguard
```

sysfs surface: `/sys/kernel/synapse/` — `syscall_log`, `ai_hints`, `stats`,
`status`, `config`, `version`.

---

## Detection

- **Path / argument rules** on syscalls.
- **Keylogger detection** — alerts on `/dev/input` access.
- **Worm / trojan detection** — a `connect()` probe recording destination IP:port,
  a `netwatch` per-PID fan-out alert (**≥20 distinct hosts in 10s**), persistence-
  write rules, and an `AF_UNIX` filter on `socket()`.
- **Escalation rules** for exec out of `/proc` and `/dev` (softened from *deny* to
  *escalate*, with `/proc/self/exe` explicitly allowed).

`chibi` has a read-only **sentinel aspect** that watches the same feed.

---

## Enforcement — the two paths, and why they are not equivalent

There are two entirely different things `synguard` can do about a rule match, and
the difference decides whether anything was actually prevented.

| | **post-hoc kill** | **in-kernel gate** |
|---|---|---|
| Mechanism | kprobe sees the syscall, daemon sends `SIGKILL` | BPF-LSM `file_open` hook returns `-EPERM` |
| Timing | after the fact | before the file is opened |
| Prevents the access? | **no** — it punishes it afterwards | **yes** |
| Needs | nothing | `--bpf-enforce`, and a kernel with the BPF LSM active |

```bash
synguard --mode enforce --bpf-enforce
```

**Mode is separate from the gate.** `--mode` decides whether a DENY verdict does
anything at all; `--bpf-enforce` decides *how*:

| Mode | Meaning |
|---|---|
| `audit` | log only, never block — **the default, deliberately** |
| `enforce` | act on DENY verdicts |
| `learning` | build a baseline profile, flag anomalies |
| `lockdown` | block everything not explicitly allowed |

Without `--ai-enforce` the classifier is **advisory**: a model verdict is clamped
to *alert* and cannot reach a kill. Only rule verdicts can.

### What the gate cannot do

- **It runs after the ordinary permission check.** `security_file_open` is reached
  only once DAC has already said yes, so an open that fails with `EACCES` or
  `ENOENT` never reaches the gate at all. The gate can refuse an access that
  would otherwise have succeeded — it cannot "catch" one the kernel already
  refused.
- **The `bpf` LSM runs last** in the stack and is additive. It can add a refusal;
  it cannot overrule an AppArmor or SELinux decision made earlier. Returning `0`
  means *no opinion*, not *allow*.
- **It cannot suspend a process.** An LSM hook has no way to `SIGSTOP`, so
  **quarantine is never lowered to the kernel** — that verdict is userspace-only.
- **The deny target must exist.** BPF never sees an open of a path that isn't
  there, and the post-hoc path sees it too late to matter. A rule pointed at a
  file that does not exist looks armed and does nothing.

### A DENY that stands down

Enforcement declines to kill in exactly two cases, and both **fail toward
enforcing** — when in doubt it still acts:

1. **The syscall failed.** Nothing was accessed, so a kill prevents nothing.
2. **The gate is armed *and* live for that exact rule** — the kernel already
   refused it, and a userspace kill only widens the blast radius.

An *unknown* outcome still kills, because "unknown" is not "failed". A rule the
kernel was never given still kills, because then the post-hoc path is the only
enforcement there is.

Detection is untouched in both cases: the alert still fires and the audit line is
still written, with the reason enforcement stood down. Two counters make it
visible rather than silent — `failed-syscall-skips` and `kernel-enforced-skips`
in the stats line.

> **Why this matters.** Before the kernel module reported the syscall's *return
> value*, an event said "this process opened this file" when what had happened
> was "it asked, and the kernel said no". Both were treated as an access. A
> process could be killed for an open it was never allowed to complete — and
> `ld.so` probes a nonexistent `/etc/ld.so.preload` on **every exec**, so a deny
> rule on that path is a rule against starting programs.

### Reading the stats line

```
synguard: stats — events=… rules=… ai=… ai-skipped=… denials=… alerts=…
  quarantines=… protected-skips=… stale-pid-skips=… failed-syscall-skips=…
  kernel-enforced-skips=… dropped=… suppressed=… lag=Nms/Nmax
```

- `dropped` above zero means the ring overflowed and events were **lost** — a
  detector that misses what it was watching for reports nothing, which reads
  identically to a quiet system.
- `lag` is how far behind the reader is. It exists because a blocking model call
  used to run inside the ring-drain loop and could stall it for seconds;
  classification now runs on its own worker thread, and the reader keeps draining.
- `denials` counts verdicts, not preventions. Cross-check against
  `kernel-enforced-skips` to see how many were actually refused in-kernel.

### Testing a deny rule without taking your session with it

Run the thing you expect to be denied as a **transient unit**, never from your
own shell:

```bash
systemd-run --collect --pipe --wait -- cat /path/covered/by/the/rule
```

A DENY that resolves to a `SIGKILL` kills the *process tree*, and a shell you
typed the command into is part of that tree. Testing this from a terminal is how
you lose the terminal — and, if it was your login session, everything in it.

---

## Anti-tamper hardening

- **Kernel-side protected-PID guard** on `ai_hints` — previously anyone could
  write `HINT pid=1 class=idle` and DoS the system.
- **Probe self-integrity watchdog.**
- **Lockdown self-pin** — `rmmod` returns `EBUSY`.
- Tightened sysfs permissions; `kptr_restrict` raised `0 → 2`.
- An **opt-in** `modules_disabled` unit.

> **Why `sig_enforce` is not on by default here:** with Secure Boot off — which
> is the shipped state — enabling `module.sig_enforce=1` refuses to load unsigned
> out-of-tree modules, which on an NVIDIA machine means **no GPU driver**. `syn-secureboot` handles this properly —
> see [Secure Boot](Secure-Boot).

---

## The bug that should change how you read this code

**For the entire life of the project, every path and argument rule was silently
dead.** `ai` was `0` throughout.

The kmod's kprobes read `regs->di` as the first syscall argument. But at a
kprobe on a syscall entry point, `regs->di` is **not** the first argument — it's a
**pointer to the user's `pt_regs`**. Every rule that inspected a path or an
argument was therefore reading garbage, matching nothing, and reporting clean.

The fix (`a6ce919`, kmod + synguard pkgrel 6) was a `syscall_uregs()` deref. It
**resurrected detection wholesale** and armed a pile of rules that had been
dormant since they were written.

**The lesson:** a security monitor that reports "clean" is indistinguishable from
a security monitor that is broken. If you add a rule, you must also add a
**positive test that makes it fire** — otherwise you have no evidence it works,
and silence will convince you everything is fine for months.

---

## Other bugs worth knowing

**The security feed leaked a client slot per departed subscriber.** It wedged at
16 clients and then refused every new subscriber ("at capacity") while spamming
the log about it forever. Fixed with a `poll()` reap and a 60s log throttle
(pkgrel 3, `33d8272`).

**Stale DKMS modules survived kernel upgrades**, failing to load with `ENOEXEC`
while `dkms status` insisted all was well. See
[Development Notes](Development-Notes#stale-dkms-modules-survive-kernel-upgrades) —
the short version is **never trust `dkms status`; compare vermagic to
`uname -r`**.

**Hardened systemd units didn't take effect** because stale copies in `/etc`
shadowed the packaged ones in `/usr/lib`. `systemctl show -p FragmentPath`.

See also: [Secure Boot](Secure-Boot), [Troubleshooting](Troubleshooting).
