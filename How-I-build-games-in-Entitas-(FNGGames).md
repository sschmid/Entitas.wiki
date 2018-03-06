# This post is unfinished #

## Definitions

**Data**: The game *state*. Data such as health, inventory, experience, enemy type, ai state, movement speed etc.

**Logic**: The rules for how the data can be transformed. PlaceInInventory(), BuildItem(), FireWeapon() etc.

**View**: The code responsible for displaying the game state to the player, rendering, animation, audio, ui widget etc.

**Services**: Outside sources and sinks for information e.g. Pathfinding, Leaderboards, Anti-Cheat, Social, Physics, even the game engine itself. 
 
**Input**: Outside input to the simulation, usually via limited access to parts of the game logic e.g. controller / keyboard / mouse input, network input.

## Architecture

The core of any game is just a numerical simulation happening in a CPU. Every game is just a collection of data (the game's *state*) undergoing periodic numerical transformations (the game's *logic*). Game *state* includes things like score, health, xp, NPC dialog, inventories etc etc etc. The game's *logic* dictates the rules of the transformations that these data can undergo (calling `PlaceItemInInventory()` alters the game state in a defined manner). The entire simulation can exist without any additional layers.

In general, the difference between a game and a pure simulation is that there is an external user in the loop, with the ability to use the simulation logic to change the game state manually from the outside. With the addition of user, there also comes the requirement of communicating the state of the simulation to her. This is the "View Layer". The part of the code base that is responsible for communicationg the game state by rendering actors to the screen, playing audio, updating UI widgets etc. Without this layer there is no way the user can understand of meaninfully interact with the simulation. 

Most game architectures aim to actively maintain a distinction between the *logic and data* layers and the *view* layer. The idea is that the simulation layers shouldn't care or even know that they are being drawn on a screen. The method that determines how a player's health should change when they take damage should not contain code for rendering a blood effect on the screen or playing a pain sound effect. 

The way I maintain this separation is by structuring my project following the diagram below. I'll try to describe each part of the diagram and broadly how concepts like abstraction, through the use of interfaces, helps to acheive this.

