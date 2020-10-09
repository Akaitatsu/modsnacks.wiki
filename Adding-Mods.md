This is the process for adding mods to the various instances.
1. Download the mod to your modcache directory (`D:\modsnacks\modcache`)
1. Add an entry for the mod in the appropriate section of the \modsnacks\packdata\instances.json file (example below, see [[instances.json]] for more details)
```json
{
    "name": "AI Improvements",
    "modid": "adfinders",
    "filenamePattern": "AI-Improvements-1.15.2-%ver%",
    "currentVersion": "0.3.0"
}
```
3. Run `\modsnacks\build\Install-Instances.ps1`
1. Launch each instance and verify that the pack still starts and a world can be created