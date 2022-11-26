# The Problem

If one was to download an old version of GTFO and just launch the game by opening the GTFO.exe executable, the game wouldn't be playable.
You'd be stuck at the initial loading screen because the game isn't able to connect to Steam.

The usual way to resolve this problem was to have all the old versions in the `steamapps/common/` folder next to the default `GTFO` folder and whenever you'd want to play one of those you would just rename the current GTFO install folder to something else and then rename one of the old versions folders to `GTFO` instead.  
This makes Steam think that the game is up to date but upon launching it's gonna start an old version instead, however this can lead to a bunch of nasty issues, most notably *your old game files corrupting because of a new game update release*.  
It's also rather cumbersome to have to rename folders every time that you want to launch the old builds.

# The Solution

Add the old builds as 'Non-Steam Game's.

By adding them like this you'll have them available in steam and are ready to go with a single button press.

## 1 - Preparation

Decide where you want to store your old versions.  
This can be in `steamapps/common/` or **any other folder on your PC**.  
Once decided on where you want to put the game files, take one version at a time, place it in your designated folder and rename it to something that makes sense:  
Something like `GTFO_Rundown_1` / `GTFO_R1` or similar. This is just so you know which folder is for which game version.

![image](https://user-images.githubusercontent.com/37329066/204091475-03e010e7-4d4d-4690-9c36-50df98d50124.png)

## 2 - steam_appid.txt

By adding a file called `steam_appid.txt`, containing the app id of GTFO `493520`, into the root folder of all the old versions (right next to GTFO.exe) we're gonna be able to tell Steam that the game that's launching is actually GTFO.  
This allows us to have the game stored in a location that is not `steamapps/common/GTFO/` which also means that an update to the game can't break it.

You can either create the file yourself (match the spelling), open it and type/copy `493520` into the file and save, or download it here: [steam_appid.txt](https://github.com/AuriRex/GTFO_TheArchive/files/10096356/steam_appid.txt)  
Make sure to copy the file next to all your GTFO.exe files / into every folder from step 1.

![image](https://user-images.githubusercontent.com/37329066/204092103-b3f58652-331b-4e5c-95ac-058200ca5f3e.png)

