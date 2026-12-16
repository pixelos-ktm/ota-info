# PixelOS 17 Changelog — OnePlus Ace 6 (`ktm` / `PLQ110`)

## 2026-12-16 — v2 Major Performance & Stack Upgrade (`PixelOS_ktm-17.0-20261215-1542-UNOFFICIAL`)

### Scheduling, Graphics & ART
- **Lineage `libperfmgr` Power HAL + ADPF**: Migrated from legacy QTI Power HAL to `android.hardware.power-service.lineage-libperfmgr` with SM8750-calibrated `powerhint.json`, 5 ADPF PID + `uclamp` profiles (`DEFAULT`/`SF`/`HWUI`/`GAME`/`LOW_POWER`), `debug.hwui.use_hint_manager` & `debug.sf.enable_adpf_cpu_hint`, full SEPolicy `sys_nice`/`setsched` permissions, `power-ext-oplus` DT2W preserved, and `fas-rs` compatibility (`GAME` leaves CPU freq caps untouched). Added opt-out switch `persist.vendor.powerhal.disable=1` (reboot) for users who prefer third-party global schedulers (Scene/Uperf).
- **SurfaceFlinger Skia Graphite (Vulkan)**: Upgraded RenderEngine from legacy OpenGL ES Ganesh to Android 17 Skia Graphite Vulkan (`debug.renderengine.graphite=true` + precompiled pipeline disk cache).
- **ART Oryon & Flagship Heap**: Switched `TARGET_CPU_VARIANT := oryon` with `dalvik.vm.isa.arm64.features=runtime` (unlocks full `crc,lse,fp16,dotprod` HWCAP in ART JIT/AOT), upgraded Dalvik Heap (`24m / 512m / 768m / 48m`), tuned 6+2 Oryon `dex2oat` thread affinity, and enabled full `speed` AOT preopt for `NexusLauncherRelease`, `Settings`, and `SystemUI`.
- **Background `cpuset` & PinnerService**: Tightened `background` (`0-1`) and `system-background` (`0-1,4-5`) cpusets to align with `core_ctl`; fixed upstream `config_pinnerHomePinBytes` typo (`6MB → 60MB`) for stable Pixel Launcher residency.

### Memory, Storage & Filesystems
- **Android 17 Rust `mmd` 3-Tier ZRAM Pipeline**: Handed over `zram0` cleanly to native `mmd` — **75% RAM size** (~9 GiB on 12 GB / ~11.1 GiB on 16 GB), **`lz4`** hot primary + automatic idle **`zstd`** recompression + **2 GiB encrypted Writeback** capped at **1 GiB/day** (min 2 GiB free), with `vm.page-cluster=0`.
- **mTHP (`contpte` 64KB) + MGLRU + Cgroup v2 + LMKD PSI**: Enabled `hugepages-64kB=always` + `16kB=madvise` (`defrag=never`, `shrink_underused=1`), MGLRU `min_ttl_ms=1000`, `/sys/fs/cgroup/system/memory.min=384 MiB`, and calibrated `ro.lmk.*` PSI thresholds for 12/16 GB RAM.
- **Full Dynamic EROFS + F2FS `atgc,gc_merge` + UFS Read-Ahead**: Migrated `system`/`system_ext`/`product` to compressed `erofs` (`lz4hc,9` + block deduplication), enabled `atgc,gc_merge` on `/data`, and lowered post-boot UFS `read_ahead_kb` to `128KB`.

### Kernel (`6.6.164-android15-8-g2d6daf0b0524`) & Connectivity
- **Compiler & Sched/IO/Net**: Built with **Clang ThinLTO + AutoFDO** (`kernel.afdo`) + link-time **MLGO** + `-mtune=oryon-1`; enabled **BORE 5.9.6** CPU scheduler, **ADIOS** default I/O scheduler, **BBRv3 + Fair Queue (`fq`)** compile-time defaults, `FQ_PIE`/`TTL`/`HL`/`kTLS`, and fixed `fs/susfs.c` ADB socket hiding.
- **Wi-Fi 7 Hotspot & Monet Fix**: Enabled `WIFI_FEATURE_HOSTAPD_11BE` (802.11be hotspot) and fixed Clean Flash first-boot Monet dynamic wallpaper color extraction (`PixelOSThemingDefaultsOverlayKtm`).

### Notes for Users
- **Do NOT install third-party ZRAM / Swap modules** — they will conflict with Android 17 native `mmd` 3-tier ZRAM.
- **Third-party schedulers**: `fas-rs` works out of the box. If you insist on using Scene global scheduler / Uperf, run `su -c 'setprop persist.vendor.powerhal.disable 1'` and reboot so `libperfmgr` yields cleanly while keeping DT2W.

### Matching Companion Downloads (Cloudflare R2 CDN)
- **Download Portal**: https://pixelos.929652.xyz/
- **Fastboot Images & SHA256SUMS**: `https://pixelos.929652.xyz/ktm/images/` (`boot.img`, `init_boot.img`, `vendor_boot.img`, `dtbo.img`, `recovery.img`, `SHA256SUMS.txt`)
- **BakaSU Manager (APK v2 verified, matching `ee6f4c6d`)**: https://pixelos.929652.xyz/ktm/bakasu-manager/BakaSU_v4.2.0-rc3_35308-arm64-v8a-release_ee6f4c6d.apk
- **NoMount Metamodule (same-commit `d18aecb`, arm64)**: https://pixelos.929652.xyz/ktm/nomount-module/NoMount-v2.3.1-dev-d18aecb-860-arm64.zip

---

## 2026-12-14 — Initial Release (`PixelOS_ktm-17.0-20261214-1221-UNOFFICIAL`)
- Built from clean upstream PixelOS 17 (`seventeen`, Android 17, `2026-12-01` security patch) + fresh LineageOS 24.0 device trees
- Native `LineageOS 24.0` `vendor/codeaurora/telephony` & SM8750 QCOM-CAF HALs (full VoLTE / 5G NR SA VoNR calling)
- Standard Android 15 GKI inline Linux `6.6.164-android15-8-g2d6daf0b0524` kernel (BakaSU + SuSFS + Stealth Hardening + Baseband Guard + NoMount + NTSync + Droidspaces + AmneziaWG + zstd 1.5.7)
- Stock ColorOS 16 `odm/bin/hw/ufcsd` fast-charge daemon + native OPLUS fast-charge lockscreen status (`/sys/class/oplus_chg/battery/fast_charge`)
- Device-local `android.hardware.health-service.oplus` Health HAL reading `/sys/class/oplus_chg/battery/battery_soh` for accurate Android 17 `batteryStateOfHealth` and Battery Info maximum capacity reporting
- Stock OPLUS Face Unlock HAL enabled (`ParanoidSense` disabled) + Ultrasonic UDFPS
- Native PixelOS 17 `Updater` (`net.pixelos.ota`) online streaming Virtual A/B OTA support
- Signed with permanent private `PIXELOS-KTM` release keys (non-AOSP Subject DN; future updates support seamless online A/B OTA)
