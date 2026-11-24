# Privacy, Open Source, and Attribution

## Privacy model

Aura Protect scans selected files locally with the active ClamAV engine. Virus definitions and engine update information are downloaded from official upstream services. Scan reports remain on the Mac unless you explicitly save or share them.

Full Disk Access allows comprehensive local scanning. It does not authorize automatic deletion: Aura Protect's quarantine remains a separate, explicit user action.

## Live console measurements

The scan console derives file rates and worker progress from local scanner output. Its recent-minute chart keeps at most 61 samples in memory. File paths are shown locally and may be visible in screenshots; redact them before sharing. These measurements do not add a remote telemetry service.

## Local history and optional background work

The latest 100 completed scans are stored privately at `~/Library/Application Support/Aura Protect/scan-history.json`. Turn off **Save scan history** in **History** to stop saving new results. Use **Clear All History…** and confirm to remove saved entries. Entries include paths and detection details; review private paths before sharing reports. Quarantine files and recovery metadata are stored under the same support directory in `Quarantine`.

Daily scheduling and Downloads monitoring are optional and off by default. They run only while Aura is open, use local scanning, and never move detected files automatically. Monitoring does not prevent a file from opening.

The current release bundles ClamAV 1.5.4. Engine downloads are verified against their published digest and Cisco installer identity. Aura itself continues to use ad-hoc signing.

## Aura Protect license

Aura Protect is free and open-source software distributed under the GNU General Public License, version 2 only (GPL-2.0-only).

- [Aura Protect source](https://github.com/TonyPHX/aura-protect)
- [Aura Protect GPLv2 license](https://github.com/TonyPHX/aura-protect/blob/main/LICENSE)
- [Third-party notices](https://github.com/TonyPHX/aura-protect/blob/main/THIRD_PARTY_NOTICES.md)

The copyright year shown in **About & Licenses** follows the Mac's system year and never displays a year earlier than 2026. Beginning with Aura Protect 1.1.1, the year is rendered as an unlocalized literal so it appears as a calendar year such as 2026, without a thousands separator.

## ClamAV attribution

Aura Protect is powered by ClamAV, the open-source antivirus engine maintained by the ClamAV Team and Cisco Systems, Inc.

The application includes an official ClamAV runtime and can install a newer official engine. **About & Licenses** reports the version actually in use, links to that version's corresponding source, and opens the active engine's license when available.

- [ClamAV project](https://www.clamav.net)
- [ClamAV source releases](https://github.com/Cisco-Talos/clamav/releases)
- [Bundled license notices](https://github.com/TonyPHX/aura-protect/tree/main/Vendor/ClamAV/licenses)

The active ClamAV runtime is distributed under the GNU General Public License version 2. ClamAV's third-party notices are preserved with the runtime and in the Aura Protect source repository.

Aura Protect is an independent community project and is not affiliated with, sponsored by, or endorsed by Cisco Systems or the ClamAV project. Product names and trademarks belong to their respective owners.

## Scan-completion flag

The American flag is always visible in **About & Licenses**. After the first completed scan, fireworks play for 30 seconds when the page is viewed, once per app session. Reduce Motion suppresses the fireworks.

The installed Aura Protect version appears beneath the app name in **About & Licenses**.
