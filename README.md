# LineageOS 24.0 (Android 17) Local Manifest for Motorola `nicobar` (SM6125) — Kernel 4.19

Unified device tree for:
- `rav` (Moto G8 / Moto G Fast 2020)
- `sofia` (Moto G Power 2020)
- `sofiap` (Moto G Stylus 2020)
- `sofiap_sprout` (Moto G Pro 2020)
- `sofiar` (Moto G8 Power)

> **Branch note:** `lineage-24.0_4.19` tracks `kernel/motorola/msm-4.19` and `device/motorola/nicobar` (`lineage-24.0_4.19`). The `lineage-24.0` branch remains on the legacy 4.14 kernel.

## Usage

```bash
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
git clone https://github.com/moto-nicobar/local_manifests.git -b lineage-24.0_4.19 .repo/local_manifests
repo sync -c -j$(nproc)
source build/envsetup.sh
breakfast nicobar
mka bacon
```

Or run `brunch nicobar` directly after `source build/envsetup.sh` to execute `breakfast nicobar` and `mka bacon` in one step.
