---
title: Reversing and Mobile Operations Index
type: index
category: 02_RedTeam_Enterprise > Reversing_and_Mobile_Pwn
tags:
  - enterprise
  - reversing
  - mobile
  - android
  - frida
  - index
last_reviewed: '2026-06-17'
status: active
---

# Reversing and Mobile Operations Index

Use this as the routing page for Android reversing, Frida labs, mobile application testing, native-library analysis, and OWASP Mobile notes. This folder currently contains both original vault playbooks and an imported Frida-Labs submodule, so do not bulk-move or delete artifacts without a backlink and duplicate check.

## Canonical Entry Points

| Need | Open This | Why |
|---|---|---|
| Static APK/AAB review | [[Android_Static_Analysis_and_Reversing_Playbook]] | APK anatomy, JADX, apktool, smali patching, signing, storage, secrets, and manifest review. |
| Dynamic Android testing | [[Android_Dynamic_Analysis_and_Frida_Hooking_Playbook]] | Frida setup, device prep, runtime hooks, SSL pinning, root checks, anti-debugging, and native hooks. |
| Android/iOS root CA trust | [[Mobile_Root_CA_Certificate_Trust_Playbook]] | Root CA install paths for Android old/new devices, Android 14+ APEX behavior, iOS profiles, validation, pinning triage, and rollback. |
| Android root and iOS jailbreak lab setup | [[Mobile_Root_and_Jailbreak_Lab_Setup_Playbook]] | Rooted emulator, Magisk, Samsung caveats, palera1n, Dopamine, validation, rollback, and evidence capture. |
| Android HTTPS interception setup | [[Android_Burp_CA_System_Trust_Playbook]] | Burp CA system trust workflow, rooted device prerequisites, validation, troubleshooting, and rollback. |
| Frida challenge map | [[README]] | Imported Frida-Labs overview for `Challenge 0x1` through `0xB`. |
| First Frida challenge walkthrough | [[Frida 0x1/Solution/Solution|Frida 0x1 Solution]] | Best starting point for lab setup and basic method hooking. |
| Native Android libraries | [[Native Libraries]] | JNI, NDK, `.so` discovery, ARM/x86 analysis, and JNIEnv concepts. |
| Obfuscation triage | [[Obfuscation]] | Static deobfuscation patterns and when dynamic analysis is more efficient. |
| OWASP Mobile M1 | [[M1. IMPROPER  CREDENTIAL USAGE|M1 Improper Credential Usage]] | Hardcoded secrets, insecure storage, logs, memory, and transport leakage. |
| OWASP Mobile M2 | [[M2. Inadequate Supply Chain Security|M2 Inadequate Supply Chain Security]] | SDK, dependency, repository, Gradle, and supply-chain review. |
| Folder cleanup plan | [[Reversing_and_Mobile_Cleanup_Audit|Cleanup Audit]] | Current duplicate inventory, misplaced artifacts, and safe migration phases. |

## Recommended Workflow

1. Confirm authorization, app package name, test accounts, device type, rooted/non-rooted status, and whether interception/hooking is allowed.
2. Run static triage first: manifest, permissions, exported components, deep links, network config, hardcoded secrets, storage code, dependencies, native libraries, and obfuscation.
3. Run dynamic validation next: install app, proxy traffic, capture logcat, exercise workflows, hook sensitive methods, and verify whether static findings are reachable.
4. If native code matters, extract `.so` files, identify architecture, load into Ghidra/IDA/rizin, map Java-to-JNI call sites, then instrument with Frida.
5. Report impact with evidence, exact app version/hash, device state, affected API or component, exploitability condition, and remediation.

## Artifact Rules

- Keep challenge artifacts inside their owning `Frida 0x*/` folder: APK, hook script, and solution note.
- Treat root-level duplicate APKs/hooks/images as cleanup candidates, not canonical material.
- If a root-level `Solution.md` reappears, treat it as a cleanup candidate and compare it with the relevant `Frida 0x*/Solution/Solution.md` note before keeping it.
- Keep screenshots in `assets/` unless a challenge folder intentionally owns local screenshots.
- Keep large third-party PDFs, XLSX, and PPTX as external references or move candidates for `99_References_External/` after attribution is preserved.
- Prefer new production notes over editing imported challenge walkthroughs unless correcting metadata, broken links, or unsafe formatting.

## Placement Rules

- Put Android/iOS app testing, Frida, mobile reverse engineering, and OWASP Mobile notes here.
- Put general binary exploitation in `../Exploit_Development/`.
- Put Windows malware execution/evasion in the relevant MITRE tactic folder unless the note is primarily reverse engineering.
- Put copied third-party references in `../../99_References_External/` or keep them as attributed imports.

## Next Cleanup Pass

- Create a stable taxonomy only after deciding how to handle the Frida-Labs submodule.
- Normalize frontmatter categories to `02_RedTeam_Enterprise > Reversing_and_Mobile_Pwn`.
- Split lab walkthroughs from production playbooks.
- Remove or relocate root duplicates only after comparing hashes and preserving links.
