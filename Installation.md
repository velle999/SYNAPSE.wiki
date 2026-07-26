# Installation

> **Status: alpha (0.1.x).** Actively developed and daily-driven by the author,
> but early and fast-moving. **Try it in a VM before you give it a disk.**

---

## Try it in QEMU first

```bash
git clone https://github.com/velle999/SYNAPSE.git && cd SYNAPSE
QEMU_RAM=8G ./archiso/build_scripts/qemu-test.sh   # auto-detects the newest ISO
```

Uses KVM when available, boots UEFI via OVMF (falling back to BIOS), and attaches
a persistent 20 GB test disk. **Give it 8 GB+ of RAM** when the model is embedded
— it's a 7B model, and it will thrash or OOM below that. Kernel and boot output
are mirrored to the serial console: *View → serial0* in the QEMU window.

---

## Install to hardware

Grab the latest ISO from
[Releases](https://github.com/velle999/SYNAPSE/releases/latest) and boot it.

Releases are **split into `.part*` files** because GitHub caps release assets at
2 GiB and the ISO is ~6.5 GB. Reassemble before writing:

```bash
cat SynapseOS-*.iso.part* > SynapseOS.iso
sha256sum -c SHA256SUMS          # if published alongside
sudo dd if=SynapseOS.iso of=/dev/sdX bs=4M status=progress oflag=sync
```

The default ISO embeds **Mistral 7B Instruct** (Q4_K_M, ~4.1 GB), so the AI is
**live on first boot** with nothing to configure. Slim (`--no-model`) ISOs fetch
the model on first boot via `syn-firstboot` — that one needs a network.

Then run the installer from the live session (`syn-install`).

---

## Install modes

On UEFI, when the target disk already holds an OS, the installer asks which of
two things you mean:

| Mode | What it does |
|---|---|
| **ERASE** | Whole-disk install. Destructive. |
| **ALONGSIDE** | Non-destructive dual-boot — one ext4 root in the **largest existing free region**, **reusing** the machine's ESP |

The ESP is **mounted, never reformatted**, because it carries the other OS's
bootloader. So make free space *first* (shrink the Windows partition from
Windows' own disk manager), then install.

### Full-disk encryption

The erase paths (UEFI and BIOS) offer **LUKS2 on the root filesystem**. It is
deliberately **not** offered alongside an existing OS: encrypting into free space
works in principle, but shipping an untested variant of the destructive path is
worse than not offering it.

**`/boot` is a separate plain partition**, not inside the encrypted root. That is
not an oversight:

- Putting `/boot` inside LUKS means **GRUB** must unlock it, and GRUB can only
  open LUKS2 volumes that use **PBKDF2** — not the `argon2id` that cryptsetup
  defaults to and that makes LUKS2 worth using.
- The alternatives are weakening the KDF or fighting GRUB's cryptodisk support,
  and GRUB is already the most fragile part of this distro's boot path.
- A separate `/boot` costs one partition and leaves the initramfs as the only
  thing that unlocks anything.

The ESP itself can never be encrypted — firmware has to read it.

Manage it afterwards with **`syn-crypt`**:

```bash
syn-crypt status                       # is root actually encrypted?
syn-crypt add-key                      # a second passphrase
syn-crypt change-key
syn-crypt backup-header /run/media/…/luks-header.img
```

> **Back the header up.** A corrupted LUKS header means the data is gone *even
> with the right passphrase*. `syn-crypt` refuses to guess a device — it either
> takes one explicitly or resolves it from the actually-mounted root, because a
> LUKS operation on the wrong device destroys a disk.

---

## Requirements

| | |
|---|---|
| **Arch** | x86-64 |
| **RAM** | 8 GB minimum with the embedded model (it's a 7B) |
| **Disk** | ~20 GB |
| **GPU** | Optional. The ISO ships a **CPU** llama build so it starts anywhere. |

**On GPU:** the shipped ISO runs `synapd` on the **CPU by design** — a CUDA-linked
build needs `libcuda.so.1` and would fail to start on any machine without an
NVIDIA driver. After installing, switch to the CUDA package
(`synapse-llama-cuda`) to get GPU offload. Then **verify it**, because this
specific thing lied to us for months:

```bash
grep -c nvidia /proc/$(pidof synapd)/maps   # 0 means you are still on the CPU
```

See [synapd](synapd#gpu-offload).

---

## After installing

Everything starts on boot:

```bash
systemctl status synapd      # AI inference daemon
systemctl status synguard    # security monitor
systemctl status synnet      # network policy
lsmod | grep synapse_kmod    # kernel module
cat /sys/kernel/synapse/status
```

Open a shell and you should see `⚡ AI online`. Press **`Super`+`C`** for the
control panel, which lists every keyboard shortcut —
see [Keybindings](Keybindings).

**Wi-Fi**: `Super`+`I`, or the bar's network module. Installing over Wi-Fi is
supported.

**Make it yours**: `Super`+`T` themes, `Super`+`W` wallpaper,
`Super`+`Shift`+`P` [cursors](Cursor-Themes), `Super`+`S`
[sounds](Sound-Themes) (silent until you turn them on), `Super`+`Shift`+`A`
[desktop widgets](The-Desktop#desktop-widgets), `Super`+`E`
[window effects](Window-Effects) (off by default on a fresh install).

---

## Secure Boot

Not enabled by default, and enabling it is a deliberate exercise —
see **[Secure Boot](Secure-Boot)**. The one-line version: `sbctl` cannot enroll
keys until the firmware is in **Setup Mode**, and **rebooting will never put it
there** no matter what sbctl's error message implies. You must clear the Platform
Key from the BIOS menu. Run `syn-secureboot enroll`, which checks this for you.
