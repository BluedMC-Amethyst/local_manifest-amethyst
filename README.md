# amethyst local manifest (sixteen-miuicamera, LineageOS 23.2)

Clone this branch into `.repo/local_manifests` inside your ROM source tree:
```bash
git clone -b sixteen-miuicamera https://github.com/BluedMC-Amethyst/local_manifest-amethyst.git .repo/local_manifests
```

Then sync and build:
```bash
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
source build/envsetup.sh
breakfast amethyst userdebug
m bacon
```

**Kernel.** `amethyst-kernel.xml` brings in the kernel, its DTB/DTBO and
its modules from the kernel repos' `seventeen` branch, which serves
LineageOS 23.2 and 24 alike. The device tree builds them with the clang the
kernel names (r547379, part of LineageOS 23.2). Delete
`amethyst-kernel.xml` to use the stock prebuilt kernel instead, or pass
`TARGET_BUILD_KERNEL_FROM_SOURCE=true` or `false` to choose explicitly.
