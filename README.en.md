# Facility Studio 5.7.3 | Facility engineering estimates and HVAC calculations

[繁體中文](README.md) · [Visual tour](docs/visual-tour.en.md) · [Getting started](docs/getting-started.en.md) · [Guides](docs/guides/README.en.md) · [FAQ](docs/faq.en.md) · [Documentation](docs/README.en.md)

**Traditional Chinese / English · Offline local calculations · Runtime bundled with packaged builds**

Facility Studio 5.7.3 supports preliminary facility engineering calculations, option comparison and design-demand documentation within its stated model scope. It can assist selected FEED activities. Software verification does not certify a project's FEED deliverables, regulatory compliance or vendor equipment performance. Project-specific design inputs, vendor data, deliverable requirements and professional review remain necessary.

![Facility Studio 5.7.3 v22 r3 native macOS ARM64 PV vacuum screen, English interface](docs/images/facs-5.7.3-v22-macos-arm64-vacuum-en.jpg)

*Actual 5.7.3 v22 r3 macOS ARM64 candidate running natively, **English interface**, uncropped and unretouched. Native launch and selected screens have been checked; the package remains **UNVALIDATED-COMPILE-ONLY**, not fully accepted or FEED-certified. Long English sidebar labels are visibly clipped at this window size.*

[Current workbench and visual tour](docs/visual-tour.en.md#screenshots) · [Artifact identity, original SHA256 and test scope](docs/images/README.md#v573-v22-r3). The Git source commit for this candidate remains unverified.

<a id="installation-and-first-launch"></a>
## Download and run

As of 2026-12-02, GitHub marks **Windows x64 5.7.3 v22** as the latest release in this repository.

| Platform | Version and availability | Verification and remaining gaps |
| --- | --- | --- |
| Windows x64 | [Download the 5.7.3 v22 portable EXE](https://github.com/azx4121/facility-studio/releases/download/facs-v22-windows-verified-42538089644-2/Facility-Studio-5.7.3-v22-Windows-x64-Portable.exe). Verify its SHA256 and open it directly. | The same executable passed tests on Windows Server 2022 and 2025. Windows 10/11 devices, high DPI, full GUI interaction and installation remain untested. |
| macOS on Apple Silicon | 5.7.3 v22 r3 is an ARM64 prerelease marked **UNVALIDATED-COMPILE-ONLY**. See the [candidate release notes](https://github.com/azx4121/facility-studio/releases/tag/facs-v22-r3-macos-arm64-unvalidated). | Native launch and selected screens have been checked. Full GUI, packaged application and engineering acceptance remain open. This version targets ARM64 only. |
| Web | The repository's [Releases](https://github.com/azx4121/facility-studio/releases) list no web deliverable. | Browser interaction, project round trips and report exports still need version-specific comparisons with desktop. |

<a id="windows-v22-download-status"></a>
The Windows EXE is 102,853,589 bytes. Its SHA256 is `7835d4b84cf99ea3e5e681b17eecc2bc8c2155a71463bda30a5e27c65351290b`. [Checksums](https://github.com/azx4121/facility-studio/releases/download/facs-v22-windows-verified-42538089644-2/SHA256SUMS.txt) · [Release notes](https://github.com/azx4121/facility-studio/releases/tag/facs-v22-windows-verified-42538089644-2) · [Same-EXE native tests](https://github.com/azx4121/facility-studio/actions/runs/42538089644) · [Verification record](https://github.com/azx4121/facility-studio/releases/download/facs-v22-windows-verified-42538089644-2/Windows_Verification.txt)

The Windows test controllers used Python installed on the hosts. The tested EXE used its bundled runtime. The EXE is unsigned and may trigger a security prompt. [Security guidance](docs/signing.en.md)

For the historical 5.6.0 prereleases, consult [Windows win.10](https://github.com/azx4121/facility-studio/releases/tag/v5.6.0-win.10) or [macOS mac.8](https://github.com/azx4121/facility-studio/releases/tag/v5.6.0-mac.8) for the hosts, architectures and file hashes covered by that version.

## Choose by task

- [Electrical estimates](docs/guides/electrical.en.md) include historical sizing examples. Windows v22 restricts automatic ampacity, conductor, breaker, voltage-drop and protective-earth selections.
- [Ducts](docs/guides/duct.en.md): dimensions and route pressure loss using entered conditions.
- [Gases and standalone PV vacuum](docs/guides/gas-vacuum.en.md): volume conversion, pipe sizing and pumping-speed necessary conditions, not complete pump selection.
- [Water, liquid/pure-water piping and pumps](docs/guides/water.en.md): verify properties, materials, phase and suction conditions.
- [Lighting](docs/guides/lighting.en.md): catalogue U and IES/LDT direct illuminance; not full reflections or UGR.
- [Psychrometrics](docs/guides/psychrometrics.en.md) and [units](docs/guides/units.en.md): air states, full charts and conversions.
- [Equipment schedules](docs/guides/equipment.en.md): Excel/CSV, DI and PCW supply groups, without merging different supply boundaries.
- [Workbench](docs/guides/workbench.en.md) and [AHU](docs/guides/ahu.en.md): cleanroom, heat loads and seasonal stage demands; required states are distinct from achievable supply.
- [Capacity planning](docs/guides/capacity.en.md) and [design review](docs/guides/design-review.en.md): current/expansion/N−1 screening and document preparation.

There are 12 direct quick tools, including standalone PV and liquid/pure-water piping. Workbench projects, capacity plans and design reviews have separate saving scopes. One successful calculation does not approve the whole project.

## First use

[Six-step visual workflow](docs/visual-tour.en.md#workflow) · [Installation and SHA256 checks](docs/getting-started.en.md)

1. Check the published version, architecture and SHA256. Confirm **Facility Studio 5.7.3** in the application and choose Traditional Chinese or English.
2. Enter one tool's actual inputs and units. Calculate and read adopted assumptions, missing data and failed conditions.
3. Recalculate changed inputs/upstream sources, explicitly reimport downstream values, then save or export. Successful export does not clear engineering warnings.
4. Follow the [workbench walkthrough](docs/guides/workbench.en.md) and [offline tutorial](docs/tutorial/README.md). Historical example numbers are not a fresh 5.7.3 acceptance result.

The formal default data directory is `Facility Studio Data-5.7.3` under the user's home directory. Old release/preview data is not automatically migrated or overwritten. Back up first, import copies and check results; do not overwrite new projects with an older application. See [saving and rollback](docs/faq.en.md#saving).

<a id="current-source-revision"></a>
## Revision and evidence

5.7.3 addresses engineering guards, source invalidation, C2 feasibility and BF/ADP search, necessary vacuum pumping speed, DI continuous-circulation template formula, reports and language consistency. Historical numeric chilled-water remedies are not guarantees; recalculate the complete operating conditions. See the [version changes and release contract](docs/releases/v5.7.3.md) and [formal acceptance evidence schema](docs/verification/5.7.3-release-acceptance.md).

[Image provenance](docs/images/README.md) distinguishes the actual 5.7.3 v22 r3 candidate from historical screenshots. Acceptance results cannot be transferred between them. Complete networks, protection coordination, construction drawings and field acceptance remain outside this tool's delivery.

[Development](docs/development.md) · [Contributing](CONTRIBUTING.md) · [License examples](LICENSE_GUIDE.en.md) · [LICENSE](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)

Report issues with version, OS/CPU, steps, inputs/units and expected/actual results at [Issues](https://github.com/azx4121/facility-studio/issues). Remove confidential project data.

**DESIGNED BY ANDY HUANG ©**
