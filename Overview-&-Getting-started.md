# Entitas Modules
Entitas C# is modular so you can choose which modules to use in your project. In a pure C# project simply remove all Unity modules. In a Unity project use all modules and enjoy the seamless integration into Unity!

- **Entitas:** Contains the complete ECS, basically everything you need to get started
- **Entitas.CodeGenerator:** Contains the optional but highly recommended code generator
- **Entitas.Unity:** Contains the plugin based Entitas preferences panel for Unity
- **Entitas.Unity.CodeGenerator:** Plugs into the Entitas preferences panel and adds convenient menu items
- **Entitas.Unity.VisualDebugging:** Integrates Entitas into Unity. Inspect pools, entities, components and systems


# Overview
Entitas is fast, light and gets rid of unnecessary complexity. There are less than a handful classes you have to know to rocket start your game or application:

- Entity
- Pool
- Group
- Group Observer

```
+------------------+
|       Pool       |
|------------------|
|    e       e     |      +-----------+
|        e     e---|----> |  Entity   |
|  e        e      |      |-----------|
|     e  e       e |      | Component |
| e            e   |      |           |      +-----------+
|    e     e       |      | Component-|----> | Component |
|  e    e     e    |      |           |      |-----------|
|    e      e    e |      | Component |      |   Data    |
+------------------+      +-----------+      +-----------+
  |
  |
  |     +-------------+
  |     |      e      | Groups
  |     |   e     e   |
  +---> |        +------------+
        |     e  |    |       |
        |  e     | e  |  e    |
        +--------|----+    e  |
                 |     e      |
                 |  e     e   |
                 +------------+
```

After you've read the wiki, take a look at the [example projects](https://github.com/sschmid/Entitas-CSharp/wiki/Examples) to see Entitas in action. These projects illustrates how systems, groups, observers and entities all play together seamlessly.


### Entity
An entity is a container holding data to represent certain objects in your application. You can add, replace or remove data from entities in form of `IComponent`. Entities have corresponding events to let you know if components were added, replaced or removed.

Here's how you can interact with an entity. To enjoy a more natural and more readable API, simply use the code generator that comes with Entitas. In this example you can see some generated methods for `PositionComponent`, `HealthComponent`, `MovableComponent`.
```cs
entity.AddPosition(3, 7);
entity.AddHealth(100);
entity.isMovable = true;

entity.ReplacePosition(10, 100);
entity.ReplaceHealth(entity.health.health - 1);
entity.isMovable = false;

entity.RemovePosition();

var hasPos = entity.hasPosition;
var movable = entity.isMovable;
```

### Pool
The Pool is the factory where you create and destroy entities. Use it to filter entities of interest.
```cs
// Total components is kindly generated for you by the code generator
var pool = new Pool(ComponentIds.TotalComponents);
var entity = pool.CreateEntity();
entity.isMovable = true;

// Returns all entities having MovableComponent and PositionComponent.
// Matchers are also generated for you.
var entities = pool.GetEntities(Matcher.AllOf(Matcher.Movable, Matcher.Position));
foreach (var e in entities) {
    // do something
}
```

### Group
Groups enable super quick filtering on all the entities in the pool. They are continuously updated when entities change and can return groups of entities instantly. Imagine you have thousands of entities and you only want those who have a `PositionComponent` - just ask the pool for this group, it already has the result waiting for you in no time.
```cs
pool.GetGroup(Matcher.Position).GetEntities();
```
Both the group and getting the entities is cached, so even calling this method multiple times is super fast. Always try to use goups when possible. `pool.GetEntities(Matcher.Movable)` internally uses groups, too.

### Group Observer
The Group Observer provides an easy way to react to changes made in a group. Let's say you want to collect and process all the entities where a `PositionComponent` was added or replaced.
```cs
var group = pool.GetGroup(Matcher.Position);
var observer = group.CreateObserver(GroupEventType.OnEntityAdded);
```
```cs
foreach (var e in observer.collectedEntities) {
    // do something
}
observer.ClearCollectedEntities();
```

To stop observing, simply deactivate the observer.
```cs
observer.Deactivate();
```

## Processing entities with Systems
Implement `ISystem` to process your entities. I recommend you create systems for each single task or behaviour in your application and execute them in a defined order. This helps to keep your app deterministic.
```cs
using Entitas;

public class MoveSystem : IExecuteSystem, ISetPool {
    Group _group;

    public void SetPool(Pool pool) {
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

Entitas also provides a special system called `ReactiveSystem`, which is using an Group Observer under the hood. It holds changed entities of interest at your fingertips. Be sure to check out the [example projects](https://github.com/sschmid/Entitas-CSharp/wiki/Examples).
```cs
using Entitas;
using UnityEngine;

public class RenderPositionSystem : IReactiveSystem {
    public IMatcher GetTriggeringMatcher() {
        return Matcher.AllOf(Matcher.View, Matcher.Position);
    }

    public GroupEventType GetEventType() {
        return GroupEventType.OnEntityAdded;
    }

    public void Execute(Entity[] entities) {
        foreach (var e in entities) {
            var pos = e.position;
            e.view.gameObject.transform.position = new Vector3(pos.x, pos.y, pos.z);
        }
    }
}
```

