# Background Scans and Finder

These features are available in Aura Protect 1.1.9. Downloads monitoring and scheduling are opt-in under **Scan Settings → While Aura is open**.

## Daily scheduled scans

Enable **Run a daily scheduled scan**, choose a local hour, and use **Choose Scheduled Target…** to select a file or folder. Aura runs once per local day after that hour when available. A missed scan can run after the scheduled hour when Aura is open and ready; it does not wake or launch a closed app.

## Completed Downloads monitoring

Enable **Scan new completed Downloads**. Aura checks new or changed regular files directly inside your Downloads folder. It waits for stable size and modification time across two checks, ignores common partial-download extensions, and does not sweep existing files or subfolders automatically. Use **Scan Downloads** for a manual folder scan.

This is post-download scanning, not real-time access blocking. A paused writer can resume changing a file; later observed changes can queue another scan.

## Queue and review behavior

Requests wait while Aura is busy, updating, or not ready. Unreviewed detections pause further background work. Review Results, quarantine selected files, or explicitly choose **Keep Remaining Files and Mark Reviewed…**. Nothing is quarantined automatically.

Settings shows the queue status and **Clear Waiting Requests**. Clearing requests does not disable monitoring or scheduling; turn their toggles off to stop future automatic requests.

## Finder Services and Open With

Launch the built app once so macOS can register it. In Finder, select files or folders and choose **Services → Scan with Aura Protect**. If missing, enable the service under **System Settings → Keyboard → Keyboard Shortcuts → Services**. Registration may take time to refresh. **Open With → Aura Protect** is another route.

Multiple selected targets are queued and processed when ready. Finder requests need the current built app; a source checkout alone does not register a service.
