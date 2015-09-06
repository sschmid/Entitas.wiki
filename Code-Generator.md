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

## Fixing compilation errors
Entitas code generator is based on Runtime reflection. The project has to compile before you can generate.
This is not an issue when you creating new components, however when it comes to changing or deleting components, your code might stop compiling. Here is a list of recipes how you can avoid bigger hassle while changing and deleting components.

1. Renaming Component properties is the easiest one. Just use rename refactoring of your IDE and generate. Things should not break because properties only affect method parameter names in the generated methods. Your code should be safe.
2. Renaming Component name. Again use rename refactoring of your IDE, but after generate you will get compile errors due to the fact that Component name is reflected in generated Method Names. This is in my experience easily fixable. However if you want to avoid the hassle you can go to the generated class after you rename refactored your component name and than perform rename refactoring on each method name. It is up to 7 method names. It is inconvenient, but not as inconvenient as solving compile errors. Press generate and you are good to go.
3. Adding new properties to component. This by itself is fine, However after generate you will get compile errors. Because 2 methods will get more parameters (AddXXX/ReplaceXXX). If your IDE lets you refactor method signature, than you are good. However if we are reasonable you have to change your code anyways so that you can add and replace components according to new set of properties. In this case having compile errors is actually a good thing.
4. Removing properties from component. This will directly lead to compilation errors because you probably used it somewhere already or at least the generated classes are using them. In this case you can just comment out implementation inside of (AddXXX/ReplaceXXX) methods of generated classes and fix your code which uses a property which you just removed. Press generate and you are good to go.
5. Deleting component. Delete the generated class completely, fix your code.
6. Renaming Pool names. Use rename refactoring of your IDE to rename Pool Attribute class name, than hit generate.