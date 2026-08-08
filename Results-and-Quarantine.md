# Results and Quarantine

## Scan overview

After a scan, Aura Protect presents a graphical summary and a saved-report option.

Review these values:

- **Files scanned** — files actually submitted to ClamAV during this run
- **Threats** — concerning detections reported by ClamAV
- **Scan errors** — scanner or per-file errors
- **Skipped by limits or access** — files not submitted because they were too large or unreadable
- **Unchanged files reused** — clean results reused by optional incremental mode
- **Duration** and **average throughput**
- **Protection signatures** active for the scan

A completed progress bar does not convert skipped or reused files into scanned files. Those categories remain separate for transparency.

## Findings log

The log focuses on concerning detections, warnings, access problems, and fatal scanner errors. Clean per-file output is intentionally omitted.

If there are no concerns, Aura Protect reports that no concerning detections or scan errors were found.

## Files not scanned

When files exceed the configured maximum or cannot be read, Aura Protect displays up to 100 examples and records the total in the report.

Review this section before deciding that a scan was comprehensive. You may adjust the maximum file size or correct permissions and run another scan.

Hidden-file and symbolic-link settings can also intentionally exclude paths.

## Save a report

Select **Save Report…** after the scan. The text report includes:

- Completion time and target
- Active ClamAV engine
- Protection-signature count
- Scanned, detected, error, skipped, and reused totals
- Duration and throughput
- Detection paths
- Quarantine disposition
- Concerning findings and errors
- Up to 100 skipped-file details

Review and redact private paths before sharing a report publicly.

## Quarantine is always manual

Aura Protect never deletes or quarantines a file automatically.

If detections are present:

1. Review the detected paths.
2. Consider whether a detection could be a false positive.
3. Select **Quarantine Detected Files…** only if you want isolation.
4. Read the confirmation.
5. Confirm the move.

The file is moved into Aura Protect's private quarantine folder. Recovery metadata is saved with it.

## Open quarantine

Select **Show Quarantine Folder** to inspect isolated items and their metadata.

Do not execute quarantined files. Restore or delete anything only after you have independently determined the appropriate action.

## False positives

No malware scanner is perfect. A detection name alone is not proof that a file is malicious.

Useful next steps include:

- Confirm the file's origin.
- Compare the signature name with reputable security references.
- Scan the file with another trusted product when appropriate.
- Report a suspected false positive to the ClamAV project.
- Keep the file quarantined while investigating.

## Incremental results

When **Reuse unchanged clean files** is enabled, the reuse total represents files previously reported clean during the same app session whose path, size, and modification time remain unchanged.

The cache resets after an engine or daily-definition version change and when Aura Protect quits. Turn incremental mode off for a fresh scan of every eligible file.