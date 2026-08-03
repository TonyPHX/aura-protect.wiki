# Running a Scan

## Choose what to scan

1. Open **Scan** in the sidebar.
2. The default target is your home folder.
3. Select **Choose…** to scan a different file or folder.
4. Confirm that the readiness message is green.
5. Select **Start Scan**.

Aura Protect first counts the files it expects to scan. The progress display then compares completed files with that fixed total and estimates the remaining time.

## Scan settings

Open Aura Protect settings to control:

- Parallel scanning and worker count
- Recursive folder scanning
- Archive scanning
- Hidden-file scanning
- Potentially unwanted application detection
- Symbolic-link behavior
- Detection alert sound
- Maximum file size

Parallel scanning divides the prepared file list among several ClamAV clients. If the background ClamAV service cannot start or accept connections, Aura Protect falls back to the reliable single-process scanner. The dashboard records the parallel-worker condition.

## During a scan

The scan screen shows:

- Files scanned and total files
- Percentage complete
- Elapsed time
- Estimated time remaining once enough files have been processed

Select **Cancel** to stop an active scan. Cancellation does not remove or quarantine anything.

## Performance tips

- Leave parallel scanning enabled on modern multi-core Macs.
- Avoid setting more workers than the app recommends; excessive workers can increase disk contention.
- Large archives and disk images can take much longer than ordinary files.
- Other disk-intensive applications can reduce scanning speed.
