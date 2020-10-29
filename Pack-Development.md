# Skills Needed for this Project
Mod Snack development isn't terribly complicated, but there are different tools used by different people. It's important to be comfortable with the following tools/skills if you want to help.
* MultiMC (Twitch is garbage but we might switch to the Curse Launcher when it returns)
* Basic Programming (you don't need to know how to create mods or anything, but it helps to understand the scripts we use to build the projects and configure the Mod Snacks)
   * PowerShell (Build scripts)
   * JavaScript (Mod Snack configuration such as recipe edits)
   * Git/GitHub/Git Flow (This isn't exactly programming, but not many non-programmers use source control)
* Mod Configuration (Mod config files follow pretty standard formats so changing them is pretty easy, at least the ones that are documented well)
# Development Environment Setup
Follow these instructions if you wish to do development on the Mod Snack series.

1. Establish your root workspace (D:\ will be used in the documentation). Everything will be set up under this location.
1. Install _MultiMC_ to a directory called **MultiMC** in the root workspace (D:\MultiMC).
1. Create three MultiMC instances called **LCMS**, **WFMS**, and **GWMS** as follows.
   1. Chose **Vanilla**
   1. Choose version **1.15.2**
   1. You can use any group you like, or none (I use _Mod Snacks Testing_)
   1. After the instance is created, install Forge version **31.2.45**.
1. Clone the _modsnacks_ repo to to the root workspace (D:\modsnacks)
1. Run `\modsnacks\build\Install-Instances.ps1` from a PowerShell prompt (I open the _modsnacks_ folder in Visual Studio Code and I can run the scripts from there as well.)
# Working on Mod Snacks
First time developers should read through the following pages one time before starting. After that, just use them for reference.
* [[Adding Mods]]
* [[Configuring Mods]]
* [[Testing Mod Snacks]]