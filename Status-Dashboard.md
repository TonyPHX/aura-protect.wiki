# Status Performance Dashboard

**Historical guide for 1.2.2–1.2.6.** In 1.2.7, open the [Scan page](Scan-Console) for throughput and scanner readiness.

Aura Protect 1.2.2 turns Status into a native performance cockpit while preserving the separate [Scan Console](Scan-Console) and the 1.2.1 scan scheduler.

![Native Status dashboard preview](images/status-dashboard-1.2.2.png)

*Native interface preview with explicitly illustrative readings. The application displays actual scan observations, not these preview values.*

## Instruments

- **Scan Velocity:** file completions during the latest measured interval, normally one second. The needle moves as new observations arrive. Idle, preparation, and stopped states do not display a fabricated live rate.
- **Session Average:** completed files divided by measured scan-client processing time through the latest sample. Inventory and scanner startup are excluded. **Peak Interval** is the highest observed interval in this scan, retained even after that point leaves the chart.
- **Files Scanned:** a digital count of files processed in the current or most recent scan. It updates while files are still being discovered. Skipped, reused, incomplete, and error counts appear separately.

The two speed dials share an adaptive numerical range, shown as **AUTO** and a files/second ceiling. The range follows the measured session peak. Needle position is relative to that visible range, not a hardware performance rating or a comparison with another computer.

## Throughput and session state

The trace shows the recent minute of actual samples, bounded to 61 points, normally one per second plus a final partial interval. A long archive can create a zero-completion interval while its inspection continues. The dashboard adds no animation timer or random activity; it consumes the existing telemetry.

**Live Telemetry** is shown while scan clients are running, **Loading Scanner** while preparing clients, **Building Inventory** during enumeration, **Stopping Scan** during cancellation, and **Last Scan** for retained session measurements. The live needle is parked when scanning stops. A retained average, peak, and trace describe the last session rather than current activity. A new scan resets the session measurements.

Elapsed time includes preparation and startup; average rate does not. Estimated remaining time remains approximate and depends on file mix. **Current File** is reserved for an explicit scanning event; otherwise the last reported path is shown. Hover for its full path.

## System cards and controls

Engine, definitions, file access, and scan-client cards preserve their checks and update/access actions. **Choose a scan** or **Open scan** goes to the Scan screen; the update button opens Updates. Results is available when scan results can be reviewed.

Active scan clients are running client queues, including clients that may be waiting on a file or the daemon. This is not CPU utilization. Missing Full Disk Access is labeled **Readable files only**, and stale/unverified update state remains visible. Installed signature counts describe databases; they are not a protection score.

## Layout and accessibility

Wide windows show all three dials together. Compact windows stack the live-speed panel above the other instruments, and the page scrolls. Needle transitions respect Reduce Motion. Instruments have spoken measurement/scale labels, controls remain keyboard-accessible, and paths truncate with hover details.

The UI is drawn natively in SwiftUI/Canvas. The preview image is not embedded in the application. Validation includes 15 telemetry and scanner regression tests, native wide/compact/idle previews, and universal Mac builds. Runtime checks ran on Apple silicon; Intel was cross-compiled. This release makes activity more visible; it does not claim an additional scan-speed improvement beyond 1.2.1.
