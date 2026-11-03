# Aura Protect 1.2.1 Performance

Released November 3, 2026. **Release reviewed here: [Aura Protect 1.2.1](https://github.com/TonyPHX/aura-protect/releases/tag/v1.2.1).** [Download the universal Mac app](https://github.com/TonyPHX/aura-protect/releases/download/v1.2.1/Aura-Protect-1.2.1-macOS.zip).

For the newest download, see [Home](Home). Version 1.2.2 adds the [Status Dashboard](Status-Dashboard) while preserving these 1.2.1 scheduling improvements.

## Baseline and preserved features

This release is based on published 1.2.0 commit `e856d96e31eff0e18a5f01740762ad6f80d5b5f5`. The segmented progress ring, measured throughput, worker lanes, file activity, Reduce Motion behavior, quarantine/recovery, content-verified reuse, offline readiness, Finder integration, and opt-in background scans are retained.

ClamAV 1.5.4 remains bundled and was confirmed as the latest stable engine on November 3, 2026. Engine and definition updates remain separate from the Aura app version.

## Scheduling and timings

Larger inventories are split into smaller, byte-balanced batches in a shared queue. Each worker takes another batch after its previous one exits. The active worker limit still follows the selected scan mode and existing power/thermal rules. Four workers create at most 32 batches; small scans retain four lists. All workers share one daemon and its definitions.

Worker lanes show **completed / assigned files**. Their assigned total can increase as another batch is allocated. The global ring still uses the complete eligible inventory; its denominator does not change during scanning. A slow archive can still delay its own worker, but other workers can continue pulling batches. If a batch returns fewer or more results than expected, Aura Protect reports an error instead of claiming clean coverage.

New History entries and text reports separate:

- **Preparation:** inventory and optional reuse checks.
- **Startup:** time waiting between completed inventory and scan-client dispatch, including daemon startup when needed.
- **Scanning:** the remaining file-processing interval, including client and result handling.

Old History entries remain readable without phase details. Enumeration still completes before matching starts, preserving exact-total progress. No directories, hidden files, or archive inspection were silently excluded to improve measurements.

## Measured comparison

| Targeted stage / workload | 1.2.0 | 1.2.1 |
| --- | ---: | ---: |
| Preparation of 20,000 small files, median of six alternating-order trials | 0.436s | 0.223s |
| Uneven 1,024-file workload with full current definitions, confirmation after compilation | 18.810s | 6.858s |

The second fixture deliberately puts costly equal-sized ZIPs into one old worker queue. It diagnoses scheduling imbalance rather than simulating an average disk. Both policies use four active clients; startup is excluded and the daemon cache is disabled for both measurement policies. The app's normal cache remains enabled. Full-definition versions: daily 28173, main 63, bytecode 339, refreshed in isolated storage. Customer definitions and scan history were not modified.

Results are about 49% less preparation time and 64% less matching time for these fixtures. They are not full-disk duration, battery, or Intel runtime guarantees. Hardware, file mix, permissions, definitions, and storage change the result.

## Validation and package

- Eleven regression tests pass, including a real 1,001-file engine scan with a harmless detection, exact coverage, bounded scheduling, missing-result reporting, cancellation, content-cache safety, and old-history decoding.
- Separate engine checks cover clean files, harmless detections, archive inspection, archive opt-out, and daemon scanning.
- Optimized Apple silicon and Intel builds pass. Runtime checks ran on Apple silicon; Intel was cross-compiled.
- Universal ZIP was extracted and its version, both executable architectures, Finder registrations, and deep/strict ad-hoc signature verified.
- Published asset: `Aura-Protect-1.2.1-macOS.zip`.
- SHA-256: `9da98888a155dbfb07e5462db4f693be4ad0e29d163a06e0eda8f892dd6e1d9e`.

## Source and housekeeping

[Tagged release source](https://github.com/TonyPHX/aura-protect/tree/v1.2.1) · [Full performance methodology](https://github.com/TonyPHX/aura-protect/blob/v1.2.1/PERFORMANCE.md) · [Release status](https://github.com/TonyPHX/aura-protect/blob/main/RELEASE_STATUS.md)

Source was merged through PR #6 and tagged at `ba37da646b40e29c7eb05c56e51926084f4baad0`. The universal ZIP and checksum file are published with the release. Home, Release Notes, usage guidance, and download links have been promoted together. Documentation-only housekeeping may advance main without changing the tagged executable source.

See [Release Housekeeping](Release-Housekeeping) for the maintained checklist.
