# WNARaven Windows downloads

This repository hosts public release downloads and update metadata for WNARaven.
The application source is maintained separately in a private repository.

## Download

Version 2.4.0 adds **Server** rankings, rival tracking and equipment comparisons. Inspect a player and choose **Compare with my equipment → All gear** to find the pieces behind a stat gap. Review spending in **Refining → Forge history** and monitor CPU, memory and storage in **Settings → App**.

To schedule Spirit Realm, follow these steps. Save a route in **Info → Realm Map**, then enable **Toggles → Spirit Realm**.
Open Play → Week Planner to take the tour, preview recommended schedules
and track Daily and Weekly chests across your characters.

Open [Releases](https://github.com/NostawMul/WNARaven-Releases/releases) and download
the `WNARaven-…-windows-x64.zip` asset. Extract the complete ZIP into its own folder
and run `WNARaven.exe`. Keep the DLLs and `data` folder together with the executable.
No GitHub account is required. [Latest release](https://github.com/NostawMul/WNARaven-Releases/releases/latest)
includes the Windows ZIP, full changelog, SHA-256 checksum and updater metadata.

## In-app updates

Updater-enabled builds check once a day while open. Use **Settings → App → Version & updates**
to check sooner. On 2.3.0 use **Extra → Check for updates**. New versions appear
in the sidebar as **Update WNARaven**. The app downloads and verifies the full
Windows bundle, then offers a restart to install it. **Prompt to restart after
future updates** shows a confirmation when a verified update is ready. Choose
**Later** to keep sessions running. To downgrade, select a dated release under
**Roll back to a previous version**, verify the download, then confirm the restart.

Saved accounts, settings and Gallery plans stay in the separate application data
directory. Normal Auto launch settings apply after restart. Existing older builds
need one manual installation of version 0.6.0 or later first.

Release assets contain the Windows bundle and `update.json`; this repository does
not require or distribute GitHub credentials or WNARaven account data.
