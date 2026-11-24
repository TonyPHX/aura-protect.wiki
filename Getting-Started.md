# Getting Started

## Download the Mac app

Open the [latest GitHub release](https://github.com/TonyPHX/aura-protect/releases/latest), download the macOS ZIP, extract **Aura Protect.app**, and move it to Applications. Quit an older running copy before replacing it. Version 1.2.7 supports Apple silicon and Intel Macs running macOS 14 or later.

## Build from source

Alternatively, build using a compatible Swift toolchain supplied by Xcode or Apple Command Line Tools.

```sh
git clone https://github.com/TonyPHX/aura-protect.git
cd aura-protect
chmod +x build_app.sh
./build_app.sh
```

The finished application is created at `outputs/Aura Protect.app`. Move it to your Applications folder before regular use.

The official universal ClamAV runtime is bundled with Aura Protect. Homebrew is not required.

## Open Aura Protect

Because community builds are ad-hoc signed rather than notarized with an Apple Developer ID, macOS may ask you to confirm the first launch. In Finder, Control-click Aura Protect, choose **Open**, and confirm only if you obtained the app from this repository or built it yourself.

## Grant Full Disk Access

Aura Protect checks Full Disk Access when it launches.

1. On **Scan**, expand the readiness row and select **Enable access…**.
2. In **System Settings → Privacy & Security → Full Disk Access**, add or enable Aura Protect.
3. Quit and reopen Aura Protect if macOS requests it.
4. Return to the Full Disk Access dialog and select **Check Again**.

Full Disk Access lets Aura Protect read protected locations such as Mail, Messages, browser data, and other privacy-controlled folders. It does not give Aura Protect permission to delete detections automatically.

## Let startup checks finish

Expand the readiness row on **Scan** to check:

- Full Disk Access
- ClamAV engine version
- Virus-definition freshness
- Parallel scan-worker availability

Aura Protect automatically attempts to update the engine and definitions. A working installed engine and installed databases allow scanning even if an online update check fails. Check **Updates** for the last successful definition check and update when internet access is available.

Full Disk Access is required for protected locations, not every readable file. A parallel-worker problem affects speed; Aura can fall back to single-process scanning.

For next steps, see [Running a Scan](Running-a-Scan), [Background Scans and Finder](Background-Scans-and-Finder), and [Engine and Definition Updates](Engine-and-Definition-Updates).

## Current release and source

The current public release is [1.2.7](https://github.com/TonyPHX/aura-protect/releases/tag/v1.2.7). The [Scan page](Scan-Console) shows current scan speed and system readiness. For performance changes, validation, and limitations, see [1.2.1 details](Development-1.2.1).
