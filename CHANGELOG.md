# What's new in OmniShed

User-facing release notes, newest first. Each version's installer is on the
[Releases page](https://github.com/Aroharyo/omnished/releases).

## [Unreleased]

## 2.1.1 — 20 December 2026 (first public release)

The first public download. Same features as 2.1 below, prepared for release:
- The built-in demo is now an invented project, **Bukit Hijau**: its names, people, locations, lab references and results
  are all made up.
- The installer shows a licence agreement. Your projects, database files and settings are unchanged.

**Download:** `OmniShed-Setup-2.1.1.exe` (per-user install, no admin rights), checked with `SHA256SUMS.txt`; for IT,
`OmniShed-2.1.1-IT_Pack.zip`.

## 2.1 — 4 December 2026 (internal)

- **Offline by default.** On first start you choose a network mode: Offline (recommended), Approved servers only, or
  Standard. The only web use is background maps on the dashboard, and every request is logged (Window › Help › Security).
- **IT policy:** IT can fix the network mode for a PC; users can only choose stricter settings.
- **Memory report** (Window › Help › Memory) and lower memory use when idle; tested with 1.2 million rows.
- **Stronger passwords** (PBKDF2, 600,000 rounds), upgraded at the next sign-in. Install 2.1 on every PC of a team.
- **Sealed submissions:** a package changed outside OmniShed, or sent by someone who isn't a project member, can't be committed.
- Newer desktop engine, updated libraries, new start-up window.

## Earlier internal versions

- **2.0** (November 2026): five import schemes with a field-by-field diff, duplicates tool, faster and leaner Excel copies,
  lab certificates in any layout (map by columns, Excel lab templates), lab validation report, assay priority, QAQC
  insertion rates, survey dog-leg check, lab dates and re-reported jobs, Extract QAQC, speed on large projects.
- **1.0** (October 2026): first Windows release — plain SQLite project file, Excel and Access viewer copies, editable
  validation rules, users and roles per project, manual lab mapping, query tables, QAQC page, dashboards for any structure.
