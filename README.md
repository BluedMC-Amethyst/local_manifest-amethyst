# amethyst local manifest (seventeen-oss)

This branch builds LineageOS 24 for amethyst with the kernel, every kernel
module that has source, and the DTB/DTBO all built from source:

| Manifest | Projects |
|---|---|
| `amethyst.xml` | Device (`seventeen-oss`), vendor, hardware, sepolicy, MiuiCamera, ViPER4AndroidFX, LunarisDolby |
| `amethyst-kernel.xml` | Kernel, clang r487747c, Xiaomi's flourite DT and module sources, and the SM7635 modules from LineageOS's Fairphone (Gen. 6) tree |

Clone this branch into `.repo/local_manifests` inside your ROM source tree:
```bash
git clone -b seventeen-oss https://github.com/BluedMC-Amethyst/local_manifest-amethyst.git .repo/local_manifests
```

Then sync and build:
```bash
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
source build/envsetup.sh
breakfast amethyst userdebug
m bacon
```

`source build/envsetup.sh` reassembles clang's `bin/clang-17` the first time it
runs ("including vendor/xiaomi/amethyst-clang/vendorsetup.sh").

Delete `amethyst-kernel.xml` to build with the stock prebuilt kernel. The
device tree detects that the kernel is missing and falls back to stock.
To choose explicitly, pass `TARGET_BUILD_KERNEL_FROM_SOURCE=true` or `false`.

The source kernel has not been validated on hardware yet. The `seventeen`
and `seventeen-miuicamera` branches stay on the stock kernel.
