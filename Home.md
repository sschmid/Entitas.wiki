# [_Help!_ I have a question (Gitter)](https://gitter.im/sschmid/Entitas-CSharp)

Alternatively, you may use the [Issue Tracker](https://github.com/sschmid/Entitas-CSharp/issues).

# Upgrade Notice

## Regarding terminology `Context` was previously `Pool`

* Since Entitas [v0.36.0](https://github.com/sschmid/Entitas-CSharp/releases/tag/0.36.0) `Pool` has been renamed to `Context`
* All references to `Pool/Pools` in older documentation or tutorials should be interpreted as `Context/Contexts`. 
* See the [Upgrade Guide](https://github.com/sschmid/Entitas-CSharp/blob/master/EntitasUpgradeGuide.md) for more information on how to upgrade older projects.

# Installation

## 1. Download Entitas 

* Each [release](https://github.com/sschmid/Entitas-CSharp/releases) is published with zip files which contain all source files you need
    * For C# projects use [**Entitas-CSharp.zip**](https://github.com/sschmid/Entitas-CSharp/blob/master/Build/deploy/Entitas-CSharp.zip?raw=true)
    * For Unity projects use [**Entitas-Unity.zip**](https://github.com/sschmid/Entitas-CSharp/blob/master/Build/deploy/Entitas-Unity.zip?raw=true)

## 2. Setup

### Setup for Unity3D

1. Copy the contents of the **Entitas-Unity.zip** into the Assets folder of your Unity project. 
    * It's best to place this in a sub-folder like `Assets/Libraries/Entitas` for organization, but you can place it anywhere in the project.
2. Open the Entitas Preferences from the Menu Bar -> Entitas -> Preferences
3. Specify all the paths and set everything up to your liking
4. Use the generate button or the menu item

<img src="https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity.VisualDebugging-Preferences.png" height="400">
<img src="https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Entitas.Unity-MenuItems.png" width="400">

### Setup for a C# project
* **Option A:** Use the [EntitasPure](https://github.com/sschmid/EntitasPure) sample project 
* **Option B:**
    1. Add the contents of Entitas-CSharp.zip to your project
        * If you want to use the code generator you can create yourself a simple helper console application which you can run as a post compile command.
        * See [EntitasPure Program.cs](https://github.com/sschmid/EntitasPure/blob/master/CodeGenerator/Program.cs)
    2. The project file must be updated in order to recognize the generated files
    3. Add this to your .csproj
        * See [EntitasPure.csproj](https://github.com/sschmid/EntitasPure/blob/master/EntitasPure/EntitasPure.csproj#L104-L106)

Example:
```
<ItemGroup>
  <Compile Include="Generated\**\*.cs" />
</ItemGroup>
```

## Done. You're awesome! 🎉
Add contexts, write some components and systems and make an awesome game. Feel free to share what you've created with Entitas in the [Community Section in the Wiki](https://github.com/sschmid/Entitas-CSharp/wiki/Games-and-Examples) and use [#madeWithEntitas](https://twitter.com/hashtag/madeWithEntitas) in your Tweets so we can all enjoy playing your game or learn from it!

https://github.com/sschmid/Entitas-CSharp/wiki/Example-projects