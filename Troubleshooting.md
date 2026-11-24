# Troubleshooting

## A readiness item is red

Open **Scan**, expand the readiness row, and review the affected item. Aura needs a working installed engine and installed databases. Update checks can fail while offline without disabling those components. Check the last successful definition check in **Updates** and update when possible.

Full Disk Access is needed for protected locations; readable files can still be scanned without it.

Parallel scanner availability affects performance, not malware-detection logic. If it cannot connect, Aura Protect uses the single-process scanner and reports the fallback on the dashboard.

## Full Disk Access is unavailable

1. Open **System Settings → Privacy & Security → Full Disk Access**.
2. Add or enable Aura Protect.
3. Quit and reopen Aura Protect if macOS requests it.
4. Return to the Full Disk Access dialog and select **Check Again**.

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

Confirm internet access and try again. Aura verifies the official package digest and Cisco publisher identity, then checks the runtime programs before activating a private managed engine. A failure keeps the installed engine available. If a newly installed engine has problems, **Updates → Restore Previous Engine** is available when a previous runtime was retained. Homebrew remains optional. See [Engine and Definition Updates](Engine-and-Definition-Updates).

The About & Licenses screen displays the engine version actually in use rather than a fixed bundled version.

## Parallel workers cannot connect

Aura Protect will:

1. Stop the failed daemon.
2. Mark parallel acceleration unavailable.
3. Continue using the same discovery pass in single-process mode.
4. Show the fallback status on the dashboard.

If this repeats:

- Quit and reopen Aura Protect.
- Confirm the ClamAV engine is current.
- Confirm definitions are current.
- Expand the readiness row on **Scan** and choose **Check workers**.

A warm daemon is reused only while it remains healthy and its settings still match the next scan.

## The console has no throughput yet, or reports zero files per second

Inventory is indeterminate until a total exists. Throughput samples begin once scanning starts and a measurement interval completes. The chart measures completed files, not bytes or CPU use. An archive can occupy the scanner without completing another file, so a zero interval or unchanged ring is not by itself evidence of a stalled scanner.

**Last Reported File** is a file ClamAV has reported; it is not necessarily the file currently being inspected. The console uses **Current File** only for an explicit scanning event. Start/Cancel controls remain fixed at the bottom while the content scrolls. See [Scan Console](Scan-Console).

## Progress appears slow near completion

Large archives can take much longer than ordinary files. Compressed contents can expand unpredictably.

The total becomes known when file discovery completes. Scanning can already be underway. Oversized, unreadable, reused, or intentionally excluded files are reported separately rather than silently counted as scanned.

## Files were skipped

Review **Results → Files not scanned** and the saved report.

Possible reasons:

- The file exceeds the configured maximum size.
- Its filename contains a line break; rename it before scanning.
- macOS denied read access.
- A containing directory could not be enumerated.
- Hidden files were excluded by settings.
- Symbolic links were not followed.
- Optional incremental mode reused a previous clean result.

Increase the file-size limit or correct access only when appropriate. Larger limits may substantially increase scan time and memory use.

## Incremental mode reused unexpected files

Incremental reuse checks file contents, identity, and stable metadata, and is invalidated by changes to scan options, the engine executable/version, and every database file. It lasts only for the current app session. Reuse defaults on when no preference is saved. Content hashing itself takes time; disable reuse if it does not help your workload.

Turn **Reuse unchanged clean files** off and run another scan to force every eligible file through ClamAV again.

## A detection appears

Do not panic and do not delete it automatically.

1. Review the detected path and signature name.
2. Save the scan report.
3. Research possible false positives.
4. Use individual **Remediate…** or **Remediate All…** only if you decide isolation is appropriate.
5. Confirm the quarantine action.

Aura Protect moves confirmed files into its private quarantine and saves recovery metadata. It does not automatically delete them.

## The log is too detailed

Current definition-update logs remove terminal control codes, progress bars, duplicate warnings, and routine transport messages. Scan results omit clean files and focus on detections and errors.

If old update chatter remains, launch Aura Protect 1.0.3 or newer once; it normalizes the existing history.

## Scheduled scans, Downloads, or Finder requests do not run

See [Background Scans and Finder](Background-Scans-and-Finder). Aura must remain open for monitoring and scheduling. Work waits while a scan/update is busy or findings need review. Existing Downloads files are not scanned merely by enabling monitoring, and partial or unstable downloads wait.

Finder Services may require enabling **Scan with Aura Protect** in macOS Keyboard Shortcuts → Services after launching the current built app. Open With is an alternative.

## An encrypted or inspection-limited file appears

This is an incomplete inspection, not a malware verdict. Review the affected path, obtain a readable/decrypted copy only when appropriate, or adjust the configured size limit and scan again. Do not treat the file as confirmed clean.

## Crashes and freezes

Aura Protect records unexpected exits and main-thread stalls locally. After relaunching, open **Help → Open Diagnostics Folder** and look for `last-issue.json`. If a matching macOS crash report is available, the file also includes its termination reason.

The report includes the last responsive time, scan phase, file count, and any observed stall duration. If macOS did not supply a matching report, Aura Protect records the exit as unexpected with the cause unavailable. Diagnostics stay on this Mac.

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

## Comparing scan performance

Aura Protect records preparation, startup, and scanning time separately in History and reports. Include those values, mode/worker count, engine/database versions, and skipped/incomplete totals when reporting performance. Expensive single archives can still take a long time; increased workers do not split one file across parsers. The reported fixture improvements are not a full-disk guarantee. See [measurements and release status](Development-1.2.1).

## Why does the Scan page show Standby?

A file/second reading measures completed files, not CPU work. A long archive can leave a measured interval at zero while scanning continues. Rates appear after the scanner has measured throughput. After a scan, the panel retains the last measured rate, average, peak, and recent trace. See [Scan Console](Scan-Console).
