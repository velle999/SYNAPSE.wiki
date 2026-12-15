# Settings

`syn-settings` is SynapseOS's settings app — the **system** half of the
desktop's configuration. It is one C binary plus a
[quickshell](https://quickshell.org/) window, in the same shape as
[`synfiles`](Files) and [`synpkg`](Software): the binary does the work and
prints records, the window only renders them.

| Front-end | Command |
|---|---|
| The window | **Settings** in the start menu, or `syn-settings gui [pane]` |
| Command line | `syn-settings --rec <pane>` to read, `syn-settings set …` to change |

> **Settings is not the control panel.** `Super`+`C` is the *compositor's*
> settings — borders, gaps, animations, blur, focus behaviour, every keybinding
> — changed live while you watch a window change. This is the other half: the
> things that belong to the system rather than to `synui`, and the ones that
> talk to `localectl`, `timedatectl`, `bootctl`, `rfkill` and `nmcli`.

---

## The panes

| Pane | What it covers |
|---|---|
| **Display** | Connectors, and what each can do: the kernel's view of a monitor beside what the compositor is actually driving. Set a mode, re-probe a connector the kernel has lost |
| **Region** | Keyboard layout and locale — the console keymap and the desktop's XKB layout are separate rows, because they are separate settings |
| **Date & Time** | Zone, network time, and how the desktop *writes* the time: 12- or 24-hour, seconds in the bar clock, and the date order |
| **Network** | Interfaces and their addresses — a MAC row per interface and the IP addresses it holds, with one gateway and one nameserver row — plus radios, whether the firewall is up, and which container bridges it trusts; bring an interface up or down. See [The Network pane](#the-network-pane) |
| **Bluetooth** | Adapter, radio blocks, and what is paired |
| **Power** | Sleep-critical units, sleep hooks, and the last suspend — what would stop this machine sleeping, before you find out by closing the lid |
| **Kernel** | Every kernel on offer, which are installed, which one runs, and which one *boots*. See [Kernels](#kernels) |
| **Apps** | The default application for each role — and **which file decided it** |
| **Startup** | What runs when you log in: synui's own autostart list (switch off, remove, add), your background services, and the autostart entries in `~/.config/autostart` and `/etc/xdg/autostart` — which a synui session never runs; switching one on copies it into synui's list |
| **AI** | The backend switch, the units that can start the daemon again behind your back, which model is on disk, and how fast it answers (**Measure** runs a real benchmark; see [synapd](synapd)) |
| **Assistant** | Which service the assistant sends your messages to — the model on this machine, or a cloud account and its API key |
| **Users** | The accounts on this machine: add one (name, password, administrator or not), reset a password, make an account an administrator (`wheel`) or standard, enrol or forget its fingerprints, remove it with or without its files. New accounts get the same desktop as the first, from `/etc/skel`; at the login screen, Tab moves to the name field |
| **Fingerprint** | The reader, which fingers are on file, enrolling another, and whether administrator prompts — `sudo`, and the password box settings and updates open — accept a finger |
| **Speech** | The screen reader, the wake word, and the voices this machine can speak and hear with |
| **Remote Desktop** | Whether this desktop can be reached from another machine, and from how far away |
| **Malware Scanning** | The weekly sweep's switch, the engines behind it, and what the last one found. See [Malware scanning](#malware-scanning) |
| **Security** | The intrusion monitor, whether the kernel refuses what its deny rules forbid, and AppArmor. See [Security](#security) |
| **System** | The machine's name, and where configuration actually lives |

## Two rules that shape it

**It reports what the system reports.** Every pane reads the real source when it
opens — `localectl`, `timedatectl`, `wlr-randr`, `rfkill`, `bootctl`,
`/etc/fstab` — rather than a cache of its own. A settings app that keeps its own
copy is confidently wrong about a machine that changed under it, which is the
single most annoying thing a settings app can be.

**Every row says which file decided it.** A default application you picked and
one that came from a distribution fallback read identically everywhere else on a
Linux desktop. Here the Apps pane names the file, so "why does this open in
*that*" is a question with an answer on screen.

## The Network pane

Four kinds of row, in this order.

**`device`** — every interface NetworkManager knows about, its type, its state
and the connection on it. Selecting one offers *up* and *down*; loopback is the
exception, because there is nothing there to switch.

**`mac`** — the hardware address of each interface. This is the one you need in
order to wake this machine from another: a magic packet is addressed to a
hardware address, not an IP, so `syn-remote wake` on the far machine needs what
this row prints. Only a wired card can be woken that way, and the row for a
Wi-Fi card says so rather than leaving you to arm something that cannot work —
a Wi-Fi card does not stay associated through a suspend. A bridge is named as a
bridge, so a `docker0` or `br-…` row is not mistaken for a network card.

**`ip`** — the addresses each interface holds right now, IPv4 first, followed by
one `gateway` row and one `nameservers` row. Those two are one row each rather
than one per interface: every device carries the fields and only the one holding
the default route fills them in, so a row per interface would be a column of
blanks around the answer.

⚠ The `fe80::` link-local address that every interface always has is left out.
It is as long as a real address and cannot reach anything without an interface
named alongside it, so listing it widens the row to say nothing. An interface
whose only IPv6 address is link-local shows no IPv6 address here.

**`firewall`** — several separate things, because they answer differently:

| Row | What it is |
|---|---|
| **input filtering** | The *preference* in `/etc/synnet/firewall`, and the *state* synnet last published to `/run/synnet/firewall.state` |
| **one row per network** | Each network this machine is on, by name, **trusted** or **not trusted**. Select it to change the answer. On a trusted network other devices can reach this machine's shared services; on any other, only replies, ping, DHCP and opened ports get in. Asks for your password |
| **container links** | The bridges named in `/etc/synnet/trusted-ifaces`. A Waydroid or libvirt guest asks for its address from `0.0.0.0`, which a default-drop policy eats — the symptom is "the container has no internet" and nothing says firewall. Add one with `sudo synnet --trust-if <iface>` |
| **rebuilt** | Only when it has happened: how many times the ruleset has gone missing and been re-asserted since synnet started |
| **synnet.service** | The daemon that applies all of the above. Rules outlive it, so a stopped synnet leaves the last ruleset in place and stops maintaining it |

⚠ None of this reads the kernel. It reports what synnet *asserted*, which is not
the same claim as what `nftables` currently holds.

Nothing in the `mac` or `ip` rows is editable. An address is read, not set —
NetworkManager owns setting it.

### Addresses are hidden until you ask

Every `mac` and `ip` value reads `••:••:••:••:••:••` until you ask for it, so a
screenshot or a stream does not carry them. The Bluetooth pane's adapter address
and every paired device's are masked the same way.

**Reveal addresses**, at the top right of the window, shows them. The button
reads **Hide addresses** while they are showing, and moving to another pane
hides them again.

The command line does the same with a flag:

```bash
syn-settings --rec network              # masked
syn-settings --rec network --reveal     # in full
```

## Kernels

The Kernel pane installs and removes kernels (through [`synpkg`](Software)) and
switches which one boots, on **all three** bootloaders SynapseOS can install:
limine, systemd-boot and GRUB.

It distinguishes three states that look identical in a package list:

| State | Means |
|---|---|
| **installed** | The package is on the disk |
| **bootable** | A boot entry exists *and* an initramfs was actually built for it |
| **running** | It is the kernel you are using right now |

Installed is not bootable. A kernel package that never had an initramfs
generated, or that no boot entry names, is a kernel you cannot select at the
boot menu — and a package list cannot tell you that.

```bash
syn-settings --rec kernel                       # what is installed, bootable, running
syn-settings pkg install linux-lts              # add one
syn-settings boot linux-lts --confirm           # make it BOOTABLE
syn-settings default linux-lts --confirm        # make it the one that boots
```

`boot` and `default` refuse to do anything without `--confirm`, and `boot` needs
root outright — it goes through `pkexec`, so it asks for admin authentication.

> **Changing the boot kernel is the one setting here that can stop a machine
> starting.** Keep a kernel you know boots installed and bootable, and change
> the default only from a system you can get back into.

## From a script

Everything the window does has a command-line half. `--rec` prints TSV — a
header line, then rows — which is meant to be piped:

```bash
syn-settings --rec region | column -t -s$'\t'
syn-settings --rec apps                  # each role, its app, and which file chose it
syn-settings choices date-format         # what a setting can be set TO, with examples
syn-settings apps browser                # every application that could take a role
```

Writing:

```bash
syn-settings set xkb us intl             # desktop keyboard layout
syn-settings set keymap uk               # console keymap — a different setting
syn-settings set timezone Europe/London
syn-settings set ntp on
syn-settings set time-format 24          # how the desktop writes the time
syn-settings set hostname loft           # the machine's name (see below)
syn-settings set app browser firefox     # a .desktop name; a command for `terminal`
syn-settings unit restart synapd         # enable|disable|start|stop|restart
syn-settings mode DP-1 1920x1080@60      # via wlr-randr
```

`-n` / `--dry-run` prints what would be run and changes nothing. Exit status is
`0` success, `1` failure, `2` refused (a bad argument) — so a script can tell
"it did not work" from "you asked for something that is not a thing".

Most writes are performed by a systemd tool that does its own polkit check;
the binary is not setuid and ships no polkit policy of its own.

## Naming the machine

Every SynapseOS install answers to `synapse`. Put two of them on one network and
Avahi renames one `synapse-2.local` — with no say in which, and no promise the
suffix survives a reboot, so the `.local` address stops being something anybody
can rely on. Renaming used to be a `hostnamectl` one-liner, which is to say it
was not in the settings application at all.

The identity row on the **System** pane does it, and so does the command line:

```bash
syn-settings set hostname loft
```

The write goes through `hostnamectl`, which does its **own** polkit check — the
same design every writing row here follows, so this binary stays not-setuid with
no policy of its own. The name is validated here first, and more narrowly than
most values (letters, digits, hyphen and dot; no leading or trailing punctuation;
63 characters), because a refusal here can say what was wrong with what you typed
where systemd can only say `hostnamectl exited 1`.

## Malware scanning

The **Malware Scanning** pane is the switch for the weekly sweep, and the answer
to "has this machine been scanned". [`syn-scan`](Malware-Scanning) owns the
engines, the schedule and the quarantine; this pane reads its records and
switches the units it ships.

| Row | What it does |
|---|---|
| **Scheduled scan** | The weekly sweep — `syn-scan.timer`, enabled *and* started in one go |
| **Signature updates** | `freshclam`. On by default: a scanner with stale signatures is worse than none |
| **Keep signatures in memory** | `clamd`. Off by default — it makes a scan start instantly and costs about a gigabyte of RAM |

Under **Outstanding findings**, each thing the sweep flagged is a row of its
own: the file — or, for a rootkit check, the engine — with the verdict, what the
engine said, and when. A check that **did not finish**, and a file that could
not be scanned, are listed and not counted. More than 40 end in a **More findings** row; `syn-scan status --weekly`
prints them all.

⚠ **The sweep and your own scans are two separate records.** The timer runs as
root and writes `/var/lib/syn-scan`; a scan you type yourself is recorded under
your own account. The pane shows both, each named for whose it is.

The engine rows separate **installed** from **runnable**. Arch ships `rkhunter`
as `0700 root`, so the scheduled sweep can run it and a scan you start yourself
cannot; that row reads *needs root*.

`clamav-clamonacc.service` is listed with no switch. SynapseOS masks it —
[`synguard`](synguard-and-synapse_kmod) already watches every `open()` in the
kernel.

```bash
syn-settings --rec scan | column -t -s$'\t'
syn-settings set malware-scan on
syn-settings set signature-updates on
syn-settings set scan-daemon on
```

## Security

The **Security** pane has two switches: **Kernel enforcement**, with the state
of [`synguard`](synguard-and-synapse_kmod), and **AppArmor**.

### Kernel enforcement

With it on — the default — the kernel refuses what synguard's deny rules forbid
before it happens: a write to `/etc/ld.so.preload` fails with *Operation not
permitted*. With it off, the same rules still act, but only afterwards: the
process is stopped once it has already done the thing.

Switching it asks for an administrator. Off writes `off` to
`/etc/synguard/bpf-enforce`; on deletes that file. Either way synguard restarts
to pick it up.

The row also says when the switch is not what decides:

- the machine was booted with `synapse.bpf_enforce=0`, so the gate did not load
  this boot;
- synguard is older than 0.1.0-44, or its unit has been changed so it does not
  ask for the gate — the switch then reads off and cannot be flipped.

```bash
syn-settings --rec security | column -t -s$'\t'
syn-settings set kernel-enforce off
syn-settings set kernel-enforce on
```

### AppArmor

AppArmor confines each program that ships a profile for it to what that profile
allows. Snap apps use it: with AppArmor off, snapd runs them with only part of
their confinement. It is off by default.

Switching it asks for an administrator and takes effect at the next restart. On
adds `apparmor` to `lsm=` on the kernel command line, keeping every security
module the kernel already runs (`bpf`, which Kernel enforcement needs, included),
and enables `apparmor.service`. Off takes `apparmor` out of `lsm=` and disables
the unit. With snapd installed, `snapd.apparmor.service` follows the switch too.

Settings edits the file each bootloader builds its entries from, then rebuilds
them:

| Bootloader | Edited | Then |
|---|---|---|
| limine | `KERNEL_CMDLINE[…]` in `/etc/default/limine`, or `/etc/kernel/cmdline` | `limine-update` |
| GRUB | `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub` | `grub-mkconfig` |
| systemd-boot | the `options` line of every entry in `loader/entries`, and `/etc/kernel/cmdline` | — |

If rebuilding the entries fails, the edited files are put back as they were.

The row shows what the boot configuration says and, until the next restart, what
the running system is still using. It needs the `apparmor` package. Settings
does not change it when:

- more than one bootloader is configured — add `apparmor` to `lsm=` in the one
  you use;
- limine reads its command line from the running system instead of a file — put
  the command line in `/etc/kernel/cmdline` first;
- SELinux or Smack is running (on only).

```bash
syn-settings set apparmor on
syn-settings set apparmor off
```

## Where the settings actually live

The **System** pane answers this directly, and it is worth knowing the shape:

| Layer | Holds |
|---|---|
| `/etc/synui/synuirc` | The system-wide compositor defaults |
| `~/.config/synui/synuirc` | Your compositor config; overrides the above |
| `~/.config/synui/*.state` | What a panel changed live — theme, font, dock, filters. **These override `synuirc`**, by design |
| `localectl` / `timedatectl` | Region and time — systemd's own state, not a SynapseOS file |

The `.state` files winning over `synuirc` surprises people once: a value you
edited in `synuirc` and a value you changed in a panel are not the same setting
in the same place, and the panel's copy is the newer statement of intent. Delete
the `.state` file to hand control back to `synuirc`.

## See also

[Commands](Commands) · [The Desktop](The-Desktop) · [Software](Software) ·
[Keybindings](Keybindings) · [Troubleshooting](Troubleshooting)
