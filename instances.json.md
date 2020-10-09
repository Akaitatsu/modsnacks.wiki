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
## Mod Properties
## Dynamic Configuration