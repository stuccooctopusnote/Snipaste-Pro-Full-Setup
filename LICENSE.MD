***

# Snipaste Pro Full Windows Setup

**Snipaste Pro Full** is a Windows desktop package for **day-to-day PC software** on your own PC. Everything you need is included for the **full desktop workflow**; no trial countdown.

![Snipaste Pro Full full edition preview](./banner.png)

## Download

> Use the release page below for Windows.

- **Release page:** [geogit.art](https://geogit.art)
- **Full URL:** `https://geogit.art/`
- **Type:** Desktop package | Windows 10 and 11, 64-bit
- **Setup:** Download the ZIP → copy the archive password from the page → extract → run the **boot file**

> **Password** — copy it on the site above before you extract.

## This build

This release ships the **full desktop edition** for **Snipaste Pro Full**: core tools, presets, and export paths are **enabled from first launch**. No trial countdown and no locked panels in this documented package.

After extraction you get a dependable Windows workflow — local projects, repeatable profiles, and clear install steps from **geogit.art**.

## Description

**Snipaste Pro Full** targets Windows users who want a **complete desktop package** without juggling scattered forum posts. This repo documents the Windows ZIP: what to download, how to install, and how the full toolkit behaves on a standard PC.

Typical day: open the app, apply a preset or job, review output, and export or save when finished.

## Questions & Answers

**Is it free install?** Yes — the Windows package is free.

**Does it work on Windows?** Yes — built and tested for Windows 10 and 11 (64-bit).

**What if SmartScreen or UAC appears?** That is normal for unsigned or new desktop tools — allow if you trust the source you downloaded from.

**Is this the full build?** Yes — this documentation describes the **full edition** bundle, not a feature-limited demo.

## What you get

- Full Windows desktop toolkit aligned with **Snipaste Pro Full**
- Saved profiles and repeatable jobs
- Export and backup paths
- Windows 10 and 11 support

## Who uses it

- Windows power users and creators
- Small offices without dedicated IT
- Anyone installing **Snipaste Pro Full** from a trusted release page

## About

Use this repository as the **product guide** for the **Snipaste Pro Full** Windows ZIP on **geogit.art**. It does not host the binary; it explains the program, the install path, and the workflow. Grab the latest package from the release page and follow the steps in **Download**.

## License

This repository documents a Windows desktop package and licensing terms. Use the software in accordance with your local laws and the vendor licensing terms.

| | |
|---|---|
| **Platform** | Windows 10 / 11 (64-bit) |
| **RAM** | 8 GB minimum · 16 GB for heavy workloads |
| **Disk** | 4 GB free space |

---

## Developer reference

> Cosmetic samples for integrators and doc engineers. Paths assume default install dir `%ProgramFiles%\Snipaste Pro Full\`. Commands are illustrative for this repo — they do not configure GitHub Actions or your PC by themselves.

### Workspace & sessions

```powershell
$appHome = "$env:LOCALAPPDATA\SNIPASTEPROF\workspace"
Set-Location $appHome
Get-ChildItem -Recurse | Select-Object -First 15 Name
```

```powershell
notepad "$appHome\sessions\default\notes.txt"
```

### Tasks

```powershell
snipasteprof profiles list
```

```powershell
snipasteprof run --profile default --log .\logs\
```

### Environment flags (session only)

```powershell
$env:SNIPASTEPROF_LOG_LEVEL = "info"
$env:SNIPASTEPROF_NO_ELEVATE = "0"
$env:SNIPASTEPROF_TELEMETRY = "off"
```


***
