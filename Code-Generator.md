# Entitas.CodeGenerator
The Code Generator generates classes and methods for you, so you can focus on getting the job done. It radically reduces the amount of code you have to write and improves readability by a huge magnitude. It makes your code less error-prone while ensuring best performance. I strongly recommend using it!

The Code Generator is flexible and can be customized to fit your needs. In a pure C# project, simply choose your generators [like this.](https://github.com/sschmid/Entitas-CSharp/blob/develop/Entitas.CodeGenerator/Program.cs)
In a Unity project you can set up the Code Generator by selecting desired generators:

![Entitas.Unity.CodeGenerator](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity.CodeGenerator.disabledCodeGenerators.png)

## Customizing and extending the Code Generator
You can easily implement your own generators by implementing one of the available `ICodeGenerator`
- IComponentCodeGenerator
- IPoolCodeGenerator
- ISystemCodeGenerator

## ComponentExtensionsGenerator
This Code Generator is smart and produces different output based on the content of the component. The Code Generator differentiates between four types:
- standard component with public fields (e.g. PositionComponent)
- single standard component that is meant to exist only once in the pool (e.g. UserComponent)
- flag component without any fields (e.g. MovableComponent)
- single flag component that is meant to exist only once in the pool (e.g. AnimatingComponent)

#### Standard component (e.g. PositionComponent)

```csharp
public class PositionComponent : IComponent {
    public int x;
    public int y;
    public int z;
}
```

You get

```csharp
var pos = e.position;
var has = e.hasPosition;

e.AddPosition(x, y, z);
e.ReplacePosition(x, y, z);
e.RemovePosition();
```

#### Single standard component (e.g. UserComponent)

```csharp
[SingleEntity]
public class UserComponent : IComponent {
    public string name;
    public int age;
}
```

You get

```csharp
// all from standard component plus methods for the pool

var e = pool.userEntity;
var name = pool.user.name;
var has = pool.hasUser;

pool.SetUser("John", 42);
pool.ReplaceUser("Max", 24);
pool.RemoveUser();
```

#### Flag component (e.g. MovableComponent)

```csharp
public class MovableComponent : IComponent {}
```

You get

```csharp
var movable = e.isMovable;
e.isMovable = true;
e.isMovable = false;
```

#### Single flag component (e.g. AnimatingComponent)

```csharp
[SingleEntity]
public class AnimatingComponent : IComponent {}
```

You get

```csharp
// all from flag component plus methods for the pool

var e = pool.animatingEntity;
var isAnimating = pool.isAnimating;
pool.isAnimating = true;
pool.isAnimating = false;
```