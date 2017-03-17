# Step 1 - Install Entitas

Create a new Unity Project. Download [**Entitas-Unity.zip**](https://github.com/sschmid/Entitas-CSharp/blob/master/Build/deploy/Entitas-Unity.zip?raw=true). Unzip and move the folders "Entitas" and "Addons" to the assets folder of your unity project. Feel free to drop them in a sub folder to keep your project organised. Now create a folder for your game's source code (e.g. "Source"). Create a folder called "Generated" inside there.

# Step 2 - Generate Contexts

Before you create any components or systems you must point Entitas to the folder you where you want your generated code to go. Open the menu Entitas->Preferences` and browse to the folder we just created for Generated code. 

It's also time to define our contexts. In this example we will only use the Game context, but it is okay to keep thee default GameState and Input contexts as they are. Click Generate. You should now have some new folders and files in your generated folder and a message in the console letting you know what's been done. Now we have what we need to start writing components.

# Step 3 - Create your first component

For this example we will only need one component. It's going to store the message we want to print to the console. Let's create create a new folder inside "Source" called "Components". Create a new C# script called DebugComponent and clear the code Unity has generated for you.

**DebugMessageComponent.cs**
```csharp
using Entitas;

[Game]
public class DebugMessageComponent : IComponent 
{    
    public string message;
}
```

Save your file, go back to Unity, wait for the compiler to complete, then click Generate again. You should now have a file inside your generated folder called GameDebugMessageComponent.cs (in Generated -> Game -> Components).  

# Step 4 - Create your first System

We need a system to deal listen out for entities with this component added. We don't need it to update every frame, and we only care when an entity has been added - after that we can forget about it. ReactiveSystems are perfect for this.

Our first system then is going to be a ReactiveSystem that operates on the Game context. When we notice that an entity has had a DebugMessageComponent added to it, we want to print that message to the log.

**DebugMessageSystem.cs**
```csharp
using System.Collections.Generic;
using Entitas;
using UnityEngine;

public class DebugMessageSystem : ReactiveSystem<GameEntity>
{
    public DebugMessageSystem(Contexts contexts) : base(contexts.game)
    {
    }

    protected override Collector<GameEntity> GetTrigger(IContext<GameEntity> context)
    {
        // we only care about entities with DebugMessageComponent and we only
        // care about them when they're added, we forget about them afterward
        return context.CreateCollector(GameMatcher.DebugMessage, GroupEvent.Added);
    }

    protected override bool Filter(GameEntity entity)
    {
        // good practice to perform a final check in case the entity has been
        // altered in a different system.
        return entity.hasDebugMessage;
    }

    protected override void Execute(List<GameEntity> entities)
    {
        // this is the list of entities that meet our conditions
        foreach (var e in entities)
        { 
            // we can safely access their DebugMessage component
            // then grab the string data and print it
            Debug.Log(e.debugMessage.message);
        }
    }
}
```

# Step 5 - "Hello World!" System

We now have a component to hold the message data and a system to print the message whenever that component is added to an entity. We now need to create a system to generate the "Hello World!" message. We'll use an Initialize System since we want it to be created at the start of our program.

**HelloWorldSystem.cs**
```csharp
using Entitas;

public class HelloWorldSystem : IInitializeSystem
{ 
    // always handy to keep a reference to the context if we're going to be interacting with it
    readonly GameContext _context;

    public HelloWorldSystem(Contexts contexts)
    { 
        // get the context from the constructor
        _context = contexts.game;
    }

    public void Initialize()
    {
        // create an entity and give it a DebugMessageComponent with
        // the text "Hello World!" as its data
        _context.CreateEntity().AddDebugMessage("Hello World!");
    }
}
```

# Step 6 - Bring your systems together into a Feature

Features are there to keep your systems organised. They also provide neat visual debugging tools for your systems and keep them visually separated for inspection in your Unity hierarchy. Let's put our two systems together into a feature now. The order in which we add them will define the order in which they get executed when the program runs. Features require that you implement a constructor, where you can use the `Add()` method to add your systems.

**TutorialSystems.cs**
```csharp
using Entitas;

public class TutorialSystems : Feature
{
    public TutorialSystems(Contexts contexts) : base ("Tutorial Systems")
    {
        Add(new HelloWorldSystem(contexts));
        Add(new DebugMessageSystem(contexts));
    }
}
```

# Step 7 - Putting it all together

To make all this code actually execute we need to create a `MonoBehaviour` that we can add to an object in our Unity hierarchy. In your Source folder, create a new C# script and name it `GameController.cs`. This is our point of entry. It's responsible for creating, initializing and executing the systems. 

**GameController.cs**
```csharp
using Entitas;
using UnityEngine;

public class GameController : MonoBehaviour
{
    Systems _systems;

    void Start()
    {
        // get a reference to the contexts
        var contexts = Contexts.sharedInstance;
        
        // create the systems by creating individual features
        _systems = new Feature("Systems")
            .Add(new TutorialSystems(contexts));

        // call Initialize() on all of the IInitializeSystems
        _systems.Initialize();
    }

    void Update()
    {
        // call Execute() on all the IExecuteSystems and ReactiveSystems that were triggered last frame
        _systems.Execute();
        // call cleanup() on all the ICleanupSystems
        _systems.Cleanup();
    }
}
```

Once you've saved your script, create a new empty GameObject in your hierarchy and add your `GameController.cs` to it. Save your scene and press play.




