# amethyst local manifest (seventeen-oss)

This branch builds LineageOS 24 for amethyst with the kernel, every kernel
module that has source, and the DTB/DTBO all built from source:

| Manifest | Projects |
|---|---|
| `amethyst.xml` | Device, vendor, hardware, sepolicy, MiuiCamera, ViPER4AndroidFX, LunarisDolby |
| `amethyst-kernel.xml` | `android_kernel_xiaomi_sm7635` (kernel), `-devicetrees` (DTB/DTBO, matched to stock) and `-modules` (LineageOS FP6's SM7635 modules, Xiaomi's flourite audio/display/camera/wlan, and the amethyst-only drivers) |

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

**Compiler.** The current 6.1.68 kernel needs clang r487747c, which is not
part of LineageOS. Until the kernel moves to the Fairphone (Gen. 6) base and
LineageOS's own clang, the device tree builds the source kernel only when
`prebuilts/clang/kernel/linux-x86/clang-r487747c` is installed (it comes from
AOSP's `platform/prebuilts/clang/host/linux-x86`, `android14-release`).
Without it, the build uses the stock kernel.

Delete `amethyst-kernel.xml` to build with the stock prebuilt kernel. The
device tree detects that the kernel is missing and falls back to stock.
To choose explicitly, pass `TARGET_BUILD_KERNEL_FROM_SOURCE=true` or `false`.

The source kernel has not been validated on hardware yet. The `seventeen`
and `seventeen-miuicamera` branches leave out `amethyst-kernel.xml` and so
stay on the stock kernel.
