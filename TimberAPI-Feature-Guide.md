# How to use TimberAPI

TimberAPI exists to make common tasks easy. Here are all the features currently supported by the API and how to use them.

**To access the features of the API, add this BepInEx annotation**
```c#
[BepInDependency("com.timberapi.timberapi")]
```

## Dependency Injection:
1. Create a configurator and bind your class:
```c#
public class ExampleConfigurator : IConfigurator {
    public void Configure(IContainerDefinition containerDefinition) {
        containerDefinition.Bind<ExampleEventListener>().AsSingleton();
    }
}
```
2. Register it with the game
```c#
TimberAPI.DependencyRegistry.AddConfigurator(new ExampleConfigurator());
```
For a more in depth look into how to use this, see [Dependency Injection](https://github.com/Timberborn-Modding-Central/TimberAPI/wiki/Dependency-Injection)

## Event Listening
1. Extend the TimberAPI Event Listener class, which will automatically hook the eventbus
2. Listen to an event with `[OnEvent]`
```c#
public class ExampleListener : EventListener {
    [OnEvent]
    public void OnDroughtStarted(DroughtStartedEvent droughtStartedEvent) {...}
```
3. Register your class with the game through a configurator (see Dependency Injection above)

## Localization Labels 
1. Add a label
```c#
TimberAPI.Localization.AddLabel("ExampleMod.ToolGroups.ExampleToolGroup", "Example Label");
```

## UIBuilder
TODO: Update to v2


## Asset Loader
1. Use the `IAssetRegistry` to load assets into a scene  (default asset file location `assets`, default InGame)
```c#
TimberAPI.AssetRegistry.AddSceneAssets("TimberAPIExample");
```
Custom asset root location:
```c#
TimberAPI.AssetRegistry.AddSceneAssets("TimberAPIExample", SceneEntryPoint.InGame, new []{ "assets", "ingame" });
```
2. `IAssetLoader` will automatically be injected into bound classes, use it to fetch loaded assets
```c#
private readonly IAssetLoader _assetLoader;
_assetLoader.Load<Sprite>("prefix/subfolder/filename/itemname")
```

## Entity Linker
TimberAPI adds a custom `EntityLinker` Monobehaviour class to all buildings in the game. The `EntityLinker` class can be used to link two entities with eachother. A new link creates a new instance of `EntityLink` which is stored in both the linker and linkees `EntityLinks` property.
1. Creating a new link
```c#
var linker = gameObject.GetComponent<EntityLinker>();
var linkee = otherGameObject.GetComponent<EntityLinker>();
linker.CreateLink(linkee);
```
2. Deleting a link
```c#
var linker = gameObject.GetComponent<EntityLinker>();
linker.DeleteLink(linker.EntityLinks.First());
```

How to use these links is left to the modder. 
See the EntityLinkerExample on the [TimberAPI Examples](https://github.com/Timberborn-Modding-Central/TimberAPI/tree/main/TimberAPIExample) for an example implementation.
