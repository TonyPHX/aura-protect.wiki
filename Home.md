# Aura Protect User Guide

Aura Protect is a native macOS graphical front end for the open-source ClamAV antivirus engine. It provides on-demand scanning, automatic engine and definition updates, size-balanced parallel scanning, accurate progress reporting, transparent skipped-file reporting, and user-controlled quarantine.

> Aura Protect is an on-demand scanner. It does not claim to provide always-on or real-time protection.

## Start here

1. [Install and complete first-launch setup](Getting-Started)
2. [Run and optimize a scan](Running-a-Scan)
3. [Review results and use quarantine](Results-and-Quarantine)
4. [Resolve common problems](Troubleshooting)
5. [Read the detailed release notes](Release-Notes)

## What is new in 1.1.0

Aura Protect 1.1.0 improves complete-scan performance without reducing detection coverage:

- Files are inventoried once for progress and scanner input.
- Parallel workers are balanced by estimated file size instead of file count.
- Worker count can be tuned automatically for the Mac's CPU and memory.
- The ClamAV daemon remains warm between scans, avoiding repeated signature loading.
- Optional incremental mode can reuse unchanged clean results during the current session.
- Oversized, unreadable, and inaccessible files are clearly reported.

See [Release Notes](Release-Notes) for behavior, safety details, and limitations.

## Important safety behavior

- Aura Protect never deletes files automatically.
- A detected file is moved to quarantine only after you explicitly select the quarantine action and confirm it.
- False positives are possible. Review every detection before changing or restoring a file.
- Full Disk Access is needed to inspect protected macOS locations.
- Incremental mode is optional and off by default. Use a normal full scan whenever you want every eligible file examined again.

## Requirements

- macOS 14 Sonoma or newer
- Internet access for engine and virus-definition updates
- Full Disk Access for comprehensive scans

Aura Protect and its source code are available under the GNU General Public License version 2. See [Privacy, open source, and attribution](Privacy-and-Licensing).