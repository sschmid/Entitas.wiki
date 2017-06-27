# (Q) I Edited A Component, Now I Have Compile Errors and I Can't Generate, Help!
Entitas code generation uses reflection, so it requires a solution with no compile errors. Renaming or editing components break links in generated code and cause compile errors, preventing you from regenerating your code.

## Editing Components Guide
You **can** rename component fields safely without regeneration as long as you apply rename-refactoring (i.e. you change the name in the rest of your code base at the same time). 

You **cannot** rename components or add/delete fields in components without breaking the generated code. Here is a guide to dealing with this problem:

1. Create a folder called "StreamingAssets" in your assets folder (or just create a folder outside of your unity project where your code won't be compiled).
2. Move all your Entitas code (Components/Systems/GameController) into this folder leaving only your "Generated" folder, where entitias generated code is found.
3. Delete the entire contents of the generated folder, but leave the folder itself in place.
4. Generate (this will create the contexts and feature classes again.
5. Move your components back to their original location and perform your renaming and refactoring.
6. Generate again (this creates all the component files)
7. Move the rest of your code (Systems/GameController) back into your project.
8. Fix errors in your systems if the changes you made cause any.
9. Your done!

This process is a workaround until we have the Roslyn code generator. It is not ideal, but the whole process only takes a minute or so once you've done it a few times. See also: [Code Generator - Compile Errors](https://github.com/sschmid/Entitas-CSharp/wiki/Code-Generator#fixing-compilation-errors)


# (Q) Should I store references to entities inside components?
Storing direct references to other entities is not recommended ([why?](https://medium.com/@icex33/let-s-talk-about-relationships-in-entitas-csharp-2aee8efda8b6)). Instead make use of the PrimaryEntityIndex along with a unique entity ID generator to create an `IdComponent`. In your game controller you can subscribe to the `OnEntityCreated` event on each of your contexts to invoke your id generator and assign an IdComponent to the newly created entity. Below is an example of such a system using an integer IdComponent which takes its value from a unique integer on each entity (its creationIndex).

*Components.cs*
```csharp
[Game, Input, Ui] 
public class IdComponent {
    [PrimaryEntityIndex]
    public int value;
}
```

To auto-assign ids on entity creation do the following

*Game Controller.cs*
```csharp
// define an interface for an entity with an Id
public interface IdEntity : IEntity, IId {}
// declare that your various entities implement the interface
public partial class GameEntity : IIdEntity {}
public partial class InputEntity : IIdEntity {}
public partial class UiEntity : IIdEntity {}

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

        // ... systems init
    }

    // systems update

    // add an id to every entity as it's created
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

To find an entity using its ID, call `context.GetEntityWithId(id);`. If it is null the entity was not found.



# To Do
## Unity3D Qs

### Physics?? FixedUpdate()??
See [#402](https://github.com/sschmid/Entitas-CSharp/issues/402)
See [#378](https://github.com/sschmid/Entitas-CSharp/issues/378)

(issue links should be summarized and presented on the page)