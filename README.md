<p align="center"><img src="assets/icon.png" width="96" alt="OmniShed icon"></p>
<h1 align="center">OmniShed <sub><sup>DataShed</sup></sub></h1>
<p align="center"><b>Centralize data. Preserve knowledge. Accelerate discovery.</b></p>
<p align="center">
  <a href="https://github.com/Aroharyo/omnished/releases/latest"><img alt="Latest release" src="https://img.shields.io/badge/version-2.1.1-12A08A?style=flat-square"></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%2F11-33434F?style=flat-square">
  <img alt="Offline first" src="https://img.shields.io/badge/offline-first-12A08A?style=flat-square">
  <img alt="Omni Platform stage" src="https://img.shields.io/badge/Omni%20Platform-CONNECT-33434F?style=flat-square">
</p>

The geological database of the Omni Platform: one checked, approved and shared store for drillholes, surface data, samples, assays and QAQC. Data is checked at the door, reviewed and approved before it is committed, and kept in one plain SQLite file per project that OmniGIS opens directly; drillhole file sets go to Omni3Dx and OmniSyte.

## Download

Download `OmniShed-Setup-2.1.1.exe` from the latest release below; it comes with an invented demo project ("Bukit Hijau") so you can try every page without your own data.

**→ [Latest release](https://github.com/Aroharyo/omnished/releases/latest)** · [All releases](https://github.com/Aroharyo/omnished/releases) · [What's new](CHANGELOG.md)

## What it does

- **Checked at the door:** 42 rules on every import (intervals, overlaps, gaps, depths, surveys, sample IDs, codes), bulk fixes, and a validation report in Excel, Word or PDF.
- **Lab certificates read as they come:** ALS, Intertek and Geoservices layouts and one-row-per-sample tables read directly, any other layout mapped once; the laboratory's value is kept beside the cleaned one; lab QC on arrival.
- **QAQC page:** standards with control charts, blanks, duplicates, insertion rates, and a check that every sample has an assay.
- **Submit, review, commit:** geologists import their logging workbooks (Excel templates or OmniField exports), fix the issues and submit; the database manager reviews and commits.
- **One file per project, no server:** a plain SQLite database, plus Excel and Access viewer copies for the team, shared through OneDrive, SharePoint or a network folder.
- **8 user roles,** from administrator to guest, with an audit trail of every change.
- **Ask without SQL:** a query builder with joins and saved query tables, configurable dashboards and a map.
- **Big data sets:** tested with 1.2 million rows.

## Requirements

- Windows 10 or 11, 64-bit
- 8 GB RAM or more (a 485,000-row project uses about 1 GB)
- No admin rights needed (per-user install)
- For teams: a shared folder (OneDrive, SharePoint or a network share)
- Optional: the Microsoft Access Database Engine, for the Access viewer copy (without it, the Excel copy and an Access build kit are written)

## Install and update

1. Download `OmniShed-Setup-<version>.exe` from the [latest release](https://github.com/Aroharyo/omnished/releases/latest).
2. Run it. It installs for your Windows user only, with no admin rights. If SmartScreen warns, choose **More info › Run anyway** (the installer is not code-signed yet).
3. Optional: check the download with `Get-FileHash .\<file>.exe` in PowerShell and compare it with the SHA-256 in the release notes.
4. To update, run the new setup over the old one. Your projects and settings stay.

## User guide

A user guide is in preparation. Until then, each page of the app explains its steps, and the IT pack on each release covers installation, network use and security.

## Your data

Offline by default: no account, no licence server, no telemetry and no automatic updates. The only online feature is background maps on the dashboard; it works only in the network mode you choose, every web request is written to a log you can read in the app, and an IT policy file can lock the mode. Passwords are stored with PBKDF2 (600,000 rounds).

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
