# Results and Quarantine

## Reading the report

After a scan, open **Results**. Aura Protect emphasizes concerning information instead of listing every clean file.

The summary includes:

- Total files scanned
- Concerning detections
- Scan errors
- Scan duration and average throughput
- Engine and protection-signature information

Use **Save Report…** to export a text report. Review permission errors because inaccessible files may not have been scanned.

## Quarantine is always manual

Aura Protect never deletes or quarantines a detected file automatically.

To quarantine detections:

1. Review every path under **Detected files**.
2. Select **Quarantine Detected Files…**.
3. Read the confirmation, accounting for possible false positives.
4. Explicitly confirm the quarantine action.

Files are moved into Aura Protect's private quarantine folder, renamed with collision-resistant identifiers, and assigned restrictive permissions. Recovery metadata stored beside each item records its original path, quarantine path, date, and engine version.

Select **Show Quarantine Folder** to inspect the stored files and metadata. Do not open or execute quarantined content.

## If quarantine partly fails

Aura Protect reports which files were moved and which could not be moved. Common reasons include:

- The file was already removed or renamed
- The source volume became unavailable
- macOS denied access
- The destination could not be written

The app does not silently treat a failed move as successful.
