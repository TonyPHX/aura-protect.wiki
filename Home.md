# Aura Protect User Guide

Aura Protect is a native macOS graphical front end for the open-source ClamAV antivirus engine. It provides on-demand scanning, automatic engine and definition updates, size-balanced parallel scanning, accurate progress reporting, transparent skipped-file reporting, and user-controlled quarantine.

> Aura Protect is an on-demand scanner. It does not claim to provide always-on or real-time protection.

## Start here

1. [Install and complete first-launch setup](Getting-Started)
2. [Run and optimize a scan](Running-a-Scan)
3. [Review results and use quarantine](Results-and-Quarantine)
4. [Resolve common problems](Troubleshooting)
5. [Read the detailed release notes](Release-Notes)

## Current release: 1.2.2

[Download Aura Protect 1.2.2](https://github.com/TonyPHX/aura-protect/releases/tag/v1.2.2) for macOS 14 or later. The app supports Apple silicon and Intel and uses ad-hoc signing.

- A native [Status performance cockpit](Status-Dashboard) with live and average speedometers, session peak, inventory progress, and measured throughput.
- Shared batches keep available workers processing large inventories, with faster metadata preparation and explicit batch coverage checks.
- History and saved reports separate preparation, scanner startup, and scanning time. [1.2.1 performance details and limits](Development-1.2.1).
- A native dark [Scan Console](Scan-Console) with segmented progress, measured throughput, actual worker queues, and persistent scan controls.
- Bundled ClamAV 1.5.4 and scanning with installed definitions when offline.
- Content-verified optional clean-result reuse, invalidated by scan settings, engine changes, and all definition files.
- Quiet, Balanced, and Fast modes with CPU, memory, Low Power Mode, and thermal limits.
- Quarantine restoration, detection details, and the latest 100 completed scans in History.
- Downloads, Desktop, and Applications presets, plus Finder Services and Open With requests.
- Opt-in daily scans and stable Downloads monitoring while Aura remains open.
- Publisher-verified engine updates with previous-engine rollback.

See [Release Notes](Release-Notes), [Background Scans and Finder](Background-Scans-and-Finder), and [Engine and Definition Updates](Engine-and-Definition-Updates).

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
