---
title: Mobile Root CA Certificate Trust Playbook
type: playbook
category: 02_RedTeam_Enterprise > Reversing_and_Mobile_Pwn
tags:
  - mobile
  - android
  - ios
  - burp
  - proxy
  - ca-certificate
  - tls
last_reviewed: '2026-06-17'
status: production-ready
supersedes:
  - Android_Burp_CA_System_Trust_Playbook.md
---

# Mobile Root CA Certificate Trust Playbook

Use this playbook to make a lab device trust a testing root CA for HTTPS interception. Only install a private root CA on owned or explicitly authorized test devices. Remove it after the assessment, and never reuse a long-lived interception CA across clients.

## Decision Matrix

| Platform | Best Path | Use When | Limits |
|---|---|---|---|
| Android app debug build | Network Security Config `debug-overrides` | You can rebuild or get a debug build. | Does not help with third-party production APKs. |
| Android 6/API 23 and older | User-installed CA often works | Legacy device or old target SDK. | Rare in modern testing; still validate app target SDK and custom trust managers. |
| Android 7/API 24+ normal device | User CA only works if app opts in | App explicitly trusts user CAs. | Most production apps targeting modern Android do not trust user CAs by default. |
| Android rooted <=13 | Copy CA into `/system/etc/security/cacerts/` or tmpfs overlay | Rooted emulator/device where system CA path is visible to apps. | Dynamic partitions, AVB, and read-only mounts can block persistent writes. |
| Android 14+ rooted | APEX/Conscrypt namespace injection | Modern rooted emulator/device. | Temporary unless automated at boot; apps may need restart. |
| iOS/iPadOS normal device | Configuration profile + Full Trust toggle | Safari/WebKit and apps using system trust. | Apps with pinning or custom TLS still fail. |
| iOS managed device | MDM/Apple Configurator profile | Enterprise/lab fleet. | Requires supervision or management workflow. |
| iOS jailbroken device | Usually still install profile first; use jailbreak for pinning bypass or app instrumentation | App ignores normal trust or needs runtime hooks. | Device/version support is limited and changes often. |

## Build the CA Material

Export the proxy CA from Burp, mitmproxy, Charles, or HTTP Toolkit. Prefer a dedicated assessment CA per client and per lab. Keep the private key off shared systems.

For Android system stores, convert to PEM and calculate the old OpenSSL subject hash:

```bash
openssl x509 -inform DER -in burp.der -out burp.pem
HASH=$(openssl x509 -inform PEM -subject_hash_old -in burp.pem | head -n 1)
cp burp.pem "${HASH}.0"
openssl x509 -in "${HASH}.0" -noout -subject -issuer -fingerprint -sha256
```

For iOS profiles, DER or PEM is fine when wrapped in a configuration profile. If manually sharing a file, use a `.cer` extension.

## Android: App-Level Trust for Debug Builds

Use this when you control the APK source or can request a debug build. Android's Network Security Configuration supports custom trust anchors and debug-only CAs.

`AndroidManifest.xml`:

```xml
<application
    android:networkSecurityConfig="@xml/network_security_config"
    ...>
</application>
```

`res/xml/network_security_config.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <debug-overrides>
        <trust-anchors>
            <certificates src="@raw/debug_cas" />
        </trust-anchors>
    </debug-overrides>
</network-security-config>
```

Validation:

```bash
adb shell dumpsys package com.example.app | grep -i debug
adb logcat | grep -i -E 'trust|ssl|certificate|pin'
```

If the release build still fails, expect certificate pinning, a custom `TrustManager`, native TLS, Cronet, OkHttp pins, Flutter/Dart TLS, or mTLS.

## Android: User CA Install

Use this for browser testing, old apps, or modern apps that explicitly opt into user CAs.

1. Transfer the certificate to the device.
2. Open Settings and install from storage. The exact menu varies by OEM, commonly `Settings > Security > Encryption & credentials > Install a certificate > CA certificate`.
3. Configure Wi-Fi proxy or VPN/proxy tooling to the intercepting host.

Validation:

```bash
adb shell settings get global http_proxy
adb shell am start -a android.intent.action.VIEW -d https://example.com
```

Expected result: browser traffic is decrypted in the proxy. If only the browser works and the app fails, the app is not trusting user CAs or is pinning.

Rollback: remove the credential from Android credential storage and clear the proxy/VPN configuration.

## Android: System CA Install on Rooted Android <=13

Use a rooted emulator or disposable physical device. This method is temporary if you mount `tmpfs`; persistent edits require systemless modules or rebuilding images.

```bash
adb push "${HASH}.0" /data/local/tmp/
adb shell
su
CERT=/data/local/tmp/<hash>.0
BACKUP=/data/local/tmp/ca-backup

mkdir -p -m 700 "$BACKUP"
cp /system/etc/security/cacerts/* "$BACKUP"/

mount -t tmpfs tmpfs /system/etc/security/cacerts
cp "$BACKUP"/* /system/etc/security/cacerts/
cp "$CERT" /system/etc/security/cacerts/

chown root:root /system/etc/security/cacerts/*
chmod 644 /system/etc/security/cacerts/*
chcon u:object_r:system_file:s0 /system/etc/security/cacerts/*
```

Validation:

```bash
adb shell su -c 'ls -l /system/etc/security/cacerts | grep <hash>'
adb shell su -c 'openssl x509 -in /system/etc/security/cacerts/<hash>.0 -noout -subject'
adb shell am force-stop com.target.app
```

Restart the target app after modifying trust. If the CA disappears after reboot, that is expected for `tmpfs`.

## Android: System CA Install on Android 14+

