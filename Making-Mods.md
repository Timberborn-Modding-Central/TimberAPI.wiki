# Getting Started
Timberborn is a fantastically written game made with the Unity Game Engine. It's quite fun to mod!

Modding currently requires a basic knowledge of programming / C# (which is basically Java).

## Getting Set Up
To make your life easier, we provide a NuGet package you can install in Visual Studio to quickly get everything you need!

https://www.nuget.org/packages/TimberAPI/

This installs:
- BepInEx
- TimberAPI
- Timberborn GameLib

## BepInEx
All current mods for Timberborn use the framework BepInEx, which provides a great starting point for loading and interacting with the game. 

BepInEx provides a great tutorial for how to get started and create your first mod:

https://docs.bepinex.dev/articles/dev_guide/plugin_tutorial/index.html

You can use this as your starting layout:
```
using BepInEx;
namespace MyFirstPlugin
{
    [BepInPlugin("com.yourdomain.examplemod", "Example Timberborn Mod", "1.0.0")]
    public class ExamplePlugin : BaseUnityPlugin
    {
        private void Awake()
        {
        }
    }
}
```

Once you have that working, we can move on to more interesting things.

## Learning the Game
The NuGet package you installed earlier gives you the Timberborn GameLib https://nuget.bepinex.dev/packages/timberborn.gamelibs/
which allows you to see the general structure of the game. However, it's recommended to decompile the game to see how exactly it works. There are many decompilers such as ILSpy. 

## TimberAPI
TimberAPI gives you the tools you need to get started with interacting with the game. 

We have two guides to how to use TimberAPI which I recommend checking out 
### [TimberAPI Feature Guide](https://github.com/Timberborn-Modding-Central/TimberAPI/wiki/TimberAPI-Feature-Guide)
The main documentation of TimberAPI features with examples
### [Dependency Injection Guide](https://github.com/Timberborn-Modding-Central/TimberAPI/wiki/Dependency-Injection)
An in-depth guide to how to use Dependency Injection

## Example Plugin
While developing TimberAPI we created a fully functioning mod to showcase how to use various TimberAPI functionalities:
https://github.com/Timberborn-Modding-Central/TimberAPI/tree/main/TimberAPIExample

It's also helpful to look at existing mods code such as 
https://github.com/hawkfalcon/Timberborn-Mods
