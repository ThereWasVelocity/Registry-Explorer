# ⚡ VIBECODE
### Advanced Windows Forensics & Anti-Cheat Investigation

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.1.0-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Platform-Windows-blue?style=for-the-badge&logo=windows" />
  <img src="https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet" />
  <img src="https://img.shields.io/badge/Architecture-x64-black?style=for-the-badge" />
  <img src="https://img.shields.io/badge/License-See%20Repository-lightgrey?style=for-the-badge" />
</p>

<p align="center">
  <b>Investigate. Analyze. Verify. Document.</b>
  <br/>
  A Windows forensic investigation utility designed to help identify suspicious execution artifacts, registry traces, persistence mechanisms, and potential anti-forensic activity.
</p>

---

## 🔴 Overview

**VIBECODE** is a Windows-based forensic investigation tool built for examining system artifacts and collecting evidence during anti-cheat investigations and technical system analysis.

It provides a centralized interface for examining Windows Registry artifacts, application execution traces, service configurations, persistence mechanisms, and other system indicators.

Instead of relying on a single suspicious file or registry entry, VIBECODE organizes findings into evidence categories to help investigators understand what happened and determine what requires further verification.

### ✨ Key Highlights

- Advanced Windows Registry artifact inspection.
- Application execution trace analysis.
- BAM and UserAssist investigation.
- ShimCache and AppCompat artifact inspection.
- Suspicious persistence mechanism detection.
- Windows service configuration analysis.
- COM hijacking indicators.
- IFEO debugger redirection checks.
- Prefetch investigation tools.
- Structured forensic findings.
- Exportable Markdown investigation reports.

---

## 🧩 Features & Capabilities

### 1. Execution Artifacts Analysis

Investigate Windows artifacts that can provide information about application activity and execution history.

| Artifact | Description |
|---|---|
| BAM | Examines Background Activity Moderator execution records and associated timestamps. |
| UserAssist | Analyzes Explorer execution records and decodes ROT13-encoded application names. |
| ShimCache | Inspects Windows Application Compatibility Cache records. |
| RecentDocs | Examines recently accessed document records. |
| OpenSavePidlMRU | Investigates files and locations accessed through Open/Save dialogs. |
| LastVisitedPidlMRU | Examines application and folder activity associated with Open/Save dialogs. |
| MuiCache | Identifies executable information cached by Windows Explorer. |
| PCA Store | Inspects Program Compatibility Assistant records. |
| FeatureUsage | Examines Windows Explorer feature-usage records. |
| TypedPaths | Checks paths entered through Windows Explorer. |

### 2. Registry Investigation

Inspect important Windows Registry locations associated with application activity, system configuration, and persistence.

Supported inspection areas include:

- HKLM (HKEY_LOCAL_MACHINE)
- HKCU (HKEY_CURRENT_USER)
- HKU (HKEY_USERS)
- HKCR (HKEY_CLASSES_ROOT)
- HKCC (HKEY_CURRENT_CONFIG)

Additional capabilities:

- Registry artifact inspection.
- Registry key and value analysis.
- Last-write timestamp inspection.
- Registry hive loading from copied hive files.
- Persistence-related registry inspection.
- Detection of PE/MZ headers embedded in selected registry values.

**Registry Hive Support**

VIBECODE includes functionality for loading copied registry hive files, including:

- NTUSER.DAT
- SYSTEM
- SOFTWARE

> Important: Always use a COPY of the original registry hive. Loading a hive may replay its transaction logs and write to the copied file. Never load the original hive directly from the player's computer.

### 3. Persistence & Hijacking Investigation

Examine registry locations and configurations that may be associated with persistence or execution redirection.

**Run & RunOnce**

- HKLM Run
- HKLM RunOnce
- HKLM Run (WOW6432Node)
- HKCU Run
- HKCU RunOnce

**Winlogon**

Inspect important Winlogon values:

- Shell
- Userinit
- AppSetup
- Taskman
- VMApplet

**Image File Execution Options (IFEO)**

Investigate:

- Debugger redirection.
- GlobalFlag configuration.
- SilentProcessExit monitoring.
- ReportingMode.
- LocalDumpFolder.

**COM Hijacking Indicators**

Inspect:

- HKLM Classes CLSID registrations.
- HKCU Classes CLSID registrations.
- InprocServer32.
- LocalServer32.
- Missing COM server targets.
- User-writable COM registrations.
- Suspicious COM registration overrides.

**Shell Extensions**

Inspect approved shell extensions and identify registrations pointing to missing DLL files.

### 4. Windows Services Analysis

Investigate Windows services and their configurations.

VIBECODE examines:

- Service registry entries.
- Service ImagePath values.
- ServiceDll configurations.
- Service startup types.
- Automatic, Manual, and Disabled configurations.
- Delayed automatic startup.
- Service trigger information.
- Suspicious service-related registry values.

It also includes checks for important services and their states.

Example service indicators include:

- DPS
- SysMain
- WSearch
- Schedule
- BAM
- DcomLaunch

The tool can organize service findings and provide additional verification guidance.

### 5. Prefetch Investigation

Prefetch is an important Windows artifact that can provide information about application execution.

