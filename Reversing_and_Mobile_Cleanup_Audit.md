---
title: Reversing and Mobile Cleanup Audit
type: audit
category: 02_RedTeam_Enterprise > Reversing_and_Mobile_Pwn
tags:
  - enterprise
  - reversing
  - mobile
  - cleanup
  - audit
  - submodule
last_reviewed: '2026-06-17'
status: active
---

# Reversing and Mobile Cleanup Audit

This audit records the current state of `02_RedTeam_Enterprise/Reversing_and_Mobile_Pwn/` and defines a safe cleanup plan. No destructive cleanup should happen until the Frida-Labs submodule status is understood and backlinks are checked.

## Current State

| Finding | Evidence | Risk |
|---|---|---|
| Folder is a Git submodule/import | `.git` points to `../../.git/modules/Mobile/Frida-Labs`; parent repo tracks it as mode `160000`. | Moving files from the parent repo may break submodule expectations or create confusing dirty state. |
| Submodule is already dirty | `git -C 02_RedTeam_Enterprise/Reversing_and_Mobile_Pwn status --short` shows many modified and untracked files. | Cleanup must separate user/vault edits from upstream Frida-Labs content. |
| Root APK duplicates exist | Every root `Challenge 0x*.apk` is byte-identical to the matching `Frida 0x*/Challenge 0x*.apk`. | Root APKs add repository weight and confuse canonical lab location. |
| Root hook duplicates exist | Root `hook.js` = `Frida 0xA/hook.js`; root `hook_v2.js` = `Frida 0x7/hook_v2.js`; root `hook_arm.js` and `hook_x86.js` = `Frida 0xB/` hooks. | Readers may edit the wrong script. |
| Root images were removed from current state | Earlier root numeric PNGs are no longer present; remaining loose images are under `assets/`. | Continue checking links before deleting any remaining asset. |
| Root `Solution.md` is no longer present | Earlier review found it was a misplaced Frida `0xB` walkthrough; current folder listing no longer contains it. | If it reappears, compare it with `Frida 0xB/Solution/Solution.md` before keeping it. |
| External binary references are mixed in | PDF, PPTX, XLSX sit beside playbooks and labs. | These are not atomic notes and may belong in `99_References_External/` or a local references folder. |
| Metadata categories are inconsistent | Examples include `Reversing_and_Mobile_Pwn`, `Reversing and Mobile Pwn`, and `02_RedTeam_Enterprise > Reversing_and_Mobile_Pwn`. | Dataview and routing can become unreliable. |
| Lab notes and production playbooks are mixed | `Frida 0x*/Solution/` walkthroughs live beside master playbooks and OWASP Mobile notes. | Hard to know where to start or what is production-ready. |

## Confirmed Duplicate APKs

These root APKs are byte-identical to the same file inside their matching challenge folder:

| Root File | Canonical Candidate |
|---|---|
| `Challenge 0x1.apk` | `Frida 0x1/Challenge 0x1.apk` |
| `Challenge 0x2.apk` | `Frida 0x2/Challenge 0x2.apk` |
| `Challenge 0x3.apk` | `Frida 0x3/Challenge 0x3.apk` |
| `Challenge 0x4.apk` | `Frida 0x4/Challenge 0x4.apk` |
| `Challenge 0x5.apk` | `Frida 0x5/Challenge 0x5.apk` |
| `Challenge 0x6.apk` | `Frida 0x6/Challenge 0x6.apk` |
| `Challenge 0x7.apk` | `Frida 0x7/Challenge 0x7.apk` |
| `Challenge 0x8.apk` | `Frida 0x8/Challenge 0x8.apk` |
| `Challenge 0x9.apk` | `Frida 0x9/Challenge 0x9.apk` |
| `Challenge 0xA.apk` | `Frida 0xA/Challenge 0xA.apk` |
| `Challenge 0xB.apk` | `Frida 0xB/Challenge 0xB.apk` |

## Confirmed Duplicate Hooks

| Root File | Canonical Candidate |
|---|---|
| `hook.js` | `Frida 0xA/hook.js` |
| `hook_v2.js` | `Frida 0x7/hook_v2.js` |
| `hook_arm.js` | `Frida 0xB/hook_arm.js` |
| `hook_x86.js` | `Frida 0xB/hook_x86.js` |

