# Engine and Definition Updates

**About & Licenses** shows the active ClamAV runtime. The engine can be updated independently of Aura Protect.

## Engine updates

Aura checks the official ClamAV release and downloads the universal macOS package when a newer engine is available. It verifies the published SHA-256 and Cisco installer identity, prepares the private runtime, and checks the required programs before activation. No system-wide Homebrew installation is required.

The previous runtime is retained. If necessary, choose **Updates → Restore Previous Engine** while no scan or update is running. A failed update leaves the installed working engine available. A future upstream publisher-identity change requires a reviewed Aura update.

## Virus definitions

Definitions live in `~/Library/Application Support/Aura Protect/Database`. Aura attempts updates at startup, checks every four hours while open, and retries failures with delays. **Updates** shows attempts, successful checks, database information, and the filtered update log.

Updates wait for an active scan to finish. Reuse of clean results is invalidated by changes to any database file, rather than only the daily database version.

## Offline use

A working installed engine and installed definitions permit scanning even when online checks fail. This does not mean those components are current: review the last successful check and update when connectivity returns. Missing or unusable components still prevent successful scanning.

Full Disk Access affects access to protected locations, not whether a readable file can be submitted to the engine.

## Engine activation

Before switching to a downloaded engine, Aura Protect checks that it can scan a clean file and recognize a harmless test fixture. It also checks the installed definitions when available. If validation fails, the current engine stays active.
