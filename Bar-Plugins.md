# Bar Plugins

The bar takes third-party widgets, in
**[Omarchy's shell-plugin format](https://omarchy.org/manual/shell-plugins/)**.

## Why that format

[Omarchy](https://omarchy.org/)'s desktop is a single long-lived
[quickshell](https://quickshell.org/) process in which the bar, the panels and
the overlays are all plugins. SynapseOS's bar is quickshell too.

That makes their format the only one already describing *"a QML widget you can
drop into a quickshell bar"* — so synui reads it, rather than growing an
incompatible directory layout for the same idea. A widget written once can load
on either desktop.

---

## Using them

```bash
synui-plugins list                  # what is installed, and why anything is refused
synui-plugins synapse.uptime on     # turn one on
synui-plugins synapse.uptime toggle
synui-plugins scan                  # the TSV the bar reads
```

```
  synapse.uptime          off  How long this machine has been up
  needs.hypr              unsupported — needs Hyprland (synui is not Hyprland)
```

Everything is **off until you ask for it**: a plugin is third-party code running
inside the bar's own process. Turning one on writes
`~/.config/synui/plugins.state`, which the bar watches — no reload, no logout.

### Where they live

Searched in this order:

| | |
|---|---|
| `~/.config/omarchy/plugins/` | **Omarchy's own.** `omarchy plugin add <git-url>` clones here, so a plugin installed that way is found without copying it |
| `~/.config/synui/plugins/` | yours |
| `/usr/share/synui/plugins/` | shipped with synui |

---

## Writing one

A plugin is a directory with a `manifest.json` and some QML.

```json
{
  "schemaVersion": 1,
  "id": "example.uptime",
  "name": "Uptime",
  "version": "1.0.0",
  "kinds": ["bar-widget"],
  "entryPoints": { "barWidget": "Uptime.qml" },
  "barWidget": { "displayName": "Uptime", "category": "System",
                 "allowMultiple": false }
}
```

> ⚠ **`kinds` is hyphenated and `entryPoints` is camelCase.** The kind is
> `bar-widget`; its entry point is `barWidget`. That asymmetry is Omarchy's
> spelling, and getting it wrong is the likeliest reason a hand-written manifest
> lists but loads nothing.

Root the QML at `BarWidget` and you are handed the contract Omarchy documents:

```qml
import QtQuick
import qs.Ui

BarWidget {
    id: root
    implicitWidth: 40
    implicitHeight: root.barSize
    Text { anchors.centerIn: parent; text: "hi" }
}
```

| | |
|---|---|
| `bar` | the host bar |
| `moduleName` | this plugin's manifest id, filled in by the host |
| `settings` | per-widget overrides — **empty on synui today** |
| `vertical` | is the bar a column (`false`: synui's bar is a strip) |
| `barSize` | the bar's thickness in pixels |
| `broadcast(m)` | run method `m` on every instance — one per screen |
| `setting(n, f)` | one settings value, with a fallback |

> ⚠ **Set `implicitWidth`.** The bar lays widgets out by it, and one that leaves
> it at 0 is loaded, running and invisible.

`/usr/share/synui/plugins/synapse.uptime/` is the worked example — heavily
commented, shipped off, and the thing to copy.

---

## What SynapseOS cannot host

**An arbitrary Omarchy widget will not run here**, and `synui-plugins` says so
by name rather than leaving an empty space on the bar.

Their shipped widgets root at `BarWidget` — that part is portable and is
implemented here — but they also:

- **`import qs.Commons`**, Omarchy's own singletons. `Style.qml` alone is 23 KB
  of API; reproducing it would be reimplementing their desktop.
- **`import Quickshell.Hyprland`**, which talks to Hyprland's IPC socket. synui
  is its own wlroots compositor and there is nothing to shim.

Both are refused **before** the bar sees them, and `synui-plugins <id> on`
refuses too — a state file claiming a plugin is enabled with nothing on screen
is the failure the whole check exists to prevent.

> The check is asked of the **filesystem**: quickshell resolves `import qs.Foo`
> to `<shell root>/Foo`, so `qs.Ui` passes because it is genuinely provided
> (it is where `BarWidget` lives) and anything else fails because it genuinely
> is not.

Anything that gets past that is loaded in its own `Loader`, so a syntax error or
a type that will not resolve costs that one widget rather than the bar — which
is the thing you would use to fix it. The failure is logged with the plugin's
id.

---

## See also

- [The Desktop](The-Desktop) — the bar itself
- [The Dock](The-Dock)
- [Commands](Commands)