## Current Image Inventory

Image files are currently spread across shared `assets/` and per-challenge solution folders:

| Location | Image Count | Notes |
|---|---:|---|
| Folder root | 0 | Root numeric PNGs are no longer present in the current working tree. |
| `assets/` | 11 | Remaining files: `14.png`, `15.png`, `16.png`, `18.png`, `19.png`, `20.png`, `21.png`, `22.png`, `23.png`, `24.png`, `25.png`. |
| `Frida 0x*/Solution/images` or `Images` | 145 | Challenge-owned screenshots. Some folders use lowercase `images`, while `0x3` and `0x9` use uppercase `Images`. |

Remaining `assets/` images should be treated as cleanup candidates unless an active note references them. Do not delete them until every Markdown embed has been checked, because imported challenge notes have inconsistent image-path conventions.

## Remaining `assets/` Image Comparison

The remaining `assets/*.png` files were compared against the vault by checksum, filename, size, dimensions, and lightweight visual hash.

| Asset | Exact Duplicate | Same-Name Candidates | Assessment |
|---|---|---:|---|
| `assets/14.png` | None | 4 | Misplaced Windows/AD ACL screenshot. Shows PowerView `Set-DomainUserPassword` / `runas` against `delegate@offense`; not mobile or Frida lab material. |
| `assets/15.png` | `Frida 0xB/Solution/images/15.png` | 4 | Exact duplicate of Frida `0xB` image. |
| `assets/16.png` | None | 4 | Misplaced Windows/AD ACL screenshot. Shows PowerView `Set-DomainUserPassword -AccountPassword ...`; not mobile or Frida lab material. |
| `assets/18.png` | `Frida 0xB/Solution/images/18.png` | 3 | Exact duplicate of Frida `0xB` image. |
| `assets/19.png` | `Frida 0xB/Solution/images/19.png` | 3 | Exact duplicate of Frida `0xB` image. |
| `assets/20.png` | `Frida 0xB/Solution/images/20.png` | 3 | Exact duplicate of Frida `0xB` image. |
| `assets/21.png` | None | 3 | Misplaced Windows/AD ACL screenshot. Shows `Set-ADObject -SamAccountName delegate -PropertyName scriptpath` and ADUC user profile UI; not mobile or Frida lab material. |
| `assets/22.png` | None | 3 | Misplaced Windows security screenshot. Shows an Advanced Security Settings ACL dialog; not mobile or Frida lab material. |
| `assets/23.png` | `Frida 0xB/Solution/images/23.png` | 3 | Exact duplicate of Frida `0xB` image. |
| `assets/24.png` | `Frida 0xB/Solution/images/24.png` | 3 | Exact duplicate of Frida `0xB` image. |
| `assets/25.png` | `Frida 0xB/Solution/images/25.png` | 3 | Exact duplicate of Frida `0xB` image. |

Conclusion: `assets/15.png`, `18.png`, `19.png`, `20.png`, `23.png`, `24.png`, and `25.png` are safe duplicate candidates if no note needs the shared `assets/` path. `assets/14.png`, `16.png`, `21.png`, and `22.png` should not be moved into Frida challenge folders; they are Windows/AD images and should be quarantined or deleted after confirming no intended AD note still embeds them.

## Expanded Cross-Vault Image Check

The four unmatched assets were compared against all 848 local image files in the vault, not only `Reversing_and_Mobile_Pwn`.

| Asset | Result | Likely Topic |
|---|---|---|
| `assets/14.png` | No checksum match and no exact-dimension match anywhere in the vault. | AD ACL abuse / ForceChangePassword with PowerView. |
| `assets/16.png` | No checksum match and no exact-dimension match anywhere in the vault. | AD ACL abuse / non-interactive password reset with PowerView. |
| `assets/21.png` | No checksum match and no exact-dimension match anywhere in the vault. | AD ACL abuse / GenericWrite user logon script path. |
| `assets/22.png` | No checksum match and no exact-dimension match anywhere in the vault. | Windows ACL review / Advanced Security Settings. |

