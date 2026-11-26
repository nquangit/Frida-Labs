---
title: Mobile Root and Jailbreak Lab Setup Playbook
type: playbook
category: 02_RedTeam_Enterprise > Reversing_and_Mobile_Pwn
tags:
  - mobile
  - android
  - ios
  - root
  - jailbreak
  - magisk
  - palera1n
  - dopamine
last_reviewed: '2026-06-17'
status: production-ready
---

# Mobile Root and Jailbreak Lab Setup Playbook

Use this playbook to prepare owned or explicitly authorized mobile test devices for dynamic analysis, proxying, Frida, file-system review, and runtime instrumentation. Do not root or jailbreak production personal devices, client-owned devices without permission, or devices that must keep warranty/DRM/payment integrity.

## Decision Matrix

| Need | Recommended Path | Why |
|---|---|---|
| Fast Android dynamic testing | Android Studio rooted emulator or Genymotion-style lab image | Disposable, snapshot-friendly, easiest rollback. |
| Physical Android app behavior | Unlock bootloader + Magisk on a supported device | Closest to real hardware while keeping systemless root. |
| Samsung Android | Magisk AP patch + Odin/Heimdall if model allows unlock | Samsung flow differs and trips Knox. |
| Kernel-level Android research | KernelSU/APatch/custom kernel on dedicated lab device | Advanced; validate device support first. |
| iOS normal traffic testing | No jailbreak; install trusted CA profile first | Many apps use platform trust and do not need jailbreak. |
| iOS legacy/checkm8 device | palera1n on A11 and earlier compatible firmware | Useful for research devices; often computer-assisted. |
| iOS semi-untethered supported firmware | Dopamine where device/iOS version matches | Re-jailbreak from app after reboot; rootless model. |
| Current latest iPhone/iOS | Usually no public jailbreak | Use simulator, TestFlight/debug build, MDM, or older lab device. |

## Baseline Inventory

Record this before modification.

Android:

```bash
adb devices -l
adb shell getprop ro.product.manufacturer
adb shell getprop ro.product.model
adb shell getprop ro.build.version.release
adb shell getprop ro.build.version.sdk
adb shell getprop ro.boot.verifiedbootstate
adb shell getprop ro.boot.flash.locked
```

iOS/macOS host:

```bash
ideviceinfo -k ProductType
ideviceinfo -k ProductVersion
ideviceinfo -k BuildVersion
ideviceinfo -k UniqueDeviceID
```

If `ideviceinfo` is unavailable, use Finder/Xcode Devices, Apple Configurator, or device Settings.

## Safety Rules

- Back up the device first.
- Expect bootloader unlock to wipe Android data.
- Expect warranty, DRM, banking, wallet, and enterprise controls to break.
- Keep a stock firmware restore path ready before starting.
- Do not relock an Android bootloader unless every flashed partition is stock and verified for that exact build.
- Avoid storing real client data on rooted/jailbroken devices.
- Change default SSH passwords on jailbroken iOS immediately.

## Android Root Path 1: Rooted Emulator

Use this first when the target behavior does not depend on hardware-backed attestation, OEM firmware, Play Integrity, or physical sensors.

```bash
adb devices -l
adb root
adb remount
adb shell id
adb shell getenforce
```

Expected result: `adb shell id` shows `uid=0(root)` after `adb root`, or the image is not root-capable. Use Google APIs images or AOSP images depending on the test; Play Store images are usually more locked down.

Snapshot before installing certificates, Frida server, or test apps.

## Android Root Path 2: Bootloader Unlock + Magisk

Use a device with an unlockable bootloader. Pixel and many development-friendly devices are easiest; some carrier/OEM variants cannot be unlocked.

### Preconditions

- OEM unlocking toggle is available.
- Platform tools are installed.
- Full stock firmware for the exact build is downloaded.
- `boot.img`, `init_boot.img`, or `recovery.img` is extracted from that exact firmware.
- Device battery is charged and USB cable is reliable.

### Unlock

