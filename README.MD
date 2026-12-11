# MiuiCamera Leica Mod for Xiaomi 12T (plato)
> Originally adapted from an awesome project: [NaufalSaputraa/PlatoCamera](https://github.com/NaufalSaputraa/PlatoCamera) - Big thanks to them <3

1. Get started by cloning this repo to: `device/xiaomi/plato-miuicamera`
2. Clone [Vendor repo](https://gitlab.com/archcloudy/android_vendor_xiaomi_plato-miuicamera) to: `vendor/xiaomi/plato-miuicamera`
3. Inherit it from `device.mk` in your device tree:
```
# Camera
$(call inherit-product-if-exists, device/xiaomi/plato-miuicamera/device.mk)
```

The Leica 6.0 APK and ten matching vendor camera libraries come from the RHPorts plato module. Keep the pinned blobs in the camera and plato vendor repositories together when updating. The APK uses the ROM platform certificate at build time. Its resource table places the overlayable metadata after the resource types for AAPT2 compatibility.

The vendor APK includes the [AOSP compatibility patch](blob-patches/leica-6.0-aosp.patch) for video camera selection, recorder audio extensions and the Beauty panel. To reproduce the dex changes on version 6.0.001240.1, disassemble the first three dex files with baksmali into `classes/`, `classes2/` and `classes3/` using API 35 and code-offset labels. Apply the patch from their parent directory and assemble each directory with smali using the same API level.

## Credits
- RHPorts (raph) for the Leica 6.0 plato APK, camera HAL fixes and Vidhance settings.
- [NaufalSaputraa/PlatoCamera](https://github.com/NaufalSaputraa/PlatoCamera) - PlatoCamera Project | ANGLE/Mediatek Libs fixes, Adapt to Xiaomi 12T compatibility
- [@HolyBearHome](https://github.com/a406010503) | [@itzdfplayer](https://t.me/itzdfplayer_stash2) | @Sevtinge - MiuiCamera Leica Mod v5.0 + Other Mods
