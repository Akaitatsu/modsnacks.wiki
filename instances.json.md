The `instances.json` file describes each of the Mod Snack instances that will be created by the build scripts. Each instance (Low Carb, Whole Food, and Gut Wagon) has its own section in the file, but they do build on each other. When the build script runs, it will include mods from the Low Carb section in the Whole Food instances and the Gut Wagon instance will get the mods for all three.
# Instance Settings
The instance settings are pretty simple: a full name (**name**), short name (**shortName**), the amount of memory to configure in the MultiMC instance (**maxMemoryMB**), and finally the list of mods associated with this instance.
#### Example
```json
    {
        "name": "Low Carb Mod Snack",
        "shortName": "LCMS",
        "maxMemoryMB": 4096,
        "mods": []
    }
```
# Mod List
This is the list of mods for each instance. Remember that each successive instance includes the mods from the previous.
## Mod Properties
All mods must include the full name (**name**), Mod ID (**modid**), the filename pattern (**filenamePattern**), and current version used in the mod snacks (**currentVersion**). Some mods have some dynamic configuration properties which are described farther down this page.
#### Example
```json
{
    "name": "Druidcraft",
    "modid": "druidcraft",
    "filenamePattern": "Druidcraft-1.15-%ver%",
    "currentVersion": "0.4.31"
}
```
## Dynamic Configuration
Sometimes it's simpler to generate configuration files dynamically when the instances are installed, particularly when a lot of files need to be created. This is currently only done for the _Large Ore Deposits_ mod, but there might be more in the future.

When this is needed, it is added to the Mod Properties with all the information needed to generate the additional configuration. This ensures that the configuration files related to the parent mod are only added to the instances that mod is part of.
### Large Ore Deposits
The _Large Ore Deposits_ configuration property is called largeOreDepositsConfig and is used to generate files for the Deposits configuration. If we don't control these files, duplicate ores will be generated for mods that aren't configured to generate them otherwise.\
#### Example
```json
"largeOreDepositsConfig": [
    {
        "blockRegistryName": "fiery_glass_ore",
        "rarity": 1100,
        "maxHeight": 64,
        "minHeight": 16,
        "maxVeinSize": 1000,
        "minVeinSize": 500,
        "indicationFlowerRegistryId": "minecraft:red_tulip"
    }
]
```
This example is for the Druidcraft mod, so it will only be added to instances that include Druidcraft. The **blockRegistryName** tells the _Large Ore Deposits_ mod that it can generate deposits of `druidcraft:fiery_glass_ore`. The other properties pretty much match the configuration properties in the Deposits files. Take a look at one after installing the instances and you can see that the properties are populated from the `instances.json` file.