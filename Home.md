![Entitas](https://raw.githubusercontent.com/sschmid/Entitas-CSharp/master/Readme/Images/Entitas-Header.png)
# What is Entitas?
Entitas is a super fast and lightweight Entity-Component-System (ECS) framework specifically designed for C# and the Unity engine. Internal caching and blazing fast component access makes it second to none. Several design decisions have been made to work optimal in a garbage collected environment and to go easy on the garbage collector. Entitas also comes with an optional code generator which radically reduces the amount of code you have to write and makes your code read like well written prose.

# Installation
Each release of Entitas is published in the [releases](https://github.com/sschmid/Entitas-CSharp/releases) section with zip files which contain all the files you need to get up and running quickly.

## Unity Projects
Simply download the latest [**Entitas-Unity.zip**](https://github.com/sschmid/Entitas-CSharp/blob/master/Build/deploy/Entitas-Unity.zip?raw=true) release then open it and copy the the folder named `Entitas` into your Unity project . For more information on setting up Entitas in Unity please checkout the [[step-by-step guide|Using-Entitas-with-Unity]].

## Pure C# Projects
The quickest and easiest way to get started is to download the [**EntitasPure**](https://github.com/sschmid/EntitasPure) sample project that is already setup for you. However, if you'd rather setup your own project or just want to update an existing project you can download the latest [**Entitas-CSharp.zip**](https://github.com/sschmid/Entitas-CSharp/blob/master/Build/deploy/Entitas-CSharp.zip?raw=true) release and then copy the contents into your project manually.

If you want to use the code generator you can create a simple helper console application which you can run as a post compile command. The project file must also be updated in order to recognize the generated files. 

**Example:**

```
<ItemGroup>
  <Compile Include="Generated\**\*.cs" />
</ItemGroup>
```

Take a look at the [EntitasPure.csproj](https://github.com/sschmid/EntitasPure/blob/master/EntitasPure/EntitasPure.csproj#L104-L106) file for more information on how to setup your project.