---
title: Android Burp CA System Trust Playbook
type: playbook
category: 02_RedTeam_Enterprise > Reversing_and_Mobile_Pwn
tags:
  - android
  - mobile
  - burp
  - proxy
  - ca-certificate
  - dynamic-analysis
last_reviewed: '2026-06-17'
status: production-ready
source_notes:
  - 03_Systems_and_Infra/Blog_Articles/Install Burp CA as a system-level trusted CA - Android 11 (Rooted Physical Device).md
  - 03_Systems_and_Infra/Blog_Articles/Android Remove System Cert.md
---

# Android Burp CA System Trust Playbook

Use this for authorized mobile app dynamic testing when user-installed certificates are ignored and HTTPS interception requires Burp CA to be trusted as a system CA. Prefer an emulator or disposable rooted test device. Do not run this on a personal or production device.

## Preconditions

- Written authorization for mobile traffic interception.
- Rooted Android test device or emulator with `adb` access.
- Burp proxy listener reachable from the device.
- Backup or snapshot before modifying trust stores.
- App package, version, and test account documented.

## Mechanism

Android stores system CAs under `/system/etc/security/cacerts/` using OpenSSL subject-hash filenames such as `<hash>.0`. Modern Android often mounts `/system` read-only or uses dynamic partitions, so direct remount may fail. A temporary `tmpfs` overlay on the CA directory can add the certificate for the current boot without permanently modifying the partition.

## Install Workflow

Export Burp CA in DER format, then convert and name it for Android:

```bash
openssl x509 -inform DER -in burp.der -out burp.pem
HASH=$(openssl x509 -inform PEM -subject_hash_old -in burp.pem | head -n 1)
cp burp.pem "${HASH}.0"
adb push "${HASH}.0" /sdcard/
```

On the rooted device shell:

```bash
su
CERT=/sdcard/<hash>.0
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

Do not reboot if using the `tmpfs` method; the overlay is temporary.

## Validation

- In Android settings, confirm PortSwigger/Burp appears under system trusted credentials.
- Configure Wi-Fi proxy or VPN/proxy tooling to Burp.
- Browse to an HTTPS site and confirm Burp sees decrypted requests.
- Launch the target app and check whether traffic appears or still fails due to certificate pinning.

## Troubleshooting

- `mount: '/system' not in /proc/mounts`: inspect mounts with `cat /proc/mounts | grep ' / '` and prefer the `tmpfs` overlay method.
- Certificate not shown: verify filename is `<subject_hash_old>.0`, mode is `644`, owner is `root:root`, and SELinux context is `u:object_r:system_file:s0`.
- App still fails TLS: test for certificate pinning, network security config restrictions, mTLS, custom trust managers, or proxy detection.
- No traffic in Burp: validate device proxy, DNS, VPN state, Burp listener interface, and firewall rules.

## Rollback

For `tmpfs`, reboot the device to remove the temporary CA overlay. For persistent modifications, remove the copied hash file, restore original CA files from backup, reset permissions and contexts, then reboot and validate the certificate is gone.

