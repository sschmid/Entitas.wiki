This page contains detailed step-by-step instructions on using Entitas with the Unity game engine. If you still have questions after reading through this then please feel free to ask for help in the [chat](https://gitter.im/sschmid/Entitas-CSharp).

# New Unity Project
1. Create a new empty Unity project.
2. Create a folder in the root of the new project to hold all Entitas related add-ons named "Libraries".

![Libraries folder](https://user-images.githubusercontent.com/7953130/33785047-6b4c7f72-dc31-11e7-9637-e140a9bef35d.png)

3. Download the latest release of [Entitas-Unity.zip](https://github.com/sschmid/Entitas-CSharp/blob/master/Build/deploy/Entitas-Unity.zip?raw=true) which contains the Entitas add-on for Unity.

4. Open the zip file you just downloaded and drag and drop the folders named "CodeGenerator" and "Entitas" in the zip onto the "Libraries" folder in your Unity project you created earlier.

![Entitas zip folders](https://user-images.githubusercontent.com/7953130/33786923-01877f1c-dc39-11e7-857a-04ca0977c9e9.png)

![Unity folders after import](https://user-images.githubusercontent.com/7953130/33786858-c4264b08-dc38-11e7-8a72-303deabaad2a.png)

5. If everything imported without errors you should now have a new section on the menu toolbar named "Tools". Click on it and select "Entitas" > "Preferences" to open the Entitas preferences window.

![Entitas menu](https://user-images.githubusercontent.com/7953130/33787778-db8789b6-dc3c-11e7-83d7-c36b8142a7b2.png)

5. In the Entitas preferences window press the button labeled "Auto Import". This will automatically detect plugins and set them in Entitas.properties for you.

<img src="https://user-images.githubusercontent.com/233700/32833491-5381fc6c-c9ff-11e7-99ac-cccc60957596.png" width="450" />

6. Press the big green button labeled "Generate" to test the code generator. This will also create a new folder inside your Unity project containing all the generated code. By default this is located at "Sources/Generated".

## All done. You're awesome! 🎉😉
Congratulations! You are now all ready to start creating amazing things with Entitas and Unity! To learn how to start making components, systems and game logic, check out the [[Tutorials]] and [Examples](Example-projects) sections.

