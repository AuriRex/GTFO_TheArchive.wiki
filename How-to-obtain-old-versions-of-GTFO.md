# Why?

The old versions, especially Rundown 1 to 5 are still worth playing even after the `ALT://` release in the newest game version as that's how the levels were originally designed.  
The newer `ALT://` versions differ in level generation as well as game feel, balance and graphics (which does not mean the old ones looked bad but different!)

# How?

There are a few methods of obtaining the old files:

* [Using the console in the Steam client](#using-the-steam-console-to-download-old-versions)
* [Using DepotDownloader](#using-depotdownloader-to-download-old-versions)
* [Downloading files hosted by others online (not recommended)](#downloading-user-uploaded-game-files-not-recommended)

# Things to keep in mind

* Starting an old version vanilla / without the mod **is going to reset your game settings** (keybinds, FOV, graphics settings, etc)! You'll have to redo those every time you switch versions.
* On some versions (notable Rundown 6) you are not going to be able to save your expedition progress resulting in you not being able to play anything other than A1 unless you already have it unlocked (circumventable by either playing with someone who has them unlocked or by using the mod with local progression)
* Playing on old versions of the game means dealing with bugs that have been fixed in newer ones.
* Old game versions take up a bunch of extra storage space as well, approximately 10 to 12 GB per version.

---

## Using the Steam console to download old versions

todo

`steam://open/console/`

---

## Using DepotDownloader to download old versions

DepotDownloader is a third-party open-source tool that enables users to download files directly from Steams download servers.

⚠️ **A Steam account that owns GTFO is required!** ⚠️

### First time setup (do once)
#### What you need
* [.Net 6 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/6.0)  
Pick the `Windows Installer x64` from the `.Net Runtime` section
* [DepotDownloader GitHub](https://github.com/SteamRE/DepotDownloader/releases/latest/)  
(Download the `.zip` from the `Assets` section)

#### 1. .Net 6 Runtime
First make sure the .Net 6 Runtime is installed on your system.  
Download the Windows installer from the `.Net Runtime 6.x.x` section and run it.

![image](https://user-images.githubusercontent.com/37329066/205494562-7e85fb6f-ed9a-45e2-be14-b6452bb627c4.png)

Go through the setup wizard and install the `.Net 6 Runtime`.  
Once the installer is finished or if it says that it's already installed go to the next step.

#### 2. DepotDownloader

Download DepotDownloader and extract the contents of the zip archive into a folder of your choosing.  
This folder should now have a bunch of files inside of it including `DepotDownloader.dll` and `DepotDownloader.exe` (or just `DepotDownloader` if known file extensions are hidden.)

Next, with the folder open, hold down the `Shift`-key and `Right-Click` anywhere on the empty space inside of the explorer window.  
Select the option `Open PowerShell window here` in the dropdown menu.

![image](https://user-images.githubusercontent.com/37329066/205494241-a3df4675-e51e-4fb0-b708-e1a34b628ad0.png)

A blue PowerShell window is going to open up, this is where you're going to interact with DepotDownloader.

Using the command `./DepotDownloader.exe -app 493520 -depot 493521 -manifest <manifest> -username <username>` you're able to download old versions of the game.  
⚠️ The parameter `<manifest>` has to be replaced with a numeric value representing the version you want to download.  
The required values for each of the Major/Final versions can be found here: [Game Revision Index](https://github.com/AuriRex/GTFO_TheArchive/wiki/Game-Revision-Index#major-final-versions)  
⚠️ The parameter `<username>` has to be replaced with your **Steam login name**. (do not include the brackets `<>`!)

You can paste into the PowerShell window by Right-Clicking anywhere inside of it.  
(**The command in the screenshot below is just an example, it won't work because no correct manifest or username is provided!**)

![image](https://user-images.githubusercontent.com/37329066/205496661-103d983b-28f0-4660-a450-7723bf458690.png)

#### 3. Example Commands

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

#### 4. Starting the download

Enter the command into the PowerShell window and press Enter on your keyboard.  
It's going to ask you for your steam password and after that for your Two-Factor authenticator code.  
After providing both of these it's going to start downloading the old files.

#### 5. Moving the downloaded files

The files are downloaded into a new folder, next to the DepotDownloader executable, called `depots`, specifically `depots/493521/<numbers>/` (where `<numbers>` is some id that we do not have to worry about).  
Inside of that `<numbers>` folder is the `GTFO.exe` game executable and a few other game related files and folders.  
I'd recommend moving this `<numbers>` folder somewhere easy to maintain (For example: Into the `steamapps/common/` folder next to up-to-date GTFO or on a folder directly on the root of one of your drives `C:/GTFO_OldVersions/` or similar).  
Remember to also rename the folder to something more descriptive like `GTFO_R1` or `GTFO_Rundown_1` for example.

![image](https://user-images.githubusercontent.com/37329066/204091475-03e010e7-4d4d-4690-9c36-50df98d50124.png)

Continue to [next steps](#what-next---adding-the-games-to-steam-for-ease-of-use)

---

## Downloading user uploaded game files (not recommended)

This might be the most straightforward and convenient method of obtaining old files **HOWEVER** you are putting yourself at risk of downloading modified files that **MAY** contain malware or a virus.  
I am not aware of any such malicious version floating around however this is a point worth considering.

I also can't provide links as this is at best a legal gray area and at worst piracy, so you're on your own.

# What next? - Adding the games to Steam for ease of use

Consider adding the old game versions as separate games in steam.  
This makes it easy to find and launch those versions from within your Steam Library.  
⛓️ [[How to add old versions as separate games in Steam]]