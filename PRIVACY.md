# SpaceBadger privacy policy

Effective 2026-12-13. This policy covers the SpaceBadger desktop app on Windows, macOS, and Linux, however it was installed (a release download, winget, or Chocolatey).

## Summary

SpaceBadger collects no telemetry, analytics, crash reports, or usage data, and sends nothing over the network. It has no accounts, no ads, and no update checks. Everything it learns about your files stays on your computer.

## What SpaceBadger reads

To show what fills a folder or drive, SpaceBadger reads file system metadata: names, sizes, allocated sizes, modified times, and attributes of the files and folders you scan. It reads file contents only when you ask it to find duplicate files, and then only the files it compares; it never downloads cloud files. While scanning, it reads a few small files Git keeps (such as `HEAD` and `config`) to recognize repositories. None of this leaves your computer.

## What SpaceBadger saves

**Scan snapshots.** Each time a scan completes (not when it's cancelled), SpaceBadger saves a snapshot of it, so a later scan of the same folder can be compared with it. A snapshot holds:

- the scanned folder's path, when the scan finished, and its total size and file count;
- the name of every folder under it, with each folder's size and file count, and whether it could be read;
- the name and size of every file of 1 MiB or more;
- for smaller files, only a 32-bit hash of each name, not the name itself.

Snapshots don't hold file contents, modified times, owners, or permissions.

Snapshots are kept in the app's local data folder:

| System | Folder |
| --- | --- |
| Windows | `%LOCALAPPDATA%\app.spacebadger.desktop\snapshots` |
| macOS | `~/Library/Application Support/app.spacebadger.desktop/snapshots` |
| Linux | `~/.local/share/app.spacebadger.desktop/snapshots` |

**Display preferences.** SpaceBadger remembers a few display choices, such as the color mode, whether the legend is collapsed, and the last export format. They're kept by the app's web view in the same local data folder and hold no file names or paths.

**Exports.** A CSV or text report is written only when you export one, to the place you choose.

## Retention and deletion

For each scanned folder, SpaceBadger keeps its newest 5 snapshots, the first snapshot of each earlier day, and always its first. When all snapshots together exceed 256 MiB, the oldest are removed. Nothing else expires on its own.

To delete snapshots, close SpaceBadger and delete the `snapshots` folder above; to delete everything SpaceBadger has saved, delete the whole `app.spacebadger.desktop` folder. Uninstalling with winget or Chocolatey removes the program but leaves this folder, so delete it yourself if you no longer want it.

## Third parties

SpaceBadger shares no data with anyone. On Windows, it draws its interface with Microsoft Edge WebView2, a part of Windows that SpaceBadger doesn't control; any diagnostic data it sends follows your Windows settings and Microsoft's privacy statement. On macOS and Linux, the system web view is used in the same way. SpaceBadger loads no web content: its interface is bundled with the app and may connect only to the app itself.

When you choose **Show in Explorer** (or the Finder or file manager), **Open**, or **Move to Recycle Bin**, SpaceBadger hands the item to your system to do it.

## Changes

Changes to this policy are recorded in this file's history in the [SpaceBadger repository](https://github.com/stevenpickles/spacebadger/commits/main/PRIVACY.md), and the effective date above is updated.

## Contact

Ask questions or report concerns in [SpaceBadger's issues](https://github.com/stevenpickles/spacebadger/issues).
