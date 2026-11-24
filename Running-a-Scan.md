# Running and Optimizing a Scan

## Before scanning

A working installed ClamAV engine and installed definition databases are required. An unsuccessful online update check does not prevent scanning with those installed components. The readiness row on **Scan** distinguishes available scanning from current update checks.

Full Disk Access allows protected locations to be inspected. Readable files can be scanned without it; inaccessible locations may be skipped. Parallel availability affects speed, with single-process fallback when parallel startup fails.

## Choose a target

Your macOS home folder is selected when Aura Protect opens. To scan it again after choosing a different target, select **Scan → Quick targets → Scan Home Folder (username)**.

The default target is your home folder. Use **Choose Target…** to select another file or folder, or open **Quick targets** to scan Downloads, Desktop, Applications, or Entire Disk. **Scan Entire Disk** starts at the filesystem root and follows your scan settings and macOS permissions. Finder Services and Open With can queue selected targets; see [Background Scans and Finder](Background-Scans-and-Finder).

Aura Protect starts ClamAV while discovering eligible files and sends each eligible file to the scanner as it is found. The console shows the completed file count during discovery and adds the percentage and estimated time remaining when the eligible total is known.

## Start, pause, resume, or cancel

1. Open **Scan**.
2. Confirm the target.
3. Select **Start Scan**.
4. Watch the segmented file-progress ring, measured throughput, worker queues, elapsed time, and approximate remaining time in the [Scan Console](Scan-Console).
5. Select **Pause Scan** to suspend malware inspection. File discovery continues and queues the files it finds. Select **Resume Scan** to continue the same scan. Parallel workers can receive queued files even if another worker is still busy.
6. Select **Cancel Scan** to stop, including while paused. Cancellation does not delete or quarantine anything.

The estimate becomes more useful after enough files have completed. Large archives and disk contention can still change the remaining time.

## Performance settings

Open **Scan Settings** from the Scan screen.

### Faster parallel scanning

Parallel scanning uses ClamAV's warm daemon and byte-balanced concurrent file-list clients. Aura Protect:

- Keeps the daemon warm between scans so definitions do not need to be loaded repeatedly.
- Balances workers using estimated file size, reducing the chance that one worker receives all large files.
- Receives eligible paths as discovery runs.
- Streams eligible paths to a single scanner process if parallel startup fails.

The warm daemon stops before engine or definition updates and when Aura Protect exits.

### Automatically tune workers

Automatic tuning is recommended. Choose a mode:

- **Quiet:** one worker with lower process priority.
- **Balanced:** up to four workers, within CPU and physical-memory limits.
- **Fast:** up to eight workers, within those limits.

Automatic tuning reduces workers during Low Power Mode or high thermal pressure. Quiet stays at one worker even if manual tuning was previously selected. History records the actual mode, worker count, and duration.

The [manual benchmark results](https://github.com/TonyPHX/aura-protect/blob/main/PERFORMANCE.md) explain the synthetic measurements and their limits; they do not establish full-database memory or battery guarantees.

Turn automatic tuning off only when testing a specific manual value. More workers are not always faster; storage contention and archive decompression can become the limiting factors.

### Reuse unchanged clean files

File verification runs off the UI thread so file reads and hashing do not directly block the Scan screen.

Reuse defaults to on when you have no saved preference. Aura Protect remembers your choice.

Aura Protect keeps up to 100,000 clean results for reuse during the current session. Reaching the limit can reduce reuse on later scans. Eligible files without a verified cached result are still scanned.


When enabled:

- Reuse requires matching file contents (SHA-256), identity, and stable metadata. Clean files are checked before and after scanning before being cached.
- Reuse is invalidated by changes to scan-affecting settings, the engine executable/version, or any database file.
- Content verification adds disk I/O; turn reuse off if it does not help your workload.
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
- Named with line breaks, which the command-line result protocol cannot safely represent
- Intentionally excluded through hidden-file or symbolic-link settings
- Reused through clean-file reuse

Encrypted files or files that hit inspection limits appear under **Files needing further inspection**. They are not confirmed clean or confirmed malware.

Review skipped, incomplete, reused, and error totals before treating a scan as comprehensive. Elapsed time includes inventory and scanner startup.

## Results and quarantine

Detections have a dedicated panel; genuine operational errors have a separate log. Clean per-file output and routine access-failure chatter are omitted from that log. Review skipped and incomplete details separately.

Aura Protect never deletes files automatically. See [Results and Quarantine](Results-and-Quarantine).
