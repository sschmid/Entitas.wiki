# Should I store references to entities inside components?
Answer: No! Storing direct references to other entities is not recommended. Instead make use of the PrimaryEntityIndex along with a unique entity ID generator to create an `IdComponent`. In your game controller you can subscribe to the `OnEntityCreated` event on each of your contexts to invoke your id generator and assign an IdComponent to the newly create entity. Below is an example of such a system using an integer IdComponent which takes its value from a unique integer on each entity (its creationIndex).

```csharp
[Game, Input, Ui] 
public class IdComponent {
    public int id;
}

// define an interface for an entity with an Id
public interface IdEntity : IEntity, IId {}
// declare that your various entities implement the interface
public partial class GameEntity : IIdEntity {}
public partial class InputEntity : IIdEntity {}
public partial class UiEntity : IIdEntity {}

// GameController
```csharp
public class GameController : MonoBehaviour
{
    private Systems _systems;

    void Start()
    {
        Contexts contexts = Contexts.sharedInstance;
        foreach (var context in contexts.allContexts)
        {
            context.OnEntityCreated += AddId;
        }

        _systems = CreateSystems(contexts);
        _systems.Initialize();
    }

    void Update()
    {
        _systems.Execute();
        _systems.Cleanup();
    }

    private static Systems CreateSystems(Contexts contexts)
    {
        return new Feature("Systems"); // Add systems
    }

    private void AddId(IContext context, IEntity entity)
    {
        IIdEntity e = entity as IIdEntity;
        if (entity != null)
        {
            e.AddId(entity.creationIndex);
        }
    }
}
```

# To Do

#### Q: Compiler errors!! Help!
(Some answers in [#395](https://github.com/sschmid/Entitas-CSharp/issues/395))

## Unity3D Qs

### Physics?? FixedUpdate()??
See [#402](https://github.com/sschmid/Entitas-CSharp/issues/402)
See [#378](https://github.com/sschmid/Entitas-CSharp/issues/378)

(issue links should be summarized and presented on the page)