# Dock Mode

Switch between sets of pinned apps from the menu bar without closing your open apps. Keep a different Dock for each desktop or switch manually.

**[Download Dock Mode for Apple silicon](https://github.com/tsealex/dockmode-release/releases/latest)** · macOS 13 or later · [All releases](https://github.com/tsealex/dockmode-release/releases)

## Install

Build 0.9.10 is listed as **Mac Dock** and stores its data in `~/Library/Application Support/DockProfiles/`. Quit it before opening Dock Mode.

1. Open the downloaded disk image and drag the app into **Applications**.
2. Launch the app from Applications. It backs up your Dock and saves your pins as **Default**.
3. Choose **New Dock** in the menu bar, then arrange your pins. Switch back to **Default** whenever you like.

Dock Mode updates your Dock preferences and restarts the Dock when applying a layout. Automatic desktop detection uses private macOS APIs and may change with macOS updates. You can turn it off in Settings and switch manually.

Use **Quit** from the menu bar to save changes and restore your Default layout before updating or uninstalling. Your profiles and original backup live in `~/Library/Application Support/DockMode/`.

## Feedback

[Report a bug or request a feature](https://github.com/tsealex/dockmode-release/issues/new/choose). Issues are public. Remove personal information from screenshots and logs.

This repository hosts downloads and tracks issues. The app source is private.