Android 14+ commonly exposes system CAs through Conscrypt APEX at `/apex/com.android.conscrypt/cacerts`. Directly mounting over `/system/etc/security/cacerts` may not affect app mount namespaces. Use namespace-aware bind mounting on rooted test devices.

```bash
adb push "${HASH}.0" /data/local/tmp/
adb shell
su
CERT=/data/local/tmp/<hash>.0
WORK=/system/etc/security/cacerts
TMP=/data/local/tmp/tmp-ca-copy

mkdir -p -m 700 "$TMP"
cp /apex/com.android.conscrypt/cacerts/* "$TMP"/

mount -t tmpfs tmpfs "$WORK"
cp "$TMP"/* "$WORK"/
cp "$CERT" "$WORK"/

chown root:root "$WORK"/*
chmod 644 "$WORK"/*
chcon u:object_r:system_file:s0 "$WORK"/*

ZYGOTE_PIDS="$(pidof zygote || true) $(pidof zygote64 || true)"
for ZPID in $ZYGOTE_PIDS; do
  nsenter --mount=/proc/$ZPID/ns/mnt -- \
    /bin/mount --bind "$WORK" /apex/com.android.conscrypt/cacerts
done

APP_PIDS=$(echo "$ZYGOTE_PIDS" | xargs -n1 ps -o PID -P | grep -v PID || true)
for PID in $APP_PIDS; do
  nsenter --mount=/proc/$PID/ns/mnt -- \
    /bin/mount --bind "$WORK" /apex/com.android.conscrypt/cacerts &
done
wait
```

Validation:

```bash
adb shell su -c 'ls -l /apex/com.android.conscrypt/cacerts | grep <hash>'
adb shell su -c 'pidof zygote zygote64'
adb shell am force-stop com.target.app
```

If apps still fail, restart the app, repeat namespace injection for new PIDs, or soft reboot and reapply. This method is temporary unless automated with a root module or boot script.

## iOS/iPadOS: Manual Profile Install

Use this first for iPhone/iPad testing. Apple requires manually installed certificate profiles to be explicitly trusted for SSL/TLS.

1. Send the CA certificate or profile to the device using AirDrop, local web server, email, or MDM.
2. Open the downloaded profile and approve installation.
3. Go to `Settings > General > VPN & Device Management` and install the profile if prompted.
4. Go to `Settings > General > About > Certificate Trust Settings`.
5. Under `Enable full trust for root certificates`, enable the test CA.

Validation:

- Open Safari to an HTTPS test site and confirm decrypted traffic appears in the proxy.
- Test the target app and compare failures against Safari.
- If Safari works but the app fails, expect pinning, custom TLS, mTLS, Network.framework edge cases, or non-HTTP traffic.

Rollback:

1. Disable full trust under Certificate Trust Settings.
2. Remove the profile from `Settings > General > VPN & Device Management`.
3. Remove proxy/VPN settings and reboot if traffic still routes unexpectedly.

## iOS/iPadOS: Managed or Fleet Install

Use Apple Configurator or MDM for repeatable lab devices. Managed certificate payloads can be deployed as trusted profiles without asking each tester to manually toggle trust.

Recommended controls:

- One profile per lab or client.
- Clear display name such as `Lab Proxy Root CA - Client - Expiry`.
- Removal profile or MDM command documented before testing starts.
- Inventory of devices that received the CA.

## Handling Certificate Pinning

Root CA trust only solves platform trust. It does not defeat certificate pinning.

Common pinning locations:

- Android: OkHttp `CertificatePinner`, TrustKit, network security config pins, custom `X509TrustManager`, native TLS, Flutter/Dart, React Native modules, Cronet.
- iOS: TrustKit, Alamofire/URLSession delegate validation, custom SecTrust evaluation, Network.framework, embedded SDKs, native C/C++ TLS.

Validation workflow:

1. Prove browser interception works first.
2. Prove the app fails only on the pinned host.
3. Capture logcat/device logs for pinning errors.
4. Use static analysis to locate pinning libraries or trust callbacks.
5. Use authorized Frida/runtime hooks only after documenting that CA trust is working.

## Troubleshooting Checklist

- Wrong Android filename: must be `<subject_hash_old>.0`.
- Wrong Android permissions: use `root:root`, mode `644`, SELinux `system_file`.
- Android app not restarted after CA injection.
- Android 14+ app mount namespace not updated.
- User CA installed but app target SDK does not trust user CAs.
- iOS profile installed but Full Trust toggle not enabled.
- Proxy configured on wrong Wi-Fi network or VPN profile.
- App uses certificate pinning or mTLS.
- Device clock is wrong, causing certificate validity failures.
- Proxy certificate expired or reused from another lab.

## Reporting Notes

Document device model, OS version, patch level, root/jailbreak state, CA fingerprint, proxy tool, app package/bundle ID, app version, whether browser interception works, and whether the target app requires pinning bypass.

## References

- Android Network Security Configuration: https://developer.android.com/privacy-and-security/security-config
- Android Debug Bridge: https://developer.android.com/tools/adb
- Android bootloader locking/unlocking: https://source.android.com/docs/core/architecture/bootloader/locking_unlocking
- HTTP Toolkit Android 14 CA injection research: https://httptoolkit.com/blog/android-14-install-system-ca-certificate/
- ropnop Android Nougat/Burp CA background: https://blog.ropnop.com/configuring-burp-suite-with-android-nougat/
- Apple manual certificate trust: https://support.apple.com/en-us/102390
- Apple configuration profiles on iPhone: https://support.apple.com/guide/iphone/install-or-remove-configuration-profiles-iph6c493b19/ios

