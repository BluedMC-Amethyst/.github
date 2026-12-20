# Redmi Note 14 Pro+ 5G (`amethyst`)

Device tree for the **Xiaomi Redmi Note 14 Pro+ 5G (amethyst)**.

## Repositories

| Repository         | Link                                                                         |
| ------------------ | ---------------------------------------------------------------------------- |
| Device Tree        | https://github.com/BluedMC-Amethyst/device_xiaomi_amethyst                   |
| Vendor Tree        | https://github.com/BluedMC-Amethyst/vendor_xiaomi_amethyst                   |
| Vendor SEPolicy    | https://github.com/BluedMC-Amethyst/device_qcom_sepolicy_vndr                |
| Local Manifest     | https://github.com/BluedMC-Amethyst/local_manifest-amethyst                  |
| Kernel Devicetrees | https://github.com/BluedMC-Amethyst/android_kernel_xiaomi_sm7635-devicetrees |
| Kernel Modules     | https://github.com/BluedMC-Amethyst/android_kernel_xiaomi_sm7635-modules     |
| Kernel Source      | https://github.com/BluedMC-Amethyst/android_kernel_xiaomi_sm7635             |

---

## Device Information

| Component    | Details                                          |
| ------------ | ------------------------------------------------ |
| Device       | Xiaomi Redmi Note 14 Pro+ 5G                     |
| Codename     | `amethyst`                                       |
| SoC          | Qualcomm Snapdragon 7s Gen 3 (SM7635)            |
| CPU          | 1× Cortex-A720 + 3× Cortex-A720 + 4× Cortex-A520 |
| GPU          | Adreno 810                                       |
| Architecture | arm64                                            |
| Android      | 14                                               |
| Kernel       | Linux 6.1                                        |

---

## Getting Started

Initialize your ROM source as usual, then clone the local manifest:

```bash
mkdir -p .repo/local_manifests

git clone https://github.com/BluedMC-Amethyst/local_manifest-amethyst \
    .repo/local_manifests
```

Sync the source:

```bash
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
```

Build your ROM following its standard build instructions.

---

## Included Trees

* Device configuration
* Common Qualcomm vendor SEPolicy
* Prebuilt vendor blobs
* Kernel source

Everything required to build for **amethyst** is provided through the local manifest.

---

## Credits

Special thanks to:

* **amethyst-playground** for the original bring-up and development work:
  https://github.com/amethyst-playground

---
