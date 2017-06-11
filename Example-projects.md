# Unity examples
Here are some example projects built with Entitas and the Unity game engine to help you get started and learn the basics.

## [» Basic Example](https://github.com/sschmid/Entitas-CSharp-Example)
Basic introduction example project that illustrates how systems, groups, collectors and entities all play together seamlessly.

<img src="https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/ExampleProject.png" alt="Entitas-Example-Project" height="240">

## [» Match One](https://github.com/sschmid/Match-One)
Simple CandyCrush-like Matching game example, except it's Match One. For an in-depth walk-through of the project watch the [Unite Europe 2015 talk](https://www.youtube.com/watch?v=1wvMXur19M4) this project was built for, but please be aware that recent versions of Entitas have changed the concept of `Pool` to `Context`. So all references in the video to "pool/s" now actually refer to the "context/s" in the example. 

**Demonstrates**
- systems list in GameController
- how you can use reactive system to only process changed entities
- the usage of EntityIndex for super fast entity access
- how you can use multiple contexts to reduce the memory footprint of each entity (Input, Core, Score)
<img src="https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Match-One.png" alt="Entitas-Match-One" height="240">


## [» Shmup](https://github.com/sschmid/Entitas-Shmup)
A basic Shoot 'Em Up done with Entitas. Watch the [Unite Europe 2016 talk](https://www.youtube.com/watch?v=lNTaC-JWmdI) for this project to get an in-depth walk-through.

**Demonstrates**
- systems list in GameController
- how you can use reactive system to only process changed entities
- the usage of EntityIndex for super fast entity access
- how you can use multiple contexts to reduce the memory footprint of each entity
- how you can use external logic like Unity Physics and Input
- how you can do GameObject object pooling
- that Entitas is perfect for TDD (Test Driven Development)
<img src="https://github.com/sschmid/Entitas-CSharp/raw/develop/Readme/Images/Entitas-Shmup.png" alt="Entitas-Shmup" height="480">

## [» Tanks!](https://github.com/cloudjubei/EntitasTanks)
Entitas port of the Official Unity Tanks! Tutorial project.

<img src="https://unity3d.com/sites/default/files/projectbanner.jpg" alt="Entitas-Shmup" height="240">

## [» Unity 2d Roguelike](https://github.com/JamesMcMahon/entitas-2d-roguelike)
Entitas port of the Official Unity Roguelike Tutorial project.

<img src="https://cloud.githubusercontent.com/assets/916676/9822396/344f58ba-588e-11e5-9798-73d3a65a108c.gif" alt="Entitas-RogueLike" height="240">

## [» Pong](https://github.com/RivelloMultimediaConsulting/EntitasPong)
Pong clone using Entitas.

<img src="https://raw.githubusercontent.com/RivelloMultimediaConsulting/EntitasPong/master/entitas_pong_screenshot.png" alt="Entitas-Shmup" height="240">

## [» Asteroids](https://github.com/mikecann/Entitasteroids)
Asteroids clone using Entitas.

<img src="https://camo.githubusercontent.com/13ee108b44b988975f2758f28835f0aecea0aa20/687474703a2f2f7777772e6d696b6563616e6e2e636f2e756b2f77702d636f6e74656e742f75706c6f6164732f323031352f31312f323031352d31312d30395f30392d32322d35362e676966" alt="Entitas-Shmup" height="240">  