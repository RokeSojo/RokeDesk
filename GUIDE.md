# Using RokeDesk

[Get the Windows installer](https://github.com/RokeSojo/RokeDesk/releases/latest/download/RokeDesk-Setup-x64.msi) or [run the standalone app](https://github.com/RokeSojo/RokeDesk/releases/latest/download/RokeDesk.exe). Both versions use the same local settings and holding area. The screenshots here use sample drives and files.

## Install or update

Quit earlier copies, including any standalone EXE. If the RokeDesk icon is in the system tray, right-click it and choose **Quit RokeDesk**. Open the MSI, choose **Install** or **Update** and leave **Open RokeDesk after setup** checked to start the app. Silent installs do not open a window.

Find **RokeDesk** in Start. The number beside **About** should read **v1.1.2**. If an earlier copy is still running, close it and choose **Retry**. Updating keeps your preferences and held files.

## Check your download

RokeDesk v1.1.2 has no digital signature. Windows may warn that the publisher is unknown. A matching SHA-256 checksum tells you the file matches this release. It cannot verify the publisher's identity.

Open PowerShell in the folder containing your download. Run the command for the file you chose.

~~~powershell
Get-FileHash .\RokeDesk-Setup-x64.msi -Algorithm SHA256
~~~

~~~powershell
Get-FileHash .\RokeDesk.exe -Algorithm SHA256
~~~

Compare the full hash with [SHA256SUMS.txt](https://github.com/RokeSojo/RokeDesk/releases/download/v1.1.2/SHA256SUMS.txt) for v1.1.2. If the values differ or Windows blocks the app, stop and [contact RokeSojo](mailto:contact@rokesojo.com). Leave Windows security protections enabled.

## Your first scan

1. On **Overview**, select the amount you want to free. The preview uses the drive with the lowest percentage of free space. Choose **Review goal** to change drives. You can also open **Smart review** from the sidebar.
2. Select **Find suggestions** for files or **Compare games** to see if moving a game would cover the goal.
3. Open a result to inspect the location and the reason it appeared. Choose **Show in Explorer** to see it on disk.
4. Select only items you recognize. RokeDesk starts each scan with nothing selected.

![Setting a 10 GB goal with personal media left out of the suggestions](images/goal.png)

## Read the drive rings

Each color matches a drive in the list. The filled length shows the fraction in use. The center shows total space used across all drives. Hover over a ring or a drive row for that drive’s percentage. Click to scan for large files. The chart shows up to five drives.

The moving color is decorative. Choose **Settings** and clear **Animate drive rings** to stop it. Motion also pauses when minimized, while a dialog is open or when Windows animation effects are disabled.

## How suggestions work

Smart review checks creation and modification times, names from Windows Recent, installed apps and active processes. It considers files of at least 100 MB and possible AppData leftovers of at least 1 MB with no detected changes for 90 days. It tries downloaded programs first, then archives and unmatched app folders. Media, documents and projects require a separate opt-in for suggestions. **All options** also lets you review alternatives directly.

![A sample selection in Smart review](images/suggestions.png)

**Try another** sets aside an item for this scan. RokeDesk looks for a replacement using the space still needed after your selections. **Always keep** records a path locally. To undo it, find the path in Large files, AppData or Quick clean and choose **Allow again**.

![Why a downloaded installer appeared in the results](images/details.png)

Windows does not track every use. A missing shortcut or app match cannot prove that a file is disposable. Portable apps and games can store important settings and saves in unexpected folders.

## Cleanup risk

Select the **Risk** heading to sort. Use **All risks** to filter. Choosing one level deselects items outside that level. A search or type filter can hide a selection. Clear the filter to review it or use **Drop hidden selections** before continuing.

| Level | What to check |
| --- | --- |
| Low | Recognized caches that apps usually rebuild. Close the app first. Downloads may be needed again. |
| Medium | Logs, temporary files, installers, package caches and shaders. Check whether you need a report, a specific version or an offline copy. Shader rebuilds may cause stutter. |
| High | Personal files, archives, app folders and other items that could contain your only copy. Check your backup. |
| Protected | Inspect only. Includes kept paths, some recent matches, known app data and unsupported types. |

The levels estimate the impact of deleting an item. They do not measure malware risk.

## How to get space back

**Large files** starts at 100 MB. Set the minimum as low as 1 MB. The headline includes protected files. For some personal files, **Review anyway** enables a high-risk review. It leaves the file unselected. Select the item and confirm a move before it goes to Holding. A file under Windows, in an installed game or marked read-only remains protected.

**AppData** checks Local, Roaming and LocalLow. RokeDesk remembers when a folder had an exact match to an installed application. If a later scan finds no match, the detail view explains the change. Always check the folder before deciding whether to move it. **Quick clean** checks Spotify browser caches separately from its offline tracks and local account files.

**Large files, Smart review and AppData** move your selections to the holding area on the same drive. Moving a folder can affect app settings or game saves. Keep a separate backup of important files. Try the apps you normally use before deleting anything.

In **Holding area**, select items and choose **Restore** to return them to their original locations. If an app has recreated the original path, RokeDesk refuses to overwrite it. Check both copies. To release space, select **Review deletion**, check each path and confirm. Only the final **Delete forever** button starts permanent deletion.

**Quick clean** skips the holding area. Open a row to choose individual files. Temporary files must be at least seven days old. Review the selection and confirm permanent deletion. Both permanent deletion paths bypass the Recycle Bin.

## Find what changed

Open **Folder growth**, pick a drive and start with **24 hours**. You can also choose 48 hours, 7 days or 30 days. Open a row for file names, local times and sizes. In a regular scan, choose a file to select it in Explorer.

* **Added** counts files with a Windows creation time inside the selected period. Copying, moving, restoring or updating files can change those dates.
* **Changed** lists older files modified during that period. The size is what the file measures now. A small edit to a 10 GB video can put all 10 GB in this column.
* **Compare** shows the change in free space and the size change of folders measured on both scans. The first regular scan in v1.1.2 establishes the baseline. Each folder counts its direct files. New, removed and partially read folders lack comparable totals. Compression, sparse files and multiple links can also affect the difference.

![Recent activity on a sample drive](images/growth.png)

## Scan access

Large files and Folder growth include read-only and hidden files, Windows folders and AppData. **Scan report** lists individual exceptions with their paths. Filter by **Access denied**, **Links & cloud** or **Other**. The report also counts files below the chosen size or older than the longest activity period. The scan does not follow links and mount points, download cloud placeholders or inspect other user profiles.

For more access, tick **Request administrator access for a read-only scan** in the drive picker or choose **Scan as administrator** in the report. Windows asks for authorization. The separate window limits you to inspecting metadata. It cannot change file attributes, ownership, permissions, history, cleanup selections or system settings. Windows can still withhold access.

![Sample scan report](images/report.png)

## Search

Press **Ctrl+F** or click the search field. Use **Ctrl+A** to replace a query. Select the question mark for examples.

| Search | Result |
| --- | --- |
| `"studio setup" -backup` | Exact phrase, excluding matches for backup |
| `drive:d ext:zip` | ZIP archives on D |
| `>2gb age:>30d` | Items over 2 GB last changed more than 30 days ago |
| `risk:low app:spotify` | Low risk Spotify caches |
| `launcher:steam` | Games listed by Steam |

For grouped results, the size filter applies to the whole row. A matching file name can surface its parent row. Open the row to review individual files.

## Games

Open **Games** to read local launcher records and supported install folders. RokeDesk checks Steam libraries, Epic Games manifests, XboxGames folders, GOG and Ubisoft registrations and some EA and Battle.net folders. Custom paths, protected installations and titles with incomplete records may be missed. **Add folder** includes one local game for this session. Rescan after installing or moving a game.

Filter by launcher or search by name or path. Select a column to sort by title, launcher, drive, last played or size. A missing play date means unknown. RokeDesk uses dates reported by Steam and never interprets a missing date as inactivity.

**Smart review** can compare game sizes with free space on other drives. It favors games with older reported play dates. The estimates exclude the extra space a launcher may require. Check the game details and use your launcher to move or uninstall it. RokeDesk does not move game installations.

Choose **Uninstall game** in game details. For a verified Steam title this opens Steam's uninstall flow. For other launchers, find the title in Windows or use the launcher's own library. Check saves, mods and screenshots before you confirm removal.

## Installed apps

Search by app or publisher, then choose a row. A verified Windows Installer product opens the normal removal wizard. A Windows package opens its settings. Other desktop apps use the Windows app list. Windows controls the available uninstall options. RokeDesk never runs uninstall commands copied from the registry or deletes installation folders. Rescan after the uninstaller finishes.

## Settings and performance

Choose **Settings** for Aurora, Graphite, Midnight, Pine, Ember, Light, Linen or Ice. Turn on the tray option to keep RokeDesk available after closing the window. Closing to the tray stops scans. Right-click the tray icon to reopen or quit.

![RokeDesk theme picker and optional tray setting](images/themes.png)

**Performance** shows memory use and links to Windows startup, power and drive tools. **Game mode** works from this page or the tray menu. While enabled, it stays in the tray on close and periodically checks the foreground program against detected games. When a game has focus, RokeDesk pauses its scans. File moves, restores and confirmed deletions are allowed to finish.

The optional **High performance on AC** switch uses the Windows High performance plan only on supported PCs starting from Balanced. RokeDesk requests Balanced again when the game loses focus, you unplug, disable the mode or quit normally. It respects a manual switch to another plan. Check Windows power settings after a crash or forced exit. High performance can increase heat, fan noise and power use. Frame rate improvements vary. Game mode turns off on exit.

## Uninstall and recovery

If you have files on hold, restore the ones you want first. Quit the tray app if it's running. In Windows **Settings**, open **Apps**, find **RokeDesk** and choose **Uninstall**. If you use the standalone version, close it and remove the EXE.

Uninstalling keeps settings, held items and recovery records. Reinstall or run the standalone app under the same Windows account to access them. Reconnect any original drives before opening **Holding area**.

RokeDesk stores preferences and recovery records under `%LOCALAPPDATA%\RokeDesk`. Records include original file paths. Held items stay in its `Holding` folder or in a hidden folder starting with `.rokedesk-` on the original drive. Keep those folders and the `Records` directory intact while you have items on hold.

## Help

For private help, email [contact@rokesojo.com](mailto:contact@rokesojo.com). For a [public bug report](https://github.com/RokeSojo/RokeDesk/issues/new), include your Windows version, RokeDesk version and steps to reproduce the issue. Remove personal names, file paths and private screenshots.
