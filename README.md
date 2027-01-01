# 🐉 kali-nethunter-a04s

Official-style **Kali NetHunter** image/package builder for the **Samsung Galaxy A04s (`SM-A047F/DS`, Exynos 850, Linux `4.19.198`)**, powered by the [**VoltHunter-A047F**](https://github.com/wrecked-crab/VoltHunter-A047F) custom kernel.

[![Latest Release](https://img.shields.io/github/v/release/wrecked-crab/kali-nethunter-a04s?label=Latest%20Release&style=for-the-badge)](https://github.com/wrecked-crab/kali-nethunter-a04s/releases/latest)
[![Kernel](https://img.shields.io/badge/Kernel-VoltHunter--A047F-blue?style=for-the-badge)](https://github.com/wrecked-crab/VoltHunter-A047F)

## 📦 What's inside each release
- **VoltHunter-A047F AK3 Kernel** (`VoltHunter-A047F-AK3.zip`): CPU `performance`, Mali-G52 **1001 MHz**, 8 GB LZ4 ZRAM, Kali NetHunter core, USB HID/BadUSB, WireGuard, all in-tree 4.19 Wi-Fi / BT / Ethernet / Serial drivers.
- **TP-Link Archer T2U Plus (`RTL8821AU`)**: `8821au.ko` bundled and copied to `/data/local/wifi_modules/8821au.ko`.
- **Official Kali NetHunter APKs**: NetHunter, NetHunter KeX, NetHunter Terminal, NetHunter Store.
- **Official Kali ARM64 Rootfs**: Choose `minimal` (default, fits under GitHub's 2 GB limit), `nano`, or `none` (apps + kernel only) when running the GitHub Action.

## 🛠️ How to install
1. Download the latest `nethunter-a04s-oneui-volthunter-kalifs-minimal.zip` from [**Releases**](https://github.com/wrecked-crab/kali-nethunter-a04s/releases/latest).
2. Flash the zip in **Magisk** — it extracts:
   - Wi-Fi modules → `/data/local/wifi_modules/`
   - APKs, `VoltHunter-A047F-AK3.zip`, and `kalifs-arm64-*.tar.xz` → `/sdcard/Download/NetHunter/`
3. Flash **`VoltHunter-A047F-AK3.zip`** in Kernel Flasher / TWRP *(if you haven't already)*.
4. Install the APKs from `/sdcard/Download/NetHunter/`, open **NetHunter → Kali Chroot Manager**, and restore the bundled `kalifs-arm64-*.tar.xz`.
5. Plug in your **TP-Link Archer T2U Plus** via OTG and run:
   ```sh
   su -c "insmod /data/local/wifi_modules/8821au.ko"
   ```

> **Note:** Always back up your stock `boot.img` before flashing any custom kernel.

## 🙏 Credits
- [Kali NetHunter Installer](https://gitlab.com/kalilinux/nethunter/build-scripts/kali-nethunter-installer)
- [VoltHunter-A047F Kernel](https://github.com/wrecked-crab/VoltHunter-A047F)
- [morrownr/8821au-20210708](https://github.com/morrownr/8821au-20210708)
