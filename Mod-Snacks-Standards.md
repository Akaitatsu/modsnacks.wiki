Much of this page covers standard best practices for any mod pack, but there are a few things that might be specific to Mod Snacks. Either way, it's important to document these items as it can help guide us in our decisions.
# Fun to Play
* The Mod Snack series is not intended to be just another kitchen sink pack. The intention is for a group of close friends and family to play together and have fun, even they have different play styles. The key elements we want to balance are as follows:
  * Adventure: For the brave that like to find the caves and dungeons and slay the beasties within
  * Building: For the architects that want to create grand cities and maybe start a new civilization
  * Exploration: For the scouts that like to wander the world, discover amazing scenery, and meet new villagers
  * Technology: For the engineers that want to build machines to power the world and craft lots of gear
* Make sure that we remove as much clutter as possible.
  * Remove duplicate ores and make sure functionality is maintained in mods where ores are disabled.
  * Remove unnecessary items from GUIs (such as unused ores in Just Enough Items).
* Don't restrict players because we think something is overpowered. Mod Snacks are not for competitive or Player-versus-Player play.
# Good Performance
Mod Snacks come in three "flavors" to allow players with different levels of PC hardware to join in the fun. Naturally, everyone in a particular group will have to use the same Mod Snack, but they should all have the same balance of the above mentioned play styles.
* _Low Carb Mod Snack_ should run on a budget gaming system with at least 8 GB of RAM. We would like to limit the instance to **3.5 GB** to provide RAM to other applications the players might have open. This might require scaling down the game settings though the players may opt to go with higher settings if they wish to allocate more RAM.
* _Whole Food Mod Snack_ should be playable on a decent PC with at least 8 GB of RAM, but likely won't be able to run anything else when playing. The target memory limit is **5 GB**.
* _Gut Wagon Mod Snack_ is the monster and will need a PC with at least 12 GB of RAM and a decent CPU to handle the Java garbage collection. The memory will be configured to use **8 GB** by default but some heavy users may need to increase this. Mod Snack developers will want to go to 10 GB for this one when running data dumps with _Tell Me_ or _CraftDumper_.
# Easy to Maintain
Developers shouldn't have a hard time working on Mod Snacks. So let's keep things as simple as possible, and automate where it isn't possible.
* Document changes and additions so we can come back later and understand why something was done.
  * Use detailed comments in the code when it isn't self-explanatory. Focus on _why_ the code is doing what it does; source control will keep track of what code changed and where the changes are, who changed it, and when it was changed.
  * If a process changes, whether it be automated or manual, update the documentation in the wiki.
* Only maintain configuration files in the project that have non-default settings. Use default settings unless they make the game less fun to play.
* Maintain configuration as data when it reduces the amount of stuff that needs to be maintained.