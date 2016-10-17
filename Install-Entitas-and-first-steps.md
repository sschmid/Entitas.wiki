# Install Entitas
Each [release](https://github.com/sschmid/Entitas-CSharp/releases) is published with zip files which contain all source files you need:

- For C# projects use [**Entitas-CSharp.zip**](https://github.com/sschmid/Entitas-CSharp/blob/master/bin/Entitas-CSharp.zip?raw=true)
- For Unity projects use [**Entitas-Unity.zip**](https://github.com/sschmid/Entitas-CSharp/blob/master/bin/Entitas-Unity.zip?raw=true)

# First steps

### C# project
The easiest way to get started with a new C# project is to download the working sample project [EntitasPure](https://github.com/sschmid/EntitasPure). It's a simple project with the code generator already set up.

Alternatively follow these steps:
Add the contents of Entitas-CSharp.zip to your project. If you want to use the code generator you can create yourself a simple helper console application which you can run as a post compile command. 

```csharp
using System;
using System.Reflection;
using Entitas;
using Entitas.CodeGenerator;

class MainClass {
    public static void Main(string[] args) {
        generate();
    }

    static void generate() {

        // All code generators that should be used
        var codeGenerators = new ICodeGenerator[] {
            new ComponentIndicesGenerator(),
            new ComponentExtensionsGenerator(),
            new PoolAttributesGenerator(),
            new PoolsGenerator(),
            new BlueprintsGenerator()
        };

        // Specify all pools
        var poolNames = new [] { "Core", "Meta" };

        // Specify all blueprints
        var blueprintNames = new string[0];

        var assembly = Assembly.GetAssembly(typeof(Entity));
        var provider = new TypeReflectionProvider(assembly.GetTypes(), poolNames, blueprintNames);

        const string path = "../../Generated/";
        var files = CodeGenerator.Generate(provider, path, codeGenerators);

        foreach (var file in files) {
            Console.WriteLine(file.generatorName + ": " + file.fileName);
        }

        Console.WriteLine("Done. Press any key...");
        Console.Read();
    }
}
```

The project file must be updated in order to recognize the generated files. Add this to your .csproj

```
<ItemGroup>
  <Compile Include="Generated\*.cs" />
</ItemGroup>
```

### Unity project
Copy the contents of Entitas-Unity.zip to your Assets folder in your project.

Open the Entitas Preferences from the Menu Bar -> Entitas -> Preferences...

![Entitas Preferences](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity.VisualDebugging-Preferences.png)

Specify all the paths and set everything up to your liking. Use the generate button or the menu item

![Menu Generate](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity-MenuItems.png)

# Done. You're awesome! 🎉
Add pools, write some components and systems and make an awesome game. Feel free to share what you've created with Entitas in the [Community Section in the Wiki](https://github.com/sschmid/Entitas-CSharp/wiki/Games-and-Examples) and use [#madeWithEntitas](https://twitter.com/hashtag/madeWithEntitas) in your Tweets so we can all enjoy playing your game or learn from it!

https://github.com/sschmid/Entitas-CSharp/wiki/Games-and-Examples