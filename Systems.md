# Systems
There are 3 different types of Systems:
- **IInitializeSystem:** Executes once (`system.Initialize()`)
- **IExecuteSystem:** Executes every frame (`system.Execute()`)
- **IReactiveSystem:** Executes when the observed group changed (`system.Execute(Entity[])`)

I recommend you create systems for each single task or behaviour in your application and execute them in a defined order. This helps to keep your app deterministic.

```csharp
var systems = new Systems()
    .Add(pool.CreateSystem(new SomeInitializeSystem()))
    .Add(pool.CreateSystem(new SomeInitializeSystem>()))
    .Add(pool.CreateSystem(new SomeReactiveSystem>()))
    .Add(pool.CreateSystem(new SomeExecuteSystem>()));
```

Note that there is no semicolon after creating Systems, each system is added in a [fluent interface-style](https://en.wikipedia.org/wiki/Fluent_interface). Get inspired by Match-One [GameController.cs](https://github.com/sschmid/Match-One/blob/master/Assets/Scripts/GameController.cs)

# Example MoveSystem

```csharp
using Entitas;

public class MoveSystem : IExecuteSystem, ISetPool {
    Group _group;

    // Implement ISetPool to get the pool used when calling
    // pool.CreateSystem<MoveSystem>();
    public void SetPool(Pool pool) {
        // Get the group of entities that have a Move and Position component
        _group = pool.GetGroup(Matcher.AllOf(Matcher.Move, Matcher.Position));
    }

    public void Execute() {
        foreach (var e in _group.GetEntities()) {
            var move = e.move;
            var pos = e.position;
            e.ReplacePosition(pos.x, pos.y + move.speed, pos.z);
        }
    }
}
```

# ReactiveSystem
Entitas also provides a special system called `ReactiveSystem`, which is using an Group Observer under the hood. It holds changed entities of interest at your fingertips. Imagine you have 100 fighting units on the battlefield but only 10 of them changed their position. Instead of using a normal IExecuteSystem and updating all 100 views depending on the position you can use a IReactiveSystem which will only update the views of the 10 changed units. So efficient :)

```csharp
using Entitas;
using UnityEngine;

public class RenderPositionSystem : IReactiveSystem {
    public TriggerOnEvent trigger { get { return Matcher.AllOf(Matcher.Position, Matcher.View).OnEntityAdded(); } }

    public void Execute(List<Entity> entities) {
        // Gets executed only if the observed group changed.
        // Only changed entities are passed as an argument
        foreach (var e in entities) {
            var pos = e.position;
            e.view.gameObject.transform.position = new Vector3(pos.x, pos.y, pos.z);
        }
    }
}
```