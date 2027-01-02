# 🐉 kali-nethunter-a04s

**Kali NetHunter Magisk Module** for the **Samsung Galaxy A04s (`SM-A047F/DS`, Exynos 850, Linux `4.19.198`)**, powered by the [**VoltHunter-A047F**](https://github.com/wrecked-crab/VoltHunter-A047F) custom kernel.

[![Latest Release](https://img.shields.io/github/v/release/wrecked-crab/kali-nethunter-a04s?label=Latest%20Release&style=for-the-badge)](https://github.com/wrecked-crab/kali-nethunter-a04s/releases/latest)
[![Kernel](https://img.shields.io/badge/Kernel-VoltHunter--A047F-blue?style=for-the-badge)](https://github.com/wrecked-crab/VoltHunter-A047F)
[![Build](https://img.shields.io/github/actions/workflow/status/wrecked-crab/kali-nethunter-a04s/build-nethunter.yml?label=Build&style=for-the-badge)](https://github.com/wrecked-crab/kali-nethunter-a04s/actions)

---

## 📦 What's inside each release

| File | Size | Description |
|------|------|-------------|
| `nethunter-a04s-magisk-<variant>-<build>.zip` | ~150 MB | **Main Magisk module** (flash in Magisk Manager) |
| `kali-nethunter-rootfs-minimal-arm64.tar.xz` | ~121 MB | Minimal rootfs (core tools only) |
| `kali-nethunter-rootfs-nano-arm64.tar.xz` | ~172 MB | Nano rootfs (core + essential pentest tools) |
| `kali-nethunter-rootfs-full-arm64.tar.xz` | ~1.7 GB | Full rootfs (complete Kali toolset) |

### Module Contents
- **VoltHunter-A047F Kernel** (embedded `VoltHunter-A047F-AK3.zip`): CPU `performance`, Mali-G52 **1001 MHz**, 8 GB LZ4 ZRAM, NetHunter core, USB HID/BadUSB, WireGuard, all in-tree 4.19 Wi-Fi/BT/Ethernet/Serial drivers
- **TP-Link Archer T2U Plus (`RTL8821AU`)**: `8821au.ko` → `/data/local/wifi_modules/8821au.ko`
- **Official NetHunter APKs**: NetHunter, NetHunter KeX, NetHunter Terminal, NetHunter Store
- **Bundled Rootfs**: `none` (default), `minimal`, or `nano` — chosen at build time
- **Extra Tools** (in `/sdcard/Download/NetHunter/tools/`):
  - `download-rootfs.sh` — Download any rootfs variant
  - `chroot-manager.sh` — Start/stop/shell into Kali chroot manually
  - `load-wifi.sh` — Load 8821au.ko for Archer T2U Plus
  - `nethunter-boot.sh` — Boot hooks for Termux:Boot/Tasker

---

## 🛠️ Two Installation Methods

### 📖 GUIDE 1: Via NetHunter App (Recommended)
*Uses the app's built-in downloader — handles checksums, extraction, chroot setup automatically.*

#### 1. Flash Magisk Module
- Open **Magisk Manager** → **Modules** → **Install from storage**
- Select `nethunter-a04s-magisk-<variant>-<build>.zip`
- Reboot

#### 2. Flash Kernel
- After reboot, module extracts files to `/sdcard/Download/NetHunter/`
- Flash `VoltHunter-A047F-AK3.zip` in **Kernel Flasher** / **TWRP**
- Reboot

#### 3. Install APKs
- Install all APKs from `/sdcard/Download/NetHunter/`

#### 4. Install Rootfs (via NetHunter App)
- Open **NetHunter app** → **Kali Chroot Manager**
- Tap **"Download & Install"** (or "Install" if using bundled rootfs)
- Select variant:
  - **Minimal** (~121 MB) — core tools only
  - **Nano** (~172 MB) — core + essential pentest tools
  - **Full** (~1.7 GB) — complete Kali toolset
- Wait for download, verification, and extraction
- Tap **"Start Kali"** when done

#### 5. Archer T2U Plus Wi-Fi
```sh
su -c "insmod /data/local/wifi_modules/8821au.ko"
```

---

### 📖 GUIDE 2: Manual Rootfs + Repack Method
*For users who want full control / offline install / custom rootfs / want `full` rootfs pre-bundled.*

#### Prerequisites
- Downloaded Magisk module zip (`nethunter-a04s-magisk-none-<build>.zip`)
- Downloaded rootfs `.tar.xz` from release (minimal/nano/**full**)
- PC with `zip`/`unzip` **or** Android with Termux/RAR/ZArchiver

#### Steps

**1. Extract the Magisk module**
```sh
unzip nethunter-a04s-magisk-none-<build>.zip -d nethunter-mod
```

**2. Copy rootfs into module**
```sh
# For full rootfs (~1.7 GB):
cp kali-nethunter-rootfs-full-arm64.tar.xz nethunter-mod/kalifs-arm64-full.tar.xz

# For minimal:
cp kali-nethunter-rootfs-minimal-arm64.tar.xz nethunter-mod/kalifs-arm64-minimal.tar.xz

# For nano:
cp kali-nethunter-rootfs-nano-arm64.tar.xz nethunter-mod/kalifs-arm64-nano.tar.xz
```

**3. Repack as Magisk module** (preserve structure!)
```sh
cd nethunter-mod
zip -r6 ../nethunter-a04s-magisk-full-repack.zip .
```
⚠️ **Critical**: Must use `-r6` (store compression) and run from **INSIDE** the folder to keep paths correct.

**4. Flash repacked module**
- Transfer `nethunter-a04s-magisk-full-repack.zip` to phone
- Flash in Magisk Manager → Modules → Install from storage
- Reboot

**5. Flash Kernel & Install APKs** (same as Guide 1, steps 2–3)

**6. Rootfs is already in place** — open NetHunter app → Kali Chroot Manager → **"Restore"** → select the bundled rootfs

#### ⚠️ Common Pitfalls (Guide 2)
| Issue | Cause | Fix |
|-------|-------|-----|
| `module.prop not found` | Wrong zip structure | `module.prop` must be at ZIP root |
| Magisk fails to install | Used deflate compression | Use `zip -r6` (store), not `zip -r9` |
| Missing scripts | Extracted to subfolder | Run `zip` from **inside** extracted folder |
| Chroot won't start | Bind mounts failed | Run `chroot-manager.sh start` from tools |

---

## 🔧 Extra Tools (in `/sdcard/Download/NetHunter/tools/`)
```sh
# Download rootfs manually (minimal/nano/full)
sh download-rootfs.sh full

# Manage chroot manually
sh chroot-manager.sh start
sh chroot-manager.sh shell
sh chroot-manager.sh stop

# Load Wi-Fi module
sh load-wifi.sh

# Boot hooks (add to Termux:Boot or Tasker)
sh nethunter-boot.sh
```

---

## ⚙️ Build Variants (GitHub Actions)
Run the workflow manually with:
| Input | Options | Default | Description |
|-------|---------|---------|-------------|
| `rootfs_bundled` | `none`, `minimal`, `nano` | `none` | Rootfs bundled **inside** Magisk module |
| `include_extra` | `true`, `false` | `true` | Include helper tools/scripts |

> **Note:** `full` rootfs (1.7 GB) is **never bundled** (exceeds 2 GB limit). It's always a separate release asset. Use Guide 2 to bundle it yourself.

---

## 🙏 Credits
- [Kali NetHunter Installer](https://gitlab.com/kalilinux/nethunter/build-scripts/kali-nethunter-installer)
- [VoltHunter-A047F Kernel](https://github.com/wrecked-crab/VoltHunter-A047F)
- [morrownr/8821au-20210708](https://github.com/morrownr/8821au-20210708)
- [osm0sis/AnyKernel3](https://github.com/osm0sis/AnyKernel3)

---

> **Warning:** Always back up your stock `boot.img` before flashing any custom kernel.
> Rootfs is NOT bundled by default (saves ~180 MB). Download it in the NetHunter app (Guide 1) or use Guide 2 for offline/full.