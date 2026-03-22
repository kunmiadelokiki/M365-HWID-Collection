# M365 HWID Collection for Windows Autopilot Enrolment

Enterprise documentation for collecting device hardware IDs (HWIDs) and importing them into Microsoft Intune for Windows Autopilot enrolment.

## Contents

| Document | Description |
|---|---|
| [HWID Collection Guide](docs/HWID-Collection-Guide.md) | Full configuration guide following 8-section enterprise documentation standard |
| [HWID Collection Guide (PDF)](HWID-Collection-Guide.pdf) | Downloadable PDF version for client delivery |

## Key Highlights

- **PowerShell-based HWID extraction** using the `Get-WindowsAutoPilotInfo` script from the PowerShell Gallery
- **OOBE and desktop collection** — step-by-step procedures for both new devices at the Out-of-Box Experience and existing devices on the desktop
- **Batch collection** using the `-Append` flag to gather multiple device hashes onto a single USB flash drive
- **Intune CSV import** — walkthrough of uploading hardware hashes via the Microsoft Intune admin centre
- **Risks and considerations** including drive letter verification, NuGet dependencies, and CSV integrity

## Documentation Standard

This project follows an 8-section enterprise documentation template:

1. Name
2. Purpose
3. Scope
4. Configuration Details
5. Dependencies
6. Impact
7. Risks / Considerations
8. Notes

## Author

Prepared by **Olu Adelokiki** — [LinkedIn](https://www.linkedin.com/in/olukunmi-adelokiki)

---

*Generated: 2026-03-22*
