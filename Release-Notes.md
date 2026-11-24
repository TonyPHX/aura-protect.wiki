# Aura Protect Release Notes

## Version 1.2.15

[Release and universal Mac download](https://github.com/TonyPHX/aura-protect/releases/tag/v1.2.15).

Aura Protect releases temporary buffers sooner during file discovery, hashing, and scan output handling. It caps the clean-result cache at 100,000 entries and releases scan-only verification state when a scan ends. Eligible files beyond the cache limit still get scanned.

A focused workload completed 450,000 verification checks at 7.5 MiB peak process memory. The original full-scan failure remains unverified with this version.

## Version 1.2.14

[Release and universal Mac download](https://github.com/TonyPHX/aura-protect/releases/tag/v1.2.14).

Clean-file verification now reads and hashes files in bounded batches off the UI thread. This removes a source of interface stalls during large scans. Aura Protect still requires matching content and metadata before reusing a clean result.

## Version 1.2.13

[Release and universal Mac download](https://github.com/TonyPHX/aura-protect/releases/tag/v1.2.13).

Aura Protect records unexpected exits and main-thread stalls locally. After relaunching, open **Help → Open Diagnostics Folder** and look for `last-issue.json`. If a matching macOS crash report is available, the file also includes its termination reason.

[Diagnostics instructions](Troubleshooting#crashes-and-freezes).

## Version 1.2.12

[Release and universal Mac download](https://github.com/TonyPHX/aura-protect/releases/tag/v1.2.12).

The **Scanner Ready** section collapses automatically when a scan starts, making more room for scan progress and worker activity. You can reopen it during a scan.

## Version 1.2.11

[Release and universal Mac download](https://github.com/TonyPHX/aura-protect/releases/tag/v1.2.11).

- Fixed a resume issue where one full worker pipe could leave other parallel scan workers idle.
- Added **Scan Home Folder (username)** as the first Quick Targets option. Your macOS home folder is selected when the app opens.

## Version 1.2.10

[Release and universal Mac download](https://github.com/TonyPHX/aura-protect/releases/tag/v1.2.10).

**Pause Scan** suspends malware inspection while file discovery continues. **Resume Scan** continues the same scan and processes the queued files. **Cancel Scan** is available while paused. See [Running a Scan](Running-a-Scan).

## Version 1.2.9

[Release and universal Mac download](https://github.com/TonyPHX/aura-protect/releases/tag/v1.2.9).

- **History** lets you turn off saving new scan results or clear all saved entries after confirmation. Saving is on by default.
- Scans that fail after starting are labeled in History. History also shows local storage errors.
- The American flag is always visible in **About & Licenses**. Fireworks play once per app session when you view the page after the first completed scan. Reduce Motion suppresses the fireworks.

## Version 1.2.8

[Release and universal Mac download](https://github.com/TonyPHX/aura-protect/releases/tag/v1.2.8).

- File discovery starts while ClamAV launches. Aura Protect buffers the first paths, then sends later paths in small batches.
- Scan History and exported reports show discovery time, scanner input delivery time including waits, and time to first file result.
- **Reuse unchanged clean files** defaults on for installations with no saved preference. Existing preferences are preserved. Reuse verifies file contents during the current app session.

Eighteen tests passed. The build environment blocks the Unix socket required by one parallel ClamAV integration test. A before-and-after full-disk speedup remains unmeasured.

## Version 1.2.7

[Release and universal Mac download](https://github.com/TonyPHX/aura-protect/releases/tag/v1.2.7).

- The Scan page combines target selection, scan progress, worker queues, and live, average, and peak throughput. Expand the readiness row for engine, definitions, file access, and worker checks.
- Choose **Scan → Quick targets → Scan Entire Disk** to scan from the filesystem root using your current settings and macOS permissions.
- **About & Licenses** shows the installed Aura Protect version beneath the app name.

## Version 1.2.6

[Release and universal Mac download](https://github.com/TonyPHX/aura-protect/releases/tag/v1.2.6).

The Performance Cockpit shows a digital **Files Scanned** counter. It updates during file discovery and keeps the final count visible after the scan.

The scan-completion flag in **About & Licenses** fades into view with a blue-white shimmer. Once it fully appears, the 30-second fireworks play once per app session. The flag stays visible until the app quits. Reduce Motion suppresses the animated effects.

## Version 1.2.5

[Release and universal Mac download](https://github.com/TonyPHX/aura-protect/releases/tag/v1.2.5).

After the scan-completion flag fully appears in About & Licenses, fireworks play around it for 30 seconds the first time the page is viewed in that app session. The flag stays visible until Aura Protect quits, including during later scans. With Reduce Motion enabled, the flag appears without fireworks.

## Version 1.2.4

[Release and universal Mac download](https://github.com/TonyPHX/aura-protect/releases/tag/v1.2.4).

Aura Protect now scans eligible files as it discovers them. During discovery, the console shows files completed. A percentage and estimated time remaining become available once the eligible total is known.

About & Licenses has a small American flag easter egg. It appears when a scan starts and is fully revealed when the scan completes.

The universal macOS ZIP includes ClamAV 1.5.5. A real-engine serial test verified that a file result arrives before the input list closes. Live parallel validation remains pending because the test environment blocks ClamAV’s daemon socket.

## Version 1.2.3

[Release and universal Mac download](https://github.com/TonyPHX/aura-protect/releases/tag/v1.2.3).

Aura Protect 1.2.3 bundles the ClamAV 1.5.5 security update.

- Scan Results explain incomplete inspections and skipped files, with Finder and Full Disk Access shortcuts where applicable.
- Engine updates check scan readiness with clean and harmless detection fixtures before activation.
- Synthetic serial scans of 512 small files and 24 ZIPs both completed faster than with 1.5.4. Parallel throughput validation remains pending because the test session could not bind the daemon socket.

The macOS ZIP contains a universal, ad-hoc-signed app for Apple silicon and Intel. A SHA-256 checksum is provided alongside the download.

## Version 1.2.2 — Status Performance Cockpit

Released November 3, 2026. [Release and universal Mac download](https://github.com/TonyPHX/aura-protect/releases/tag/v1.2.2).

- Replaced the Status list with a graphite/cyan/blue/violet dashboard and three speedometer-style instruments: current files/second, session average/peak, and inventory completion.
- Added the recent-minute throughput trace, session timing/result readouts, file activity, and system/readiness cards while preserving their actions.
- Speed measurements use actual file completions and monotonic elapsed intervals. Shared adaptive dial ranges are explicit. Idle/preparation/stopped states do not invent live activity.
- Session peak survives chart eviction; average/peak reset for a new scan. No continuous animation timer was added. Needle transitions honor Reduce Motion, and compact layouts remain scrollable.
- Preserved the Scan Console, 1.2.1 scheduler, ClamAV 1.5.4, coverage rules, updates, and quarantine/recovery behavior.

Validation: 15 tests, including dashboard timing/scale/reset checks and existing real-engine, cancellation, coverage, cache, and history regressions; native wide/compact/idle previews inspected; optimized universal builds and package verification. Apple silicon was exercised; Intel was cross-compiled. No additional scan-speed or CPU-utilization claim is made.

[Status Dashboard guide and native preview](Status-Dashboard).

## Version 1.2.1 — Faster Scan Scheduling

Released November 3, 2026. [Release and universal Mac download](https://github.com/TonyPHX/aura-protect/releases/tag/v1.2.1). [Performance details](Development-1.2.1).

- Preserves the native 1.2.0 Scan Console and existing product features. ClamAV remains 1.5.4.
- Uses bounded shared batches for larger scans, allowing workers to take more work as soon as they finish. Small scans retain one batch per worker.
- Prefetches readability with directory metadata and creates temporary lists only for populated batches.
- Adds preparation, scanner-startup, and matching durations to new History entries and exported reports; old history remains readable.
- Checks each batch's expected versus returned file count and reports missing results as unconfirmed coverage. Cancellation stops pending work from launching.
- Explicitly builds both Mac architectures. Eleven tests pass, including real-engine scanning, missing-result refusal, cancellation, cache safety, and history compatibility. Intel is cross-compiled, not exercised on separate Intel hardware.

Targeted comparisons measured roughly 49% faster preparation and 64% faster matching on a deliberately uneven workload with current full definitions. These fixture results do not establish a full-disk speed guarantee. [Methodology and measurements](https://github.com/TonyPHX/aura-protect/blob/v1.2.1/PERFORMANCE.md).

## Version 1.2.0 — Native Scan Console

Released October 24, 2026. [Release and universal Mac download](https://github.com/TonyPHX/aura-protect/releases/tag/v1.2.0).

- Replaced the basic Scan screen with a native dark science-console interface: segmented progress, cyan/amber/violet accents, precise typography, and restrained motion.
- Added measured recent-minute throughput, elapsed time, approximate ETA, and actual worker-queue completion. Rate history is bounded to 61 samples.
- Distinguished explicit **Current File** events from **Last Reported File** output. No synthetic worker activity or security score is displayed.
- Kept detections, skipped files, incomplete inspections, errors, and reused results separate.
- Kept Start/Cancel controls visible during scrolling, added responsive narrow-window layout, and respected Reduce Motion for ring and queue transitions.
- Preserved scan presets, cancellation, offline operation, quarantine safeguards, and background scan behavior. Bundled ClamAV remains 1.5.4; signing remains ad-hoc.

Validation included native rendered-state inspection at wide and narrow sizes, measured-telemetry checks, real ClamAV fixture scans with matching inventory/worker/completion counts, a live app-loop check over 3,500 harmless files, and optimized Apple silicon/Intel builds. Intel is cross-compiled rather than tested on separate Intel hardware. No new automated build/test pipeline or Developer ID signing was added.

See [Scan Console](Scan-Console) for the graphics, data meanings, and limitations.

## Version 1.1.9 — Safer Scanning and Mac Conveniences

Released October 24, 2026. [Release and universal Mac download](https://github.com/TonyPHX/aura-protect/releases/tag/v1.1.9).

- Bundled ClamAV 1.5.4 security fixes; macOS 14 or later, Apple silicon and Intel.
- Kept useful scanning available offline with a working installed engine and definitions.
- Strengthened optional clean-result reuse with content and metadata checks, invalidating on scan-setting, engine, and all database-file changes.
- Verified Cisco engine-package identity and digest, checked runtime programs before activation, and retained the previous engine for rollback.
- Added Quiet, Balanced, and Fast modes with automatic resource limits and measured byte-balanced concurrent queues. [Benchmark details and limitations](https://github.com/TonyPHX/aura-protect/blob/main/PERFORMANCE.md).
- Added quarantine restoration, detection details, overwrite/changed-file refusal, and local history for the last 100 completed scans.
- Distinguished incomplete inspections from confirmed detections and clean results, with separate scanned/reused/skipped/incomplete counts and report details.
- Added scan presets, Finder Services/Open With requests, opt-in daily scans, and stable completed-Downloads monitoring while Aura is open.
- Paused background work for unreviewed detections; quarantine remains manual.
- Drained scanner output before completion, isolated cancelled scans, and avoided daemon socket collisions during restarts.

Validation included optimized builds for both architectures, universal ZIP extraction and deep/strict signature verification, native Apple silicon fixture checks, and an isolated real official engine installation. Intel was cross-compiled rather than exercised on separate Intel hardware. Synthetic benchmarks do not establish full-database memory or battery guarantees. Finder service registration depends on macOS registering the launched app.

Ad-hoc signing remains in use. Developer ID signing, notarization, CI, and an automated test suite were not added.

## Version 1.1.8 — Compact, Structured Logs

Released August 21, 2026.

- Added a clearly labeled **Detections and concerning results** section with direct access to individual remediation and **Remediate All**.
- Constrained the detections, files-not-scanned, genuine-error, and definition-update panels to modest heights.
- Added visible vertical scroll indicators to every log-style panel.
- Large result sets remain fully reviewable without expanding the Results or Definitions screens into walls of text.
- The optimized release build passed and the packaged application signature was verified.


## Version 1.1.7 — Focused Error Logging

Released August 21, 2026.

- Refactored scan logging so successfully scanned files with an `OK` status never appear in the log.
- Detection results remain in the dedicated remediation list rather than being duplicated in the error log.
- Routine file-access failures—including permission denials, inaccessible paths, and files that cannot be opened—are suppressed from the log.
- The log now displays only genuine operational scanner errors.
- A clean error log reports: “No genuine scan errors were reported.”
- **Remediate All** and individual remediation remain available for detected files.
- The optimized release build passed and the packaged application signature was verified.


## Version 1.1.6 — Simplified Definition Status

Released August 12, 2026.

Removed the display of definition count changes between updates. The metric didn't contribute to the primary goal of helping users efficiently scan and assess their host, so the interface has been simplified to focus on information that directly supports that workflow.

- The Status dashboard continues to show the current protection-signature total and database breakdown.
- Aura Protect no longer records a previous signature snapshot solely for comparison.
- The optimized release build passed and the packaged application signature was verified.


## Version 1.1.5 — Bulk Remediation

Released August 9, 2026.

- Added a prominent **Remediate All** action when a completed scan contains one or more detections.
- Power users can quarantine all outstanding detections together instead of processing each file separately.
- Added an individual **Remediate** action beside every unquarantined detection for selective review.
- Bulk and individual actions share the same validated quarantine engine and ignore paths that are no longer eligible.
- Every remediation still requires an explicit confirmation.
- Detected files are moved into Aura Protect’s private quarantine; they are never automatically deleted.
- Recovery metadata and restrictive file permissions continue to be saved for every successfully quarantined item.
- Partial failures report how many files were moved and identify each file that could not be remediated.
- Debug and optimized release builds passed, and the packaged application signature was verified.


## Version 1.1.4 — Signature Delta Display Fix

Released August 9, 2026.

- Corrected the dashboard comparison for the number of protection signatures.
- The comparison is calculated as the current signature total minus the previous update total.
- A green “since previous update” value is displayed only when the current total is greater than the previous total.
- Unchanged totals and decreases no longer display zero or negative deltas.
- The first recorded signature snapshot continues to show “Baseline recorded.”
- Debug and optimized release builds passed, and the packaged application signature was verified.


## Version 1.1.3 — Application Icon Repair

Released August 8, 2026.

- Fixed corrupted 16×16 and 32×32 icon representations that could appear as colored noise in Finder, window lists, or minimized views.
- Rebuilt the application icon from clean high-resolution macOS representations.
- Added proper transparency around the rounded icon corners.
- Updated the repeatable icon-generation utility so future icon builds preserve the repaired output.
- Packaged the corrected icon in both the application bundle and the Dock icon used while Aura Protect is running.
- Debug and optimized release builds passed, and the packaged application signature was verified.


## Version 1.1.2 — Scan Completion Status Fix

Released August 8, 2026.

- Fixed completed scans being labeled “Scan failed” whenever any ClamAV worker returned an error code.
- Aura Protect now reports “Scan complete with issues” when files were successfully processed but ClamAV encountered one or more access, read, or worker errors.
- “Scan failed” is now reserved for errors that occur before any file can be processed.
- The Scan page displays an orange explanation and directs the user to Results.
- Results and saved reports preserve the affected paths, error count, ClamAV exit code, and skipped-file details.
- ClamAV exit code 1 continues to mean detections were found, not scanner failure.
- Debug and optimized release builds passed; the packaged app signature was verified.


## Version 1.1.1 — Copyright Year Formatting Fix

Released August 7, 2026.

- Fixed the About & Licenses copyright year appearing with a locale-specific thousands separator, such as “2,026.”
- The current system year is now converted to an unlocalized year string and rendered verbatim.
- The existing safeguard remains: Aura Protect never displays a copyright year earlier than 2026.
- No scanning, definition-update, quarantine, or performance behavior changed in this maintenance release.
- The application was compiled in debug and optimized release configurations, packaged as version 1.1.1, and its app signature was verified.

## Version 1.1.0 — Scan Performance and Transparency

Released August 7, 2026.

Version 1.1.0 is a substantial scan-pipeline update focused on completing comprehensive scans faster while making coverage limits visible to the user.

### Highlights

- Size-aware parallel workload balancing
- Automatic worker tuning
- Reusable warm ClamAV daemon
- Single inventory pass for progress and scanner input
- Optional definition-aware incremental scanning
- Explicit skipped-file reporting
- Cleaner scan reports and preserved user settings

### Size-aware parallel balancing

Earlier versions distributed files by count. Equal file counts do not represent equal work: one worker might receive several large archives while another receives small documents.

Aura Protect now estimates each file's size during inventory and assigns the next file to the worker with the smallest accumulated byte total. This reduces idle workers and the long tail caused by a single heavily loaded worker.

This is an estimate. Archive compression ratio, file format, and storage latency can still make similarly sized files require different scan times.

### Automatic worker tuning

The recommended default automatically chooses a conservative worker count using active CPU cores and physical memory. Aura Protect uses at least two and no more than eight workers.

Manual control remains available. Increasing the worker count beyond the automatic choice may reduce performance when storage bandwidth, memory pressure, or archive decompression is the bottleneck.

### Warm ClamAV daemon

The parallel scanner now remains loaded while Aura Protect is open. Subsequent scans can begin without reloading the complete signature database.

For safety and freshness, Aura Protect stops the warm daemon:

- Before a virus-definition update
- Before an engine update check or installation
- When scan settings require a different daemon configuration
- When the app exits
- When the parallel scanner fails and Aura Protect switches to fallback mode

A fresh daemon is started with the current engine, definitions, and settings when needed.

### Single inventory pass

Aura Protect must identify the total number of eligible files before scanning so the progress meter has a real denominator.

Version 1.1.0 reuses that inventory as the scanner's input. The fallback scanner also accepts the prepared list, avoiding a second directory traversal when parallel startup fails or parallel scanning is disabled.

### Optional incremental scanning

A new **Reuse unchanged clean files** setting can accelerate repeated scans during one app session.

Incremental reuse is deliberately conservative:

- It is disabled by default.
- A file is reusable only after a clean result.
- The identity check includes path, file size, and modification time.
- Detected files and scan errors are never treated as reusable clean files.
- The entire cache is invalidated when the ClamAV engine version changes.
- The entire cache is invalidated when the daily-definition version changes.
- The cache is memory-only and is discarded when Aura Protect quits.
- Results report the number of unchanged files reused.

Disable this setting whenever you want a fresh scan of every eligible file.

### Transparent skipped-file reporting

Aura Protect now separately counts files that cannot be submitted to ClamAV because they exceed the configured maximum or cannot be read.

The Results screen shows:

- Total files scanned
- Threat detections
- Scan errors
- Files skipped by limits or access
- Unchanged clean files reused
- Duration and average throughput

Up to 100 skipped-file examples are displayed, and saved reports include the skipped total. This makes it easier to judge whether a completed scan covered the intended target.

Some paths may also be intentionally excluded when hidden-file scanning or symbolic-link following is disabled.

### Progress and result behavior

The progress total represents files actually scheduled for the current scan. Files skipped before scanning and unchanged files reused through incremental mode are reported separately.

The findings log remains intentionally concise: clean per-file chatter is omitted while detections, warnings, access failures, and fatal scanner errors remain visible.

### Compatibility and upgrade behavior

- Requires macOS 14 Sonoma or newer.
- Existing settings remain compatible.
- Full Disk Access remains necessary for protected macOS locations.
- The default scan target remains the current user's home folder.
- Incremental scanning is off by default.
- Automatic worker tuning is on by default.
- Automatic quarantine and deletion remain prohibited.
- The active ClamAV engine and definition databases continue to update independently of the Aura Protect app version.

### Validation

The 1.1.0 release was compiled in debug and optimized release configurations. The packaged application signature and bundled ClamAV command-line interface were verified before packaging.

## Version 1.0.4 — Dynamic Attribution

- About & Licenses now displays the ClamAV engine version actually in use.
- The corresponding ClamAV source link follows the active version.
- The license button opens the active engine's license when available.
- The copyright year follows the system clock and never displays a year earlier than 2026.

## Version 1.0.3 — Logging Cleanup

- Definition-update logs retain outcomes, meaningful milestones, warnings, and errors.
- Terminal escape codes, progress-bar artifacts, duplicate messages, and repetitive transfer diagnostics are removed.
- Existing verbose update history is condensed when the version first launches.

## Version 1.0.2 — Definition Signature Verification Fix

- Aura Protect supplies ClamAV with the correct certificate directory when validating downloaded databases.
- Generated FreshClam and daemon configurations include the active certificate location.
- Certificate-path failures receive a clearer human-readable update error.

## Version 1.0.1 — Reliable Definition Updates

- Added definition checks every four hours while Aura Protect is open.
- Added controlled retries after update failures.
- Added persistent update history and last-attempt/last-success timestamps.
- Added daily database version and release information.
- Improved update failure explanations.

## Security model

Aura Protect is an on-demand scanner, not a real-time endpoint-security product. It does not delete files automatically. Quarantine happens only after the scan, when the user explicitly requests and confirms it.

Aura Protect and ClamAV are open-source software distributed under GPL-compatible terms described on the [Privacy and Licensing](Privacy-and-Licensing) page.
