# Scan Console

Aura Protect 1.2.0 introduces a native dark science-console design on the Scan screen. The graphics are drawn in SwiftUI, with cyan activity, amber cautions, muted violet accents, and red for observed detections. Other pages retain their native appearance.

![Aura Protect scan console](images/scan-console-1.2.0.png)

*Native interface preview with illustrative figures. Real measurements depend on the selected files and scan settings.*

## Progress and phases

- **Discovering files:** scanning can already be underway. The console shows the completed file count while the total is unknown.
- **Preparing scanner:** definitions or workers may still be loading. Rates remain unavailable until work is measured.
- **Scanning after discovery:** the ring shows completed files divided by the eligible scan inventory. Reused and skipped files have separate counts.
- **Stopped, failed, or finished:** the console preserves observed counts. A cancelled scan retains partial progress; completion does not turn incomplete or skipped files into clean files.

## Measured throughput and timing

**Files / sec** measures observed file completions. The chart retains the recent minute with at most 61 samples, normally one per second plus a final partial interval. It does not display fabricated waveforms, CPU load, or a security score. Initial data can be a single point; an interval with no file completions can be zero.

Discovery begins as ClamAV launches and continues while it scans. Aura Protect holds a bounded set of initial paths and delivers subsequent paths in small batches. History and exported reports show directory discovery time separately from input delivery, which includes waiting for the scanner. Time to first file result measures from scan start. These timings can overlap. Remaining time is an estimate and can change sharply with large or compressed files. The chart's time axis starts when the scan clients begin.

## Worker queues

Each lane represents a scanner worker. Its count tracks file results as paths are streamed to the scanner, with the latest reported path available on hover. Finished, stopped, and issue states are labeled.

Files are balanced by estimated size, not assigned permanently to workers by file type. Single-process fallback is shown as one queue.

## File activity and result counts

**Current File** appears only for an explicit scanning event from ClamAV. Otherwise **Last Reported File** identifies the latest reported path. Long paths truncate visually, with their full text available on hover.

Detections, skipped files, incomplete inspections, operational errors, and reused clean results remain distinct. Red is reserved for observed detections; an empty detection count is not a guarantee that all files are clean.

## Controls and accessibility

Start/Cancel stays at the bottom while content scrolls. **Choose Target…**, **Quick targets**, and **Scan Settings** remain available when idle. **View Results** opens the report after a scan. Existing detection/incomplete-result navigation is preserved.

Narrow windows stack the progress and telemetry panels. Worker lists scroll when necessary. Ring and queue transitions respect macOS Reduce Motion; numeric counters update directly. Key progress and worker counts have accessibility labels, and controls remain native keyboard-accessible buttons.

## 1.2.1 worker lanes

In 1.2.1, lanes show **completed / assigned files**. The assigned total can grow as a worker pulls another batch, while the global ring retains its fixed full-inventory denominator. The native console styling and controls remain intact. See [1.2.1 release details](Development-1.2.1).

## Scanner readiness

Expand the readiness row on **Scan** for engine, definitions, Full Disk Access, worker checks, and installed signature counts. The throughput panel includes live, average, and peak rates.
