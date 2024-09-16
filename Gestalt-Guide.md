# Table of contents

- [Guide To Multiple Classes Per Level Up (Gestalt Characters)](#guide-to-multiple-classes-per-level-up-gestalt-characters)
  - [Concepts](#concepts)
    - [What is this ***Gestalt*** that everyone is talking about??](#what-is-this-gestalt-that-everyone-is-talking-about)
    - [ToyBox Implementation](#toybox-implementation)
    - [Why does ToyBox separate out the Gestalt Flag and Multiclass Selection?](#why-does-toybox-separate-out-the-gestalt-flag-and-multiclass-selection)
  - [Gestalting Your Main Character (Knight Commander)](#gestalting-your-main-character-knight-commander)
  - [Gestalting Your Companions](#gestalting-your-companions)
    - [Gestalting A Companion Using Respec](#gestalting-a-companion-using-respec)
    - [Gestalt Existing Companion](#gestalt-a-companion-with-toybox-only)
  - [Gestalting an Animal Companion](#gestalting-an-animal-companion)

# Guide To Multiple Classes Per Level Up (Gestalt Characters)

## Concepts

### What is this ***Gestalt*** that everyone is talking about?? 
Gestalt is an enhancement to Pathfinder multiclassing where instead of taking different classes sequentially, you can take more than one class as part of a single level up.

### ToyBox Implementation

If you open up `Level Up` tab in Toybox and scroll to the bottom, you will see options to pick a class that you can level up along with your chosen class and the gestalt flag .

<details open> <summary>Click to show/hide an example!</summary>
Here in this example, the Druid class is selected. When you level up, and you choose a class besides Druid, you will gain a level in the chosen class and gain a level in Druid.

![image](https://user-images.githubusercontent.com/331144/228397053-472e69ef-7010-4a3f-b84e-8da722f6d96f.png)

</details>

### Why does ToyBox separate out the Gestalt Flag and Multiclass Selection?
Take a look at this example. Here, we have Lann in the `Party Editor`. You'll see that he is Level 11 and has 3 normal classes. Normally, this would make him level 33, but two of the classes are marked **gestalt**, which means those classes don't count as part of Lann's level. You can think of them as being folded into his primary class. 
<details open><summary>Click to show/hide image!</summary>

![image](https://user-images.githubusercontent.com/331144/228399380-967a41dd-66b7-4445-8106-f9b6bf6e7584.png)

</details>

You can check **gestalt** for a class on any existing multiclass character, and it will fold that class into a gestalt multiclass that sits alongside your main progression. **NOTE**: checking **gestalt** will not automatically level up the gestalt class when you level up in your main progression. To do this click on the **Config** control marked here and select the class that you previously had marked gestalt
<details open><summary>Click to show/hide image!</summary>

![image](https://user-images.githubusercontent.com/331144/228398892-11289cdc-7f2c-434e-a5a7-648926d53d90.png)

</details>

## Gestalting Your Main Character (Knight Commander)

You have two paths to making a gestalt main character
#### 1 - Gestalt on Character Creation/Respec 
<details open><summary>Click to show/hide!</summary>

1. On the main menu, open your UMM (default keybind: `CTRL F10`), and go to the `Level Up` subtab, and scroll down to enable `Multiple Classes On Level-Up`
![Level Up Tab](https://user-images.githubusercontent.com/91767316/227396683-1609b279-5270-4ff9-893a-4ac9633ebd6f.png)
![Multiclass toggle](https://user-images.githubusercontent.com/91767316/227396692-cab22695-f073-4633-b6d4-e7174955dc96.png)
2. Go all the way through character creation like normal, until you name your character, and then name your character
*TODO: insert photo here*
3. Click on the `Classes` tab, and then mark the checkbox of the additional class(es) you want to multiclass in
![2023-03-23 20_28_21-Pathfinder Wrath Of The Righteous](https://user-images.githubusercontent.com/91767316/227399061-fe96fc70-d1b2-4a4a-b717-b827b9de7eab.png)
4. There should now be more options for you to select, so continue through character creation. 
5. After you gain control of your character, confirm that you have 2 classes
![Character Level matches](https://user-images.githubusercontent.com/91767316/228372894-b974a8cf-6c00-4b7b-b2f6-96c212bfcfb3.png)
6. Open your UMM, and go to the `Level Up` tab, scroll down to `Class Selection` and select your Knight Commander. Ensure the checkbox to the left of your multi-class(es) are checkmarked and that your main class is not checkmarked. Also ensure that the `Gestalt` flag next to each of your multi-class(es) are enabled
![Multiclass Config MC](https://user-images.githubusercontent.com/91767316/227400901-1624bbc3-e7d4-4464-bb7b-1e6e7aee2d61.png)
7. To make sure you encounter no issues leveling up pets go to 'Level Up' Tab and select 'Char Gen' under the multiclass menu and uncheck all classes 
![image](https://user-images.githubusercontent.com/331144/235413225-56aa6163-0965-4320-bd4d-e9758e3eedcf.png)
8. Pat yourself on the back, because you just finished setting up your Knight Commander as a Gestalt! 

</details>

#### 2 - Gestalt an Existing Character using Toybox only
<details open><summary>Click to show/hide!</summary>

1. Open your UMM (default keybind: `CTRL F10`), and go to the `Party` subtab, and next to your character, toggle `Multiple Classes On Level-Up`
![KC Multiclass Party Tab](https://user-images.githubusercontent.com/91767316/228375924-73b384d3-1fb0-4713-95cd-103df35b9817.png)
2. Give the character +1 level, then go through the level up process but with the class you want to gestalt in
![Add a level](https://user-images.githubusercontent.com/91767316/228375077-6883c991-4484-4596-b4a7-a9e44d20e0d2.png)
3. Enable your original class as "Gestalt", and then remove a level from your character, and level up the new class until you are caught up
![Primary Gestalt](https://user-images.githubusercontent.com/91767316/228376553-3b2474fc-d80c-4129-9c2e-2ffb508d2dc2.png)
4. Uncheck mark your original class as "Gestalt", and mark your new class as "Gestalt"
5. Click on the Config section, next to the `Multiple Classes On Level-Up`, and then mark the checkbox of the additional class(es) you want to multiclass in
![Multiclass Config Party Tab](https://user-images.githubusercontent.com/91767316/228375512-ace3490f-516e-46e9-9126-4fca5bb36f16.png)
6. Confirm that you have 2 classes at the correct level
![Character Level matches](https://user-images.githubusercontent.com/91767316/228372894-b974a8cf-6c00-4b7b-b2f6-96c212bfcfb3.png)
7. Open your UMM, and go to the Level Up tab, scroll down to `Class Selection` and select your Knight Commander. Ensure the checkbox to the left of your multi-class(es) are checkmarked and that your main class is not checkmarked. Also ensure that the `Gestalt` flag next to each of your multi-class(es) are enabled
![Multiclass Config MC](https://user-images.githubusercontent.com/91767316/227400901-1624bbc3-e7d4-4464-bb7b-1e6e7aee2d61.png)
7. Pat yourself on the back, because you just finished setting up your Knight Commander as a Gestalt! 

</details>

## Gestalting Your Companions

Like with your main character you can gestalt with respec or gestalt an existing companion. 

### Gestalting A Companion Using Respec

_**As of Toybox version 1.5.4, gestalting companions with Respec mod is broken. If you use Respec mod alongside [Homebrew Archetype's submod AC](https://www.nexusmods.com/pathfinderwrathoftherighteous/mods/279) or CascadingDragon's [Level 1 Companions mod](https://github.com/CasDragon/lvl1companions), then it should work as intended. This text will be removed once it's fixed, until then use the "Toybox Only" instructions if you aren't using one of the 2 listed mods**_

**Warning** The game has a limitation on respecing companions where you are forced to take the first level in their pre-defined class. You can work around this limitation with [Barley's Respec Mod](https://github.com/BarleyFlour/RespecMod). This ensures that you don't get bonuses from the same level twice, as you might with the other method. 

This is not a requirement for gestalting companions, but it is highly recommended

<details open><summary>Click to show/hide!</summary>

_**As of Toybox version 1.5.4, gestalting companions with Respec mod is broken. If you use Respec mod alongside [Homebrew Archetype's submod HC](https://www.nexusmods.com/pathfinderwrathoftherighteous/mods/279) or CascadingDragon's [Level 1 Companions mod](https://github.com/CasDragon/lvl1companions), then it should work as intended. This text will be removed once it's fixed, until then use the "Toybox Only" instructions if you aren't using one of the 2 listed mods**_
1. Open your UMM (default keybind: `CTRL F10`), and go to the `Party` subtab, and next to your character, toggle `Multiple Classes On Level-Up`
![KC Multiclass Party Tab](https://user-images.githubusercontent.com/91767316/228375924-73b384d3-1fb0-4713-95cd-103df35b9817.png)
2. Click on the Config section, next to the `Multiple Classes On Level-Up`, and then mark the checkbox of the additional class(es) you want to multiclass in
![Multiclass Config Party Tab](https://user-images.githubusercontent.com/91767316/228375512-ace3490f-516e-46e9-9126-4fca5bb36f16.png)
3. Use Respec mod on your companion
![Respec Companion Options](https://user-images.githubusercontent.com/91767316/228377559-6e055cd1-fcf6-4403-a1d5-35cdfe2bafd9.png)
4. Go through the level up process
5. Confirm that the companion have 2 classes at the correct level
![Character Level matches](https://user-images.githubusercontent.com/91767316/228372894-b974a8cf-6c00-4b7b-b2f6-96c212bfcfb3.png)
6. Open your UMM, and go to the Level Up tab, scroll down to `Class Selection` and select the companion. Ensure the checkbox to the left of your multi-class(es) are checkmarked and that the original class is not checkmarked. Also ensure that the `Gestalt` flag next to each of your multi-class(es) are enabled
![Multiclass Config MC](https://user-images.githubusercontent.com/91767316/227400901-1624bbc3-e7d4-4464-bb7b-1e6e7aee2d61.png)

</details>

### Gestalt a Companion with Toybox only
<details open><summary>Click to show/hide!</summary>

**_Workaround for Respec issue_**: Respec your companion to your desired primary class, and level up like normal until you hit that character's recruit level, then proceed with the directions below

1. Open your UMM (default keybind: `CTRL F10`), and go to the Party subtab, and next to your character, toggle `Multiple Classes On Level-Up`
![KC Multiclass Party Tab](https://user-images.githubusercontent.com/91767316/228375924-73b384d3-1fb0-4713-95cd-103df35b9817.png)
2. Give the character +1 level, then go through the level up process but with the class you want to gestalt in
![Add a level](https://user-images.githubusercontent.com/91767316/228375077-6883c991-4484-4596-b4a7-a9e44d20e0d2.png)
3. Enable your original class as **Gestalt**, and then remove a level from your character, and level up the new class until you are caught up
![Primary Gestalt](https://user-images.githubusercontent.com/91767316/228376553-3b2474fc-d80c-4129-9c2e-2ffb508d2dc2.png)
4. Uncheck mark the companion's original class as "Gestalt", and mark the new class as "Gestalt"
5. Click on the Config section, next to the `Multiple Classes On Level-Up`, and then mark the checkbox of the additional class(es) you want to multiclass in
![Multiclass Config Party Tab](https://user-images.githubusercontent.com/91767316/228375512-ace3490f-516e-46e9-9126-4fca5bb36f16.png)
6. Confirm that the companion have 2 classes at the correct level
![Character Level matches](https://user-images.githubusercontent.com/91767316/228372894-b974a8cf-6c00-4b7b-b2f6-96c212bfcfb3.png)
7. Open your UMM, and go to the Level Up tab, scroll down to `Class Selection` and select the companion. Ensure the checkbox to the left of your multi-class(es) are ticked and that the original class is not ticked. Also ensure that the `Gestalt` flag next to each of your multi-class(es) are enabled
![Multiclass Config MC](https://user-images.githubusercontent.com/91767316/227400901-1624bbc3-e7d4-4464-bb7b-1e6e7aee2d61.png)

</details>

## Gestalting an Animal Companion
**_This is the only method for pets_**
<details open><summary>Click to show</summary>

1. Go through the animal companion creation page like normal for the first level.
1. Open your UMM (default keybind: `CTRL F10`), and go to the `Party` subtab, and next to your animal companion, toggle `Multiple Classes On Level-Up`
![KC Multiclass Party Tab](https://user-images.githubusercontent.com/91767316/228375924-73b384d3-1fb0-4713-95cd-103df35b9817.png)
2. Give the animal companion +1 level, then go through the level up process but with the class you want to gestalt in
![Add a level](https://user-images.githubusercontent.com/91767316/228375077-6883c991-4484-4596-b4a7-a9e44d20e0d2.png)
3. Enable your original class as "Gestalt", and then remove a level from your animal companion, and level up the new class until you are caught up
![Primary Gestalt](https://user-images.githubusercontent.com/91767316/228376553-3b2474fc-d80c-4129-9c2e-2ffb508d2dc2.png)
4. Uncheck mark your original class as "Gestalt", and mark your new class as "Gestalt"
5. Click on the Config section, next to the `Multiple Classes On Level-Up`, and then mark the checkbox of the additional class(es) you want to multiclass in
![Multiclass Config Party Tab](https://user-images.githubusercontent.com/91767316/228375512-ace3490f-516e-46e9-9126-4fca5bb36f16.png)
6. Confirm that you have 2 classes at the correct level
![Character Level matches](https://user-images.githubusercontent.com/91767316/228372894-b974a8cf-6c00-4b7b-b2f6-96c212bfcfb3.png)
7. Open your UMM, and go to the Level Up tab, scroll down to `Class Selection` and select your animal companion. Ensure the checkbox to the left of your multi-class(es) are checkmarked and that your main class is not checkmarked. Also ensure that the `Gestalt` flag next to each of your multi-class(es) are enabled
![Multiclass Config MC](https://user-images.githubusercontent.com/91767316/227400901-1624bbc3-e7d4-4464-bb7b-1e6e7aee2d61.png)

</details>