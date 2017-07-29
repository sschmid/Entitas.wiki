## Video Tutorials

### [Entity system Architecture with Unity](https://www.youtube.com/watch?v=1wvMXur19M4)

<a href="https://www.youtube.com/watch?v=1wvMXur19M4" target="_blank"><img src="https://raw.githubusercontent.com/sschmid/Entitas-CSharp/master/Readme/Images/UniteEurope2015-Video.png" 
alt="" width="400" border="10" /></a>

Official introduction to Entitas at Unite Europe 2015 by [Maxim Zaks](https://github.com/mzaks) & [Simon Schmid](https://github.com/sschmid) from Wooga.

### [ECS Architecture with Unity by Example ](https://www.youtube.com/watch?v=lNTaC-JWmdI)

<a href="https://www.youtube.com/watch?v=lNTaC-JWmdI" target="_blank"><img src="https://raw.githubusercontent.com/sschmid/Entitas-CSharp/master/Readme/Images/UniteEurope2016-Video.png" 
alt="" width="400" border="10" /></a>

Official followup talk on Entitas at Unite Europe 2016 by [Simon Schmid](https://github.com/sschmid) and [Maxim Zaks](https://github.com/mzaks) from Wooga. Further explaining how to make Entitas work nicely with existing Unity systems such as the input system, physX, UGUI and more.

### [Introduction to Entitas](https://www.youtube.com/watch?v=p8nDrNTP_g8&list=PL4pK6pSyCCvS3rLYUvm9_MQYX6QNkSc4a)

<a href="http://www.youtube.com/watch?feature=player_embedded&v=p8nDrNTP_g8
" target="_blank"><img src="http://img.youtube.com/vi/p8nDrNTP_g8/0.jpg" 
alt="" width="400" border="10" /></a>

Step-by-step video series by Cyrill Nadezhdin showing how to download, install, setup and start using Entitas in the Unity engine.

### [ECS In Unity](https://youtu.be/jQEXETwgPDs)

<a href="http://www.youtube.com/watch?feature=player_embedded&v=jQEXETwgPDs
" target="_blank"><img src="http://img.youtube.com/vi/jQEXETwgPDs/0.jpg" 
alt="" width="400" border="10" /></a>

At the Chicago Game Developer Meetup 2016 James McMahon from Lucid Dream Party gives an introduction to Entity Component System architecture in Unity using the Entitas framework.

### [Games Gathering 2016 (Russian language)](https://www.youtube.com/watch?v=ZolWADNbBNI)

<a href="http://www.youtube.com/watch?feature=player_embedded&v=ZolWADNbBNI
" target="_blank"><img src="http://img.youtube.com/vi/ZolWADNbBNI/0.jpg" 
alt="" width="400" border="10" /></a>
***

## Text Tutorials

### ["Hello, World!"](https://github.com/sschmid/Entitas-CSharp/wiki/Unity-Tutorial-Hello-World)
This tutorial will teach how to create a simple "Hello World!" program in the Unity game engine with Entitas. The aim is to familiarize you with the different pieces that make up the Entitas framework, how they interact with each other, and how to structure your code inside an Entitas project. Best place to start if you're an experienced Unity developer that's new to Entitas.

### [Simple View and Movement](https://github.com/sschmid/Entitas-CSharp/wiki/Unity-Tutorial---Simple-Entity-View-and-Movement) 
As part of this tutorial you will see how to represent game state in Entitas (as components) and how to render that game state using Unity functionality (via systems). You'll also see how to pass Unity user-input into components that other systems can react to and carry out related game logic. Finally you'll implement a very simple AI system that allows entities to carry out movement commands issued by mouse clicks.

### [Generate Your First Component](https://github.com/sschmid/Entitas-CSharp/wiki/Generate-your-first-component)
This simple tutorial shows you how to create a simple component, entity, system and game controller using the Entitas code generator in Unity.

### [MultiReactiveSystems](https://github.com/sschmid/Entitas-CSharp/wiki/MultiReactiveSystem-Tutorial)
A simple tutorial to show you how to create MultiReactiveSystems - systems that operate over multiple contexts. These are extremely useful for boiler-plate systems that will be required throughout your game, and help eliminate the need for many separate systems that are identical but for the context-specific types declared in the code.

### [Communication Between Contexts](https://github.com/sschmid/Entitas-CSharp/wiki/Inter-context-communication-in-Entitas-0.39.0)
An in depth example of how to create entities in one context that can then trigger behaviours in other contexts. Useful for input systems and networking where inputs are propagated across different players.

### [Entitas-lang](https://github.com/sschmid/Entitas-CSharp/wiki/Tutorial-%E2%80%90-Entitas%E2%80%90lang)
This tutorial provides a brief introduction to using Entitas-lang with Entitas. In it you will learn how to install Entatas-lang and all required dependencies, then create a simple combat system with Entitas-lang where a player can attack enemies in the game by pressing the space bar.