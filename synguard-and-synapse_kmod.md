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

## Anti-tamper hardening

- **Kernel-side protected-PID guard** on `ai_hints` — previously anyone could
  write `HINT pid=1 class=idle` and DoS the system.
- **Probe self-integrity watchdog.**
- **Lockdown self-pin** — `rmmod` returns `EBUSY`.
- Tightened sysfs permissions; `kptr_restrict` raised `0 → 2`.
- An **opt-in** `modules_disabled` unit.

> **Why `sig_enforce` is not on by default here:** Secure Boot is off on the dev
> box, and enabling `module.sig_enforce=1` without SB would refuse to load the
> nvidia modules and **brick the GPU**. `syn-secureboot` handles this properly —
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
