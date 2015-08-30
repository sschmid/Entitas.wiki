# Generate your first component
Let's create our first custom component and let the Code Generator do its magic!

### Step 1
Open the Entitas preferences and set the `Generated Folder` path where the Code Generator should save files.

![Entitas.Unity.CodeGenerator](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity.CodeGenerator.disabledCodeGenerators.png)

### Step 2
Create a new class and implement `IComponent`

```csharp
using Entitas;

public class PositionComponent : IComponent {
    public float x;
    public float y;
    public float z;
}
```

### Step 3
Select `Entitas/Generate`

![Entitas.Unity.CodeGenerator](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity-MenuItems.png)

### Step 4
Have fun!

```csharp
var pool = new Pool(ComponentIds.TotalComponents);
var e = pool.CreateEntity();

e.AddPosition(1f, 2f, 3f);
e.ReplacePosition(3f, 2f, 1f);
e.RemovePosition();

var posX = e.position.x;
var hasPosition = e.hasPosition;
```

For more code examples see [Code Generator](https://github.com/sschmid/Entitas-CSharp/wiki/Code-Generator)