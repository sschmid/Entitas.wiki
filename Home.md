# Quick Start

## Download Entitas
Each [release](https://github.com/sschmid/Entitas-CSharp/releases) is published with zip files which contain all source files you need:

- For C# projects use [**Entitas-CSharp.zip**](https://github.com/sschmid/Entitas-CSharp/blob/master/Build/deploy/Entitas-CSharp.zip?raw=true)
- For Unity projects use [**Entitas-Unity.zip**](https://github.com/sschmid/Entitas-CSharp/blob/master/Build/deploy/Entitas-Unity.zip?raw=true)

***
**UPGRADE NOTICE:** Some important terminology has changed in recent updates to Entitas. The most significant change is that `Pool` has been renamed to `Context`. This means all references to the `Pool/Pools` in older documentation or tutorials is now referring to the `Context/Contexts` in Entitas [v0.36.0](https://github.com/sschmid/Entitas-CSharp/releases/tag/0.36.0) and newer. Please read the [Upgrade Guide](https://github.com/sschmid/Entitas-CSharp/blob/master/EntitasUpgradeGuide.md) for more information on how to upgrade older projects.
***

## Setup Your Project

### C# Project
The easiest way to get started with a new C# project is to download the working sample project [EntitasPure](https://github.com/sschmid/EntitasPure). It's a simple project with the code generator already set up.

Alternatively follow these steps:
Add the contents of Entitas-CSharp.zip to your project. If you want to use the code generator you can create yourself a simple helper console application which you can run as a post compile command.

See [EntitasPure Program.cs](https://github.com/sschmid/EntitasPure/blob/master/CodeGenerator/Program.cs)

The project file must be updated in order to recognize the generated files. Add this to your .csproj

See [EntitasPure.csproj](https://github.com/sschmid/EntitasPure/blob/master/EntitasPure/EntitasPure.csproj#L104-L106)

```
<ItemGroup>
  <Compile Include="Generated\**\*.cs" />
</ItemGroup>
```

### Unity Project
Copy the contents of the **Entitas-Unity.zip** file you just downloaded into the Assets folder of your Unity game project. It's best to place this in a sub-folder like _Assets/Libraries/Entitas_ for organization, but you can place it anywhere in the project. Then open Entitas Preferences from the Menu Bar -> Entitas -> Preferences...

![Entitas Preferences](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity.VisualDebugging-Preferences.png)

Specify all the paths and set everything up to your liking. Use the generate button or the menu item

![Menu Generate](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity-MenuItems.png)

## Done. You're awesome! 🎉
Add contexts, write some components and systems and make an awesome game. Feel free to share what you've created with Entitas in the [Community Section in the Wiki](https://github.com/sschmid/Entitas-CSharp/wiki/Games-and-Examples) and use [#madeWithEntitas](https://twitter.com/hashtag/madeWithEntitas) in your Tweets so we can all enjoy playing your game or learn from it!

https://github.com/sschmid/Entitas-CSharp/wiki/Example-projects