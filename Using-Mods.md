# Where do I find mods?
Most mods are hosted on Thunderstore here

**[timberborn.thunderstore.io](https://timberborn.thunderstore.io)**

There's also a showcase of some the developer recommended mods here:

[Steam Showcase](https://store.steampowered.com/news/app/1062090/view/3137323790645839943)
* Please note that Mods are not officially supported yet

# How to Install Mods
There are two ways to install mods: a mod manager, or manually:

## Mod Managers
Either of these lets you easily install mods. Unfortunately only support windows (for now)
1. [r2modman](https://thunderstore.io/package/ebkr/r2modman/)
2. [Thunderstore Mod Manager](https://www.overwolf.com/app/Thunderstore-Thunderstore_Mod_Manager)

You can use these to install any mods, and it will install all dependencies for you. Most mods require BepInEx and TimberAPI. 

## Manual Installation (guide for Mac/Steam, but should generally work for others)
All current mods for Timberborn use the framework [BepInEx](https://docs.bepinex.dev/index.html), which provides a great starting point for loading and interacting with the game!

This guide is very similar to the generic guide for installing BepInEx which you can find [here](https://docs.bepinex.dev/articles/user_guide/installation/index.html)

1. Download the latest release here https://github.com/BepInEx/BepInEx/releases
2. Move everything out of that folder to `~/Library/Application Support/Steam/steamapps/common/Timberborn`
3. Open `run_bepinex.sh` and edit it to have `executable_name="Timberborn.app"`
4. Open terminal, type `chmod +x <drag run_bepinex.sh to terminal>`
5. Open steam and set the Launch Options for Timberborn to `"<copy the full path to the run_bepinex>" %command%` and run it
(example is `"/Users/<User>/Library/Application Support/Steam/steamapps/common/Timberborn/run_bepinex.sh" %command%`)

You can install mods by downloading them manually and placing them in the plugins folder in the BepInEx folder! You'll likely need 
[TimberAPI](https://timberborn.thunderstore.io/package/Timberborn_Central/TimberAPI/)

## Windows Manual Installation (todo)
https://timberborn.thunderstore.io/package/BepInEx/BepInExPack_Timberborn/