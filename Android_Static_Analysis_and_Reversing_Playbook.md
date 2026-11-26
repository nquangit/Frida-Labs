---
title: Android Static Analysis & Reversing Playbook
type: playbook
category: Reversing and Mobile Pwn
tags:
- enterprise
- reversing
- android
- static-analysis
- jadx
- apktool
- smali
- decompile
last_reviewed: '2026-05-23'
mitre_technique: T1657
---

# Android Static Analysis & Reversing Playbook

This playbook covers standard workflows, toolchains, smali modifications, and vulnerability auditing primitives for static analysis and decompilation of Android applications (APK/AAB).

---

## 🗺️ Visual Architecture: APK Anatomy & Compilation Pipeline

Android applications are written in Java or Kotlin, compiled into Dalvik Executable (**DEX**) bytecode, and packaged into an **APK** container (a zipped file structure).

```text
[ Java/Kotlin Source ] ----( javac / kotlinc )----> [ Class Files ]
                                                           |
                                                           v (D8 / R8 Compiler)
                                                           |
                                                   [ classes.dex ] 
                                                           |
+--------------------------------------------------v-----------------------------------+
|                                 APK Zip Container                                    |
|                                                                                      |
|  +-----------------+  +----------------------+  +------------------+  +-----------+  |
|  |  classes.dex    |  |  AndroidManifest.xml  |  |  resources.arsc  |  |  lib/     |  |
|  |  (DEX Bytecode) |  |  (App configuration) |  |  (Compiled XMLs) |  |  (.so JNI)|  |
|  +-----------------+  +----------------------+  +------------------+  +-----------+  |
|                                                                                      |
+--------------------------------------------------+-----------------------------------+
                                                   |
                                                   v (Signing & Alignment)
                                                   |
                                            [ Signed APK ]
```

---

## 🛠️ Toolchain Standardization

Standardize your reversing workspace with the following tools (ensure paths are configured in WSL or your environment):

| Tool | Primary Purpose | Key Command Example |
| :--- | :--- | :--- |
| **JADX** | Decompile DEX bytecode back to readable Java/Kotlin source code. | `jadx -d out-dir app.apk` |
| **Apktool** | Decompile APK to Smali (assembler) and extract raw resources. | `apktool d app.apk -o out-dir` |
| **ZipAlign** | Optimize APK file alignment before signing (crucial for installation). | `zipalign -v 4 app-unsigned.apk app-aligned.apk` |
| **Apksigner** | Sign compiled APKs using Android's modern v2/v3 signing schemes. | `apksigner sign --ks key.keystore app-aligned.apk` |

---

## 📖 Practical Reversing Workflows

### 1. The Smali Decompile-Patch-Rebuild Pipeline

When reversing an application to bypass static licensing, client-side controls, or force debuggability, follow the **Smali patching pipeline**.

#### Step 1: Decompile to Smali
Decompile the APK to access Smali instructions and resources:
```bash
apktool d target_app.apk -o decompiled_out/
```

#### Step 2: Patch Smali Code or Configuration
1.  **Auditing Smali Register Instructions:**
    Smali code uses registers (e.g., `v0`, `v1`, `p0` for parameters). Locate the target logical validation method in `decompiled_out/smali/` or `smali_classes2/`.
    *Example logic bypass:* Change a conditional jump instruction (`if-eqz v0, :cond_0`) to an unconditional jump or force-set a boolean return value:
    ```smali
    # Original logic: return a boolean from check
    .method public isPremium()Z
        .registers 2
        ...
        return v0
    .end method

    # Patched logic: force-return true (0x1)
    .method public isPremium()Z
        .registers 1
        const/16 v0, 0x1
        return v0
    .end method
    ```

2.  **Enabling Debuggability in Manifest:**
    To allow dynamic attachment of debuggers (like JDWP), ensure the `android:debuggable` attribute is set to `true` inside the `<application>` tag of `decompiled_out/AndroidManifest.xml`:
    ```xml
    <application android:debuggable="true" ...>
    ```

#### Step 3: Rebuild the APK
Recompile the Smali codebase back into an unsigned APK container:
```bash
apktool b decompiled_out/ -o patched_unsigned.apk
```

#### Step 4: ZipAlign Alignment
Ensure byte alignment of resources for high performance and installation checks:
```bash
zipalign -v 4 patched_unsigned.apk patched_aligned.apk
```

#### Step 5: Generate a Keystore & Sign the APK
Because the original developer signature was broken during decompilation, you must sign the APK with a custom developer certificate.

1.  **Generate a temporary Keystore:**
    ```bash
    keytool -genkey -v -keystore temporary.keystore -alias temp_alias -keyalg RSA -keysize 2048 -validity 10000
    ```
2.  **Sign the APK via Apksigner:**
    ```bash
    apksigner sign --ks temporary.keystore --ks-key-alias temp_alias --out patched_final.apk patched_aligned.apk
    ```
3.  **Verify signature status:**
    ```bash
    apksigner verify patched_final.apk
    ```

---

### 2. High-Severity Static Manifest Auditing