VIBECODE includes dedicated Prefetch investigation modes:

- **PrefetchStomp Full (Experimental)**
- **PrefetchStomp Triage (Experimental)**

Additional checks include:

- Prefetch directory accessibility.
- Prefetch file availability.
- EnablePrefetcher configuration.
- EnableSuperfetch configuration.
- Prefetch file counts.
- System uptime.
- Prefetch file-to-uptime ratios.
- Potentially suspicious empty Prefetch directories.
- Prefetch-related configuration changes.

> Experimental functionality should be independently verified using dedicated forensic tools such as PrefetchView++.

### 6. Anti-Forensic Indicators

VIBECODE examines certain system conditions that may be relevant when investigating possible evidence manipulation.

Examples include:

- Disabled Prefetch configuration.
- Unexpectedly empty Prefetch directories.
- Suspicious service configuration changes.
- Registry persistence modifications.
- Missing registered executables or DLLs.
- Suspicious COM registrations.
- PE images embedded in selected registry values.
- Potential execution redirection.

These indicators are investigative leads, not automatic proof of malicious activity.

### 7. Evidence Classification System

VIBECODE organizes findings using four evidence-strength categories.

| Classification | Meaning |
|---|---|
| 🔴 DEFINITIVE | A finding with particularly strong direct evidence. |
| 🟠 NEAR-DEFINITIVE | A highly significant finding requiring contextual verification. |
| 🟡 STRONG CIRCUMSTANTIAL | A strong indicator supported by surrounding evidence. |
| 🔵 WEAK / SUPPORTING | Supporting information that requires additional investigation. |

The classification system helps investigators prioritize findings instead of treating every suspicious artifact as equally important.

### 8. Findings Management

The application provides a findings workflow for collecting and organizing investigation results.

Features include:

- Adding discovered artifacts to findings.
- Flagging suspicious entries.
- Reviewing collected findings.
- Recording manual investigation notes.
- Tracking flagged items.
- Separating findings from general scan results.

### 9. Markdown Report Generation

Generate structured investigation reports in Markdown format.

Reports include:

- Player / Case information.
- Staff information.
- Consent and recording confirmation.
- Report generation timestamp (UTC).
- Findings organized by evidence classification.
- Investigation timeline.
- Manual findings and notes.
- Investigation limitations.

Example report filename:

`vibecode-report-YYYYMMDD-HHmm.md`

Reports can be opened and edited using any Markdown-compatible editor.

---

## 🖥️ System Requirements

| Requirement | Details |
|---|---|
| Operating System | Windows |
| Architecture | 64-bit (x64) |
| Runtime | .NET 8.0 Desktop Runtime |
| Permissions | Administrator recommended |
| Internet Connection | Not established as a requirement by the executable |

### 📦 Required Dependency

VIBECODE requires the **.NET 8 Desktop Runtime**.

Download it from the official Microsoft website:

https://dotnet.microsoft.com/download/dotnet/8.0

Download the Windows x64 Desktop Runtime if it is not already installed.

---

## 🚀 Installation & Usage

1. Download `vibecode.exe` from the Releases section.
2. Install the required .NET 8 Desktop Runtime.
3. Locate the downloaded executable.
4. Run VIBECODE.
5. Administrator privileges are recommended for accessing protected Windows artifacts.
6. Select the investigation checks you want to perform.
7. Review the collected findings.
8. Add relevant findings to the investigation.
9. Export your investigation report in Markdown format.

---

## ⚠️ Important Investigation Notes

VIBECODE is an investigative utility, not an automatic cheat detector.

Please keep the following limitations in mind:

- A registry entry alone does not prove that a program was executed.
- ShimCache contains file metadata and is not, by itself, proof of execution.
- A suspicious filename does not establish that a file is malicious.
- Missing artifacts do not automatically prove evidence deletion.
- Manual or trigger-start services should not automatically be classified as suspicious.
- Prefetch-related advanced checks are experimental.
- Some registry and system artifacts require administrator privileges.
- Registry transaction log recovery and deleted-value recovery are not provided by VIBECODE.
- A clean scan only means no artifact matching the current investigation criteria was found in the collected evidence.

For stronger conclusions, correlate multiple independent artifacts and verify suspicious files using their hashes, signatures, imports, and additional forensic tools.

---

## 🛠️ Technology

Based on the executable's embedded application information:

- .NET 8
- C#
- WPF (Windows Presentation Foundation)
- Windows Registry APIs
- Windows Service Controller

---

## 📌 Project Information

| Property | Value |
|---|---|
| Project | VIBECODE |
| Internal Version | 1.1.0.0 |
| Product Version | 1.1.0 |
| Platform | Windows |
| Application Type | Desktop Application |
| Architecture | x64 |

---

## 📜 Disclaimer

VIBECODE is intended for legitimate forensic investigation, anti-cheat research, system analysis, and authorized technical examinations.

Always obtain appropriate consent before examining another person's system or collecting investigation evidence.

The developer is not responsible for misuse, unauthorized access, or conclusions made without proper forensic verification.

---

<p align="center">
  <b>VIBECODE</b>
  <br/>
  <i>Evidence matters. Context matters more.</i>
</p>
