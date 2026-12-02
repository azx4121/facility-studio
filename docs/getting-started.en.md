# Installation and first run | Facility Studio

[繁體中文](getting-started.md) · [Visual tour](visual-tour.en.md) · [Home](../README.en.md)

## 1. Find the correct package

Open [Releases](https://github.com/azx4121/facility-studio/releases), select the intended version and expand **Assets**. Check its platform, architecture, status and SHA256. Tutorial ZIPs and GitHub's automatic **Source code** archives are not ready-to-run application packages.

- **Windows x64** users can download the single 5.7.3 v22 portable EXE from the [platform table](../README.en.md#download-and-run).
- **Mac users with Apple Silicon** can review the [scope and limits](https://github.com/azx4121/facility-studio/releases/tag/facs-v22-r3-macos-arm64-unvalidated) of the 5.7.3 v22 r3 ARM64 prerelease before evaluating it.

## 2. Verify SHA256

Open a terminal in the download folder and run the command for your platform. Compare all 64 hexadecimal characters with the SHA256 in the release record for that file.

Windows PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Facility-Studio-5.7.3-v22-Windows-x64-Portable.exe'
```

macOS Terminal:

```sh
shasum -a 256 'FACS-v22-r3-UNVALIDATED-COMPILE-ONLY-macOS-arm64.zip'
```

Matching names do not establish matching contents. Stop if the hash differs and check the version/source again. A matching SHA256 establishes file identity, not trusted publisher signing or Apple notarization.

## 3. Open the application

**Windows** users can open the downloaded EXE directly after verifying its hash. No extraction or installation is required. Follow the [security guidance](signing.en.md) if Windows displays a warning.

**Mac candidate** users should extract the entire ZIP into a separate folder and retain all `.app` contents. Follow the attachment's instructions and keep accompanying guidance, evidence and checksums. If security prompts appear, check [signing and security](signing.en.md); do not disable Gatekeeper, antivirus or system protections.

Packaged applications contain their Python runtime. Source development is a separate workflow described in [development](development.md#english).

## 4. Complete one practice run

1. Verify the in-app version and choose Traditional Chinese or English.
2. Open the first [offline practice project](tutorial/README.md#english), then save your own copy.
3. Follow the [six-step workflow](visual-tour.en.md#workflow): enter inputs, recalculate and read engineering states.
4. Save the project before exporting reports. Explicitly reimport changed upstream values into downstream tools.

The formal 5.7.3 entry uses `Facility Studio Data-5.7.3` under your home directory by default. Back up older data before upgrading; do not assume older applications can read newer formats. See [saving and rollback](faq.en.md#saving).

## 5. If launch fails

Report the Release link, full asset filename, SHA256, OS/CPU, application version, reproduction steps and error text in [Issues](https://github.com/azx4121/facility-studio/issues). Remove company/client data, private paths and sensitive information; do not post original projects. For calculation issues, supply public-safe minimal inputs, units, expected formulas and actual results.

**DESIGNED BY ANDY HUANG ©**
