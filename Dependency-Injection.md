## **How to make your code accessible to Timberborn**
Timberborn has very robust Dependency Injection for a game. This means you can access most things in the game very easily, as you can tell Timberborn to automatically give you what you need.

## Using TimberAPI to Bind your class
Create a configurator and bind your class:
```c#
public class ExampleConfigurator : IConfigurator {
    public void Configure(IContainerDefinition containerDefinition) {
        containerDefinition.Bind<ExampleClass>().AsSingleton();
    }
}
```
**Register it with the game**
```c#
TimberAPI.DependencyRegistry.AddConfigurator(new ExampleConfigurator());
```

## Using your registered/bound code
When you Bind the class, the ExampleClass can automatically be passed any other Singleton and many other classes in the game.
You can either pass things in via the constructor, or using [Inject] if you are a singleton. 

### Constructor Example (Recommended)
```c#
public class Example {
    private readonly OtherClass _otherClass;
    public Example(OtherClass otherClass) {
        _otherClass = otherClass;
    }
}
```
### Direct Injection (only for singletons)
```c#
[Inject]
public void InjectDependencies(OtherClass otherClass) { ... whatever ... }
```
As long as the class you are trying to use and your class are both bound (with Bind<> and a Configurator, you can then use that service!

## Using a different SceneEntryPoint
You can also bind to different entry points with 
```c#
TimberAPI.DependencyRegistry.AddConfigurator(configurator, entryPoint)
```
You can choose InGame, MapEditor, or MainMenu for now