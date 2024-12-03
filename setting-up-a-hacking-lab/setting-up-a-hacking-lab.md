# Setting Up a Hacking Lab

## Update Notice

Before doing anything, check for updates to the course materials. Tools like Kali Linux, VirtualBox, and VMware get updated frequently and some steps may look slightly different from what's shown in older videos. The core concepts stay the same though.

---

## Lab Overview

The lab is a self-contained network of virtual machines running on my own hardware. Nothing touches the real network unless I explicitly set it up to do so.

The setup:

- **Kali Linux VM** — the attacker. This is where all tools run.
- **Metasploitable VM** — a deliberately vulnerable Linux machine. Used as a target for server-side attacks.
- **Windows VM** — used as a target for client-side attacks and post-exploitation demos.

All VMs communicate on a **host-only** or **NAT network** in VirtualBox/VMware. This keeps attack traffic isolated from the real network.

### Why virtual machines?

- Safe — mistakes don't affect the host OS
- Resettable — snapshots let me roll back to a clean state
- Portable — the whole lab lives in a folder

---

## Initial Preparation

Before installing anything:

1. Check that virtualization is enabled in BIOS (Intel VT-x or AMD-V)
2. Make sure there's enough disk space — at least 50GB free
3. Download VirtualBox (free) or VMware Workstation Player (free for personal use)
4. Download the Kali Linux ISO or the pre-built Kali VirtualBox image from the official site: `https://www.kali.org/get-kali/`

> Always download Kali from the official site. Third-party sources may include modified images.

---

## Installing Kali Linux as a VM on Windows

### Using VirtualBox

```bash
# No terminal steps here — this is all GUI
# Steps:
# 1. Open VirtualBox → New
# 2. Name: Kali Linux, Type: Linux, Version: Debian (64-bit)
# 3. RAM: minimum 2GB, recommended 4GB
# 4. Create a new virtual hard disk — VDI, dynamically allocated, 20GB+
# 5. Settings → Storage → attach the Kali ISO to the optical drive
# 6. Boot and follow the installer
```

### Network adapter settings

Set the network adapter to **NAT** for internet access during setup, then switch to **Host-Only Adapter** when running attacks to isolate traffic.

---

## Installing Kali Linux as a VM on Apple Mac OS (Intel & Silicon Chips)

### Intel Macs

Same process as Windows using VirtualBox. Intel Macs run x86_64, so the standard Kali ISO works fine.

### Apple Silicon (M1/M2/M3)

Apple Silicon is ARM-based, not x86. The standard Kali ISO won't work.

Options:
- **UTM** (free) — virtualization app for macOS that supports ARM
- **VMware Fusion** — has a free personal version and supports Apple Silicon
- Download the **Kali Linux ARM** image from the official site

```bash
# In UTM:
# 1. New VM → Virtualize (for ARM images) or Emulate (for x86, slower)
# 2. Select the Kali ARM64 ISO
# 3. Allocate RAM and storage
# 4. Boot and install as normal
```

> Performance on Apple Silicon with UTM is solid. Emulating x86 is much slower — use the ARM image.

---

## Installing Kali Linux as a VM on Linux

VirtualBox runs on Linux just like Windows. Install it from the package manager or the VirtualBox site.

```bash
# On Debian/Ubuntu-based hosts:
sudo apt update
sudo apt install virtualbox

# Then follow the same VM creation steps as Windows
```

Alternatively, use **KVM/QEMU** which is native to Linux and often faster than VirtualBox:

```bash
sudo apt install qemu-kvm virt-manager

# Open virt-manager and create a new VM from the Kali ISO
```

---

_@kayShahbaaz (kayn0x)_
