# Overview

The visual debugging unity plugin currently supports the following attributes to be used with classes:
- [**`[DontDrawComponentAttribute]`**](#`Entitas.VisualDebugging.Unity.DontDrawComponentAttribute`): You can use this attribute on a component class inheriting from `Entitas.IComponent` to hide itself from the `EntityInspector` window. The window which draws your component in the unity inspector and allows you to edit them during runtime.

### `Entitas.VisualDebugging.Unity.DontDrawComponentAttribute`

The `DontDrawComponent` attribute is located in the `Entitas.VisualDebugging.Unity` namespace. In the example below this component is apart of the Game [**context**](https://github.com/sschmid/Entitas-CSharp/wiki/Attributes#context). This component can be used just like any other but will be drawn in the unity inspector.

```c#
[Game, DontDrawComponent]
public class MyHiddenIntComponent : IComponent {
    public int myInt;
}
```