Audit the application's configuration inside `AndroidManifest.xml` to detect systemic design vulnerabilities.

#### Attack Surface A: Exported Components
Any component (Activity, Receiver, Service, Content Provider) configured with `android:exported="true"` can be launched by **any other third-party application** installed on the device.

```xml
<!-- HIGH RISK: Exported Broadcast Receiver executing arbitrary OS commands -->
<receiver android:name="com.vulnerable.app.CommandReceiver" android:exported="true">
    <intent-filter>
        <action android:name="com.vulnerable.app.EXECUTE_CMD" />
    </intent-filter>
</receiver>
```
*Exploitation Vector (ADB Shell):*
```bash
adb shell am broadcast -a com.vulnerable.app.EXECUTE_CMD --es "command" "whoami"
```

#### Attack Surface B: Implicit Intents & Deep-Link Hijacking
Deep links direct users to specific content inside an app. If a deep link handles sensitive transactions (like authentication tokens or password resets) via implicit intents without validation, attackers can register matching intent-filters to intercept transactions.

```xml
<!-- Intent Filter handling custom protocol schemes -->
<intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="myapp" android:host="authorize" />
</intent-filter>
```
*Auditing Focus:* Search for classes handling inputs from incoming intents. Extract parameters using:
```java
Intent intent = getIntent();
Uri data = intent.getData();
String token = data.getQueryParameter("token");
```
If the app relays this token to its backend without verifying state, it is vulnerable to OAuth or CSRF flow hijacking.

#### Attack Surface C: Permissive Application Backups
If `android:allowBackup="true"` is set in the `<application>` tag, an attacker with physical access to the device (or ADB enabled) can extract all private application data directories `/data/data/[package_name]/` into a backup archive without requiring root privileges.

```bash
# Extract private storage of target application
adb backup -f app_backup.ab -noapk com.vulnerable.app
```
Decrypt and unpack the Android Backup (`.ab`) container:
```bash
dd if=app_backup.ab bs=24 skip=1 | openssl zlib -d > app_backup.tar
tar -xf app_backup.tar
```

---

### 3. JNI & Native Library (.so) Static Reversing

High-performance calculations or security check features (like obfuscated cryptography or root checks) are often written in C/C++ and compiled into Native Shared Libraries (`.so` files) loaded via Java Native Interface (**JNI**).

```text
[ classes.dex (Java) ] ----( System.loadLibrary("secure") )----> [ libsecure.so (C/C++) ]
                                                                        |
                                                                        +-- Java_com_package_Class_nativeMethod
                                                                        +-- RegisterNatives()
```

#### Auditing Native Mappings
1.  **Extract the Shared Object:**
    Locate `.so` libraries under the `lib/` folder in the decompiled APK tree (e.g., `lib/arm64-v8a/libsecure.so`).
2.  **Locate JNI Declarations in Java:**
    Search Java source for native method definitions:
    ```java
    public native String stringFromJNI();
    ```
3.  **Reverse Engineering Shared Object (Ghidra / IDA Pro):**
    Open `libsecure.so` inside your disassembler.
    *   **Dynamic Resolution:** Search the Exports table for the JNI-compatible name pattern: `Java_com_package_Class_nativeMethodName`.
    *   **Static Resolution (`RegisterNatives`):** If the function is registered dynamically, search the disassembly of `JNI_OnLoad`. The shared object calls `RegisterNatives` during initialization, passing a structure containing Java method names mapped directly to native C/C++ function pointers.

---

## 🛡️ Detection Primitives & Secure Development Practices

1.  **Force Component Isolation:**
    Set `android:exported="false"` on all components that do not strictly require interaction from external applications. If interaction is required, restrict with a custom signature-level permission:
    ```xml
    <permission android:name="com.secure.app.CUSTOM_PERMISSION" android:protectionLevel="signature" />
    ```
2.  **Disable Debugging in Production:**
    Always ensure `android:debuggable="false"` is defined in release manifests.
3.  **Disable Data Backups:**
    ```xml
    <application android:allowBackup="false" ...>
    ```

---

---

## 🧠 Spaced Repetition (Anki Flashcards)

What is the primary technical concept or objective of 'Android Static Analysis and Reversing Playbook'?  
It represents the configuration settings, command operations, and structural properties defined under 'Android Static Analysis and Reversing Playbook' in this documentation.  
<!--ID: 3811046180-->

---
What key operational aspect does the section '🗺️ Visual Architecture: APK Anatomy & Compilation Pipeline' cover in relation to 'Android Static Analysis and Reversing Playbook'?  
It specifies the exact workflow, settings, commands, or principles required to implement or evaluate '🗺️ Visual Architecture: APK Anatomy & Compilation Pipeline'.  
<!--ID: 9477386015-->

---
In this playbook, what is the role or syntax example of the command: `apktool b decompiled_out/ -o patched_unsigned.apk`?  
This command is used to perform operations or configurations related to 'Android Static Analysis and Reversing Playbook' within the shell interface.  
<!--ID: 3977264065-->

