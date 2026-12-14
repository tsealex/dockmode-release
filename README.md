# Dock Mode

Switch between sets of pinned apps from the menu bar without closing your open apps. Keep a different Dock for each desktop or switch manually.

**[Download Dock Mode for Apple silicon](https://github.com/tsealex/dockmode-release/releases/latest/download/Dock-Mode.pkg)** · macOS 13 or later · [Latest release notes](https://github.com/tsealex/dockmode-release/releases/latest)

## Install

Open **Dock-Mode.pkg** and follow the installer. Dock Mode installs in `~/Applications` for your account and opens automatically. Leave **Launch at Login** checked if you want it to start when you sign in.

## Create your first Dock

1. On first launch, Dock Mode backs up your Dock and saves your current pins as **Default**.
2. Choose **New Dock** from the menu bar to copy your current layout. Pin, remove, or rearrange apps in the Dock.
3. Choose **Default** from the menu bar to switch back. Your apps stay open.

Each desktop remembers the Dock you choose there. To switch manually, turn off **Remember Dock for Each Space** in **Settings**. Desktop detection uses private macOS APIs and may change with macOS updates.

Dock Mode updates your Dock preferences and restarts the Dock when applying a different layout. Choose **Quit** from the menu bar to save your changes and restore **Default**. Your profiles and original backup are in `~/Library/Application Support/DockMode/`.

## Update

Choose **Check for Update** from the Dock Mode menu. If your version doesn’t support in-app updates, choose **Quit** and run the latest installer. An older copy in `/Applications` stays in place. Open the updated copy from `~/Applications`.

## Feedback

[Report a bug or request a feature](https://github.com/tsealex/dockmode-release/issues/new/choose). Issues are public. Remove personal information from screenshots and logs.

This repository hosts downloads and tracks issues. The app source is private.
