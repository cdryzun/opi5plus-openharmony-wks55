# Orange Pi 5 Plus OpenHarmony Firmware (5.5-inch WKS55FHD001 MIPI)

Prebuilt standalone `update.img` firmware, source patches, and SHA-256 verification files for Orange Pi 5 Plus (RK3588, 4 GB RAM, 32 GB eMMC) with the 5.5-inch WKS55FHD001 MIPI DSI screen and Goodix GT911 touch panel.

## Latest Release: OpenHarmony 7.0.2 (`v7.0.2-wks55-r1`)

- OS and Kernel: `OpenHarmony_MobileOS_7.0.2` (runtime `OpenHarmony-7.1.0.28`, API 26), `Linux 6.6.101` (48-bit VA, `CONFIG_BINDER_ONEWAY_TF_SENDER_INFO=y`)
- Release page: https://github.com/cdryzun/opi5plus-openharmony-wks55/releases/tag/v7.0.2-wks55-r1
- Source manifest: https://github.com/cdryzun/opi5p-ohos70-manifest (tag `v7.0.2-wks55-r1`)
- Architecture highlight: Pure official `device/soc/rockchip/rk3588` base with zero third-party OPC overlay repos (`device/board/orangepi/opi5plus` + `vendor/orangepi/opi5plus`) and zero `foundation/window/window_manager` fork (RK3588 RGA3 hardware scanout rotation in `display_composer_vendor`).
- Artifacts:
  - `OPI5P-OHOS7.0.2-WKS55-v7.0.2-r1.img.7z` (`650.71 MiB` / `682,322,831` bytes, unpacks to `3.76 GiB` / `4,036,768,330` bytes standalone `OPI5P-OHOS7.0.2-WKS55-final-update.img`)
  - `opi5p-ohos70-patches-v7.0.2-r1.tar.gz` (`6.85 KiB` / `7,010` bytes, `0/0` numeric owner, 7 clean text unified diffs for modified upstream repos; new board/vendor trees and binary firmware live in the pinned GitHub repositories)
  - `SHA256SUMS.txt` (`314` bytes)

### Clean-Flash Cold-Boot Verification Status (OpenHarmony 7.0.2)

| Subsystem | Status | Verified Result |
| :--- | :--- | :--- |
| System & UART | Pass | `OpenHarmony-7.1.0.28` (API 26), `Linux 6.6.101`, `const.product.model=Orange Pi 5 Plus`; `702 KiB` cold-boot UART log has zero panic/oops/spinlock/IOMMU page fault/Mali fault; `/data/log/faultlog/faultlogger/` stays empty (`0` crashes) |
| 5.5-inch MIPI & GT911 Touch | Pass | Native `1920x1080` landscape (nominal `60 Hz`, measured VBlank avg `17.23 ms` / `~58.04 Hz`) via RK3588 RGA3 `IM_HAL_TRANSFORM_ROT_90` hardware scanout rotation (3-slot `DrmGemBuffer` ring, ~`1.5 ms`/frame, zero `window_manager` fork); upright U-Boot Logo, boot animation, OOBE, SceneBoard desktop, and all preinstalled apps; GT911 (`i2c-7/7-0014`) 1:1 aligned |
| OV13855 Camera (`isp-linux-6.6` + RKAIQ 3A) | Pass | Official 7.0.2 `librkaiq.so` + `ispserver`, `camera_host_config.hcs` aligned to `BACK` with `3=YCRCB_420_SP` and `4=JPEG`; `PREVIEW` (`640x480`/`1280x960`) and `STILL_CAPTURE` (`4096x3072`) dual streams run with natural 3A color, zero stretch, and `18 MiB` shutter JPEG capture on zero-patch cold boot |
| ArkWeb & Mali-G610 GPU | Pass | Mali-G610 `g7p0` native GLES 3.2 `173.93 FPS`, Vulkan `1.2.309`; ArkWeb `com.ohos.browser` WebGL2 (`Mali-G610 (ARM)`) runs at `55~60 FPS` (`600~700 MHz`, `21~22%` load) with zero `SIGSYS` and zero GPU fault |
| Dual 2.5G Ethernet (RTL8125B) | Partial | Both `eth0`/`eth1` load `rtl8125b-2` firmware, advertise `2500baseT/Full`, disable EEE/CLKPM/L1, 1024-desc rings, A76 IRQ affinity (`CPU4`/`CPU5`) + RPS `f0` + BBR/FQ; `eth0` verified against a wired 1G peer at `929 / 933 Mbps` TX (1/4 streams) and `938 / 939 Mbps` RX (1/4 streams), 0 drops/errors; 2.5G throughput and `eth1` await a 2.5G switch |
| Wi-Fi 6 & USB Bluetooth (`0bda:b85b`) | Pass | Requires user-installed M.2 E-Key RTL8852BE module; mainline `rtw89_8852be` (CN regdom, zero spinlock panic) scans 2.4G/5G APs and associates on 5 GHz (`5200 MHz`, `720 Mbps`, RSSI `-44 dBm`, 0% gateway ping loss); USB Bluetooth `hci0` stays online, `com.ohos.settings` pre-granted `ACCESS_BLUETOOTH` passes `startBluetoothDiscovery, result : true` and receives BLE advertisements |
| CPU & ES8388 HDF Audio | CPU Pass / Audio Partial | 8 cores online (`32.3~33.3 C`, 0 zombies); DTS `headset_gpio` fix registers `/dev/hdf_audio_{control,render,capture}` with `audio_host:audio_host 0660` permissions and `AudioPolicyService` `SPEAKER`/`MIC` (`44100 Hz`); physical 3.5 mm speaker/mic acoustics await hardware connection |
| RGA3 / MPP / RKNPU / NNRt | Pass | RGA3 `v1.10.1_[10]` drives 60fps rotation scanout; MPP (`libmpp.z.so`) H.264/H.265 DEC & H.264 ENC (`avg=0.63 ms`); zero `LD_LIBRARY_PATH` `/vendor/lib64/librknnrt.so` (`v2.4.1b0`) runs 3-core `yolov8n_rk3588_i8.rknn` at `22.710 ms` / `44.03 FPS` (clean `0%` load on exit); `nnrt_host` + `libnpu_vdi_impl_2.1.z.so` online |

