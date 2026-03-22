# Collecting the Device Hardware ID (HWID) for Windows Autopilot Enrolment

## 1. Name

Device Hardware ID (HWID) Collection for Windows Autopilot Enrolment — Microsoft Intune

## 2. Purpose

Define the procedure for extracting device hardware hashes (HWIDs) from Windows devices and importing them into Microsoft Intune for Windows Autopilot enrolment. This process is required when OEMs have not pre-registered hardware hashes at the point of purchase, necessitating manual collection by the IT team.

## 3. Scope

This procedure applies to all Windows devices that require Autopilot enrolment within the organisation's Microsoft Intune tenant. It covers:

- Preparing the `Get-WindowsAutoPilotInfo` PowerShell script on a portable USB flash drive
- Extracting HWIDs from devices at the OOBE (Out-of-Box Experience) stage and from devices already on the desktop
- Collecting HWIDs from multiple devices into a single CSV file
- Importing the CSV file into the Microsoft Intune admin centre for Autopilot device registration

---

## 4. Configuration Details

### 4.1 Prerequisites and Tools

| Component | Details |
|---|---|
| Software | Microsoft Intune, PowerShell 5.1 or later |
| Hardware | USB flash drive (FAT32 formatted) |
| Script | `Get-WindowsAutoPilotInfo.ps1` (Microsoft Gallery) |
| Access Required | Intune Administrator or equivalent role in the Microsoft Intune admin centre |
| Network | Internet connectivity required on the target device for NuGet provider installation |

### 4.2 Step 1 — Prepare the Script on USB Flash Drive

Save the `Get-WindowsAutoPilotInfo.ps1` script to a USB flash drive in advance. This allows HWID extraction on devices that may not yet have full network or browser access (e.g., devices at the OOBE screen).

#### For Devices at OOBE (Out-of-Box Experience)

At the OOBE screen, press **Shift + F10** to open Command Prompt, then launch PowerShell:

| Step | Command |
|---|---|
| 1. Open PowerShell from CMD | `powershell.exe` |
| 2. Set execution policy | `Set-ExecutionPolicy RemoteSigned -Scope Process -Force` |
| 3. Install the script | `Install-Script -Name Get-WindowsAutoPilotInfo -Force` |
| 4. Accept NuGet provider | Press **Y** when prompted to install the NuGet provider |
| 5. Export HWID to USB | `Get-WindowsAutoPilotInfo -OutputFile D:\AutoPilotHWID.csv` |

#### For Devices Already on the Desktop

Open PowerShell as Administrator (right-click Start menu > Windows PowerShell (Admin) or Win + X):

| Step | Command |
|---|---|
| 1. Set execution policy | `Set-ExecutionPolicy RemoteSigned -Scope Process -Force` |
| 2. Install the script | `Install-Script -Name Get-WindowsAutoPilotInfo -Force` |
| 3. Accept NuGet provider | Press **Y** when prompted to install the NuGet provider |
| 4. Export HWID to USB | `Get-WindowsAutoPilotInfo -OutputFile D:\AutoPilotHWID.csv` |

#### Collecting Multiple Device HWIDs

To append additional device hardware hashes to an existing CSV file (e.g., when collecting from a batch of devices), use the `-Append` flag:

```
Get-WindowsAutoPilotInfo -OutputFile D:\AutoPilotHWID.csv -Append
```

This enables batch collection using a single flash drive across multiple devices.

### 4.3 Step 2 — Upload the Hardware Hash to the Intune Tenant

Once the CSV file has been collected from all target devices:

| Step | Action |
|---|---|
| 1 | Navigate to the **Microsoft Intune admin centre** (intune.microsoft.com) |
| 2 | Go to **Devices > Windows > Enrolment > Devices** |
| 3 | Click **Import** |
| 4 | Browse to and select the `AutoPilotHWID.csv` file from the USB drive |
| 5 | Click **Import** to upload the hardware hashes |
| 6 | Wait for the import to complete and verify the devices appear in the device list |

### 4.4 CSV File Format

The exported CSV file contains the following columns:

| Column | Description |
|---|---|
| Device Serial Number | Unique serial number of the device |
| Windows Product ID | Windows product identifier |
| Hardware Hash | Base64-encoded hardware hash used for Autopilot identification |

---

## 5. Dependencies

- Microsoft Intune licensing (included in Microsoft 365 Business Premium, E3, E5, or standalone Intune Plan 1/2)
- Intune Administrator or Device Enrolment Manager role assignment
- USB flash drive (FAT32 formatted) with the `Get-WindowsAutoPilotInfo.ps1` script
- Internet connectivity on the target device (required for NuGet provider installation)
- PowerShell 5.1 or later on the target device
- Windows 10/11 Pro, Enterprise, or Education edition on the target device

## 6. Impact

- Enables organisations to manually register devices for Windows Autopilot when OEMs have not pre-registered hardware hashes at the point of purchase.
- Allows IT teams to collect HWIDs from multiple devices in batch using the `-Append` flag, reducing repeated setup effort.
- Once imported, devices can be assigned Autopilot deployment profiles for zero-touch provisioning, significantly reducing the time and effort required for device deployment.
- Supports both new device onboarding (OOBE stage) and existing device registration (desktop stage), providing flexibility in deployment scenarios.

## 7. Risks and Considerations

- **This is only one part of the Autopilot deployment process.** After importing hardware hashes, devices must still be assigned an Autopilot deployment profile, an Enrolment Status Page (ESP) configuration, and any required compliance/configuration policies before end-user deployment.
- **USB drive letter may vary.** The command examples use `D:\` as the USB drive letter. Verify the correct drive letter on each device before running the export command. Use `Get-PSDrive` or `diskpart` to confirm.
- **NuGet provider installation requires internet access.** If the target device does not have internet connectivity at the OOBE stage, the script installation will fail. Pre-download the NuGet provider package as a workaround.
- **Execution policy scope.** The `-Scope Process` parameter ensures the execution policy change applies only to the current PowerShell session and does not persist, maintaining the device's security posture.
- **Admin privileges required.** The script must be run with elevated (Administrator) privileges. On OOBE devices, the Shift+F10 command prompt runs with SYSTEM-level access by default.
- **CSV file integrity.** Do not modify the CSV file manually (e.g., in Excel) before importing, as formatting changes may corrupt the hardware hash values. If the import fails, re-export from the device.
- **Import processing time.** Large CSV files with many device entries may take several minutes to process in the Intune portal. Allow adequate time for the import to complete before assigning profiles.

## 8. Notes

- The `Get-WindowsAutoPilotInfo` script is maintained in the PowerShell Gallery and can be installed directly using `Install-Script -Name Get-WindowsAutoPilotInfo`.
- For organisations deploying large volumes of devices, consider requesting OEM pre-registration of hardware hashes at the point of purchase to eliminate the need for manual collection.
- Hardware hashes can also be collected via Microsoft Endpoint Configuration Manager (MECM/SCCM) for devices already managed by that platform.
- After import, it may take up to 15 minutes for devices to appear in the Autopilot device list. A sync can be triggered manually from the Intune portal.
- This procedure is compatible with both Windows 10 and Windows 11 devices.
- For further context on the full Autopilot deployment workflow, refer to the M365-Autopilot-Config documentation project.
