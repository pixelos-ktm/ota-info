# PixelOS 17 Changelog — OnePlus Ace 6 (`ktm` / `PLQ110`)

## 2026-12-14 — Initial Release (`PixelOS_ktm-17.0-20261214-1221-UNOFFICIAL`)
- Built from clean upstream PixelOS 17 (`seventeen`, Android 17, `2026-12-01` security patch) + fresh LineageOS 24.0 device trees
- Native `LineageOS 24.0` `vendor/codeaurora/telephony` & SM8750 QCOM-CAF HALs (full VoLTE / 5G NR SA VoNR calling)
- Standard Android 15 GKI inline Linux `6.6.164-android15-8-g2d6daf0b0524` kernel (BakaSU + SuSFS + Stealth Hardening + Baseband Guard + NoMount + NTSync + Droidspaces + AmneziaWG + zstd 1.5.7)
- Stock ColorOS 16 `odm/bin/hw/ufcsd` fast-charge daemon + native OPLUS fast-charge lockscreen status (`/sys/class/oplus_chg/battery/fast_charge`)
- Device-local `android.hardware.health-service.oplus` Health HAL reading `/sys/class/oplus_chg/battery/battery_soh` for accurate Android 17 `batteryStateOfHealth` and Battery Info maximum capacity reporting
- Stock OPLUS Face Unlock HAL enabled (`ParanoidSense` disabled) + Ultrasonic UDFPS
- Native PixelOS 17 `Updater` (`net.pixelos.ota`) online streaming Virtual A/B OTA support
- Signed with permanent private `PIXELOS-KTM` release keys (non-AOSP Subject DN; future updates support seamless online A/B OTA)

### Matching Companion Downloads (SourceForge)
- **BakaSU Manager (APK v2 verified, matching `ee6f4c6d`)**: https://downloads.sourceforge.net/project/pixelos-ktm/ktm/bakasu-manager/BakaSU_v4.2.0-rc3_35308-arm64-v8a-release_ee6f4c6d.apk
- **NoMount Metamodule (same-commit `d18aecb`, arm64)**: https://downloads.sourceforge.net/project/pixelos-ktm/ktm/nomount-module/NoMount-v2.3.1-dev-d18aecb-860-arm64.zip
