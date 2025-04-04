Table of Contents
- [What are Etudes](#what-are-etudes)
- [How do I find etudes](#how-do-i-find-and-change-etudes)
- [What do I do about something that isn't listed here](#what-else-to-do)
- [Current List of Known Etude Solutions](#current-list-of-known-solutions-will-contain-spoilers)
  - [Ember Wayward Quest Start](#ember-wayward-quest-act-3)
  - [Secret/True Ending](#secret-ending-seriously-spoilers)
  - [Having both Wenduag and Lann in your Party](#having-both-wenduaglann-in-your-party-wip-just-notes-from-onmi-in-discord)
  - [Save Ramian but didn't show Hulrun the Angelic Light (Act 1)](#save-ramian-but-didnt-show-hulrun-the-angelic-light-act-1)
  - [Reset Any Companion Romance](#reset-any-companion-romance)
  - [Recruit Ciar on the Lich mythic path](#recruit-ciar-on-the-lich-mythic-path)

# What are etudes? 
Etudes are quests/quest status/conversation/flags for Wrath of the Righteous. Basically, they signify to the game that you have/have no done something, so the game can act on that. For example, there are etudes associated with if you have picked Lann or Wenduag in the beginning of the game, and depending on what you picked, the game can prepare the correct dialog for Sull. 

# How do I find and change etudes?
There are 2 ways to search for etudes. One way is in the `Search n Pick` tab of Toybox
![SearchNPick](https://github.com/cabarius/ToyBox/assets/91767316/fd0eb0a4-1644-432e-b8e6-a053b5e39c7a)

The other way is in the `Etude Viewer` tab of Toybox. This groups etudes and flags that are associated.
![EtudeEditor](https://github.com/cabarius/ToyBox/assets/91767316/42810f82-6462-4664-bd3b-05994301ab1f)

### Etude States
<details> <summary>Click here!</summary>

* Start
![SearchNPick-Etude-Start](https://github.com/cabarius/ToyBox/assets/91767316/a9a69327-2c6f-438b-9756-7fcc99bfe51f)

* Unstart
![SearchNPick-Etude-Unstart](https://github.com/cabarius/ToyBox/assets/91767316/d2838033-2e21-461a-b949-d75786ef8528)

* Complete
![SearchNPick-Etude-Complete](https://github.com/cabarius/ToyBox/assets/91767316/ceb2ea7b-d4ed-4283-8095-a3bef83181c2)


</details>

# What do I do if something isn't listed here? <a name ="what-else-to-do"></a>

You can use `Search n Pick` and filter by Flags or Etudes, the `Quest Editor` > Important NPCs In Local Area, and the `Etude Editor` to identify flags related to the NPC or quest that you are trying to fix.

Here is a [useful thread about companion flags](https://www.reddit.com/r/Pathfinder_Kingmaker/comments/qof5ei/major_spoilers_a_breakdown_of_the_behind_the/) which should help you fix their states.

Please contribute any solutions you find to this page.
Thanks
_Narria & the Toybox team_

# Current list of known solutions (will contain spoilers)
### Ember Wayward quest (Act 3)
<details> <summary>Click here! </summary>

1. Search for `Q1_Ember` in Search n Pick
2. Start `Q1_EmberTaken`
3. Visit the Citadel

[Credit to Miniwing on Discord](https://discordapp.com/channels/645948717400064030/815735034514112512/1096789088708870245)

</details>

### Secret Ending (SERIOUSLY, SPOILERS)
<details> <summary>Click here!</summary>

You need to arrive at Threshold at 16-21 Gozran, either 4716 or 4717 year.

All these etudes need to be started (either by you manually, or what you have done in the game)
_**Etudes**_
* `StitchIsFreedFromFleshMarker`
* `PlayerKnowsThatAreeluCaresABoutStitch`
* `TE_FakeYaniel`
* `TE_LexiconTrue`
* `TE_FreshCrystalProject`
* `TE_AreeSecretProject`
* `TE_BannerProject`
* `DeskariKilledinIz`
* `BaphKilledByPlayer`
* `TrueEnding_GreatPriestessSummon`
* `EchoDeskariDead`
* `TE_PuluraProject`


Edit this Flag to the values provided
* `AreeluPersuasionCounter` increase to 4

Add (or have already) this item in your inventory, you need 5 or 6 (depending on your choice during the ending)
Note that the `Purple Stone Knife` counts as 1 crystal
* `FreshNahCrystall`

All details here are provided by the [the people on Reddit here!](https://old.reddit.com/r/Pathfinder_Kingmaker/comments/putl3i/cheat_guide_to_secret_aka_true_ending_what_to/) and also Kreaddy on Discord!

</details>

### Having both Wenduag/Lann in your party (WIP, just notes from Onmi in Discord)
<details> <summary>Click here!</summary>

As an aside if I was to do an official "Wenduag and Lann" mod for release I'd have to edit the Act 3 quest for Wenduag is challenging for the right to be chieftain, they have to fight, you support one as chief, but you can support Wenduag as War Chief of the tribe. and other than that Act 4 would just not Guarantee Traitor Wenduag and would include her dad no matter the route and Act 5 would Have Lann act as distraction before you and Wenduag go in. And if you do that... things can work, there's actually relatively little conflict!

[From message here](https://discordapp.com/channels/645948717400064030/815735034514112512/1096798606364790824)

</details>

### Save Ramian but didn't show Hulrun the Angelic Light (Act 1)
<details> <summary>Click here!</summary>

To save Ramian, you have to show Hulrun the Light of the Heavens. However, if you've already started the quest 'Feud of the Faithful' and haven't already done this step, you might know that vouching for Ramian after you've talked to him will lead to Hulrun attacking you. This can be remedied by the following.

* Start the `HulrunSeenAngelicLight` etude

Now, you should be able to talk to Hulrun (once you've talked to Ramian near the Church of Desna) and vouch for Ramian which will lead to a peaceful resolution.

Credit to sgarcia90 on Github/Discord!

</details>

### Reset Any Companion Romance
<details> <summary>Click here!</summary>

If you find yourself failing any companion romance, here's a way to reset the entire romance (which then you'll have to go through old dialog or start other etudes/flags)

* Search for `<x>Romance` where "<x>" is the character's name, i.e. `CamemilaRomance`

There will be multiple results, but you should see one that's named only that.  You will need to `Complete` it if it isn't complete, and then `Start` it again, and then `Unstart` any of the other romance etudes for that companion. This will give you a fresh chance at love!

Credit to CD

</details>

### Recruit Ciar on the Lich mythic path
<details> <summary>Click here!</summary>

In the Etude Viewer:

1. Search for `MythicLich`
2. Click `Play Scene Ziggurat CiarAttack`, by expanding the following tree `MythicLich > LichStates > ZigguratState > CiarProvocationEvent`
3. Click on `Give Objective (Obj 3 KillCiar [Ciar Provocation])`
4. Follow Ciar and his troops downstairs, kill everyone and Ciar, put your group away from ciar and wait for him to resurrect. Pause, then open Toybox again. 
5. Click on `Play scene AfterFightDialogue`. Use the Evil option to raise him as an undead
6. Teleport Back to your current hub through Toybox (Search'n'Pick, look for your Hub Area name example Nexus, find a way to teleport to the right version of it.) 

Credit to this [Reddit post](https://old.reddit.com/r/Pathfinder_Kingmaker/comments/13drze7/how_to_get_ciar_lich_path_with_toybox_in_act_4/)

</details>

### Recruit Berenguer / Berengar on the Angel mythic path in Act 4 if you missed him in Act 3
<details> <summary>Click here!</summary>

In the Search 'n Pick:

1. Search for 'Rogue Paladin SE3', then click Teleport (either the BlueprintArea or the BluePrintAreaEnterPoint).
Note: This might require you to have already done his first encounters before, which should be SE1 and SE2.
2. Play the encounter dialogue out as normal, use Diplomacy to recruit him.
3. Exit the area, this will put you on the chapter 3 global map. You can go see him praying at the temple in Drezen, although you probably can't talk to him (maybe because the game thinks you're in Act 4 and his dialogue depends on the act).
4. Under AreaEntry, search for 'Nexus_Enter' and then Teleport.
5. Berenguer should be standing there across the Hand, and you should be able to talk to him as normal, and send him on his mission in Act 4.

Credit to noamto


</details>
