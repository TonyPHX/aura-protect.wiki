# Aura Protect 1.2.1 Development and Performance

Updated November 3, 2026. **Status: validated local candidate; not published.** The current public release remains [1.2.0](https://github.com/TonyPHX/aura-protect/releases/tag/v1.2.0).

## Baseline and preserved features

This candidate is based on published 1.2.0 commit `e856d96e31eff0e18a5f01740762ad6f80d5b5f5`. The segmented progress ring, measured throughput, worker lanes, file activity, Reduce Motion behavior, quarantine/recovery, content-verified reuse, offline readiness, Finder integration, and opt-in background scans are retained.

ClamAV 1.5.4 remains bundled and was confirmed as the latest stable engine on November 3, 2026. Engine and definition updates remain separate from the Aura app version.

## Scheduling and timings

Larger inventories are split into smaller, byte-balanced batches in a shared queue. Each worker takes another batch after its previous one exits. The active worker limit still follows the selected scan mode and existing power/thermal rules. Four workers create at most 32 batches; small scans retain four lists. All workers share one daemon and its definitions.

Worker lanes show **completed / assigned files**. Their assigned total can increase as another batch is allocated. The global ring still uses the complete eligible inventory; its denominator does not change during scanning. A slow archive can still delay its own worker, but other workers can continue pulling batches. If a batch returns fewer or more results than expected, the candidate reports an error instead of claiming clean coverage.

New History entries and text reports separate:

- **Preparation:** inventory and optional reuse checks.
- **Startup:** time waiting between completed inventory and scan-client dispatch, including daemon startup when needed.
- **Scanning:** the remaining file-processing interval, including client and result handling.

Old History entries remain readable without phase details. Enumeration still completes before matching starts, preserving exact-total progress. No directories, hidden files, or archive inspection were silently excluded to improve measurements.

## Measured comparison

| Targeted stage / workload | 1.2.0 | 1.2.1 candidate |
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
- Local candidate filename: `Aura-Protect-1.2.1-macOS.zip`.
- SHA-256: `9da98888a155dbfb07e5462db4f693be4ad0e29d163a06e0eda8f892dd6e1d9e`.

## Source and housekeeping

[Candidate source](https://github.com/TonyPHX/aura-protect/tree/codex/aura-protect-1.2.1) · [Full performance methodology](https://github.com/TonyPHX/aura-protect/blob/codex/aura-protect-1.2.1/PERFORMANCE.md) · [Release status](https://github.com/TonyPHX/aura-protect/blob/codex/aura-protect-1.2.1/RELEASE_STATUS.md)

Remaining release work: review/merge the source into main; tag the exact source commit; publish the verified ZIP; verify the published asset digest and latest-release designation; then promote these candidate notes to released documentation and update public download links together. There is currently no public 1.2.1 download link.

See [Release Housekeeping](Release-Housekeeping) for the maintained checklist.
