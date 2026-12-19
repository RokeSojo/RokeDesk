# Using RokeDesk

[Get the Windows installer](https://github.com/RokeSojo/RokeDesk/releases/latest/download/RokeDesk-Setup-x64.msi) or [run the standalone app](https://github.com/RokeSojo/RokeDesk/releases/latest/download/RokeDesk.exe). Both versions use the same local settings and holding area. The screenshots here use sample drives and files.

## Check your download

RokeDesk v1.0 has no digital signature. Windows may warn that the publisher is unknown. A matching SHA-256 checksum tells you the file matches this release. It cannot verify the publisher's identity.

Open PowerShell in the folder containing your download. Run the command for the file you chose.

~~~powershell
Get-FileHash .\RokeDesk-Setup-x64.msi -Algorithm SHA256
~~~

~~~powershell
Get-FileHash .\RokeDesk.exe -Algorithm SHA256
~~~

Compare the full hash with [SHA256SUMS.txt](https://github.com/RokeSojo/RokeDesk/releases/download/v1.0/SHA256SUMS.txt) for v1.0. If the values differ or Windows blocks the app, stop and [contact RokeSojo](mailto:contact@rokesojo.com). Leave Windows security protections enabled.

## Your first scan

1. In **Overview**, select **Set a space goal**. Choose a drive and the amount you want to free, then select **Find suggestions**.
2. Select a row to read the reason for the suggestion. **Show in Explorer** opens the location. Use **Always keep** for anything you want excluded from cleanup.
3. Check only the items you recognize. Choose **Review move**, check each path and confirm the move to **Holding area**.
4. Try the apps you normally use. If something is missing, restore the item. Delete held items only when you're sure you no longer need them.

![Choosing a 10 GB goal on the Windows drive](images/goal.png)

## Why a file comes up

Smart review considers large files of at least 100 MB and possible AppData leftovers of at least 1 MB. It looks for at least 90 days without changes, checks names against Windows Recent and skips locations marked to keep. Choose **All types** to see alternatives.

![Three unselected suggestions for a 10 GB goal](images/suggestions.png)

Windows does not record every file you use. A portable program may also be missing from the installed apps list. Open a row to check the location and the reason it appeared. Leave anything unfamiliar in place.

![A sample installer with its last change date and the option to always keep it](images/details.png)

## How to get space back

**Large files, Smart review and AppData** move your selections to the holding area on the same drive. Moving a folder can affect app settings or game saves. Keep a separate backup of important files.

In **Holding area**, select the items and choose **Restore** to put them back. If another file or folder now uses the original path, RokeDesk leaves it alone. Check both copies before deciding what to keep. To reclaim space, review the held items and confirm **Delete forever**. This is permanent.

**Quick clean** has a separate workflow. Close the affected apps, open a row to check individual files and choose **Review cleanup**. Temporary files must be at least seven days old. Confirmed deletion skips the holding area and Recycle Bin. Games may stutter while rebuilding shader caches.

## Settings and performance

Choose **Settings** to switch between Glass, Graphite, Midnight, Pine, Ember, Light, Linen and Ice. The optional tray mode stops scans when you close the window. Right-click the tray icon to quit.

![RokeDesk theme picker and optional tray setting](images/themes.png)

Open **Performance** to check memory use, review startup apps or open Windows drive optimization. Power plans depend on your PC. High performance can increase heat and power use.

## Uninstall and recovery

If you have files on hold, restore the ones you want first. Quit the tray app if it's running. In Windows **Settings**, open **Apps**, find **RokeDesk** and choose **Uninstall**. If you use the standalone version, close it and remove the EXE.

Uninstalling keeps settings, held items and recovery records. Reinstall or run the standalone app under the same Windows account to access them. Reconnect any original drives before opening **Holding area**.

RokeDesk stores preferences and recovery records under `%LOCALAPPDATA%\RokeDesk`. Records include original file paths. Held items stay in its `Holding` folder or in a hidden folder starting with `.rokedesk-` on the original drive. Keep those folders and the `Records` directory intact while you have items on hold.

## Help

For private help, email [contact@rokesojo.com](mailto:contact@rokesojo.com). For a [public bug report](https://github.com/RokeSojo/RokeDesk/issues/new), include your Windows version, RokeDesk version and steps to reproduce the issue. Remove personal names, file paths and private screenshots.
