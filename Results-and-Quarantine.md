# Results and Quarantine

## Scan overview

After a scan, Aura Protect presents a graphical summary and a saved-report option.

Review these values:

- **Files scanned** — files actually submitted to ClamAV during this run
- **Threats** — concerning detections reported by ClamAV
- **Scan errors** — scanner or per-file errors
- **Skipped by limits or access** — files not submitted because of size, access, or unsupported line-break filenames
- **Incomplete inspection** — encrypted files or files that reached inspection limits; neither confirmed clean nor confirmed malware
- **Unchanged files reused** — previous clean results reused after content verification
- **Duration** and **average throughput**
- **Protection signatures** active for the scan

A completed progress bar does not convert skipped or reused files into scanned files. Those categories remain separate for transparency.

## Findings log

The **Detections and concerning results** panel shows detections and their signature names, with individual **Remediate…** and **Remediate All…** actions. The **Genuine scan errors** log omits clean per-file output and routine access failures. An empty error log reads “No genuine scan errors were reported”; that does not mean there were no detections, skipped files, or incomplete inspections.

Review **Files needing further inspection** separately for encrypted or inspection-limited files.

## Files not scanned

When files exceed the configured maximum or cannot be read, Aura Protect displays up to 100 examples and records the total in the report.

Review this section before deciding that a scan was comprehensive. You may adjust the maximum file size or correct permissions and run another scan.

Hidden-file and symbolic-link settings can also intentionally exclude paths.

## Save a report

Select **Save Report…** after the scan. The text report includes:

- Completion time and target
- Active ClamAV engine
- Protection-signature count
- Scanned, detected, error, skipped, incomplete, and reused totals
- Discovery time, scanner input delivery time including waits, and time to first file result
- Duration and throughput
- Detection paths and signature names
- Incomplete-inspection paths
- Quarantine disposition
- Genuine scanner errors
- Up to 100 skipped-file details

Review and redact private paths before sharing a report publicly.

## Quarantine is always manual

Aura Protect never deletes or quarantines a file automatically.

If detections are present:

1. Review the detected paths.
2. Consider whether a detection could be a false positive.
3. Select **Remediate…** beside an individual finding or **Remediate All…** only if you want isolation.
4. Read the confirmation.
5. Confirm the move.

The file is moved into Aura Protect's private quarantine folder. Recovery metadata includes the original path, detection name, content digest, engine version, and ordinary permissions. If a file has changed since detection, Aura refuses to quarantine it; scan it again first.

## Open quarantine

Select **Show Quarantine Folder** to inspect isolated items and their metadata.

## Restore a quarantined file

Open **Quarantine**, review the record, select **Restore…**, and confirm only if you trust the file. Aura checks the stored file and digest, restores to the original location, and refuses to overwrite an existing file. Older quarantine records remain readable; some older details may be unavailable.

If the original location is occupied, move or rename the existing file yourself before retrying. If the file changed or is missing, investigate rather than forcing a restore.

## Review and history

If you choose to keep remaining detected files in place, use **Keep Remaining Files and Mark Reviewed…** and confirm. Background scans wait until findings are quarantined or explicitly reviewed.

**History** can retain up to 100 scan results on this Mac, including outcome, target, result counts, detections, mode, workers, and duration. Turn off **Save scan history** to stop recording new results. Select **Clear All History…** and confirm to delete saved entries. It does not turn a reused or incomplete inspection into a new clean scan.

## False positives

No malware scanner is perfect. A detection name alone is not proof that a file is malicious.

Useful next steps include:

- Confirm the file's origin.
- Compare the signature name with reputable security references.
- Scan the file with another trusted product when appropriate.
- Report a suspected false positive to the ClamAV project.
- Keep the file quarantined while investigating.

## Incremental results

When **Reuse unchanged clean files** is enabled, a reused result requires matching file contents and stable identity/metadata during the same session. Scan-setting, engine, or any database-file changes invalidate reuse. The cache disappears when Aura quits. Turn the option off for a fresh scan of every eligible file.

## 1.2.1 timing and coverage details

Version 1.2.1 adds preparation, scanner-startup, and scanning durations to new History entries and saved reports; older entries remain readable. A mismatch between expected and returned batch results produces an error rather than a clean completion. Quarantine and restoration behavior is unchanged. See [1.2.1 release details](Development-1.2.1).

## Scan coverage

Results opens automatically when a completed scan has skipped files. Incomplete inspections identify encryption or scan limits and provide a Finder shortcut. Skipped-file guidance covers access permissions, size limits, and filenames.
