# Why?

The old versions, especially Rundown 1 to 5 are still worth playing even after the `ALT://` release in the newest game version as that's how the levels were originally designed.  
The newer `ALT://` versions differ in level generation as well as game feel, balance and graphics (which does not mean the old ones looked bad but different!)

# How?

There are a few methods of obtaining the old files:

* [Using the Steam Console from within the Steam client](#using-the-steam-console-to-download-old-versions)
* [Using DepotDownloader](#using-depotdownloader-to-download-old-versions)

# Things to keep in mind

* Starting an old version vanilla / without the mod **is going to reset your game settings** (keybinds, FOV, graphics settings, etc)! You'll have to redo those every time you switch versions.
* On some versions (notable Rundown 6) you are not going to be able to save your expedition progress resulting in you not being able to play anything other than A1 unless you already have it unlocked (circumventable by either playing with someone who has them unlocked or by using the mod with local progression)
* Playing on old versions of the game means dealing with bugs that have been fixed in newer ones.
* Old game versions take up a bunch of extra storage space as well, approximately 10 to 12 GB per version.

---

# Using the Steam console to download old versions

Press `Windows Key + R` to open up the 'Run' dialog and type `steam://open/console/` into it and hit enter.  
(Alternatively you may also just copy and paste the above text into your browser URL bar instead.)

You should now be able to see the Steam `Console` tab in your Steam client.

Now to download the old versions you want to enter the following into the text field at the bottom:  
`download_depot 493520 493521 <manifest>`

> [!IMPORTANT]  
> The parameter `<manifest>` has to be replaced with a numeric value representing the version you want to download.  
> The required values for each of the Major/Final versions can be found here: [Game Revision Index](https://github.com/AuriRex/GTFO_TheArchive/wiki/Game-Revision-Index#major-final-versions)  

* `493520` is GTFOs 'AppID'
* `493521` is the main game content 'DepotID'

After a few seconds the console is going to print something like this:  
> `Downloading depot 493521 (XXXXX files, YYYY MB) ...`

Steam is now downloading your old game files, this might take a while (depending on your internet speed).  
GTFOs game files (compressed) are around 6 to 8 GB large if you want to estimate based on your other downloads.

After some time, the following message is going to appear in the console:  
> `Depot download complete : "C:\Program Files (x86)\Steam\steamapps\content\app_493520\depot_493521" (manifest <manifest>)`

This means your download has finished, copy the path and paste it into your file explorer.  
You should now see the main game executable and some other files and folders.  
Make sure to move this `depot_493521` folder to somewhere else and rename it to something more descriptive like `GTFO_R1` or `GTFO_Rundown_1` for example.

[Next steps](#what-next---adding-the-games-to-steam-for-ease-of-use)

---

# Using DepotDownloader to download old versions

DepotDownloader is a third-party open-source tool that enables users to download files directly from Steams download servers.

> [!WARNING]  
> ⚠️ **A Steam account that owns GTFO is required!** ⚠️


### What you need
* [DepotDownloader GitHub](https://github.com/SteamRE/DepotDownloader/releases/latest/)  
(Download the `DepotDownloader-windows-x64.zip` from the `Assets` section)

### 1. DepotDownloader

Download DepotDownloader and extract the contents of the zip archive into a folder of your choosing.  
This folder should now have a file called `DepotDownloader.exe` in it. (or just `DepotDownloader` if known file extensions are hidden.)

Next, with the folder open, hold down the `Shift`-key and `Right-Click` anywhere on the empty space inside of the explorer window.  
Select the option `Open PowerShell window here` in the dropdown menu.

![image](https://user-images.githubusercontent.com/37329066/205494241-a3df4675-e51e-4fb0-b708-e1a34b628ad0.png)

A terminal / PowerShell window is going to open up, this is where you're going to interact with DepotDownloader.

Using the command `./DepotDownloader.exe -app 493520 -depot 493521 -manifest <manifest> -username <username>` you're able to download old versions of the game.  

> [!IMPORTANT]  
> The parameter `<manifest>` has to be replaced with a numeric value representing the version you want to download.  
> The required values for each of the Major/Final versions can be found here: [Game Revision Index](https://github.com/AuriRex/GTFO_TheArchive/wiki/Game-Revision-Index#major-final-versions)  

> [!IMPORTANT]  
> The parameter `<username>` has to be replaced with your **Steam login name**. (do not include the brackets `<>`!)

You can paste into the PowerShell window by Right-Clicking anywhere inside of it.  
(**The command in the screenshot below is just an example, it won't work because no correct manifest or username is provided!**)

![image](https://user-images.githubusercontent.com/37329066/205496661-103d983b-28f0-4660-a450-7723bf458690.png)

### 3. Example Commands

(make sure to replace `<username>` with your Steam login name!)

| Rundown | Command |
| --- | --- |
| Rundown 1 | `./DepotDownloader.exe -app 493520 -depot 493521 -manifest 8000105074755596729 -username <username>` |
| Rundown 2 | `./DepotDownloader.exe -app 493520 -depot 493521 -manifest 2523183852652622954 -username <username>` |
| Rundown 3 | `./DepotDownloader.exe -app 493520 -depot 493521 -manifest 1993854016152145129 -username <username>` |
| Rundown 4 | `./DepotDownloader.exe -app 493520 -depot 493521 -manifest 5535390394874274724 -username <username>` |
| Rundown 5 | `./DepotDownloader.exe -app 493520 -depot 493521 -manifest 2154682358008197814 -username <username>` |
| Rundown 6 | `./DepotDownloader.exe -app 493520 -depot 493521 -manifest 153362338452262990 -username <username>` |
| Rundown 7 | `./DepotDownloader.exe -app 493520 -depot 493521 -manifest 6555445734028097517 -username <username>` |

### 4. Starting the download

Enter the command into the PowerShell window and press Enter on your keyboard.  
It's going to ask you for your steam password and after that for your Two-Factor authenticator code.  
After providing both of these it's going to start downloading the old files.

### 5. Moving the downloaded files

The files are downloaded into a new folder, next to the DepotDownloader executable, called `depots`, specifically `depots/493521/<numbers>/` (where `<numbers>` is some id that we do not have to worry about).  
Inside of that `<numbers>` folder is the `GTFO.exe` game executable and a few other game related files and folders.  
I'd recommend moving this `<numbers>` folder somewhere easy to maintain (For example: Into the `steamapps/common/` folder next to up-to-date GTFO or on a folder directly on the root of one of your drives `C:/GTFO_OldVersions/` or similar).  
Remember to also rename the folder to something more descriptive like `GTFO_R1` or `GTFO_Rundown_1` for example.

![image](https://user-images.githubusercontent.com/37329066/204091475-03e010e7-4d4d-4690-9c36-50df98d50124.png)

# What next? - Adding the games to Steam for ease of use

Consider adding the old game versions as separate games in steam.  
This makes it easy to find and launch those versions from within your Steam Library.  
⛓️ [[How to add old versions as separate games in Steam]]