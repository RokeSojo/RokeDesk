<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/mark-white.png">
    <img src="images/mark-black.png" width="56" alt="">
  </picture>
</p>
<h1 align="center">RokeDesk</h1>
<p align="center">Set a space goal, find what grew and decide which files to keep.</p>
<p align="center">
  <a href="https://github.com/RokeSojo/RokeDesk/releases/latest/download/RokeDesk-Setup-x64.msi"><img src="images/download.svg" width="270" alt="Download RokeDesk for Windows x64"></a>
</p>
<p align="center">
  Windows 10 and 11 (x64) &nbsp; · &nbsp;
  <a href="https://github.com/RokeSojo/RokeDesk/releases/latest/download/RokeDesk.exe">Run without installing</a> &nbsp; · &nbsp;
  <a href="https://github.com/RokeSojo/RokeDesk/releases/latest">Release notes</a>
</p>

Quit any older copy from the system tray. Open the [Windows installer](https://github.com/RokeSojo/RokeDesk/releases/latest/download/RokeDesk-Setup-x64.msi) and choose **Install** or **Update**. RokeDesk opens automatically. You can also find it in Start.

The GitHub downloads are unsigned. Windows may show **Unknown publisher** or a SmartScreen warning. [Check your download](GUIDE.md#check-your-download).

![RokeDesk v1.1.3 showing four fictional drives in the Aurora theme](images/overview.png)

## Look inside AppData

A large app folder can contain both saved work and files the app can rebuild. Sort **AppData** by **Cleanup** to find the biggest groups of caches, logs and crash reports. Click a cleanup size to choose files inside the folder. The folder itself can stay protected.

![Sample AppData folders sorted by estimated cleanup size](images/appdata.png)

**Quick clean** checks Local, LocalLow and Roaming for common file types and folder patterns. Choose **Scan a drive** to include portable apps and other locations. Open the scan report to check exclusions. Use **All ages** only after you close affected apps and check recent files.

## Where did the space go?

Open **Folder growth** and choose your drive. The first scan shows files added or changed in the last 24 hours. Open any folder to see individual names, dates and sizes. Select **Choose files to delete** to review individual files from that result. A second scan lets you compare free space and folder changes. [See how the dates work](GUIDE.md#find-what-changed).

![New and changed files on a fictional drive](images/growth.png)

**Large files** includes protected locations in its totals. Open **Scan report** for skipped paths and reasons. An optional administrator scan can inspect more folders in a separate read-only window.

## Make room for a download

Need another 25 GB for a game? Pick **25 GB** on **Overview**. The preview shows what that would leave free on your fullest drive. Choose **Review goal** to switch drives or change the target.

Hover over a drive ring to see its usage. Click the ring or its row to find large files. The [moving gradient](images/rings.mp4) stays inside the used portion. You can turn it off in **Settings**.

**Find suggestions** looks for older installers, archives and possible AppData leftovers. Open a row to see the evidence. Pick **Try another** to replace a suggestion or **Always keep** to protect a path. You decide what to move.

**Compare games** looks for a game big enough to meet the goal and a second drive with enough free space. You can compare the estimated space left on each drive before opening your launcher.

![A sample 25 GB goal and a game that could fit on another drive](images/games.png)

## Review before deleting

| Feature | What it does |
| --- | --- |
| [Cleanup risk](images/risks.png) | Sort by the impact of removal. Protected items cannot be selected. |
| [Quick clean](images/cleanup.png) | Review caches, logs, crash reports and temporary files by type and risk. |
| [Folder contents](images/contents.png) | Open an AppData folder or a Folder growth result. Hide protected files to focus on items you can select. |
| [Installed apps](images/programs.png) | Search by publisher or app name and review uninstall options. Windows or the game launcher handles removal. |
| Holding area | Put selected files or app folders aside on the same drive. Restore them or confirm permanent deletion to release space. |
| [Game mode](images/performance.png) | Pause RokeDesk scans during play. Optionally use the High performance plan on supported PCs while plugged in. |

**Review deletion** is available in Large files, AppData and Folder contents. Check the paths, tick the confirmation box and choose **Continue**. **Delete forever** skips the Recycle Bin. If you have doubts, leave the files in place.

All screenshots use fictional data. Scans stay on your PC.

For a live map of disk activity and exact duplicate searches, see [RokeDesk X](https://github.com/RokeSojo/RokeDesk-X).

[User guide](GUIDE.md) · [Eight themes](images/themes.png) · [Privacy](PRIVACY.md) · [Report a problem](https://github.com/RokeSojo/RokeDesk/issues/new)

Made by [RokeSojo](https://rokesojo.com) · [contact@rokesojo.com](mailto:contact@rokesojo.com) · [Third-party notices](THIRD-PARTY-NOTICES.txt)
