# Orange Pi 5 Plus OpenHarmony Firmware (5.5-inch WKS55FHD001 MIPI)

Prebuilt standalone `update.img` firmware, source patches, and SHA-256 verification files for Orange Pi 5 Plus (RK3588, 4 GB RAM, 32 GB eMMC) with the 5.5-inch WKS55FHD001 MIPI DSI screen and Goodix GT911 touch panel.

## Latest Release: OpenHarmony 6.1 LTS (`v6.1lts-wks55-r1`)

- OS and Kernel: `OpenHarmony-6.1.0.35` (API 23), `Linux 6.6.101` (48-bit VA, `PID_NS`/`IPC_NS`/`USER_NS`/`CGROUP_PIDS`)
- Release page: https://github.com/cdryzun/opi5plus-openharmony-wks55/releases/tag/v6.1lts-wks55-r1
- Source manifest: https://github.com/cdryzun/opi5p-ohos61-manifest (tag `v6.1lts-wks55-r1`)
- Artifacts:
  - `OPI5P-OHOS6.1LTS-WKS55-v6.1lts-r1.img.7z` (`724 MiB` / `759,323,355` bytes, unpacks to `3.8 GiB` / `4,086,315,594` bytes standalone `OPI5P-OHOS6.1LTS-WKS55-final-update.img`)
  - `opi5p-ohos61-patches-v6.1lts-r1.tar.gz` (`27 KiB`, clean text unified diffs across all 8 modified repositories; binary firmware blobs and `librkaiq.z.so` live in the pinned GitHub fork repositories)
  - `SHA256SUMS.txt`

### Clean-Flash Cold-Boot Verification Status

| Subsystem | Status | Verified Result |
| :--- | :--- | :--- |
| System & UART | Pass | `OpenHarmony-6.1.0.35`, `Linux 6.6.101`, zero panic/oops/spinlock BUG, zero `JITINFO: mprotect` false denials, zero `access_tokenid TYPE=84` spam, zero crashes in `/data/log/faultlog/faultlogger/` |
| 5.5-inch MIPI & GT911 Touch | Pass | Upright `1920x1080@60Hz` (`DPI=180`), `const.window.force_follow_desktop=1` keeps all 9 preinstalled apps upright in landscape, 1:1 touch alignment |
| OV13855 Camera (`rkisp_v6` + RKAIQ 3A) | Pass | Linux 6.6 UAPI-aligned `librkaiq.z.so` + `ispserver` auto-start with natural color and auto-exposure; `sensorOrientationSupported = "0"` removes 1.78x horizontal stretch (`1440x1080`, `TransformType: 0`, uniform 2.25x 4:3 scaling) |
| ArkWeb Chromium 132 & Mali-G610 GPU | Pass | Fixed OHOS Linux 6.6 `mm/mprotect.c` uninitialized `error` before `find_jit_memory_lhck`; `com.wifiservice.portallogin:render` stays alive with zero `SIGABRT`/`SIGSYS`, WebGL2 (`Mali-G610`) runs at `58~60 FPS` (`1.0 GHz`); native GLES 3.2 `249.25 FPS`; Vulkan `1.2.309` |
| Dual 2.5G Ethernet (RTL8125B) | Partial | Both `eth0`/`eth1` load `rtl8125b-2_0.0.2`, advertise `2500baseT/Full`, disable ASPM/CLKPM/EEE, 1024-desc rings, A76 IRQ/RPS, BBR/FQ; `eth0` verified at 1G peer line rate (`943.67 Mbps` TX / `937.18 Mbps` RX in separate unidirectional runs, 0% loss); 2.5G throughput and `eth1` await a 2.5G switch |
| Wi-Fi 6 & USB Bluetooth (`0bda:b85b`) | Pass | Mainline `rtw89_8852be` + `regulatory.db` scans 10+ APs and connects via DHCP; Bluetooth uses `HCI_CHANNEL_USER`, stays online past 12s without 5s `SIGTERM`, discovers BT/BLE devices |
| ES8388 Audio | Partial | `cardId: 0` with bench-bringup `/dev/snd/{controlC0,pcmC0D0p,pcmC0D0c}` `0666` permissions (harden to audio HAL group `0660` for production); software `Hpae` playback path verified; physical speaker/mic acoustics await 3.5 mm hardware |
| RGA / MPP / RKNPU | Pass | RGA `1080p RGBA -> 640x480 NV12` `178.93 FPS`; MPP H.264 enc/dec loopback `1155.33 / 649.01 FPS`; RKNPU v0.9.8 / RKNN v1.6.0 `mobilenet_v1` `393.95 FPS`, 3-core `yolov8n` `31.21 FPS` |

### Flash via Maskrom

```bash
(
  set -euo pipefail
  7z x OPI5P-OHOS6.1LTS-WKS55-v6.1lts-r1.img.7z
  grep -E '^[[:xdigit:]]{64} [ *]OPI5P-OHOS6\.1LTS-WKS55-final-update\.img$' SHA256SUMS.txt | sha256sum -c -
  ld_out=$(upgrade_tool ld)
  echo "$ld_out"
  test "$(printf '%s\n' "$ld_out" | grep -c 'DevNo=')" -eq 1
  test "$(printf '%s\n' "$ld_out" | grep -c 'Vid=0x2207,Pid=0x350b')" -eq 1
  test "$(printf '%s\n' "$ld_out" | grep -c 'Mode=Maskrom')" -eq 1
  read -r -p "Verify Vid/Pid and LocationID match your Orange Pi 5 Plus, then type YES: " confirm
  test "$confirm" = "YES"
  upgrade_tool uf OPI5P-OHOS6.1LTS-WKS55-final-update.img
)
```

Warning: `upgrade_tool uf` overwrites all eMMC partitions including `userdata`. Disconnect other Rockchip devices and back up any data before flashing.

## Previous Release: OpenHarmony 4.0

See existing OpenHarmony 4.0 releases on the GitHub Releases page for the Linux 5.10 prebuilt overlay release.
