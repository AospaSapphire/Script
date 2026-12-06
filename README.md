Clone Full
```bash
# Clone Device Trees for Sapphire (Full history)
echo "Cloning Device Trees for Sapphire..."

rm -rf device/xiaomi/sapphire-kernel
git clone -b calcite https://github.com/AospaSapphire/device_xiaomi_sapphire-kernel device/xiaomi/sapphire-kernel

rm -rf device/xiaomi/sepolicy
git clone -b 17 https://github.com/AospaSapphire/device_xiaomi_sepolicy device/xiaomi/sepolicy

rm -rf device/xiaomi/sapphire
git clone -b calcite https://github.com/AospaSapphire/device_xiaomi_sapphire device/xiaomi/sapphire

rm -rf vendor/xiaomi/sapphire
git clone -b calcite https://github.com/AospaSapphire/vendor_xiaomi_sapphire vendor/xiaomi/sapphire

rm -rf hardware/xiaomi
git clone -b lineage-24.0 https://github.com/LineageOS/android_hardware_xiaomi hardware/xiaomi

rm -rf hardware/dolby
git clone -b 16 https://github.com/WibuRachSapphireTree/hardware_dolby hardware/dolby

echo "============================"
echo "Device Trees cloned successfully"
echo "============================"
```

```bash
rm -rf hardware/xiaomi/aidl/touch hardware/xiaomi/packages/EsimSwitcher
```

```bash
git clone -b lineage-24.0 https://github.com/LineageOS/android_packages_apps_EuiccPolicy packages/apps/EuiccPolicy
```

```bash
ROOT=~/aospa
KEY='vendor\.qti\.data\.qmsservice\.IQmsService'
COMMON=$ROOT/device/qcom/common/sepolicy/generic/vendor/common/vndservice_contexts
DEVICE=$ROOT/device/xiaomi/sapphire/sepolicy/vendor/vndservice_contexts
RE="^[[:space:]]*${KEY}[[:space:]]"

if grep -Eq "$RE" "$DEVICE"; then
  sed -i -E "/$RE/ s|^|# |" "$COMMON" && echo "[OK] qcom common: da comment (hoac da comment san)"
  cat "$COMMON" "$DEVICE" | awk '!/^[[:space:]]*#/ && NF {print $1}' | sort | uniq -d | sed 's/^/[TRUNG] /'
else
  echo "[!] Device tree khong co IQmsService, khong sua gi"
fi
head -1 "$COMMON"
```


## Clone HALs for SM6225

```bash
# Clone HALs for SM6225
echo "Cloning HALs for SM6225..."

rm -rf hardware/qcom-caf/sm6225/audio/agm
git clone --depth 1 -b lineage-24.0-caf-sm6225 https://github.com/sapphire-sm6225/vendor_qcom_opensource_agm.git hardware/qcom-caf/sm6225/audio/agm

rm -rf hardware/qcom-caf/sm6225/audio/pal
git clone --depth 1 -b lineage-24.0-caf-sm6225 https://github.com/sapphire-sm6225/vendor_qcom_opensource_arpal-lx.git hardware/qcom-caf/sm6225/audio/pal

rm -rf hardware/qcom-caf/sm6225/display
git clone --depth 1 -b lineage-24.0-caf-sm6225 https://github.com/sapphire-sm6225/hardware_qcom_display.git hardware/qcom-caf/sm6225/display

rm -rf hardware/qcom-caf/sm6225/media
git clone --depth 1 -b lineage-24.0-caf-sm6225 https://github.com/sapphire-sm6225/hardware_qcom_media.git hardware/qcom-caf/sm6225/media

rm -rf hardware/qcom-caf/sm6225/audio/primary-hal
git clone --depth 1 -b lineage-24.0-caf-sm6225 https://github.com/sapphire-sm6225/hardware_qcom_audio.git hardware/qcom-caf/sm6225/audio/primary-hal

echo "============================"
echo "HALs cloned successfully"
echo "============================"
```
