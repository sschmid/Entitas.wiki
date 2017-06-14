![Entitas](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/master/Readme/Images/Entitas-Header.png)
# What is Entitas?
Entitas is a super fast and lightweight Entity-Component-System (ECS) framework specifically designed for C# and the Unity engine. Internal caching and blazing fast component access makes it second to none. Several design decisions have been made to work optimal in a garbage collected environment and to go easy on the garbage collector. Entitas also comes with an optional code generator which radically reduces the amount of code you have to write and makes your code read like well written prose.

# Installation
Each release of Entitas is published in the [**Releases**](https://github.com/sschmid/Entitas-CSharp/releases) section with zip files which contain all the files you need to get up and running quickly.

## Unity Project Setup
Download the latest [**Entitas-Unity.zip**](https://github.com/sschmid/Entitas-CSharp/blob/master/Build/deploy/Entitas-Unity.zip?raw=true) release and copy the contents of the `Entitas` folder into the "Assets" folder of an existing or new Unity project. Once importation is complete you will find a new Entitas related section in the menu bar under "Tools".

![Entitas menu](https://cloud.githubusercontent.com/assets/7953130/26331658/101c0b8a-3f20-11e7-90e5-32e7517ff8ac.png)

You can open the Entitas preferences window from the menu bar or with the hotkey (Shift+Ctrl+E) to configure all Entitas options and generate code.

![Entitas Preferences](https://cloud.githubusercontent.com/assets/7953130/26332047/56b7efa8-3f22-11e7-8f3f-8b2327ee9ee3.png)

## C# Project Setup
The quickest and easiest way to get started is to download the [**EntitasPure**](https://github.com/sschmid/EntitasPure) sample project that is already setup for you. However, if you'd rather setup your own project or just want to update an existing project you can download the latest [**Entitas-CSharp.zip**](https://github.com/sschmid/Entitas-CSharp/blob/master/Build/deploy/Entitas-CSharp.zip?raw=true) release and then copy the contents into your project manually.

If you want to use the code generator you can create a simple helper console application which you can run as a post compile command. The project file must also be updated in order to recognize the generated files. 

**Example:**

```
<ItemGroup>
  <Compile Include="Generated\**\*.cs" />
</ItemGroup>
```

Take a look at the [EntitasPure.csproj](https://github.com/sschmid/EntitasPure/blob/master/EntitasPure/EntitasPure.csproj#L104-L106) file for more information on how to setup your project.

## All done. You're awesome! 🎉😉
Add contexts, write some components and systems and make an awesome game. Feel free to share what you've created with Entitas in the [Community Section in the Wiki](https://github.com/sschmid/Entitas-CSharp/wiki/Games-and-Examples) and use [#madeWithEntitas](https://twitter.com/hashtag/madeWithEntitas) in your Tweets so we can all enjoy playing your game or learn from it!