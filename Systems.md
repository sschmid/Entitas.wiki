# Systems
There are 3 different types of Systems:
- **IStartSystem:** Executes once (`system.Start()`)
- **IExecuteSystem:** Executes every frame (`system.Execute()`)
- **IReactiveSystem:** Executes when the observed group changes (`system.Execute(Entity[])`)

I recommend you create systems for each single task or behaviour in your application and execute them in a defined order. This helps to keep your app deterministic.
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

Entitas also provides a special system called `ReactiveSystem`, which is using an Group Observer under the hood. It holds changed entities of interest at your fingertips. Be sure to check out the [example projects](https://github.com/sschmid/Entitas-CSharp/wiki/Example-projects).
```cs
using Entitas;
using UnityEngine;

public class RenderPositionSystem : IReactiveSystem {
    public IMatcher trigger { get { return Matcher.AllOf(Matcher.Position, Matcher.View); } }
    public GroupEventType eventType { get { return GroupEventType.OnEntityAdded; } }

    public void Execute(Entity[] entities) {
        // Gets executed only if the observed group changed.
        // Changed entities are passed as an argument
        foreach (var e in entities) {
            var pos = e.position;
            e.view.gameObject.transform.position = new Vector3(pos.x, pos.y, pos.z);
        }
    }
}
```