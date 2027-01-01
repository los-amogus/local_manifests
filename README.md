# LineageOS 24.0 (Android 17) Local Manifest for Motorola `nicobar` (SM6125)

Unified device tree for:
- `rav` (Moto G8 / Moto G Fast 2020)
- `sofia` (Moto G Power 2020)
- `sofiap` (Moto G Stylus / G Pro 2020)
- `sofiar` (Moto G8 Power)

## Usage

```bash
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
git clone https://github.com/moto-nicobar/local_manifests.git -b lineage-24.0 .repo/local_manifests
repo sync -c -j$(nproc)
source build/envsetup.sh
breakfast nicobar
mka bacon
```

Or run `brunch nicobar` directly after `source build/envsetup.sh` to execute `breakfast nicobar` and `mka bacon` in one step.
