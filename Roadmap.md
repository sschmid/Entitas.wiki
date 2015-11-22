# Planned or in development

##### Entitas
- Better error messages with hints

##### Entitas.CodeGenerator
- Optional custom method name for flag components, e.g. e.shouldBeDestroyed = true

# Research

##### Entitas
- Improving matcher performance by utilising bitwise comparisons

##### Entitas.CodeGenerator
- Find a nice solution to generate files, even when the solution does not compile
- Experiment with [roslyn](https://github.com/dotnet/roslyn)


# Uncertain

##### Entitas.CodeGenerator
- Generate multiple pool and entity types based on pool attributes (e.g. UIPool, UIEntity) which only offer code completion for supported components

##### Entitas.Unity.VisualDebugging
- IComponentDrawer, draws not only the type, but the whole component