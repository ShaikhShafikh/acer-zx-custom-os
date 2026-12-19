# Device Intel — Capture Template (Phase 0)

Run these on the Acer Super ZX (USB debugging enabled). **Share only text output; never share IMEI/serial/PII.** Remove serials before committing.

## Commands (Windows PowerShell)

```powershell
# Confirm device
adb devices -l

# Core identity (REDACT serial/IMEI before sharing)
adb shell getprop ro.product.device
adb shell getprop ro.product.model
adb shell getprop ro.product.brand
adb shell getprop ro.build.fingerprint
adb shell getprop ro.build.version.release
adb shell getprop ro.build.version.sdk
adb shell getprop ro.build.version.security_patch
adb shell getprop ro.vendor.build.security_patch
adb shell getprop ro.boot.slot_suffix
adb shell getprop ro.hardware

# Kernel / boot
adb shell uname -a
adb shell cat /proc/version
adb shell cat /proc/cmdline

# Partitions / slots
adb shell ls -la /dev/block/by-name/
adb shell cat /proc/partitions

# Security state
adb shell getprop ro.boot.verifiedbootstate
adb shell getprop ro.boot.vbmeta.device_state
adb shell getprop ro.boot.flash.locked
adb shell getprop ro.crypto.state

# Treble / VINTF
adb shell getprop ro.treble.enabled
adb shell getprop ro.vndk.version

# Save full prop dump (sanitize before commit)
adb shell getprop > device-intel/build.prop.sanitized.txt
```

## Partition dump (requires root OR unlocked bootloader + recovery)
> Do NOT commit dump images. Store locally under `device-intel/dumps/` (gitignored).

```powershell
# If rooted (Magisk)
adb shell su -c "mkdir -p /sdcard/dumps"
adb shell su -c "for p in boot dtbo vendor_boot super vbmeta vbmeta_system vbmeta_vendor; do dd if=/dev/block/by-name/`$p of=/sdcard/dumps/`$p.img; done"
adb pull /sdcard/dumps/ device-intel/dumps/
```

## What to paste back here
- Output of the identity/kernel/partition/security commands (sanitized)
- `ro.build.fingerprint`
- `uname -r`
- `ls -la /dev/block/by-name/` (names only)
- Whether `fastboot flashing lock/unlock` works and current lock state

## Sanitize before commit
- Remove: serialno, IMEI, MACs, WiFi/BT addresses, account emails.
- Keep: device/model/fingerprint/kernel/partitions/AVB state.
