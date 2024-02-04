Table of Contents
- [What are Etudes](#what-are-etudes)
- [How do I find etudes](#how-do-i-find-and-change-etudes)
- [What do I do about something that isn't listed here](#what-else-to-do)
- [Current List of Known Etude Solutions](#current-list-of-known-solutions-will-contain-spoilers)
  - [Aeldari In Distress Quest Start](#start-aeldari-in-distress-quest)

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
### Start `Aeldari in Distress` quest
<details> <summary>Click here! </summary>

In case you didn't receive the quest correctly

* Search for `AeldariInTrouble_Yrliet_quest` in Search n Pick and `Start` it
* Go to the Quest tab, find the quest `DO NOT FINISH STEPS`, and start the 3 basic objectives for finding the ships

[Credits to TaKo on the discord](https://discord.com/channels/645948717400064030/815735034514112512/1188161389051781332)

</details>

### Jae's Act 4 Quest Rat Hunting
<details> <summary>Click here! </summary>

Problem 1: Quest Won't Start!

    * Put your character into the voidship bridge OR your quarters (THE SCENE WILL NOT PLAY OTHERWISE!)
    * Open Toybox "Etudes"
    * In Search, type "JaeQ2"
    * Scroll down to "JaeQ2_KTC" (it should be under Companions > JaeCompanion > Jae_KTC)
    * Click on the '6 elements' text to drop down a list of thingamabobs
    * Click ["Play scene KTC_Private_OnePersonParam"](https://i.imgur.com/za7gUeE.png)

Hopefully, this should start the quest. If not, go to Problem 2.

Problem 2: I got Jae's dialogue in my quarters, but the Rat Hunting Quest hasn't triggered!

    * Open Toybox "Search 'n Pick"
    * On the left list, scroll down and select "Quests"
    * Type "JaeQ2" into the search box (search box is the long one underneath your character names)
    * Find "JaeQ2_quest" and hit the "Start" button next to it"
    * NOW go back to the Problem 1 steps and click "Play scene KTC_Private_OnePersonParam" again.

This should force-start the quest AND add the objectives from the scene.

Problem 3: Quest never progresses past "Accompany Jae to Footfall"!

    * Try to do this normally by going to the Atrium section of Footfall with Jae in your party and walk in front a little bit (till about just before the steps down from the Atrium entrance). Hopefully, this works for you.
    * If you can't access Atrium for any reason, you can try going to Toybox "Search 'n Pick" --> Area Entry --> Search "Atrium" --> Teleport to "FootfallAtrium_Ch04Chorda"
    * If you have anymore problems here, god have mercy on your soul because it was 'fine on my end'. You can try the Problem 4 steps to see if it'll 'quickstart' your quest up to speed.

Now you should get the next part of the Quest to enter the Sewers.

Problem 4: OK, I got the "Go down into the sewers"... but sewer entrance won't pop up! (Very common once you've already done Chorda's quest in Footfall)

    * Open Toybox "Search 'n Pick"
    * On the left list, scroll down and select "Area Entry"
    * Type "Sewer" into the search box
    * Find "FootfallSewersCh04_FootfallSewersCh04_Enter" <- BE CAREFUL! A lot of events are very similar to this one. [Find the exact wording.](https://i.imgur.com/KuFRUji.png)

Jae's dialogue will play and you can now do the quest

[Credits to antelopunny on Reddit](https://old.reddit.com/r/RogueTraderCRPG/comments/18plflm/fixing_jaes_act_4_quest_with_toybox_guide_as_of/)

</details>

### Yrliet Romance, Act 2
<details> <summary>Click here! </summary>
https://old.reddit.com/r/RogueTraderCRPG/comments/1airhah/yrliet_romance_act_2_toybox_flags_etudes/

Will eventually remember to copy/paste into wiki - CD

Credits to user hardcoded_to_win [on Reddit](https://old.reddit.com/r/RogueTraderCRPG/comments/1airhah/yrliet_romance_act_2_toybox_flags_etudes/)

</details>