![Architecture Diagram](https://i.imgur.com/RDWkaPX.png)

## Abstraction in action

Abstraction (in this specific case) is the process of removing strong coupling between *what* you want to do and *how* you want to do it. As a very simple example, let's imagine a function for writing out debug text somewhere the user can see it. 

**Naive approach**

The most naive approach, which i'm sure most readers will know to avoid already, would be to place a call to `Debug.Log` inside every system that needs to write a log message. This immediately introduces strong coupling all over our code base and makes it a nightmare to maintain.

**Problems with the naive approach**

What happens when you want to stop using `Debug.Log` in favour of a proper log-to-file solution? What about when you get around to adding an in-game debug console and I want to print messages to that as well? With the naive approach you have to go around your entire code base and start adding or replacing these method calls. This is a truly nightmarish problem in even a medium sized project.

You also have unreadable, confusing code. There is no separation of responsibilities. If you've ever completed one of Unity's example projects you'll probably have seen this and thought it's ok because Unity do it. I'm here to tell you *it's not ok*. You character controller shouldn't be parsing raw user input, tracking inventory, playing footstep sounds and posting messages on facebook as well as making your character move. It should just be making your character move. *Separate your concerns*. 

**Decoupled code - the Entitas approach**

You probably came to Entitas in the first place because you're all too familiar with these sorts of problems. So let's do it the Entitas way now to show how much better it is:

In Entitas we would probably acheive this by creating a `LogMessageComponent (string message)` and designing a `ReactiveSystem` that collects these messages and does the actual work. With this setup we can easily create an entity, hang the component on it and have it print the message to the console.

```csharp
using UnityEngine;
using Entitias; 
using System.Collections.Generic;

// debug message component
[Debug] 
public sealed class DebugLogComponent : IComponent {
    public string message;
}

// reactive system to handle messages
public class HandleDebugLogMessageSystem : ReactiveSystem<DebugEntity> {

    // collector: Debug.Matcher.DebugLog

    // filter: entity.hasDebugLog

    public void Execute (List<DebugEntity> entities) {
        foreach (var e in entities) {
            Debug.Log(e.debugLog.message);
            e.isDestroyed = true;
        }
    }
}
```

Now whenever something wants to create a log message it just creates an entity and the system takes care of it. We are free to change our implentation as many times as we like and we will only ever have to change the code in one place (inside that system).

**Problems with (pure) Entitas approach**

This approach will be sufficient for some users, especially in smaller projects like MatchOne. But it is not without problems of its own. We have added a strong dependency on UnityEngine because we are using its API inside our system. We have also written our implentation directly into our system. 

While this is no problem in the case of `Debug.Log()`, which is one line of code, what if part of your logging involved parsing a json file or sending the message over a network? Now you have lots of implentation-specific boiler-plate code in your systems. You also have a ton of dependencies and `using` statements all over the place (UnityEngine / JSON library / Networking Library etc). The code is more difficult to read and more resistant and error prone with respect to changes to your toolset. God forbid you ever have to change engine, that's a complete re-write of your game code.

## Interfaces by example

The way to solve these dependency and clarity problems in C# is through the use of interfaces. An interface is a like a contract. By telling the compiler you class implements an interface, you are saying "this class has the same public API as this interface". 

When i write interfaces I am thinking "what information or functionality does my game need from this thing?", then I try to come up with a descriptive, simple API for it. For a logging service we might only want one method, a simple `LogMessage(string message)`. Expressed as an interface that looks like this:

```csharp
// the interface 
public interface ILogService {
    void LogMessage(string message);
}

// a class that implements the interface
using UnityEngine;
public class UnityDebugLogService : ILogService {
    public void LogMessage(string message) {
        Debug.Log(message);
    }
}

// another class that does things differently but still implements the interface
using SomeJsonLib;
public class JsonLogService : ILogService {
    string filepath;
    string filename;
    bool prettyPrint;
    // etc...
    public void LogMessage(string message) {
        // open file
        // parse contents
        // write new contents
        // close file
    }
}
```

By saying your class implements `ILogService` you are guaranteeing to the compiler that it has the method `void LogMessage(string message)`. This means you can use it in the reactive system as before. This system only sees the interface `ILogService`. If we pass in a `JsonLogService` to the system, we will get a json file with our log messages in it, but we won't be able to access the public string fields of the `JsonLogService` class since they're not included in the interface. Note that now we have pass in an instance of `ILogService` to the system's constructor. I'll return to this later.

```csharp
// the previous reactive system becomes 
public class HandleDebugLogMessageSystem : ReactiveSystem<DebugEntity> {

    ILogService _logService;
    
    // contructor needs a new argument to get a reference to the log service
    public HandleDebugLogMessageSystem(Contexts contexts, ILogService logService) {
         // could be a UnityDebugLogService or a JsonLogService
        _logService = logService; 
    }
    
    // collector: Debug.Matcher.DebugLog
    // filter: entity.hasDebugLog

    public void Execute (List<DebugEntity> entities) {
        foreach (var e in entities) {
            _logService.LogMessage(e.DebugLog.message); // using the interface to call the method
            e.isDestroyed = true;
        }
    }
}
```

A more complex example from my projects is `IInputService`. Again, I am thinking, what do i need to know about the user input? Can i define a simple set of properties and methods that would get me what i need? Here is part of my interface:

```csharp
// interface
public interface IInputService {
    Vector2D leftStick {get;}
    Vector2D rightStick {get;}
    bool action1WasPressed {get;}
    bool action1IsPressed {get;}
    bool action1WasReleased {get;}
    float action1PressedTime {get;}
    // ... and a bunch more
}

// (partial) unity implentation
using UnityEngine;
public class UnityInputService : IInputService {
   // thank god we can hide this ugly unity api in here
   Vector2D leftStick {get {return new Vector2D(Input.GetAxis('horizontal'), Input.GetAxis('Vertical'));} }
   // you must implement ALL properties from the interface
   // ... 
}
```

I can now write an `EmitInputSystem` to pull the input data into Entitas. Now it is game data that can be reacted on to do other things. The beauty of this approach is that i can swap out my unity implentation for one that uses an asset store solution such as InControl without changing any game code. Notice that in the system below the code only queries the interface.

```csharp
public class EmitInputSystem : IInitalizeSystem, IExecuteSystem {    
    Contexts _contexts;
    IInputService _inputService; 
    InputEntity _inputEntity;
    
    // contructor needs a new argument to get a reference to the log service
    public EmitInputSystem (Contexts contexts, IInputService inputService) {
        _contexts = contexts;
        _inputService= inputService;
    }

    public void Initialize() {
        // use unique flag component to create an entity to store input components        
        _contexts.input.isInputManger = true;
        _inputEntity = _contexts.input.inputEntity;
    }

    // clean simple api, 
    // descriptive, 
    // obvious what it does
    // resistant to change
    // no using statements
    public void Execute () {
        inputEntity.isButtonAInput = _inputService.button1Pressed;
        inputEntity.ReplaceLeftStickInput(_inputService.leftStick);
        // ... lots more queries
    }
}
```

## Inversion of control

The major problem here is that now we have to get an reference to an instance of the service interface into the system somehow. In the above examples I've passed it in via the constructor, but this would lead to lots of systems with different constructors. What we'd like is to have our service instances to be globally accessible. We'd also like to have only one place in our code base, somewhere near application start, where we decide *which* implementations of these interfaces we will use. From there we need to create instances of them and make them globally accessible so they can be queried in systems without having to pass them into every individual constructor.

My approach to this is to first create a helper class that has a reference to each service in it:

*Services.cs*
```csharp
public class Services
{
    public readonly IViewService View;
    public readonly IApplicationService Application;
    public readonly ITimeService Time;
    public readonly IInputService Input;
    public readonly IAiService Ai;
    public readonly IConfigurationService Config;
    public readonly ICameraService Camera;
    public readonly IPhysicsService Physics;

    public Services(IViewService view, IApplicationService application, ITimeService time, IInputService input, IAiService ai, IConfigurationService config, ICameraService camera, IPhysicsService physics)
    {
        View = view;
        Application = application;
        Time = time;
        Input = input;
        Ai = ai;
        Config = config;
        Camera = camera;
        Physics = physics;
    }

    public void Update()
    {
        Input.Update();
    }
}
```

Now in my game controller I can simply initialise it as follows:

```csharp
var _services = new Services(
    new UnityViewService(), // responsible for creating gameobjects for views
    new UnityApplicationService(), // gives app functionality like .Quit()
    new UnityTimeService(), // gives .deltaTime, .fixedDeltaTime etc
    new InControlInputService(), // provides user input
    // next two are monobehaviours attached to gamecontroller
    GetComponent<UnityAiService>(), // async steering calculations
    GetComponent<UnityConfigurationService>(), // editor accessable global config
    new UnityCameraService(), // camera bounds, zoom, fov, orthsize etc
    new UnityPhysicsService() // raycast, checkcircle, checksphere etc.
);
```

In my `MetaContext` I have a set of unique components that hold instances of these interfaces. For example: 

```csharp
[Meta, Unique]
public sealed class TimeServiceComponent : IComponent {
    public ITimeService instance;
}
```

Finally I have a Feature, the very first to run in my systems heirarchy, called `ServiceRegistrationSystems`. This takes in an extra `Services` argument in its constructor, then passes the services down to initialize systems. These systems simple assign the instances in `Services` to the unique components in the meta context. 

*ServiceRegistrationSystems.cs*
```csharp
public class ServiceRegistrationSystems : Feature
{
    public ServiceRegistrationSystems(Contexts contexts, Services services)
    {
        Add(new RegisterViewServiceSystem(contexts, services.View));
        Add(new RegisterTimeServiceSystem(contexts, services.Time));
        Add(new RegisterApplicationServiceSystem(contexts, services.Application));
        Add(new RegisterInputServiceSystem(contexts, services.Input));
        Add(new RegisterAiServiceSystem(contexts, services.Ai));
        Add(new RegisterConfigurationServiceSystem(contexts, services.Config));
        Add(new RegisterCameraServiceSystem(contexts, services.Camera));
        Add(new RegisterPhysicsServiceSystem(contexts, services.Physics));
        Add(new ServiceRegistrationCompleteSystem(contexts));
    }
}
```

*Example of one of the registration systems*
```csharp
public class RegisterTimeServiceSystem : IInitializeSystem
{
    private readonly MetaContext _metaContext;
    private readonly ITimeService _timeService;

    public RegisterTimeServiceSystem(Contexts contexts, ITimeService timeService)
    {
        _metaContext = contexts.meta;
        _timeService = timeService;
    }

    public void Initialize()
    {
        _metaContext.ReplaceTimeService(_timeService);
    }
}
```

The result is we now have global access to the service instances through the Contexts instance (`_contexts.meta.timeService.instance`). We also created all of them in one place, so it is trivial to go back, change implentation or mock up dummy implentations for tests. You could also easily use compiler directives to give you platform specific, or debug-build specific implentations. 


## View Layer Abstraction

We've looked at the service intefaces from left of the diagram, now let's take a look at the View interfaces. As we've  said, the View layer is the stuff concerned with displaying the game state to the player - animations, sounds, sprites, meshes, renderers etc.












