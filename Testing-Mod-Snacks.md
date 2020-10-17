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