# RokeDesk privacy

RokeDesk v1.1.3 is a Windows desktop app by RokeSojo. The app scans locally. It has no account, ads, analytics service or network upload. RokeSojo does not receive your drive usage, file names, game library or scan results.

## What the app reads

* Storage views read local volume information, file paths, sizes, timestamps and file attributes. RokeDesk checks installed app registrations, running process names and names of shortcuts in Windows Recent to help identify items to protect.
* Quick clean checks AppData and known cache locations. If you select a drive, it reads file and folder metadata across that volume. Folder contents uses the selected path and file dates from the current scan. Cleanup suggestions and the reasons for skipping a file stay local.
* Games reads supported launcher records and local installation folders. Performance reads memory use and power settings. Optional Game mode periodically compares the foreground program's path with detected game locations while RokeDesk is running.
* Search reads text from your clipboard only if you paste into the search box.

## What stays on your PC

Settings, the paths you mark to keep and recovery records are stored in `%LOCALAPPDATA%\RokeDesk`. Choosing Folder growth saves one local record per scanned volume with a scan time, available free space, hashed folder identifiers and size totals. The next completed scan replaces that record. Removing its `activity-*.txt` file while RokeDesk is closed resets the comparison.

AppData saves hashed folder identifiers in `app-matches.txt` for folders previously matched to registered apps. Deleting that file with RokeDesk closed resets this history. Recent file lists, searches and scan reports are held in memory. An optional administrator inspection reads metadata without writing a snapshot or changing permissions.

When you choose an uninstall option, RokeDesk opens the relevant Windows tool or Steam. These tools operate under their own privacy policies.

Files you move to the holding area stay on their original drive. Local recovery records include the original location so you can restore each item. RokeDesk keeps these files until you restore them or confirm permanent deletion. Uninstalling the app leaves these files and records in place. See [uninstall and recovery](GUIDE.md#uninstall-and-recovery) before removing any app data.

You can turn off Game mode and tray operation or quit from the tray. Game mode does not start with Windows. A folder you add manually in Games is remembered only for that session.

## Contact

Email [contact@rokesojo.com](mailto:contact@rokesojo.com) with questions or requests about support correspondence. We receive the address and information you choose to send us and use them to respond. Keep personal paths and screenshots out of public GitHub issues. GitHub, your email provider and Microsoft services handle data under their own privacy policies.
