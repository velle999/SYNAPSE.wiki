# synsh

The AI-native shell. SynapseOS boots into it. Type a command like any shell — or
just say what you want, and it asks [`synapd`](synapd).

```
⚡ AI online — type naturally or use shell commands
```

If the banner doesn't say *AI online*, `synapd` isn't reachable: check
`systemctl status synapd` and that the model is in
`/var/lib/synapd/models/synapse.gguf`.

---

## Shell features

Real GNU **readline** (line editing, history), aliases, built-ins that work
outside the REPL, redirection and pipes for built-ins, and command lists —
`;`, `&&`, `||`.

Several of those are more recent than you'd expect, because they were quietly
broken:

- **Aliases were never expanded at all** until pkgrel 8.
- **readline was a phantom dependency** — declared but never actually linked, so
  you got no line editing. Genuinely enabled in pkgrel 7.
- **Built-ins didn't work outside the REPL** and couldn't redirect or pipe.

---

## Colour output

`synsh` used to emit colour **unconditionally**: `--no-color` was dead code, and
the escape sequences **leaked into pipes**, corrupting anything that parsed its
output. Fixed in pkgrel 6 (`9681fa6`).

If you see escape codes in a pipeline, you are running something older than
pkgrel 6.

---

## ⚠️ synsh has two incompatible tokenizers

This is the single most important thing to know before touching the parser. A
change to quoting, splitting or expansion must be made in **both** or you get
behaviour that differs between code paths — and the divergence is silent.

---

## Terminal setup

The terminal is **foot**. Note that `foot.ini` is **generated in three places**;
if you change it, change all three.

A past failure worth recognising: foot **silently refused its own config** because
`[cursor].color` had been removed upstream. The symptom was a terminal that came
up with default colours and no explanation.

See also: [synapd](synapd), [Troubleshooting](Troubleshooting).
