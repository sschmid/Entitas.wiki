This page contains detailed step-by-step instructions on setting up Entitas with the Unity game engine. If you still have questions after reading through this then please check out the [[FAQ]], ask for help in the [chat](https://gitter.im/sschmid/Entitas-CSharp), or crate a new issue.

# Step 1 - Prepare New Unity Project
First create a new empty Unity project and open it. Now we need to generate some additional Unity files that are necessary before Entitas can function properly. Go to the toolbar and select **Assets>Open C# Project**. This will generate a new solution file and some script assemblies for Unity (these are hidden form the Unity editor) as well as open the default script editor (Visual Studio, MonoDevelop, etc.). You can then close or minimize the script editor after it opens, since we will not need it during setup.

![Open C# Project Menu](https://user-images.githubusercontent.com/7953130/34133645-f4da0058-e423-11e7-848c-0b1353c7fa10.png)

Next create a new folder in the root of your Unity project to hold the Entitas add-on. This is commonly named "Libraries" in most examples, but you can name it anything you want.

![Libraries folder](https://user-images.githubusercontent.com/7953130/33789197-de74aab6-dc44-11e7-8867-f57928810040.png)

# Step 2 - Import and Setup Entitas
Download the latest release of [Entitas-Unity](https://github.com/sschmid/Entitas-CSharp/blob/master/Build/deploy/Entitas-Unity.zip?raw=true). Open the zip file and drag and drop the folder named **Entitas** into the folder in your Unity project you created earlier. This is the only folder we need to import into Unity. The other files and folders are not for use inside Unity and might even cause errors if imported!

![Entitas zip folders](https://user-images.githubusercontent.com/7953130/33789205-e9997e3a-dc44-11e7-8938-22fdc9f1c84e.png)

![Unity folders after import](https://user-images.githubusercontent.com/7953130/33789199-e1e9bce0-dc44-11e7-933d-6a5a0b006a77.png)

Now go to the toolbar and select **Tools>Entitas>Preferences** to open the Entitas preferences window.

![Entitas menu](https://user-images.githubusercontent.com/7953130/34133684-2c3360a8-e424-11e7-80fc-5eae8e743ba9.png)

In the Entitas preferences window press the button labeled **Auto Import**, you will then see a warning message, just select **Continue and overwrite** and all fields in the preferences window should now be setup for you.

<img src="https://user-images.githubusercontent.com/233700/32833491-5381fc6c-c9ff-11e7-99ac-cccc60957596.png" width="450" />

# Step 3 - Verify Project Path
At this point it's very important that we make sure the project path in Entitas preferences is setup correctly or Entitas will not function in the next step. 

The default project path is set to **Assembly-CSharp.csproj**. However, if you are using Visual Studio or some other IDE the actual project file will most likely be named after the Unity project itself. You can verify the actual `.csproj` file name by right-clicking on the `Assets` folder in the Unity project window and selecting **Show in Explorer**. Then just insure that the project file name you see in that folder actual matches the file name in the Entitas project path. 

<img src="https://user-images.githubusercontent.com/7953130/34135325-fb44caea-e42d-11e7-89e9-c6690d149b9a.png"/>

If this path is not set correctly you will get a **file not found** error message in the next step.

# Step 4 - Test Code Generator
Press the big green button labeled **Generate** in the preferences window or use the hotkey **Shift+Ctrl+G** to verify that the code generator is setup correctly and to generate the core files Entitas needs to function. 

If everything was setup correctly you will see a log message in the console and a new generated folder inside your Unity project containing all the Entitas generated files. By default this is located at **Sources/Generated**.

![Generated Code folder](https://user-images.githubusercontent.com/7953130/33789463-885bc158-dc46-11e7-8eb1-7e1cea83f38c.png)

## All done. You're awesome! 🎉😉
Congratulations! You are now all ready to start creating amazing things with Entitas and Unity! To learn how to start making components, systems and game logic, check out the [[Tutorials]] and [Examples](Example-projects) sections.