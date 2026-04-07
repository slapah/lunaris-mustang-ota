# Lunaris AOSP OTA - Pixel 10 Pro XL (mustang)

Personal OTA update server for Lunaris AOSP builds.

## Structure

```
builds/
  mustang.json     # OTA manifest (device checks this for updates)
  *.zip            # ROM zip files (uploaded via GitHub Releases)

overlay/           # Device overlay to point Updater app here
```

## How It Works

1. Build Lunaris for mustang using `~/android/scripts/build-mustang.sh`
2. Run `~/android/scripts/publish-ota.sh` to upload and update the manifest
3. Your phone checks `builds/mustang.json` for updates when on any network

## Build Commands

```bash
# First time setup
cd ~/android/lunaris
repo init -u https://github.com/Lunaris-AOSP/android.git -b lineage-23.2 --git-lfs
repo sync -c -j8 --force-sync --no-clone-bundle --no-tags

# Build
~/android/scripts/build-mustang.sh --sync

# Publish OTA
~/android/scripts/publish-ota.sh /path/to/lunaris-23.2-DATE-mustang.zip
```

## Overlay Installation

The overlay must be included in your device tree. Add to `device/google/mustang/device.mk`:

```makefile
DEVICE_PACKAGE_OVERLAYS += $(LOCAL_PATH)/../../lunaris-mustang-ota/overlay
```

Or symlink the overlay into your device tree after syncing.
