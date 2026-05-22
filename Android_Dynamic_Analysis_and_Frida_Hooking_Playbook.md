---
title: Android Dynamic Analysis & Frida Hooking Playbook
type: playbook
category: Reversing and Mobile Pwn
tags:
  - android
  - dynamic-analysis
  - frida
  - hooks
  - ssl-pinning
  - root-detection
---

# Android Dynamic Analysis & Frida Hooking Playbook

This playbook outlines environmental setups, internal architectures, and dynamic instrumentation workflows using **Frida** to hook Java classes and native functions on Android devices. It includes reusable bypass scripts for root detection, anti-debugging, and SSL pinning.

---

## 🗺️ Visual Architecture: Frida Hooking Pipeline

Frida injects a QuickJS engine into the target application's process memory space. This allows running JavaScript payload scripts to hook, intercept, and rewrite native function calls and Java classes.

```
+------------------------------------+             +------------------------------------+
|         Attacker Machine           |             |           Android Device           |
|                                    |             |                                    |
|  +------------------------------+  |             |  +------------------------------+  |
|  | Frida CLI / Python Script    |  |             |  | Target App Process           |  |
|  | (Loads hook.js script)       |  |             |  |                              |  |
|  +--------------+---------------+  |             |  |  +------------------------+  |  |
|                 |                  |             |  |  | QuickJS Engine Agent   |  |  |
|                 | (Port 27042      |             |  |  | (Runs hook.js context) |  |  |
|                 |  over ADB)       |             |  |  +-----------+------------+  |  |
|                 |                  |             |  +--------------^---------------+  |
|  +--------------v---------------+  |             |                 | (Injects JS)     |
|  | ADB Port Forward             |  |             |  +--------------+---------------+  |
|  | (adb forward tcp:27042)      |  |             |  | frida-server                 |  |
|  +--------------+---------------+  |             |  | (Runs as root via adb)       |  |
|                 |                  |             |  +--------------^---------------+  |
|                 +------------------+------------->-----------------+                  |
|                                    (USB / Network ADB)                                |
+---------------------------------------------------------------------------------------+
```

---

## 🛠️ Environment Initialization & Setup

### 1. Determining Device Architecture
Connect your Android device (physical or virtualized via Genymotion/Anbox) via ADB and query its CPU architecture to download the correct `frida-server` binary:
```bash
adb devices
adb shell getprop ro.product.cpu.abi
```
*Expected Outputs:*
*   `x86` / `x86_64`: Standard Android Emulator (Genymotion / Android Studio).
*   `armeabi-v7a` / `arm64-v8a`: Physical Android Devices.

