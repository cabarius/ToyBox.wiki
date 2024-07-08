# Table of contents

- [The Game Won't Load to the Main Menu](#the-game-wont-load-to-the-main-menu)
- [The Game Won't Load my Save File](#the-game-wont-load-my-save-file)

# The Game Won't Load to the Main Menu

Steps to figure out why your game won't load to the main menu

## Wrath Instructions
<details open><summary>Click Here!</summary>

1. Did a new update come out? 
    * It's possible the update broke some of the mods you are using. _**Please be patient**_, and keep an eye on yours to look for updates
2. Check the versions of the mods you have installed. If they are for an older version of the game (or newer version for those on previous patches), they could easily stop your game from loading.
3. Verify your game files. It helps sometimes
4. Check your UMM installation, and see if it needs to be reinstalled or updated
5. Look at your game logs to see what mod is stopping you from loading your game
    * Your logs are located in the following folder `%UserProfile%\AppData\LocalLow\Owlcat Games\Pathfinder Wrath of the Righteous\` and you are looking for `GameLogFull.txt` and `Player.log`
![2023-03-28 16_36_52-Pathfinder Wrath Of The Righteous](https://user-images.githubusercontent.com/91767316/228361733-9c3ef93a-7859-49f8-a789-8022123e4316.png)
![2023-03-28 16_37_39-](https://user-images.githubusercontent.com/91767316/228361735-7b6cf4e8-0115-45e1-99c3-de3b41a9ba81.png)
![2023-03-28 16_40_28-Pathfinder Wrath Of The Righteous](https://user-images.githubusercontent.com/91767316/228361736-2b6fda4c-08f3-4f3c-baaf-1e5bbab3405c.png)
    * Within your logs, you'll want to scroll to the bottom, and then start scrolling up to the first error block you find. ([Notepad++](https://notepad-plus-plus.org/) is easier then regular Notepad for doing this). You can identify what mod is causing the issue by looking for something like this (If the image isn't legible, please right click it and click "view image" for increased size)
![error-mod](https://user-images.githubusercontent.com/91767316/228366244-484a9442-5c04-4158-971a-cea338e256ab.png)
    * Find an update / wait for an update / remove the mod, and then try loading again. You may have to repeat this step several times.

</details>

## Rogue Trader Instructions
<details open><summary>Click Here!</summary>

1. Did a new update come out? 
    * It's possible the update broke some of the mods you are using. _**Please be patient**_, and keep an eye on yours to look for updates
2. Check the versions of the mods you have installed. If they are for an older version of the game (or newer version for those on previous patches), they could easily stop your game from loading.
3. Verify your game files. It helps sometimes
4. Look at your game logs to see what mod is stopping you from loading your game
    * Your logs are located in the following folder `%UserProfile%\AppData\LocalLow\Owlcat Games\Warhammer 40000 Rogue Trader\` and you are looking for `GameLogFull.txt` and `Player.log`  (Screenshots will be updated eventually)
![2023-03-28 16_36_52-Pathfinder Wrath Of The Righteous](https://user-images.githubusercontent.com/91767316/228361733-9c3ef93a-7859-49f8-a789-8022123e4316.png)
![2023-03-28 16_37_39-](https://user-images.githubusercontent.com/91767316/228361735-7b6cf4e8-0115-45e1-99c3-de3b41a9ba81.png)
![2023-03-28 16_40_28-Pathfinder Wrath Of The Righteous](https://user-images.githubusercontent.com/91767316/228361736-2b6fda4c-08f3-4f3c-baaf-1e5bbab3405c.png)
    * Within your logs, you'll want to scroll to the bottom, and then start scrolling up to the first error block you find. ([Notepad++](https://notepad-plus-plus.org/) is easier then regular Notepad for doing this). You can identify what mod is causing the issue by looking for something like this (If the image isn't legible, please right click it and click "view image" for increased size)
![error-mod](https://user-images.githubusercontent.com/91767316/228366244-484a9442-5c04-4158-971a-cea338e256ab.png)
    * Find an update / wait for an update / remove the mod, and then try loading again. You may have to repeat this step several times.

</details>

# The Game Won't Load my Save File
1. Follow the instructions above
2. When looking at your logs, if the error says it can't find a GUID, that likely means you are missing a mod that created a save dependency. 
    * (If the image isn't legible, please right click it and click "view image" for increased size)
![error-guid](https://user-images.githubusercontent.com/91767316/228366287-70a9c9dd-7a5b-453e-9d04-2912c3da6082.png)
    * WRATH ONLY   We have a [list of known blueprint GUIDs here](https://raw.githubusercontent.com/alterasc/alterasc.github.io/main/all_blueprints.txt), where you can use `CTRL + F` to search for the GUID. Be advised, not all mods are included on this list



