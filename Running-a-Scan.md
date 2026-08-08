# Running and Optimizing a Scan

## Before scanning

The Status screen should be green for:

- Full Disk Access
- Current ClamAV engine
- Current virus definitions
- Parallel scanner availability when parallel scanning is enabled

Aura Protect will not begin a scan until the core readiness checks succeed.

## Choose a target

The default target is your home folder. Choose **Choose…** to scan another file or folder.

Aura Protect first inventories eligible files. This gives the progress meter a real total before scanning begins. In version 1.1.0, the same inventory is passed to ClamAV, avoiding a second directory traversal.

## Start, monitor, or cancel

1. Open **Scan**.
2. Confirm the target.
3. Select **Start Scan**.
4. Watch the scanned-file count, total, elapsed time, and estimated time remaining.
5. Select **Cancel** if you need to stop. Cancellation does not delete or quarantine anything.

The estimate becomes more useful after enough files have completed. Large archives and disk contention can still change the remaining time.

## Performance settings

Open **Scan Settings** from the Scan screen.

### Faster parallel scanning

Parallel scanning uses ClamAV's daemon and multiple clients. Aura Protect 1.1.0:

- Keeps the daemon warm between scans so definitions do not need to be loaded repeatedly.
- Balances workers using estimated file size, reducing the chance that one worker receives all large files.
- Reuses the inventory created for progress.
- Falls back to the same inventory in single-process mode if parallel startup fails.

The warm daemon stops before engine or definition updates and when Aura Protect exits.

### Automatically tune workers

This is recommended. Aura Protect selects a conservative worker count using the Mac's active CPU cores and physical memory, with a maximum of eight workers.

Turn automatic tuning off only when testing a specific manual value. More workers are not always faster; storage contention and archive decompression can become the limiting factors.

### Reuse unchanged clean files

This optional incremental mode is off by default.

When enabled:

- Clean files scanned earlier in the current Aura Protect session may be reused if their path, size, and modification time have not changed.
- Reuse is immediately cleared when the ClamAV engine version or daily-definition version changes.
- Detections and scan errors are never recorded as reusable clean results.
- The Results screen reports how many unchanged files were reused.
- The cache is memory-only and disappears when Aura Protect quits.

Turn this option off for a fresh full scan of every eligible file.

### Archives

Keep **Inspect archives** enabled for the broadest coverage. Archive inspection requires additional CPU and may take substantially longer for compressed or nested content.

### Hidden files

Keep **Include hidden files** enabled for a comprehensive home-folder scan. Disabling it is faster but intentionally omits hidden paths.

### Potentially unwanted applications

PUA detection broadens reporting beyond conventional malware and can increase false positives. Review findings before quarantining.

### Symbolic links

Following symbolic links can reach files outside the selected folder and can duplicate work. Leave this disabled unless you specifically need linked targets scanned.

### Maximum file size

Files larger than the configured maximum are not sent to ClamAV. Aura Protect records their count and displays up to 100 examples under **Files not scanned**.

Increasing the limit improves coverage for very large files but increases scan time and memory use.

## What “complete” means

A completed scan covers every eligible file in the selected inventory. Files may remain unscanned when they are:

- Larger than the configured file-size limit
- Unreadable because of permissions
- Inside directories macOS would not allow Aura Protect to enumerate
- Intentionally excluded through hidden-file or symbolic-link settings
- Reused through optional incremental mode

Review the **Files not scanned**, **Unchanged files reused**, and **Scan errors** totals before treating a scan as comprehensive.

## Results and quarantine

Only concerning detections and scan errors appear in the main result log. Clean per-file output is intentionally omitted.

Aura Protect never deletes files automatically. See [Results and Quarantine](Results-and-Quarantine).