### 2. Installing and Running `frida-server`
1.  Download the compiled `frida-server` release from [Frida Releases](https://github.com/frida/frida/releases) matching your exact local CLI `frida --version`.
2.  Push and execute the binary under `/data/local/tmp/` on your rooted device:
    ```bash
    # Unpack and push binary
    xz -d frida-server-XXXX-android-arm64.xz
    adb push frida-server-XXXX-android-arm64 /data/local/tmp/frida-server

    # Set executable permissions
    adb shell "chmod +x /data/local/tmp/frida-server"

    # Start frida-server in the background as root
    adb shell "su -c /data/local/tmp/frida-server &"
    ```
3.  **Verify Connection:**
    ```bash
    frida-ls-devices
    frida-ps -U
    ```

---

## 📖 Practical Hooking Playbooks

### 1. Java API Instrumentation

Java applications execute classes inside the ART (Android Runtime) VM. Frida allows you to hook classes using `Java.use` (for class declarations and rewriting methods) or `Java.choose` (for interacting with existing memory-resident object instances).

#### Pattern A: Intercepting & Modifying Method Returns (`Java.use`)
For modifying a specific method's input parameters or spoofing its output value (e.g., forcing authorization):

```javascript
Java.perform(function () {
    // Import target class
    let TargetClass = Java.use("com.target.app.SecurityManager");

    // Overwrite the specific method
    TargetClass.verifyLicense.implementation = function (licenseKey) {
        console.log("[*] Intercepted verifyLicense call with Key: " + licenseKey);

        // Call the original function to keep normal application logic
        let originalReturn = this.verifyLicense(licenseKey);
        console.log("[*] Original Return Value: " + originalReturn);

        // Force return true
        console.log("[*] Injecting spoofed return: true");
        return true;
    };
});
```

#### Pattern B: Handling Method Overloads
If the target method has overloaded definitions, you must specify the parameter types via `.overload()` to resolve the correct method signature.

```javascript
Java.perform(function () {
    let CryptEngine = Java.use("com.target.app.CryptEngine");

    // Hooking the two-argument string overload
    CryptEngine.decrypt.overload("java.lang.String", "java.lang.String").implementation = function (cipherText, key) {
        console.log("[*] Parameter cipherText: " + cipherText);
        console.log("[*] Parameter key: " + key);
        return this.decrypt(cipherText, key);
    };
});
```

#### Pattern C: Instantiating and Querying Live Heap Objects (`Java.choose`)
If you need to query attributes of an object currently active in the application's memory heap:

```javascript
Java.perform(function () {
    Java.choose("com.target.app.UserData", {
        onMatch: function (instance) {
            console.log("[+] Located active UserData instance on heap: " + instance);
            // Read direct fields from the live instance
            console.log("    Username: " + instance.username.value);
            console.log("    Session ID: " + instance.getSessionId());
        },
        onComplete: function () {
            console.log("[*] Finished heap inspection.");
        }
    });
});
```

---

### 2. Native Hooking (.so Export Interception)

When the application utilizes dynamic C/C++ native shared objects (such as cryptography, anti-debugging, or payload encoding functions), use `Interceptor` to attach directly to native pointers.

```javascript
// Attach to an export inside a loaded .so library
let nativePointer = Module.findExportByName("libsecure.so", "decryptPayload");

if (nativePointer !== null) {
    Interceptor.attach(nativePointer, {
        onEnter: function (args) {
            console.log("[+] Entered native decryptPayload");
            // args[0] is the 'this' pointer, args[1] is the first argument
            console.log("    Arg1 (Data Pointer): " + args[1]);
            // Inspect memory values at target address
            console.log("    Memory Dump: \n" + Hexdump(args[1], { length: 64, header: true }));
        },
        onLeave: function (retval) {
            console.log("[+] Exiting native decryptPayload");
            console.log("    Return Value Pointer: " + retval);
        }
    });
} else {
    console.log("[-] Native export decryptPayload not found.");
}
```

---

### 3. Bypass Master Templates

#### Bypass A: Standard SSL Pinning Bypass (OkHTTP & TrustManager)
Bypassing SSL pinning forces the app to accept custom proxies (e.g., Burp Suite certificates). This hook targets the native Java SSL contexts and standard TrustManager structures to accept all custom/self-signed certificates.

```javascript
Java.perform(function () {
    let X509TrustManager = Java.use("javax.net.ssl.X509TrustManager");
    let SSLContext = Java.use("javax.net.ssl.SSLContext");

    // TrustManager implementation that does nothing (accepts everything)
    let TrustManagerImpl = Java.registerClass({
        name: "com.secure.bypass.TrustManagerImpl",
        implements: [X509TrustManager],
        methods: {
            checkClientTrusted: function (chain, authType) {},
            checkServerTrusted: function (chain, authType) {},
            getAcceptedIssuers: function () {
                return [];
            }
        }
    });

    // Hook SSLContext init to inject our custom TrustManager
    let TrustManagers = [TrustManagerImpl.$new()];
    SSLContext.init.implementation = function (keyManager, trustManager, secureRandom) {
        console.log("[+] Injecting custom trust manager into SSLContext.init()");
        this.init(keyManager, TrustManagers, secureRandom);
    };
});
```

#### Bypass B: Root Detection Bypass (File & System Property Checks)
Root checking scripts look for files like `/system/bin/su` or verify specific build tags (`test-keys`). This hook intercepts file creations and runtime system command calls.

```javascript
Java.perform(function () {
    let File = Java.use("java.io.File");
    let SystemProperties = Java.use("android.os.SystemProperties");

    // Intercept File construction to hide typical root binary names
    File.$init.overload("java.lang.String").implementation = function (path) {
        if (path.includes("su") || path.includes("busybox") || path.includes("Superuser.apk")) {
            console.log("[*] Root-check file access intercepted: " + path + " -> Spoofing missing path");
            return this.$init("/nonexistent_path");
        }
        return this.$init(path);
    };

    // Spoof build tags to appear clean
    SystemProperties.get.overload("java.lang.String").implementation = function (key) {
        let value = this.get(key);
        if (key === "ro.build.tags" && value.includes("test-keys")) {
            console.log("[*] Spoofing ro.build.tags: release-keys");
            return "release-keys";
        }
        return value;
    };
});
```

---

## 🛡️ Diagnostics & Telemetry Validation

Always run the target app with the following Frida command structure to verify your hooks are triggering correctly:

```bash
# Inject script into a running application process
frida -U -n com.target.app -l hook.js

# Spawn application cleanly and pause at startup, waiting for hooks to load
frida -U -f com.target.app -l hook.js
```

---

## 🧠 Spaced Repetition (Anki Flashcards)

What is the operational difference between `Java.use()` and `Java.choose()` in a Frida script?  
`Java.use()` accesses the class definition to rewrite methods (`.implementation`) or instantiate new objects (`.$new()`). `Java.choose()` queries the live memory heap to locate and interact with already running instances of a class.  
<!--ID: JavaUseVsChoose-->

---

Which Frida Interceptor methods are used to inspect arguments before a native C/C++ function runs, and inspect its results upon completion?  
`onEnter` (for parameter arrays `args`) and `onLeave` (for the return pointer `retval`).  
<!--ID: FridaNativeCallbacks-->

---

How is `frida-server` initialized in a background process with root privileges over an active ADB shell connection?  
`su -c /data/local/tmp/frida-server &`  
<!--ID: RunFridaServer-->
