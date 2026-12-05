# Bootable Swiss-knife 

**One USB stick to install, repair and diagnose any PC**, built with [Ventoy](https://www.ventoy.net).

- **Windows 11, the clean way**: local account, **no Microsoft sign-in prompt**, and **already debloated**: no preinstalled junk apps, ads, Copilot and friends. At boot you choose whether to keep the **gaming features** (Xbox, Game Bar, Store).
- **Linux and Proxmox** next to it, some with automated installs too.
- **Bootable tools** for RAM tests, data recovery, partitioning, disk cloning and secure wiping.
- **Portable Windows tools** for diagnostics on a working PC, with nothing to install.

Works from **Linux, Windows or macOS**, no Rufus needed.

**Contents:** [Windows 11 setup](#what-you-need) · [One stick, many systems](#extra-one-usb-stick-many-systems) · [Technician's toolkit](#extra-a-technicians-swiss-army-knife)

---

## How the Windows part works

The trick is an answer file (`autounattend.xml`) that the Windows installer reads automatically. Ventoy injects it at boot, so the original Microsoft ISO stays untouched.

---

## What you need

- A USB stick of **at least 8 GB** for Windows alone, **64 GB** for the full toolkit (it will be wiped)
- The official **Windows 11 ISO**: [microsoft.com/software-download/windows11](https://www.microsoft.com/software-download/windows11) → *Download Windows 11 Disk Image (ISO) for x64 devices*
- **Ventoy 1.0.77 or newer**: [github.com/ventoy/Ventoy/releases](https://github.com/ventoy/Ventoy/releases)
- The two files from this repo: [`ventoy/script/autounattend.xml`](ventoy/script/autounattend.xml) and [`ventoy/ventoy.json`](ventoy/ventoy.json). The `ventoy/` folder already has the right layout: copy it as is to the root of the stick.

---

## 1. Install Ventoy on the USB stick

### From Linux

```bash
cd ~/Downloads
wget "$(wget -qO- https://api.github.com/repos/ventoy/Ventoy/releases/latest | grep -o 'https://[^"]*linux\.tar\.gz' | head -1)"
tar xzf ventoy-*-linux.tar.gz
cd ventoy-*/
lsblk                       # find your USB stick (e.g. sdb) by its size
sudo umount /dev/sdX?*      # replace sdX with your USB stick
sudo ./VentoyGUI.x86_64
```

### From Windows

Download `ventoy-x.x.xx-windows.zip`, extract it and run `Ventoy2Disk.exe`.

### In the Ventoy window

1. Make sure the **device** is the right USB stick: check the size.
2. *Option → Partition Style*: **GPT** for modern (UEFI) PCs.
3. Optional: *Option → Secure Boot Support* if the target PC has Secure Boot enabled.
4. **Install** → confirm both warnings.

> [!WARNING]
> **Warning**: everything on the USB stick will be erased.

When it's done, unplug and replug the stick: a partition called **Ventoy** will show up.

---

## 2. Copy the ISO and the files

Copy the Windows ISO **as is** (don't extract it) to the Ventoy partition and rename it **`Win11.iso`**. Then create this structure:

```
Ventoy/
├── Win11.iso
└── ventoy/
    ├── ventoy.json
    └── script/
        └── autounattend.xml
```

Contents of `ventoy.json`:

```json
{
  "auto_install": [
    {
      "image": "/Win11.iso",
      "template": "/ventoy/script/autounattend.xml"
    }
  ]
}
```

> [!NOTE]
> The path in `"image"` must match the ISO file name **exactly**, case included.

On Linux, run `sync` or safely eject the stick before unplugging it.

> [!TIP]
> You can add other ISOs too (Ubuntu, memtest86+, GParted…). At boot Ventoy lets you pick which one to start.

---

## 3. (Optional) Choose what to remove

Out of the box the file already does a full debloat. If you want to keep something, open `autounattend.xml` in a text editor. At the top there's a **CONFIGURATION** block with three checkbox lists:

```
[x] Microsoft.BingWeather                    MSN Weather, with ads
[ ] Microsoft.WindowsCalculator              Calculator
```

- `[x]` = remove / apply
- `[ ]` = leave alone

| List | What's in it |
|---|---|
| `[APPS]` | Preinstalled apps, each with a line explaining what it is. Useful apps (Calculator, Photos, Paint, Terminal…) are already set to `[ ]`. |
| `[GAMING_APPS]` | Xbox, Game Bar, Store. Removed **only if you answer "no" to the gaming question**. |
| `[TWEAKS]` | Ads and suggestions, Copilot, Recall, Widgets, OneDrive, Bing results in Start, telemetry, automatic reinstall of Outlook and Dev Home, Edge welcome screen. |

The block also has `TIMEZONE`, set to Central Europe by default (`W. Europe Standard Time`). Change it to yours: run `tzutil /l` on any Windows PC for the full list.

**Don't want Ventoy to ask questions at boot?** Replace the two variables wrapped in `$$` with fixed values in the file. For example:

```
GAMING = no
```
```xml
<Name>john</Name>
```

---

## 4. Install

1. Boot the PC from the USB stick, usually with **F12 / F11 / F8 / Esc** at startup depending on the motherboard.
2. In the Ventoy menu pick **Win11.iso**, then the **autounattend.xml** template.
3. **Ventoy asks you two questions:**
   - `USERNAME`: your account name, no spaces
   - `GAMING`: type **yes** to keep Xbox, Game Bar and Store, **no** to remove them
4. **Windows asks you for:**
   - language, time format and **keyboard**
   - **product key**: enter it if you have one, otherwise click *"I don't have a product key"*
   - **edition**: Home or Pro
   - the **disk** to install to. This is intentional, so you can't accidentally wipe the wrong one.
5. On first boot Windows asks for region and keyboard once more (already preselected), then logs you straight into your local account. No Microsoft account, no "Let's connect your phone".

### Gaming question: what changes

| | **yes** | **no** |
|---|---|---|
| Xbox app / Game Pass | ✅ | ❌ |
| Game Bar (Win+G, FPS counter, recording) | ✅ | ❌ |
| Xbox sign-in inside games | ✅ | ❌ |
| Microsoft Store | ✅ | ❌ |
| "ms-gamingoverlay" popup | n/a | already fixed |

---

## After installation

- **Set a password**: the account is created without one. *Settings → Accounts → Sign-in options*.
- **Check what was done**: the log is at `C:\Windows\Setup\Scripts\debloat.log`.
- **Activation**: if the PC already has a digital license, Windows activates on its own.
- **Want the Microsoft Store back?** From an admin Terminal: `wsreset -i`
- **Want a removed app back?** From the Store, or with `winget install <name>`.

---

## FAQ

**Will this keep working with future Windows 11 versions?**
As of today, yes. Microsoft has already killed several tricks (`oobe\bypassnro`, `start ms-cxh:localonly`), but the answer file is an official mechanism meant for enterprise deployments, so it's the most robust method. Still, there's no guarantee it will work forever.

**My PC has no TPM 2.0 or Secure Boot.**
The file already skips those checks. On compatible PCs the bypass changes nothing.

**Can I use the file without Ventoy (Rufus, Media Creation Tool)?**
Yes, but first replace the two `$$...$$` variables with fixed values (see step 3): the boot questions come from Ventoy, not from Windows. Then copy `autounattend.xml` to the **root** of the USB stick, next to `setup.exe`.

**The debloat wasn't applied.**
Open `C:\Windows\Setup\Scripts\debloat.log` and look for the "Removing app" and "Applying" lines. If the file doesn't exist, the script never ran: make sure you picked the template at boot.

**I want even more options.**
Christoph Schneegans' generator ([schneegans.de/windows/unattend-generator](https://schneegans.de/windows/unattend-generator/)) builds a custom `autounattend.xml` with dozens of settings. It works with Ventoy the same way.

---

## Extra: one USB stick, many systems

The same stick can hold as many ISOs as fit. Each ISO can have **its own automation script**, or none at all.

### Just add ISOs

Copy any ISO to the Ventoy partition (CachyOS, Ubuntu, Fedora, memtest86+, GParted Live, SystemRescue…). It shows up in the boot menu, no configuration needed. Subfolders work too:

```
Ventoy/
├── Windows/
│   └── Win11.iso
├── Linux/
│   ├── cachyos-desktop-linux.iso
│   ├── ubuntu-26.04.1-desktop-amd64.iso
│   ├── Fedora-Workstation-Live-x86_64-45.iso
│   ├── Fedora-Everything-netinst-x86_64-45.iso
│   └── proxmox-ve_9.3-1-auto-from-iso.iso
├── Tools/
│   ├── memtest86+.iso
│   ├── HBCD_PE_x64.iso
│   ├── systemrescue-amd64.iso
│   ├── rescuezilla-noble.iso
│   ├── gparted-live-amd64.iso
│   ├── clonezilla-live-amd64.iso
│   ├── netboot.xyz.iso
│   └── shredos-WIPES-ALL-DISKS.img
└── ventoy/
    ├── ventoy.json
    └── script/
        ├── autounattend.xml
        ├── ubuntu-autoinstall.yaml
        └── fedora-workstation-ks.cfg
```

### One script per ISO

In `ventoy.json`, every entry in `auto_install` links one ISO to its own template:

```json
{
  "auto_install": [
    {
      "image": "/Windows/Win11.iso",
      "template": "/ventoy/script/autounattend.xml"
    },
    {
      "image": "/Linux/ubuntu-26.04.1-desktop-amd64.iso",
      "template": "/ventoy/script/ubuntu-autoinstall.yaml"
    },
    {
      "image": "/Linux/Fedora-Everything-netinst-x86_64-45.iso",
      "template": "/ventoy/script/fedora-workstation-ks.cfg"
    }
  ]
}
```

ISOs without an entry (CachyOS, Fedora Workstation Live, the tools) simply boot normally. Proxmox VE doesn't need an entry either: its answer file goes inside the ISO itself (see below).

**Useful extras:**

- **Several scripts for one ISO**: make `template` a list, e.g. `["/ventoy/script/win-debloat.xml", "/ventoy/script/win-stock.xml"]`. At boot Ventoy asks which one to use, or none.
- **Default choice**: `"autosel": 1` preselects the first script, `"timeout": 10` picks it automatically after 10 seconds.
- **One script for a whole folder**: use `"parent": "/Linux/Fedora"` instead of `"image"`, so every ISO in that folder uses the same script. Handy when you update the ISO and the file name changes.
- The `$$VARIABLE$$` prompts work in Linux scripts too, e.g. to ask for the username.

### Which systems can be automated

Ventoy only passes the script on: the distro's own installer must support unattended installs.

| System | Script type |
|---|---|
| Windows | `autounattend.xml` (this guide) |
| Ubuntu Desktop 23.04+ (e.g. 26.04 LTS) | autoinstall (`autoinstall.yaml`). Supported by Ubuntu, but not in Ventoy's official list: test it first |
| Fedora Workstation (e.g. 45) | kickstart, but **only with the Everything netinstall ISO** (needs internet, see below) |
| Debian | preseed |
| RHEL, Rocky, Alma | kickstart |
| **Proxmox VE** (e.g. 9.3) | `answer.toml`, built into the ISO with Proxmox's own tool, not through Ventoy |
| openSUSE, SLES | AutoYaST |
| **CachyOS, other Arch-based** | not supported: boots normally, install by hand |

**Fedora Workstation and automation:** the Workstation **Live** ISO boots into a desktop and ignores kickstart files, so it can only be installed by hand. To automate it, use the **Everything netinstall** ISO with a kickstart that selects the Workstation environment (`@^workstation-product-environment` in the `%packages` section). Packages are downloaded during install, so the PC needs a wired connection.

> [!WARNING]
> Linux scripts usually include **disk partitioning**. Test them in a virtual machine first: a wrong script can wipe the wrong disk without asking.

**CachyOS and other distros with a graphical installer:** keep the ISO on the stick and install it by hand (it only takes a few clicks). To automate what comes *after* the install (packages, settings, dotfiles), put a script in a normal folder on the stick and run it on first boot.

### Proxmox VE: automated install

Proxmox VE has its own unattended installer. Instead of going through Ventoy's `auto_install`, you put an `answer.toml` file **inside** the ISO with the official `proxmox-auto-install-assistant` tool, then drop the resulting ISO on the stick like any other.

**1. Write `answer.toml`** (minimal example, check the [official docs](https://pve.proxmox.com/wiki/Automated_Installation) for every option):

```toml
[global]
keyboard = "en-us"
country = "us"
fqdn = "pve.home.lan"
mailto = "you@example.com"
timezone = "Europe/Rome"
root-password = "change-me"

[network]
source = "from-dhcp"

[disk-setup]
filesystem = "ext4"
disk-list = ["nvme0n1"]   # ⚠️ this disk gets wiped
```

**2. Build the ISO.** The tool is in the Proxmox package repository, so the easiest place to run it is an existing Proxmox host or a Debian machine with that repo added:

```bash
apt install proxmox-auto-install-assistant xorriso
proxmox-auto-install-assistant validate-answer answer.toml
proxmox-auto-install-assistant prepare-iso proxmox-ve_9.3-1.iso --fetch-from iso --answer-file answer.toml
```

You get `proxmox-ve_9.3-1-auto-from-iso.iso`. Copy it to the stick.

**3. Boot it.** The Proxmox boot menu has an **Automated Installation** entry that starts on its own after 10 seconds.

> [!WARNING]
> **Careful on a multi-ISO stick:** if you boot this ISO by mistake and walk away, after 10 seconds it wipes the disk set in `disk-list`. Give the file an obvious name, e.g. `proxmox-AUTO-WIPES-DISK.iso`.

**Known Ventoy issue:** on some setups the installed Proxmox won't boot (kernel panic), because the installer copies a Ventoy boot option (`rdinit=/vtoy/vtoy`) into `/etc/default/grub.d/installer.cfg`. To fix it:

1. In the GRUB menu press `e`, remove `rdinit=/vtoy/vtoy` from the line that starts with `linux`, then press `Ctrl+X` to boot.
2. Once logged in, remove the file and update the bootloader:
   ```bash
   rm /etc/default/grub.d/installer.cfg
   update-grub                  # GRUB setups
   proxmox-boot-tool refresh    # ZFS / systemd-boot setups
   ```

If it still misbehaves, Proxmox officially recommends writing the ISO alone to a USB stick (dd, Rufus, Etcher).

---

## Extra: a technician's Swiss army knife

With a few more ISOs and a folder of portable tools, the same stick covers diagnostics, repair, backup and secure wiping, not just installs.

### Bootable tools

A good set of tools for diagnostics, repair and wiping. All of them boot straight from Ventoy:

| Tool | What it's for |
|---|---|
| [memtest86+](https://www.memtest.org) | RAM test. Let it run a few passes when a PC crashes at random. |
| [Hiren's BootCD PE](https://www.hirensbootcd.org) | A portable Windows packed with tools: disk health (CrystalDiskInfo), sensors (HWiNFO), password reset, data recovery. The most useful one for fixing Windows PCs. |
| [SystemRescue](https://www.system-rescue.org) | Linux repair toolkit: TestDisk / PhotoRec (lost partitions, deleted files), ddrescue (failing disks), GParted, chntpw. |
| [Rescuezilla](https://rescuezilla.com) | Full disk backup and restore with a simple GUI, compatible with Clonezilla images. |
| [GParted Live](https://gparted.org/livecd.php) | Partitioning: create, resize, move, MBR ↔ GPT. |
| [Clonezilla](https://clonezilla.org) | Disk cloning and system images, also to a network share. Faster than Rescuezilla for many PCs. |
| [netboot.xyz](https://netboot.xyz) | Tiny ISO that downloads the installer of dozens of distros from the internet, so you don't need to keep them all on the stick. |
| [ShredOS](https://github.com/PartialVolume/shredos.x86_64) | Secure wipe of every disk with `nwipe`, before selling or handing over a PC. |

> [!WARNING]
> **ShredOS wipes disks**, possibly with very little interaction. Give it a name you can't miss, like `shredos-WIPES-ALL-DISKS.img`, and consider Ventoy's [password plugin](https://www.ventoy.net/en/plugin_password.html) to require a password before it boots.

### Portable Windows tools

The Ventoy partition is still a normal USB drive. Next to the ISOs you can keep a folder of **portable tools** that run straight from the stick on any working Windows PC, with nothing to install. This is what makes the stick a Swiss army knife even when you're not reinstalling anything.

```
Ventoy/
├── Windows/ Linux/ Tools/        ← bootable ISOs
├── ventoy/                       ← Ventoy config
└── Portable/                     ← run from Windows
    ├── Diagnostics/
    ├── Drivers/
    ├── Utilities/
    └── Network/
```

Download the **portable / zip** version of each tool and extract it into its folder:

| Folder | Tool | What it's for | Portable version |
|---|---|---|---|
| Diagnostics | [HWiNFO](https://www.hwinfo.com/download/) | Sensors, temperatures, voltages, full hardware inventory | "Portable" zip |
| Diagnostics | [CrystalDiskInfo](https://crystalmark.info/en/software/crystaldiskinfo/) | Disk health (SMART) | zip version |
| Diagnostics | [CrystalDiskMark](https://crystalmark.info/en/software/crystaldiskmark/) | Disk speed benchmark | zip version |
| Diagnostics | [OCCT](https://www.ocbase.com) | Stress test for CPU, GPU, RAM and PSU with error detection | single exe |
| Diagnostics | [Sysinternals Suite](https://learn.microsoft.com/sysinternals/downloads/sysinternals-suite) | Microsoft's own toolkit: Autoruns (what starts with Windows), Process Explorer, Process Monitor, TCPView | zip |
| Diagnostics | [BlueScreenView](https://www.nirsoft.net/utils/blue_screen_view.html) | Reads blue screen crash dumps and points to the driver involved | zip |
| Drivers | [DDU](https://www.wagnardsoft.com) | Fully removes GPU drivers when they misbehave | self-extracting, no install |
| Drivers | Network drivers | Offline LAN / Wi-Fi drivers (Intel, Realtek, MediaTek) for PCs with no connection after a fresh install | from the chip maker's site |
| Utilities | [7-Zip Portable](https://portableapps.com/apps/utilities/7-zip_portable) | Archives | PortableApps |
| Utilities | [Notepad++](https://notepad-plus-plus.org/downloads/) | Text and config file editor | "portable" zip |
| Utilities | [Everything](https://www.voidtools.com/downloads/) | Instant file search | "portable" zip |
| Utilities | [WizTree](https://diskanalyzer.com/download) | Shows what's eating disk space in seconds | "portable" zip |
| Network | [RustDesk](https://rustdesk.com) | Open source remote support (the debloat removes Quick Assist) | exe runs without installing |
| Network | [WinSCP](https://winscp.net/eng/downloads.php) | File transfer to servers (SFTP, SCP, FTP) | "Portable executables" |
| Network | [Advanced IP Scanner](https://www.advanced-ip-scanner.com) | Finds every device on the local network | pick "Run" instead of "Install" |

> [!TIP]
> Windows already has a lot built in: Reliability Monitor (`perfmon /rel`), Event Viewer, `chkdsk`, `sfc /scannow`, `DISM /Online /Cleanup-Image /RestoreHealth`, and the `ssh` client. Keep a text file in `Portable/` with the commands you use most.

> [!WARNING]
> **What not to carry:** "PC optimizers", registry cleaners, automatic driver updaters, CCleaner and the like. At best they do nothing useful, at worst they bundle other software or break things.

Remember to refresh the tools from time to time, especially HWiNFO and the Crystal tools, which need recent versions to recognize new hardware.