Textual source correlation: `99_References_External/HackTricks/src/windows-hardening/active-directory-methodology/acl-persistence-abuse/README.md` contains the exact `Set-DomainUserPassword`, `Set-ADObject`, `scriptpath`, `delegate`, and `OFFENSE\spotless` command context shown in `14.png`, `16.png`, and `21.png`. The local HackTricks mirror does not contain matching local image files for these screenshots, so these four assets appear to be orphaned imported screenshots rather than duplicates of existing vault images.

`Frida 0xB/Solution/Solution.md` also references `images/14.png`, `images/16.png`, `images/21.png`, and `images/22.png`, but those canonical files do not match the loose `assets/` files by checksum, dimensions, visual content, or surrounding note context. The 0xB note expects native reversing artifacts: Ghidra/disassembly around a `JNZ` patch, Frida `X86Writer` documentation, Android `logcat` flag output, and extracted `libfrida0xb.so` library folders. The loose `assets/14.png`, `16.png`, `21.png`, and `22.png` are therefore not missing 0xB images under a wrong path.

## Root `Solution.md` Review

Current status: `Solution.md` is no longer present at the folder root. Earlier review found it was not a folder-level overview; it was a Frida `0xB` instruction-patching walkthrough about `X86Writer`, `Arm64Writer`, `Memory.protect`, and Ghidra offsets.

If the file reappears:

- Compare it with `Frida 0xB/Solution/Solution.md`.
- Keep only the challenge-owned copy unless there is unique content.
- Do not use `Solution.md` as the canonical root note; use [[Reversing_and_Mobile_Operations_Index]] instead.

## Proposed Target Taxonomy

Do not create or move into this structure until the submodule strategy is chosen.

```text
Reversing_and_Mobile_Pwn/
├── Reversing_and_Mobile_Operations_Index.md
├── 01_Android_Static/
├── 02_Android_Dynamic_Frida/
├── 03_OWASP_Mobile/
├── 04_Native_Reversing/
├── 05_Frida_Labs/
├── 90_External_References/
└── assets/
```

## Safe Cleanup Phases

### Phase 1: Navigation and Freeze

- Use [[Reversing_and_Mobile_Operations_Index]] as the canonical entry point.
- Do not move imported challenge files yet.
- Add placement callouts to obvious root-level imported notes only if they are confusing readers.
- Record all duplicate candidates in this audit before deleting anything.

### Phase 2: Submodule Decision

Choose one strategy:

- Keep as submodule: leave challenge repo layout intact, put vault-authored notes outside the submodule or in a separate `Mobile_Playbooks/` folder.
- Vendor into vault: remove submodule linkage intentionally, then reorganize all files as normal vault content.
- Split: preserve upstream Frida-Labs as `05_Frida_Labs/` and keep production notes at folder root or in numbered subdirectories.

### Phase 3: Metadata Normalization

Normalize Markdown frontmatter:

```yaml
category: 02_RedTeam_Enterprise > Reversing_and_Mobile_Pwn
type: playbook
status: active
last_reviewed: '2026-06-17'
```

Use `type: lab-walkthrough` for `Frida 0x*/Solution/Solution.md` notes and `type: reference` for imported documents.

### Phase 4: Duplicate Removal

Before removing any duplicate:

1. Confirm hash equality with `sha256sum`.
2. Search backlinks and embeds with `rg "Challenge 0xA.apk|hook.js|1.png" .`.
3. If linked from notes, update links to the canonical challenge folder.
4. Remove only the duplicate root artifact, not the challenge-owned copy.
5. Re-check Obsidian rendering.

## Immediate Recommendations

- Make `Reversing_and_Mobile_Operations_Index.md` the main dashboard link.
- Keep `Android_Static_Analysis_and_Reversing_Playbook.md` and `Android_Dynamic_Analysis_and_Frida_Hooking_Playbook.md` as canonical production playbooks.
- Treat `README.md` and `Frida 0x*/` as lab/import content.
- Treat `M1` and `M2` as the start of an OWASP Mobile series; add M3-M10 later rather than mixing them into Frida labs.
- Move Android Burp CA notes from `03_Systems_and_Infra/Blog_Articles/` here only after rewriting them as mobile dynamic-analysis setup notes.
