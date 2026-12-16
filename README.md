<p align="center"><img src="assets/icon.png" width="96" alt="OmniShed icon"></p>
<h1 align="center">OmniShed <sub><sup>DataShed</sup></sub></h1>
<p align="center"><b>Centralize data. Preserve knowledge. Accelerate discovery.</b></p>
<p align="center">
  <a href="https://github.com/Aroharyo/omnished/releases/latest"><img alt="Latest release" src="https://img.shields.io/badge/version-2.1-0AA9C0?style=flat-square"></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%2F11-33434F?style=flat-square">
  <img alt="Offline first" src="https://img.shields.io/badge/offline-first-0AA9C0?style=flat-square">
  <img alt="Omni Platform stage" src="https://img.shields.io/badge/Omni%20Platform-CONNECT-33434F?style=flat-square">
</p>

The geological database of the Omni Platform: one checked, approved and shared store for drillholes, surface samples, assays and QAQC. Data is checked at the door, reviewed and approved before it is committed, and read directly by OmniGIS, Omni3Dx and OmniSyte.

## Download

The first public release is being prepared. Its installer and user guide will appear on the Releases page.

**→ [Latest release](https://github.com/Aroharyo/omnished/releases/latest)** · [All releases](https://github.com/Aroharyo/omnished/releases) · [What's new](CHANGELOG.md)

## What it does

- **Checked at the door:** 42 rules on every import (intervals, overlaps, gaps, depths, sample IDs, codes).
- **Lab certificates read as they come,** with QAQC on arrival: standards, blanks and duplicates.
- **Submit, review, commit:** field packages from OmniField and other loggers go through an inbox and an approval step.
- **8 user roles,** from administrator to guest, with an audit trail of changes.
- **Ask without SQL:** queries and dashboards for the people who need answers, not syntax.
- **Big data sets:** tested with 1.2 million rows.

## Requirements

- Windows 10 or 11, 64-bit
- 8 GB RAM
- No admin rights needed (per-user install)

## Install and update

1. Download `OmniShed-Setup-<version>.exe` from the [latest release](https://github.com/Aroharyo/omnished/releases/latest).
2. Run it. It installs for your Windows user only, with no admin rights. If SmartScreen warns, choose **More info › Run anyway** (the installer is not code-signed yet).
3. Optional: check the download with `Get-FileHash .\<file>.exe` in PowerShell and compare it with the SHA-256 in the release notes.
4. To update, run the new setup over the old one. Your projects and settings stay.

## User guide

The user guide (PDF) is attached to each release, next to the installer.

## Your data

Offline by default: no account, no licence server, no telemetry and no automatic updates. Online features (base maps, look-ups) work only in the network mode you choose, every web request is written to a log you can read in the app, and an IT policy file can lock the mode.

## Part of the Omni Platform

Collect → Connect → Discover: data is captured once in the field, checked in one database, then mapped, modelled and analysed.

| | App | Stage | Role |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/Aroharyo/Aroharyo/main/assets/icons/omnifield.png" width="22" alt=""> | [OmniField](https://github.com/Aroharyo/omnifield) | Collect | field app (Android) |
| <img src="https://raw.githubusercontent.com/Aroharyo/Aroharyo/main/assets/icons/omnished.png" width="22" alt=""> | [OmniShed](https://github.com/Aroharyo/omnished) | Connect | geological database | ← you are here
| <img src="https://raw.githubusercontent.com/Aroharyo/Aroharyo/main/assets/icons/omnigis.png" width="22" alt=""> | [OmniGIS](https://github.com/Aroharyo/omnigis) | Discover · Map | 2D maps |
| <img src="https://raw.githubusercontent.com/Aroharyo/Aroharyo/main/assets/icons/omni3dx.png" width="22" alt=""> | [Omni3Dx](https://github.com/Aroharyo/omni3dx) | Discover · Model | 3D models |
| <img src="https://raw.githubusercontent.com/Aroharyo/Aroharyo/main/assets/icons/omnisyte.png" width="22" alt=""> | [OmniSyte](https://github.com/Aroharyo/omnisyte) | Discover · Analyse | analytics and reports |

More on the platform: **[github.com/Aroharyo](https://github.com/Aroharyo)**

## Support

Found a problem or have an idea? [Open an issue](https://github.com/Aroharyo/omnished/issues/new) or write to **fajriasfaro@gmail.com**.
Please never attach real project data, coordinates or lab results to an issue.

<sub>© 2026 Aroharyo · fajriasfaro@gmail.com. All rights reserved. This repository holds releases and documentation; the source code is private.</sub>
