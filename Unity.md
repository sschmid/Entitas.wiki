# Entitas.Unity.CodeGenerator

Entitas.Unity.CodeGenerator extends Unity with a menu item that generates code with a single click.

![Entitas Header](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/MenuItems.png)

It also plugs into the Entitas preferences, where you can specify the path to the folder, where the generated files should be saved. You can specify multiple pools and the corresponding PoolAttributes will be generated for you.

![Entitas Preferences](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Entitas-Preferences.png)

# Entitas.Unity.VisualDebugging
Visual Debugging enables you to actually see and inspect all of your entities in the Unity Editor. To enable this feature just use `DebugPool` instead of `Pool`. That's it!

```cs
#if (UNITY_EDITOR)
var pool = new DebugPool(ComponentIds.TotalComponents);
DontDestroyOnLoad(pool.entitiesContainer);
#else
var pool = new Pool(ComponentIds.TotalComponents);
#endif
```

Once you use the `DebugPool` all pools and their entities will automatically show up in the hierarchy.

![Entitas Visual Debug Hierarchy](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/VisualDebug-Hierarchy.png)

Although entities are no GameObjects and components are no MonoBehaviours you can inspect them as if they were. All components of the selected entity are listed and all their fields are exposed. You can manipulate or remove components at runtime and even destroy the entity. All the default Unity drawers are supported and you can easily create your own `ITypeDrawer` to draw custom objects. [Take a look at these example implementations](https://github.com/sschmid/Entitas-CSharp/tree/develop/Entitas.Unity.VisualDebugging/Assets/Entitas.Unity.VisualDebugging/Editor/TypeDrawer)

![Entitas Visual Debug Inspector](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/VisualDebug-Inspector.png)

When you select multiple entities, you can manually destroy some of them or batch destroy all of them.

![Entitas Visual Debug MultiTarget](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/VisualDebug-MultiTarget.png)

Entitas.Unity.VisualDebugging also plugs into the Entitas preferences, where you can specify the folders where you want to save the generated IDefaultInstanceCreator and ITypeDrawer implementations.

![Entitas Preferences](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Entitas-Preferences.png)

Give it a try and checkout the [example project](https://github.com/sschmid/Entitas-CSharp-Example.git)

![Entitas Visual Debug Inspector Example](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/VisualDebug-Inspector-Example.png)
![Entitas Visual Debug Inspector Example2](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/VisualDebug-Inspector-Example2.png)
