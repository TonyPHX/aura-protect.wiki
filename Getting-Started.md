# Getting Started

## Install from source

Aura Protect currently provides a source build. You need the Swift toolchain supplied by Xcode or Apple Command Line Tools.

```sh
git clone https://github.com/TonyPHX/aura-protect.git
cd aura-protect
chmod +x build_app.sh
./build_app.sh
```

The finished application is created at `outputs/Aura Protect.app`. Move it to your Applications folder before regular use.

The official universal ClamAV runtime is bundled with Aura Protect. Homebrew is not required.

## Open Aura Protect

Because community builds are ad-hoc signed rather than notarized with an Apple Developer ID, macOS may ask you to confirm the first launch. In Finder, Control-click Aura Protect, choose **Open**, and confirm only if you obtained the app from this repository or built it yourself.

## Grant Full Disk Access

Aura Protect checks Full Disk Access when it launches.

1. Select **Enable** when the Full Disk Access status is red.
2. In **System Settings → Privacy & Security → Full Disk Access**, add or enable Aura Protect.
3. Quit and reopen Aura Protect if macOS requests it.
4. Return to **Status** and select **Check Again**.

Full Disk Access lets Aura Protect read protected locations such as Mail, Messages, browser data, and other privacy-controlled folders. It does not give Aura Protect permission to delete detections automatically.

## Let startup checks finish

The Status dashboard checks:

- Full Disk Access
- ClamAV engine version
- Virus-definition freshness
- Parallel scan-worker availability

Aura Protect automatically attempts to update the engine and definitions. Wait until the core readiness items are green before scanning. A parallel-worker problem affects speed, not the ability to run a safe single-process scan.