```bash
adb reboot bootloader
fastboot devices
fastboot flashing get_unlock_ability
fastboot flashing unlock
```

Confirm the physical warning on the device. This wipes data and persists across reboots.

### Patch and Flash

In Magisk app, choose `Install > Select and Patch a File`, then patch the correct image from the same firmware build.

```bash
adb pull /sdcard/Download/magisk_patched*.img .
adb reboot bootloader
fastboot flash init_boot magisk_patched.img
# or, on devices without init_boot:
fastboot flash boot magisk_patched.img
fastboot reboot
```

Only flash `vbmeta` with verification disabled if the device requires it and you understand the wipe/verified-boot impact:

```bash
fastboot flash vbmeta --disable-verity --disable-verification vbmeta.img
```

Validation:

```bash
adb shell su -c id
adb shell su -c magisk -v
adb shell getprop ro.boot.verifiedbootstate
adb shell getprop ro.boot.flash.locked
```

Expected result: `su -c id` returns `uid=0(root)`. Verified boot may show an unlocked/orange state depending on device.

## Android Root Path 3: Samsung Notes

Samsung is not the generic fastboot path.

- Unlocking may be region/model dependent.
- Initial Magisk install usually requires patching the `AP` tar from the exact firmware.
- Odin/Heimdall flashing is used instead of normal fastboot.
- Knox Warranty Bit is tripped permanently on supported devices.
- OTA flow changes after rooting.

Operational rule: follow the current Magisk Samsung section for the exact model and firmware, and keep full `BL`, `AP`, `CP`, and `CSC` restore packages.

Validation:

```bash
adb shell su -c id
adb shell getprop ro.boot.warranty_bit
adb shell getprop ro.boot.verifiedbootstate
```

## Android Root Rollback

1. Export notes, screenshots, and app data needed for the report.
2. Remove Magisk modules and boot scripts.
3. Flash the full stock firmware for the exact model/build.
4. Boot once and confirm the device is stable.
5. Only then consider relocking:

```bash
adb reboot bootloader
fastboot flashing lock
```

Do not relock while custom boot, recovery, vbmeta, vendor_boot, or system partitions remain.

## iOS Jailbreak Model

iOS jailbreak support is not universal. It depends on device chip, iOS version, SEP/passcode state, signing status, and whether the jailbreak is rootful/rootless, tethered, semi-tethered, or semi-untethered.

Modern iOS 15+ jailbreaks are commonly rootless: they do not rewrite the sealed system volume and place jailbreak files under paths such as `/var/jb`. Many old rootful tweak instructions are wrong on rootless devices.

## iOS Path 1: No Jailbreak

Use this first.

- Install the CA profile and enable full trust.
- Use a debug/TestFlight build if available.
- Use Xcode logs, Console.app, sysdiagnose, and app-provided debug menus.
- Use simulator for static UI/API behavior when device-only protections are not required.

If the only blocker is TLS pinning, document normal CA trust first before moving to jailbreak/runtime hooks.

## iOS Path 2: palera1n for checkm8-Class Devices

palera1n is relevant for A11/iPhone X and earlier devices on supported iOS versions. A11 devices have important SEP/passcode limitations; passcode, Touch ID/Face ID, and Apple Pay may need to be disabled in the jailbroken state.

Typical lab flow:

```bash
# macOS example from the current guide
sudo /bin/sh -c "$(curl -fsSL https://static.palera.in/scripts/install.sh)"
palera1n -l
```

Follow on-screen DFU instructions. USB-A to Lightning is often more reliable than USB-C to Lightning for DFU workflows.

After boot:

1. Open the palera1n loader.
2. Install Sileo.
3. Set command-line password when prompted.
4. Install only needed packages.

Validation:

```bash
ssh mobile@<device_ip>
uname -a
id
ls /var/jb 2>/dev/null || true
```

Immediately change passwords if OpenSSH is installed:

```bash
passwd
su
passwd
```

## iOS Path 3: Dopamine for Supported Rootless Devices

