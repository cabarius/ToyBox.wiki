# Table of contents
<details open><summary>Click here to open/close section!</summary>

- [Why is my character level 0?](#why-is-my-character-level-0)
- [Why is <companion> considered the main character all of a sudden?](#why-is-companion-considered-the-main-character-all-of-a-sudden)
- [Can I teleport to the skeleton merchant with Toybox?](#can-i-teleport-to-the-skeleton-merchant-with-toybox)
- [Where are these Log files I'm being asked for?](#where-are-these-log-files-im-being-asked-for)
- [How do I add a feat or ability to a character](#how-do-i-add-a-featability-to-a-character)
- [How do I remove a feat or ability to a character?](#how-do-i-remove-a-featability-to-a-character)
- [Something went wrong in the story, and I want to use Toybox to fix it](#something-went-wrong-in-the-story-and-i-want-to-use-toybox-to-fix-it)
- [I forgot to do something in the story, and I want to use Toybox to fix it](#i-forgot-to-do-something-in-the-story-and-i-want-to-use-toybox-to-fix-it)
- [How to I change portraits with Toybox](#how-do-i-use-toybox-to-change-portraits)
- [Updating Toybox from below 1.5.2](#updating-toybox-from-before-version-152)
- [Does Toybox let you change appearances/models/something visual](#does-toybox-let-you-change-appearancesmodelssomething-visual)
- [How do I advance my origin to rank 2? (RT)](#how-do-i-advance-my-origin-to-rank-2-rt)
- [Can Toybox remove the party size limit?](#can-toybox-remove-the-party-size-limit)
- [How do I add items to my inventory](#how-do-i-add-items-to-my-inventory)

</details>

### Why is my character level 0? 
<details open><summary>Click here to open/close section!</summary>

You have all your character's classes marked as gestalt. To fix this, turn off the `Gestalt` flag for your primary class
![Party Tab Gestlat](https://user-images.githubusercontent.com/91767316/227404188-db0f2ff2-8431-4e8e-8c2b-e17a96031273.png)

You might need to proceed to the [next FAQ](#why-is-companion-considered-the-main-character-all-of-a-sudden) if you've had this issue

</details>

### Why is one of the companions considered the main character all of a sudden?
<details open><summary>Click here to open/close section!</summary>

You had the "[Why is my character level 0?](#why-is-my-character-level-0)" issue (see the FAQ above this one if you haven't already), and then leveled the character without fixing it. Follow the advice for that issue, and then click the "Fix Incorrect Main Character" button in the first tab, with both your Knight Commander and the affected companion in your party.

![Fix Incorrect Main Character](https://user-images.githubusercontent.com/91767316/228370418-9a82aed9-81d2-4343-a308-ca48137fc004.png)

</details>

### Can I teleport to the skeleton merchant with Toybox?
<details open><summary>Click here to open/close section!</summary>

1. Go to the `Search n Pick` tab
2. Search for "Trader_Desert", "Trader_Karelia", or "Trader_Winder"
3. Click the `Teleport` button next to those areas

</details>

### Where are these Log files I'm being asked for?
<details open><summary>Click here to open/close section!</summary>

Your logs are located in the game folder (path is provided below) and you are looking for (Wrath of the Righteous) `GameLogFull.txt` and `Player.log`, or for (Rogue Trader) `GameLogFull.txt` 
* Wrath: `%UserProfile%\AppData\LocalLow\Owlcat Games\Pathfinder Wrath of the Righteous\` (Mac users, in `~/Library/Logs/Owlcat Games/Pathfinder Wrath Of The Righteous/`)
* Rogue Trader: `%UserProfile%\AppData\LocalLow\Owlcat Games\Warhammer 40000 Rogue Trader\` (Mac users, in `~/Library/Logs/Owlcat Games/Warhammer 40000 Rogue Trader/`)
![2023-03-28 16_36_52-Pathfinder Wrath Of The Righteous](https://user-images.githubusercontent.com/91767316/228361733-9c3ef93a-7859-49f8-a789-8022123e4316.png)
![2023-03-28 16_37_39-](https://user-images.githubusercontent.com/91767316/228361735-7b6cf4e8-0115-45e1-99c3-de3b41a9ba81.png)
![2023-03-28 16_40_28-Pathfinder Wrath Of The Righteous](https://user-images.githubusercontent.com/91767316/228361736-2b6fda4c-08f3-4f3c-baaf-1e5bbab3405c.png)

</details>

### How do I add a feat/ability to a character?
<details open><summary>Click here to open/close section!</summary>

1. Go to the `Party` tab, and select the `Features` subtab for the character you want to add a feat/ability to
![Party Tab - Features](https://github.com/cabarius/ToyBox/assets/91767316/db4034af-997b-4817-8b39-795adc4b6da1)
2. Select the `Show All` option, and wait for blueprints to load
![Party Tab - Features - Show All](https://github.com/cabarius/ToyBox/assets/91767316/78a4d90b-bb8f-4fd9-ac6b-9615e9ad46ee)
3. Search for the feature/ability you want, and then click the `Add` button next to it
![Party Tab - Features - Add](https://github.com/cabarius/ToyBox/assets/91767316/f8c926f1-dabe-45fc-b7cc-f3b9d798614a)

</details>

### How do I remove a feat/ability to a character?
<details open><summary>Click here to open/close section!</summary>

1. Go to the `Party` tab, and select the `Features` subtab for the character you want to remove a feat/ability from
![Party Tab - Features](https://github.com/cabarius/ToyBox/assets/91767316/db4034af-997b-4817-8b39-795adc4b6da1)
2. Search for the feature/ability you want, and then click the `Remove` button next to it
![Party Tab - Features - Remove](https://github.com/cabarius/ToyBox/assets/91767316/4d887bfc-4ea5-41bc-8772-9956611fbca6)

</details>

### Something went wrong in the story, and I want to use Toybox to fix it
See the following question 

### I forgot to do something in the story, and I want to use Toybox to fix it
<details open><summary>Click here to open/close section!</summary>

CD's answer:
 * Changing story events requires editing etudes/flags. We have a list of [Known Solutions for WotR here](https://github.com/cabarius/ToyBox/wiki/Known-Etude-Solutions-(Wotr))/[Known Solutions for Rogue Trader here](https://github.com/cabarius/ToyBox/wiki/Known-Etude-Solutions-%28Rogue-Trader%29), but if what you want done isn't listed, you will likely have to narrow things down and try things on your own. Changing things in the story is more of an art, and there's no way for us to know how to fix/change everything.

ADDB's answer:

_**Guide: I forgot to xxx and don't want to play everything again. Can I use ToyBox to fix that?**_
* It's quite likely that you can use ToyBox to do that. The challenge lies in pinpointing the precise changes you need to make in order to fix the issue. 
* In most cases, this will involve starting, unstarting, or completing Etudes, altering flag counters, and adjusting quest states—all tasks that can be easily accomplished with ToyBox. While some situations have known solutions (refer to the ToyBox FAQ Etude Solutions), you'll generally need to investigate on your own to determine the necessary edits.
* How to find out what needs to be edited:
* If you simply missed a conversation with a character, the problem can usually be resolved without too much difficulty. Follow these steps:
  * Load a save from before the missed interaction.
  * Activate `Preview Dialog Results` in ToyBox's `Bag of Tricks` tab. This will provide hints about the outcomes of each dialog choice.
  * Engage the character in conversation and take note of what the dialog does (e.g., "Etude Started: My_WonderfulEtude", "Quest Started", etc.).
  * After completing the missed dialog and recording the steps, load the save where you initially forgot the interaction.
  * Use the ToyBox `EtudeEditor`, `Quests`, and `Search 'n Pick` tabs to manually apply the changes the dialog would have made.
While this guide focuses on a specific situation (missing a conversation), it covers the majority of cases, as most game flags and states are modified during dialogs. If you're having trouble identifying what needs to be edited—particularly in scenarios that deviate from the one described here—Someone in the ⁠mod-user-general on the official Owlcat Discord might help you if you ask for help.
Every save (meaning the `.zks` archive) contains a history file which also tracks Etude changes. You might be able to use that to pin down the necessary changes. I haven't tried that method myself, so I can't say how that method compares to the one described above.

</details>

### How do I use Toybox to change portraits?
<details open><summary>Click here to open/close section!</summary>

1. If using custom portraits, put them in the portrait directory of your game
2. (RT only) Have the `Apply Bug Fixes` option toggled on
  * ![image](https://github.com/cabarius/ToyBox/assets/91767316/d8982716-015d-49b0-8c27-19ec294589ec)

3. Go to the `Party` tab, select the character's `Stats` subtab, and enter the portrait ID of the new portrait. If you don't know it, click the arrow next to `List found Portraits`
  * ![image](https://github.com/cabarius/ToyBox/assets/91767316/e42e7915-10f1-4474-8f4b-dd489b827f41)

4. Click the `Change Portrait` button
5. Save and reload your save so that all the images change correctly

</details>

### Updating Toybox from before version 1.5.2
<details open><summary>Click here to open/close section!</summary>

Toybox changed it's name so it is technically 2 separate mods in UMM, so you updated correctly. Run the game once with both installed, so the settings transfer over, and then close the game and uninstall the one complaining about an update

Bug Dragon on Discord if you need screenshots, because I haven't gotten around to doing them yet 

</details>

### Does Toybox let you change appearances/models/something visual
Or, will you consider adding that as feature?
<details open><summary>Click here to open/close section!</summary>

No
![Untitled](https://github.com/cabarius/ToyBox/assets/91767316/645e01ed-610a-4b65-b92d-73af9be94b6b)

</details>

### How do I advance my origin to rank 2? (RT)
<details open><summary>Click here to open/close section!</summary>

You don't, use the `Party` tab -> `Stats` subsection to make changes to your stats
![Untitled](https://github.com/cabarius/ToyBox/assets/91767316/645e01ed-610a-4b65-b92d-73af9be94b6b)

</details>

### Can Toybox remove the party size limit?
<details open><summary>Click here to open/close section!</summary>

While there is no option to remove the limit, you can surpass the limit by going to the `Party` tab -> `Remote` subtab, and clicking the `Add` button next to the companions you want to add past the limit.

</details>

### How do I add items to my inventory?
<details open><summary>Click here to open/close section!</summary>

Go to the `Search n Pick` tab, wait for blueprints to load, type in the name of the item in the middle search bar, and then click the `Add` button next to it. 
<images to be added when I have time> 

</details>