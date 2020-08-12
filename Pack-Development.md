# Skills Needed for this Project
Pack development isn't terribly complicated, but there are different tools used by different people. It's important to be comfortable with the following tools/skills if you want to help.
* MultiMC (Twitch is garbage but we might switch to the Curse Launcher when it returns)
* Basic Programming (you don't need to know how to create mods or anything, but it helps to understand the scripts we use to build the projects and configure the mod pack)
   * PowerShell (Build scripts)
   * JavaScript (Mod pack configuration such as recipe edits)
   * Git/GitHub (This isn't exactly programming, but not many non-programmers use source control)
* Mod Configuration (Mod config files follow a pretty standard format so changing them is pretty easy, at least the ones that are documented well)
# Development Environment Setup
Follow these instructions if you wish to do development on the Mod Snack series.

1. Establish your root workspace (D:\ will be used in the documentation). Everything will be set up under this location.
1. Install _MultiMC_ to a directory called **MultiMC** in the root workspace (D:\MultiMC).
1. Create three MultiMC instances called **LCMS**, **WFMS**, and **GWMS** as follows.
   1. Chose **Vanilla**
   1. Choose version **1.15.2**
   1. You can use any group you like, or none (I use _Mod Snacks Testing_)
   1. After the instance is created, install Forge version **31.2.30**.
1. Clone the _modsnacks_ repo to to the root workspace (D:\modsnacks)