Dopamine is a rootless, semi-untethered jailbreak for specific iOS/device ranges. Reboots return the device to stock state until the app reapplies the exploit. Current public support windows change; verify the version/device matrix before use.

Typical lab flow:

1. Confirm device model, chip, iOS version, and whether TrollStore is available.
2. Install Dopamine IPA by the supported route for that firmware.
3. Trust the developer profile if sideloaded.
4. On iOS 16+, enable Developer Mode if required.
5. Open Dopamine and tap `Jailbreak`.
6. Install Sileo/Zebra and update bootstrap packages.

Validation:

```bash
ssh mobile@<device_ip>
ls -la /var/jb
which frida-server || true
```

Operational notes:

- App signing may expire every 7 days if not installed through a persistent method.
- Rootless tweaks must support rootless paths.
- Do not mix bootstrap/jailbreak environments without cleanup.

## iOS Jailbreak Rollback

Preferred rollback is the jailbreak app's own remove/restore function. If the device must become clean:

1. Remove jailbreak packages and profiles.
2. Use the jailbreak's restore/remove environment option.
3. Reboot into stock state.
4. If stability matters, restore through Finder/Apple Configurator using a signed firmware.
5. Reinstall only needed lab profiles.

Do not erase evidence before exporting logs, screenshots, package lists, and reproduction notes.

## Lab Package Baseline

Android:

```bash
adb install target.apk
adb shell su -c 'id'
adb shell su -c 'setenforce 0' # only if explicitly needed for lab tooling
```

iOS jailbroken:

```bash
ssh mobile@<device_ip>
dpkg -l | tee packages-before.txt
```

Recommended mobile testing tools:

- Frida server matching host Frida version.
- Objection for quick runtime checks.
- Burp/mitmproxy/HTTP Toolkit/Charles for proxying.
- JADX/apktool/rizin/Ghidra for static and native review.
- ideviceinstaller/libimobiledevice tools for iOS inventory.

## Troubleshooting

Android:

- `fastboot` does not see device: use bootloader mode, USB data cable, udev rules, and latest platform-tools.
- OEM unlock missing: carrier/OEM may block unlock; choose another lab device.
- Bootloop after flashing: wrong image or wrong firmware build; restore stock firmware.
- `su` denied: approve shell in Magisk app or check Magisk install state.
- App detects root: document the detection; do not install stealth modules unless explicitly authorized.

iOS:

- DFU fails: use USB-A to Lightning, different port, no VM, and follow device-specific timing.
- Jailbreak app expires: reinstall/re-sign or use TrollStore where supported.
- No SSH: install OpenSSH from package manager and verify same Wi-Fi/VPN.
- Tweaks fail: check rootless compatibility and bootstrap conflicts.
- Latest iOS unsupported: use older dedicated lab device, simulator, or debug build.

## Evidence to Record

- Device model, OS version, patch/build number, serial/UDID redacted.
- Root/jailbreak tool and version.
- Exact firmware image used for Magisk patching.
- Bootloader lock state before and after.
- Installed CA fingerprint and expiry.
- Installed packages/modules relevant to testing.
- Rollback method and final state.

## References

- Android Debug Bridge: https://developer.android.com/tools/adb
- Android Platform Tools: https://developer.android.com/tools/releases/platform-tools
- Android bootloader locking/unlocking: https://source.android.com/docs/core/architecture/bootloader/locking_unlocking
- Magisk installation docs: https://topjohnwu.github.io/Magisk/install.html
- Apple manual certificate trust: https://support.apple.com/en-us/102390
- Apple configuration profiles on iPhone: https://support.apple.com/guide/iphone/install-or-remove-configuration-profiles-iph6c493b19/ios
- iOS Guide start page: https://ios.cfw.guide/get-started/
- iOS Guide palera1n: https://ios.cfw.guide/installing-palera1n/
- iOS Guide Dopamine: https://ios.cfw.guide/installing-dopamine/
- Dopamine project page: https://ellekit.space/dopamine/

