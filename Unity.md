# Entitas.Unity.CodeGenerator

Entitas.Unity.CodeGenerator extends Unity with a menu item that generates code with a single click.

![Entitas.Unity.CodeGenerator](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity-MenuItems.png)

It also plugs into the Entitas preferences, where you can specify the path to the folder, where the generated files should be saved. You can specify multiple pools and the corresponding Pools and PoolAttributes will be generated for you.

![Entitas.Unity.VisualDebugging-Preference](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity.VisualDebugging-Preference.png)

# Entitas.Unity.VisualDebugging
Visual Debugging enables you to actually see and inspect all of your entities in the Unity Editor. Use the generated `Pools.pool` or use `DebugPool` instead of `Pool`. That's it!

```cs
var pool = Pools.pool;
```

```cs
#if (UNITY_EDITOR)
var pool = new DebugPool(ComponentIds.TotalComponents);
DontDestroyOnLoad(pool.entitiesContainer);
#else
var pool = new Pool(ComponentIds.TotalComponents);
#endif
```

Once you use the `DebugPool` all pools and their entities will automatically show up in the hierarchy.

![Entitas.Unity.VisualDebugging-Preferences-Hierarchy](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity.VisualDebugging-Preferences-Hierarchy.png)

![Entitas.Unity.VisualDebugging-DebugPool](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity.VisualDebugging-DebugPool.png)

Although entities are no GameObjects and components are no MonoBehaviours you can inspect them as if they were. All components of the selected entity are listed and all their fields are exposed. You can manipulate or remove components at runtime and even destroy the entity. All the default Unity drawers are supported and you can easily create your own `ITypeDrawer` to draw custom objects. [Take a look at these implementations](https://github.com/sschmid/Entitas-CSharp/tree/develop/Entitas.Unity.VisualDebugging/Assets/Entitas.Unity.VisualDebugging/Editor/TypeDrawer)

![Entitas.Unity.VisualDebugging-Entity](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity.VisualDebugging-Entity.png)

When you select multiple entities, you can manually destroy some of them or batch destroy all of them.

![Entitas.Unity.VisualDebugging-Entity-MultiTarget](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity.VisualDebugging-Entity-MultiTarget.png)

Entitas.Unity.VisualDebugging also plugs into the Entitas preferences, where you can specify the folders where you want to save the generated IDefaultInstanceCreator and ITypeDrawer implementations.

When using `DebugSystems` instead of `Systems` you can easily monitor all your systems and identify slow systems.

![Entitas.Unity.VisualDebugging-DebugSystems](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity.VisualDebugging-DebugSystems.png)

Give it a try and checkout the [example projects](https://github.com/sschmid/Entitas-CSharp/wiki/Examples)