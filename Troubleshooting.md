# Troubleshooting

## Full Disk Access remains red

- Confirm Aura Protect—not an older ClamAV Desk build—is enabled in **System Settings → Privacy & Security → Full Disk Access**.
- If you moved or rebuilt the application, remove the old entry and add the current app from `/Applications`.
- Quit and reopen Aura Protect, then select **Check Again**.

## Definitions will not update

- Confirm the Mac is online.
- Try **Updates → Update Now**.
- Aura Protect stores definitions in your user-owned Application Support folder, avoiding administrator-only Homebrew directories.
- If an update server temporarily rate-limits the request, wait and try again.

## Parallel workers are red

The app can still scan safely in single-process mode. Select **Check Now** on the Status dashboard. If the workers cannot establish a verified connection, Aura Protect automatically uses the fallback scanner rather than flooding the results with connection errors.

## Scan progress seems slow

Aura Protect counts the complete target before scanning so it can provide a meaningful total. Preparation may take time for a home folder containing many files. Progress can also pause temporarily while ClamAV examines a large archive.

## Some files report permission errors

Grant Full Disk Access and rerun the scan. Files on unavailable volumes, protected system areas, or locations owned by another account may still require separate access.

## The app will not open after downloading or building

Move Aura Protect to `/Applications`. For a trusted community build, Control-click the app in Finder and choose **Open**. Do not bypass macOS security warnings for builds obtained from unknown sources.

## Getting more help

Search existing [issues](https://github.com/TonyPHX/aura-protect/issues) before opening a new one. Include:

- macOS version
- Aura Protect and ClamAV engine versions
- Whether Full Disk Access is green
- The exact error message
- The smallest safe set of steps that reproduces the problem

Do not attach personal files, malware samples, credentials, or private file paths to a public issue.
