This page contains detailed step-by-step instructions on using Entitas with the Unity game engine. If you still have questions after reading through this then please feel free to ask for help in the [chat](https://gitter.im/sschmid/Entitas-CSharp).

# New Unity Project
1. Create a new empty Unity project.
2. Create a new folder in the root of the project to hold all Entitas related add-ons named "Libraries".

![Libraries folder](https://user-images.githubusercontent.com/7953130/33789197-de74aab6-dc44-11e7-8867-f57928810040.png)

3. Download the latest release of [Entitas-Unity.zip](https://github.com/sschmid/Entitas-CSharp/blob/master/Build/deploy/Entitas-Unity.zip?raw=true).

4. Open the zip file you just downloaded and drag and drop the folder named "Entitas" onto the "Libraries" folder in your Unity project you created earlier. This is the only folder we need to import in to Unity.

![Entitas zip folders](https://user-images.githubusercontent.com/7953130/33789205-e9997e3a-dc44-11e7-8938-22fdc9f1c84e.png)

![Unity folders after import](https://user-images.githubusercontent.com/7953130/33789199-e1e9bce0-dc44-11e7-933d-6a5a0b006a77.png)

5. If everything imported without errors you should now have a new section on the toolbar named "Tools". Click on it and select "Entitas" > "Preferences" to open the Entitas preferences window.

![Entitas menu](https://user-images.githubusercontent.com/7953130/33787778-db8789b6-dc3c-11e7-83d7-c36b8142a7b2.png)

5. In the Entitas preferences window press the button labeled "Auto Import". This will automatically detect plugins and set them in Entitas.properties for you.

<img src="https://user-images.githubusercontent.com/233700/32833491-5381fc6c-c9ff-11e7-99ac-cccc60957596.png" width="450" />

6. Press the big green button labeled "Generate" to test the code generator. This will also create a new folder inside your Unity project containing all the generated code. By default this is located at "Sources/Generated".

![Generated Code](https://user-images.githubusercontent.com/7953130/33789463-885bc158-dc46-11e7-8eb1-7e1cea83f38c.png)

## All done. You're awesome! 🎉😉
Congratulations! You are now all ready to start creating amazing things with Entitas and Unity! To learn how to start making components, systems and game logic, check out the [[Tutorials]] and [Examples](Example-projects) sections.

