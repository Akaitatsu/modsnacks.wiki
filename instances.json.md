The `instances.json` file describes each of the Mod Snack instances that will be created by the build scripts. Each instance (Low Carb, Whole Food, and Gut Wagon) has its own section in the file, but they do build on each other. When the build script runs, it will include mods from the Low Carb section in the Whole Food instances and the Gut Wagon instance will get the mods for all three.
# Instance Settings
The instance settings are pretty simple: a full name (**name**), short name (**shortName**), the amount of memory to configure in the MultiMC instance (**maxMemoryMB**), and finally the list of mods associated with this instance.
### Example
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
### Example
```json
{
    "name": "Druidcraft",
    "modid": "druidcraft",
    "filenamePattern": "Druidcraft-1.15-%ver%",
    "currentVersion": "0.4.31"
}
```
## Dynamic Configuration