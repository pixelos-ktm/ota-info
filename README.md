# PixelOS 17 OTA Metadata (`pixelos-ktm`)

OTA update feed consumed by PixelOS 17's native `Updater` (`net.pixelos.ota`) via `PixelOSUpdaterOverlayKtm`:

- Feed URL: `https://raw.githubusercontent.com/pixelos-ktm/ota-info/main/ktm.json`
- Changelog URL: `https://raw.githubusercontent.com/pixelos-ktm/ota-info/main/changelogs/ktm.md`

Schema conforms strictly to `PixelOS-AOSP/android_packages_apps_Updater` (`NetworkUpdate.kt`, Android 17):
- Required fields per file: `filename`, `os_patch_level`, `os_sdk_level`, 64-char lowercase `sha256`, `size`, HTTPS `url`
- Optional streaming Virtual A/B field: `ota_property_files` (auto-extracted by `pixelos_ktm_manifest/scripts/gen_ota_json.py`)
