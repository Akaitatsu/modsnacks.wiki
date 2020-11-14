This page will be filled out more as testing procedures are defined and plans created to automate them. For now, try to make sure that [[Mod Snacks Standards]] are followed. Expect to respond to questions and justify your decisions if you submit a pull request.
# Duplicate Blocks
Eliminating duplicate blocks in world generation, particularly ores, is a must in any mod pack today. Here is a process to help identify duplicates to see if the need to be eliminated.

_Note: You might need some extra menu when performing data dumps. I usually increase Gut Wagon Mod Snack to 10,240 MB for this type of thing._

1. Launch the Mod Snack and generate a world
1. Execute the command `/tellme block-stats count range 500 ~ ~ ~` (count all blocks in a 500 block "radius" from current location)
1. When the command reports `Done`, execute the command `/tellme block-stats output-data to-file csv by-block sort-by-name`
1. Exit the game
1. Run the duplicate check PowerShell script `D:\modsnacks\analytics\Get-DuplicateBlockData.ps1 -TellMeDumpPath "D:\MultiMC\instances\GWMS\.minecraft\config\tellme"` (replace the Mod Snack instance name in the TellMeDumpPath as necessary)
1. Examine the output to see if any world generation configuration needs to be done.
# Configuration
This will help verify that configuration files are valid.
## Identify potential issues
1. Do a fresh install of the Mod Snacks (refreshes all the custom configs and clears out the rest)
1. Launch the Mod Snack and generate a world (generates new default configs for the ones we don't customize which generates a bunch of log entries)
1. Save and quit all the way out of Minecraft
1. Launch the Mod Snack and open the previously generated world (Generates the logs without the warning we get with fresh configs)
1. Save and quit all the way out of Minecraft
1. Run the `Split-MinecraftLog.ps1` script from the `analytics` directory, providing the path to the `latest.log` file
1. Run the `Get-ConfigIssues.ps1` script from the `analytics` directory
1. Check the results for potential configuration issues
## Diagnose issues
There is some doubt as to whether there is an issue in Forge with handling some configuration entries or if some of the mods are doing something wrong. Once we have a conclusion, guidance for reporting issues in the code rather than configuration files will be provided here. Some issues may not be fixable at this time, but it's worth looking to make sure the problem isn't in the Mod Snacks.

### Probable config issue
A _Probable config issue_ indicates that warnings were generated for a custom configuration. Examine the messages in the `forge.log` file (under `\analytics\splitlogs\`) and edit any values to resolve the issues reported in the log.

### Possible config issue
A _Possible config issue_ relates to something we don't configure on purpose. Examine the messages in the `forge.log` file (under `\analytics\splitlogs\`) and see if it's something that is automatically generated, but can be fixed with a custom configuration.
