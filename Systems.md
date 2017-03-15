# Systems
There are 3 different types of Systems:
- **IInitializeSystem:** Executes once (`system.Initialize()`)
- **IExecuteSystem:** Executes every frame (`system.Execute()`)
- **ReactiveSystem<Entity>:** Executes when the observed group changed (`system.Execute(Entity[])`)

I recommend you create systems for each single task or behaviour in your application and execute them in a defined order. This helps to keep your app deterministic.

```csharp
var systems = new Systems()
    .Add(pool.CreateSystem(new SomeInitializeSystem()))
    .Add(pool.CreateSystem(new SomeReactiveSystem()))
    .Add(pool.CreateSystem(new SomeExecuteSystem()));
```

Note that there is no semicolon after creating Systems, each system is added in a [fluent interface-style](https://en.wikipedia.org/wiki/Fluent_interface). Get inspired by Match-One [GameController.cs](https://github.com/sschmid/Match-One/blob/master/Assets/Scripts/GameController.cs)

# InitializeSystem
Initialize systems run once at the start of your program. They implement the interface `IInitializeSystem`, which defines the method `Initialize()`. This is where you set up your initial game state, in a similar way to Unity's `Start()` method. 

```csharp
using Entitas;

public class MyInitSystem : IInitializeSystem {

    public void Initialize() {
        // Initialization code here
    }

}
```

# ExecuteSystem
Execute systems run once per frame. They implement the interface `IExecuteSystem`, which defines the method `Execute()`. This is where you put code that needs to run every frame, similar to Unity's `Update()` method. 

```csharp
using Entitas;

public class MyExecSystem : IExecuteSystem {

    public void Execute() {
        // per-frame code goes here
    }

}
```

# ReactiveSystem
Entitas also provides a special system called `ReactiveSystem`, which is using an Group Observer under the hood. It holds changed entities of interest at your fingertips. Imagine you have 100 fighting units on the battlefield but only 10 of them changed their position. Instead of using a normal IExecuteSystem and updating all 100 views depending on the position you can use a IReactiveSystem which will only update the views of the 10 changed units. So efficient :).

Unlike the other systems, ReactiveSystems inherit from a base class ReactiveSystem<TEntity> instead of implementing an interface. Entitas generates an entity Type for each context in your game. If your contexts are `Game`, `GameState` and `Input`, Entitas generates three types: `GameEntity`, `GameStateEntity` and `InputEntity`. Reactive systems require that you provide the specific context and associated entity type to which they react. 

The base class defines some abstract methods you must implement. First you must create a constructor that calls the base constructor and provides it with the appropriate context. You must override 3 methods: `GetTrigger()` returns a collector, this tells the system what events to react to. `Filter()` performs a final check on the entities returned by the collector, ensuring they have the required components attached before `Execute()` is called on each of them. `Execute()` is where the bulk of your game logic resides. 

# Example ReactiveSystem
Below is an example Reactive system that operates in the `Game` context. In this context we have defined two components: `PositionComponent` which stores coordinates on a 2D integer grid and `ViewComponent` which stores a unity GameObject which is responsible for visualization:

```csharp
using Entitas;
using UnityEngine;

[Game]
PositionComponent : IComponent {
    int x;
    int y;
}

[Game]
ViewComponent : IComponent {
    GameObject gameObject;
}
```

The example system listens for changes to Entities' `PositionComponent`. The collector gathers all of the entities whose position has changed in the previous frame (via `entity.ReplacePosition(x, y)`). These Entities are passed through the filter to check that they also have a View added (and therefore a GameObject to move). The entities that have both a changed position and a view have their view GameObject moved to their new position.

```csharp
public class RenderPositionSystem : ReactiveSystem<GameEntity>
{
    // ctor is called during GameController.CreateSystems()
    // this system operates on the Game context so pass this to the base ctor
    public RenderPositionSystem(Contexts contexts) : base(contexts.game) {
    }

    // our collector gathers entities whose Position component has changed
    protected override Collector<GameEntity> GetTrigger(IContext<GameEntity> context)
    {
        return context.CreateCollector(GameMatcher.Position);
    }

    // filter to ensure entity has a view component and that its position component has
    // not been removed by another system since it was collected
    protected override bool Filter(GameEntity entity)
    {
        return entity.hasView && entity.hasPosition;
    }

    // walk the list of entities and move their view GameObject
    protected override void Execute(List<GameEntity> entities)
    {
        foreach (GameEntity e in entities)
        {
            var pos = e.gridPosition.position;
            e.view.gameObject.transform.position = new Vector3(pos.x, pos.y, 0);
        }
    }
}
``` 
