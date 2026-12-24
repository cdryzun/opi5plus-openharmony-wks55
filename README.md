# Orange Pi 5 Plus (RK3588) OpenHarmony for WKS55FHD001 5.5" MIPI Screen

Prebuilt OpenHarmony 4.0 firmware image adapted for Orange Pi 5 Plus with the 5.5-inch WKS55FHD001 MIPI DSI display and Goodix GT911 touchscreen, plus upcoming OpenHarmony 6.1 LTS source-build releases.

## Current Release: `v4.0-wks55-r1`

- Base image: Orange Pi OS (OH) 4.0 (`OpenHarmony-4.0.10.13` / `Linux 5.10.160`)
- Archive: `OPI5P-OHOS4.0-WKS55-final-update.7z` (`313 MiB`, unpacks to `3.3 GiB` `update.img`)
- Unpacked SHA-256: `3df7b4153ceb355628a7b39556684a004de62f93b5c88c56378dd163d2371d2e`
- Modified partitions: `resource.img`, `boot_linux.img`, `system.img`, `vendor.img` (`userdata.img` retained for clean full-flash overwrite)

### Fixes Included

1. VOP2 `vp3` reassigned to `Cluster0-win0` (`plane-mask = <0x05>`, HDMI/DP disabled) to bypass the `0x40 & 0x80 = 0` `Cluster3` mask mismatch in prebuilt `libdisplay_composer_vendor.z.so`.
2. `display_manager_config.xml` set to `REVERSE_HORIZONTAL` (`4`, upright `1920x1080@60Hz`) and `dpi=180` (`VPR=1.125`, `48 vp` bottom navigation bar).
3. U-Boot and kernel `logo.bmp` / `logo_kernel.bmp` rotated 90 degrees clockwise (`480x800`); `/system/bin/bootanimation` patched 2 bytes (`0x59fb8`, `0x59fc4`) to swap width/height registers for full-screen centered boot animation.
4. `/system/lib64/libdms.z.so` patched 2 instructions (`0x65f44`, `0x66cb4`) to lock `ScreenRotationController` to `ROTATION_270` (`3`) across clean-flash cold boots.
5. `/vendor/bin/seed_recents_landscape.sh` seeds `RecentsModeConfig.json` (`"recentMissionsRowType": "double"`) with dynamic `stat -c %u:%g` UID/GID matching on first boot.

### Verified Scope & Known Boundaries

- Verified: 5.5" MIPI DSI display (`1920x1080@60Hz`), Goodix GT911 touch 1:1 mapping, dual RTL8125B enumeration (`eth0` DHCP tested; `eth1` untested), RTL8852BE Wi-Fi 6 scan (45+ APs; vendor `8852be.ko` logs `BUG: spinlock bad magic` in serial; association/throughput untested), ES8388 ALSA registration (playback/recording untested), Mali-G610 `/dev/mali0` + EGL/GLES links + `render_service` mapping (no `libvulkan.so`, no GPU benchmark), RKNPU v0.8.8 kernel driver + MPP/RGA nodes (no `librknnrt.so`, no model inference or 4K stress test).
- Not supported in prebuilt 4.0 base: OV13855 camera (`ov13855.c` absent from 5.10 kernel) and RTL8852BE USB Bluetooth (`libbt_vendor.z.so` hardcoded to Broadcom UART `/dev/ttyS9`).

### Flash Instructions

```bash
7z x OPI5P-OHOS4.0-WKS55-final-update.7z
sha256sum -c SHA256SUMS.txt
# Enter Maskrom mode on Orange Pi 5 Plus, then flash full image:
upgrade_tool uf OPI5P-OHOS4.0-WKS55-final-update.img
```
