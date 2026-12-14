# PixelOS 17 Changelog — OnePlus Ace 6 (`ktm` / `PLQ110`)

## Initial Release (Pending v1 Build)
- Built from clean upstream PixelOS 17 (`seventeen`, Android 17) + fresh LineageOS 24.0 device trees
- Native `LineageOS 24.0` `vendor/codeaurora/telephony` & SM8750 QCOM-CAF HALs (full VoLTE / 5G NR SA VoNR calling)
- Standard Android 15 GKI inline Linux `6.6.164-android15-8-g2d6daf0b0524` kernel (BakaSU + SuSFS + Stealth Hardening + Baseband Guard + NoMount + NTSync + Droidspaces + AmneziaWG + zstd 1.5.7)
- Stock ColorOS 16 `odm/bin/hw/ufcsd` fast-charge daemon + native OPLUS fast-charge lockscreen status (`/sys/class/oplus_chg/battery/fast_charge`)
- Device-local `android.hardware.health-service.oplus` Health HAL reading `/sys/class/oplus_chg/battery/battery_soh` for accurate Android 17 `batteryStateOfHealth` and Battery Info maximum capacity reporting
- Stock OPLUS Face Unlock HAL enabled (`ParanoidSense` disabled) + Ultrasonic UDFPS
- Native PixelOS 17 `Updater` (`net.pixelos.ota`) online Virtual A/B OTA support
