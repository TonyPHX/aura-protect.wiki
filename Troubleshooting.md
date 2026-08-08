# Troubleshooting

## A readiness item is red

Open **Status** and use the action beside the red item. Aura Protect requires:

- Full Disk Access
- A working and current ClamAV engine
- Installed and current virus definitions

Parallel scanner availability affects performance, not malware-detection logic. If it cannot connect, Aura Protect uses the single-process scanner and reports the fallback on the dashboard.

## Full Disk Access is unavailable

1. Open **System Settings → Privacy & Security → Full Disk Access**.
2. Add or enable Aura Protect.
3. Quit and reopen Aura Protect if macOS requests it.
4. Return to Status and select **Check Again**.

Aura Protect cannot enable this permission on your behalf.

## Virus definitions will not update

Open **Updates** and review the Definition update log. It intentionally shows meaningful milestones, warnings, errors, and the final outcome while hiding repetitive transfer chatter.

Common causes include:

- No internet connection or DNS failure
- Temporary ClamAV mirror rate limiting
- An unwritable Aura Protect database folder
- Downloaded database validation failure
- Missing or invalid certificate directory
- A temporarily unavailable update service

Aura Protect checks every four hours while open and retries failures after controlled delays. Use **Update Now** after correcting the reported problem.

Definition data is stored under:

    ~/Library/Application Support/Aura Protect/Database

The update log is stored privately alongside Aura Protect's support data with user-only permissions.

## Certificate or code-signature verification error

If the log mentions an invalid certificate directory, code-signature verifier, or a database that fails testing:

1. Confirm you are using Aura Protect 1.0.2 or newer.
2. Open **Updates** and run the engine update check.
3. Run **Update Now** again.
4. Preserve the update log if the error continues.

Current releases pass the active ClamAV certificate directory to the updater, scanner, and daemon.

## Engine update fails

Confirm internet access and try again. Aura Protect downloads official ClamAV macOS packages, verifies the published SHA-256 digest, prepares a private managed runtime, and keeps Homebrew optional.

The About & Licenses screen displays the engine version actually in use rather than a fixed bundled version.

## Parallel workers cannot connect

Aura Protect will:

1. Stop the failed daemon.
2. Mark parallel acceleration unavailable.
3. Continue using the prepared inventory in single-process mode.
4. Show the fallback status on the dashboard.

If this repeats:

- Quit and reopen Aura Protect.
- Confirm the ClamAV engine is current.
- Confirm definitions are current.
- Return to Status and recheck parallel availability.

A warm daemon is reused only while it remains healthy and its settings still match the next scan.

## Progress appears slow near completion

Large archives can take much longer than ordinary files. Version 1.1.0 balances workers by estimated file size, but compressed contents can expand unpredictably.

The displayed total is established before scanning. Oversized, unreadable, reused, or intentionally excluded files are reported separately rather than silently counted as scanned.

## Files were skipped

Review **Results → Files not scanned** and the saved report.

Possible reasons:

- The file exceeds the configured maximum size.
- macOS denied read access.
- A containing directory could not be enumerated.
- Hidden files were excluded by settings.
- Symbolic links were not followed.
- Optional incremental mode reused a previous clean result.

Increase the file-size limit or correct access only when appropriate. Larger limits may substantially increase scan time and memory use.

## Incremental mode reused unexpected files

Incremental reuse is based on path, size, modification time, active engine version, and daily-definition version. It lasts only for the current app session.

Turn **Reuse unchanged clean files** off and run another scan to force every eligible file through ClamAV again.

## A detection appears

Do not panic and do not delete it automatically.

1. Review the detected path and signature name.
2. Save the scan report.
3. Research possible false positives.
4. Use **Quarantine Detected Files…** only if you decide isolation is appropriate.
5. Confirm the quarantine action.

Aura Protect moves confirmed files into its private quarantine and saves recovery metadata. It does not automatically delete them.

## The log is too detailed

Current definition-update logs remove terminal control codes, progress bars, duplicate warnings, and routine transport messages. Scan results omit clean files and focus on detections and errors.

If old update chatter remains, launch Aura Protect 1.0.3 or newer once; it normalizes the existing history.

## Reporting a problem

When opening an issue, include:

- Aura Protect version
- macOS version
- ClamAV engine version shown in the app
- Definition database version
- Whether Full Disk Access is green
- Whether parallel scanning was active or fell back
- Relevant human-readable log lines
- Reproduction steps

Do not post private file contents, usernames, or sensitive full paths unless necessary and intentionally redacted.