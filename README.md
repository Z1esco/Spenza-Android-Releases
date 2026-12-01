<div align="center">

# 📱 Spenza for Android

### Official signed Android APK distribution and integrity information.

**Downloads-only repository for approved signed Spenza Android releases, not application source code.**

![Project](https://img.shields.io/badge/project-Spenza-Android-Releases-2563eb) ![Stack](https://img.shields.io/badge/stack-Android%2520%25C2%25B7%2520Signed%2520APKs%2520%25C2%25B7%2520Release%2520checksums-334155)

[Why this project?](#why-this-project) · [Quick start](#quick-start) · [Requirements](#requirements) · [Safety](#safety-first) · [Full guide](#detailed-guide)

</div>

---

## Why this project?

Downloads-only repository for approved signed Spenza Android releases, not application source code.

## Quick start

Download from https://s-penza.app/download, then verify the APK SHA-256 against the published release metadata below.

### Requirements

Android 7.0+ for supported APKs; SHA-256 tool for verifying downloads

## Safety first

Keep Play Protect enabled. Confirm package, signing identity and checksum before installing. Do not treat an APK as safe solely because it is signed.

## Help

<details>
<summary><b>📖 Where is the full setup and feature documentation?</b></summary>

See the detailed guide below. Its existing commands and technical details are retained for continuity.

</details>

<details>
<summary><b>🧰 What does this repository include?</b></summary>

The detailed guide describes the current components, commands, project structure and documented limitations.

</details>

## Project layout

See the detailed guide below for the original repository-specific structure and file references.

## Detailed guide

# Spenza for Android

Spenza is a Malaysia-first personal finance app for tracking MYR spending, managing budgets and understanding everyday money. Founded in June 2026 by Ahmad Zulhilmi.

**Download and install from the official website: https://s-penza.app/download**

This repository hosts the official signed Android APKs and nothing else. It does not contain Spenza source code or signing materials. The source code is kept in a private repository.

## Latest release

**Spenza 1.0.1 (build 2)**, released 16 November 2026. [Release page](https://github.com/Z1esco/Spenza-Android-Releases/releases/tag/v1.0.1-2)

| | |
|---|---|
| Requires | Android 7.0 or later |
| Package | `com.spenza.spenza` |
| APK size | 67,565,648 bytes |
| APK SHA-256 | `6137fb5a2f155a3d54923ec17dfc9e219bf713540cc9f645bf14f9b1c6addac8` |
| Signing certificate SHA-256 | `2eab82b042e0c6d90ca53ff093784a32d57526dec344a40e0de7e39072a582e3` |

## All releases

| Version | Date | APK SHA-256 |
|---|---|---|
| [1.0.1 (build 2)](https://github.com/Z1esco/Spenza-Android-Releases/releases/tag/v1.0.1-2) | 2026-11-16 | `6137fb5a2f155a3d54923ec17dfc9e219bf713540cc9f645bf14f9b1c6addac8` |
| [1.0.0 (build 1)](https://github.com/Z1esco/Spenza-Android-Releases/releases/tag/v1.0.0-1) | 2026-10-09 | `3479ddbd3d829784db1662ac1c4df91296db484d33158708f1a822feaf89db9e` |

Every release is signed with the same certificate shown above.

## Verify your download

```bash
sha256sum spenza-1.0.1-2-6137fb5a2f15.apk
```

The output must match the APK SHA-256 above. If it does not, delete the file and download it again from https://s-penza.app/download.

## Good to know

- Spenza is distributed as a direct APK. Google Play and iOS versions are not available yet.
- Premium subscriptions are coming soon.
- Keep Play Protect turned on. Do not bypass an unsafe-app warning.

## Links

- Download and install guide: https://s-penza.app/download
- Demo: https://s-penza.app/demo
- Release notes: https://s-penza.app/changelog
- Privacy Policy: https://s-penza.app/privacy
- Contact: z1esco@s-penza.app