### Flash via Maskrom (OpenHarmony 7.0.2)

```bash
(
  set -euo pipefail
  grep -E '^[0-9a-fA-F]{64} [ *](\./)?OPI5P-OHOS7\.0\.2-WKS55-v7\.0\.2-r1\.img\.7z$' SHA256SUMS.txt | sha256sum -c -
  7z x OPI5P-OHOS7.0.2-WKS55-v7.0.2-r1.img.7z
  grep -E '^[0-9a-fA-F]{64} [ *](\./)?OPI5P-OHOS7\.0\.2-WKS55-final-update\.img$' SHA256SUMS.txt | sha256sum -c -
  ld_out=$(upgrade_tool ld)
  echo "$ld_out"
  test "$(printf '%s\n' "$ld_out" | grep -c 'DevNo=')" -eq 1
  test "$(printf '%s\n' "$ld_out" | grep -c 'Vid=0x2207,Pid=0x350b')" -eq 1
  test "$(printf '%s\n' "$ld_out" | grep -c 'Mode=Maskrom')" -eq 1
  read -r -p "Verify Vid/Pid and LocationID match your Orange Pi 5 Plus, then type YES: " confirm
  test "$confirm" = "YES"
  upgrade_tool uf OPI5P-OHOS7.0.2-WKS55-final-update.img
)
```

Warning: `upgrade_tool uf` overwrites all eMMC partitions including `userdata`. Disconnect other Rockchip devices and back up any data before flashing.

---

## Previous Release: OpenHarmony 6.1 LTS (`v6.1lts-wks55-r1`)

- OS and Kernel: `OpenHarmony-6.1.0.35` (API 23), `Linux 6.6.101` (48-bit VA, `PID_NS`/`IPC_NS`/`USER_NS`/`CGROUP_PIDS`)
- Release page: https://github.com/cdryzun/opi5plus-openharmony-wks55/releases/tag/v6.1lts-wks55-r1
- Source manifest: https://github.com/cdryzun/opi5p-ohos61-manifest (tag `v6.1lts-wks55-r1`)
- Artifacts:
  - `OPI5P-OHOS6.1LTS-WKS55-v6.1lts-r1.img.7z` (`724 MiB` / `759,323,355` bytes, unpacks to `3.8 GiB` / `4,086,315,594` bytes standalone `OPI5P-OHOS6.1LTS-WKS55-final-update.img`)
  - `opi5p-ohos61-patches-v6.1lts-r1.tar.gz` (`27 KiB`, clean text unified diffs across all 8 modified repositories; binary firmware blobs and `librkaiq.z.so` live in the pinned GitHub fork repositories)
  - `SHA256SUMS.txt`

## Earlier Release: OpenHarmony 4.0

See existing OpenHarmony 4.0 releases on the GitHub Releases page for the Linux 5.10 prebuilt overlay release.
