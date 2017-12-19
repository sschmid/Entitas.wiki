This page contains detailed step-by-step instructions on setting up Entitas with the Unity game engine. If you still have questions after reading through this then please check out the [[FAQ]], ask for help in the [chat](https://gitter.im/sschmid/Entitas-CSharp), or crate a new issue.

# Unity Project Setup
1. Create a new empty Unity project.

2. We need to generate some Unity project files that are necessary before Entitas can function properly. Go to the toolbar and select _Assets -> Open C# Project_. This will generate a new project file and some required script assemblies for you project (these are hidden form the Unity editor), as well as open the default script editor (Visual Studio, MonoDevelop, etc.). You can then close or minimize the script editor after it opens, since we will not need it during setup.

![Open C# Project Menu](https://user-images.githubusercontent.com/7953130/34133645-f4da0058-e423-11e7-848c-0b1353c7fa10.png)

3. Create a new folder in the root of the project to hold the Entitas add-on. This is commonly named "Libraries" in most examples, but you can name it anything you want.

![Libraries folder](https://user-images.githubusercontent.com/7953130/33789197-de74aab6-dc44-11e7-8867-f57928810040.png)

4. Download the latest release of [Entitas-Unity.zip](https://github.com/sschmid/Entitas-CSharp/blob/master/Build/deploy/Entitas-Unity.zip?raw=true). Open the zip file and drag and drop the folder named _Entitas_ into the folder in your Unity project you created earlier in step 3. This is the only folder we need to import into Unity. The other files are not for use inside Unity and might even cause errors if imported!

![Entitas zip folders](https://user-images.githubusercontent.com/7953130/33789205-e9997e3a-dc44-11e7-8938-22fdc9f1c84e.png)

![Unity folders after import](https://user-images.githubusercontent.com/7953130/33789199-e1e9bce0-dc44-11e7-933d-6a5a0b006a77.png)

5. Now go to the toolbar and select _Tools -> Entitas -> Preferences_ to open the Entitas preferences window.

![Entitas menu](https://user-images.githubusercontent.com/7953130/34133684-2c3360a8-e424-11e7-80fc-5eae8e743ba9.png)

6. In the Entitas preferences window press the button labeled "Auto Import", you will then see a warning message. Select "Continue and overwrite". All fields in the preferences window should now be setup for you.

<img src="https://user-images.githubusercontent.com/233700/32833491-5381fc6c-c9ff-11e7-99ac-cccc60957596.png" width="450" />

7. Make sure the Project file path is correct. The default project path is "Assembly-CSharp.csproj". However, on Windows the project file is named after the Unity project itself. So if your Unity project is named "My Game" you should change this path to "My Game.csproj". You can check the root folder of you Unity project outside of the editor or the project name in your script editor to verify the actual project name. If this path is not set correctly you will get a "file not found" error message in the next step.

 <img src="https://user-images.githubusercontent.com/7953130/34135325-fb44caea-e42d-11e7-89e9-c6690d149b9a.png"/>

8. Press the big green button labeled "Generate" in the preferences window or use the hotkey _Shift+Ctrl+G_ to verify that the code generator is setup correctly and to generate the contexts Entitas will use latter on for your components. If everything was setup correctly this will generate a new folder inside your Unity project containing all the generated code. By default this is located at "Sources/Generated".

![Generated Code folder](https://user-images.githubusercontent.com/7953130/33789463-885bc158-dc46-11e7-8eb1-7e1cea83f38c.png)

## All done. You're awesome! 🎉😉
Congratulations! You are now all ready to start creating amazing things with Entitas and Unity! To learn how to start making components, systems and game logic, check out the [[Tutorials]] and [Examples](Example-projects) sections.

