# Overview

The code generator currently supports the following attributes to be used with classes deriving from `IComponent` :
- **[CustomPrefix]:** Can be used to support custom prefixes for flag components.
- **[DontGenerate]:** The code generator will not process components with this attribute. 
- **[Pool]:** You can use this attribute to make a component be available only in the specified pool(s). e.g., [MyPoolName], [Enemies], [UI], etc.
- **[SingleEntity]:** The code generator will generate additional methods to ensure that only one entity with this component exists. It will throw an exception if the group has more than one entity.

## CustomPrefix

This attribute will work only with components that act as flags. Flag components are empty classes, therefore have no fields and act as a form of boolean flag for entities. If this attribute is used in a component with public fields it will silently fail no custom prefix will be generated.

### Example

Create a flag component:
```CSharp
[CustomPrefix("flag")]
public class DestroyComponent : IComponent {
}
```
What the code generator would normally provide without the attribute:
```CSharp
entity.isDestroy = true;
```
With the `[CustomPrefix]` attribute:
```CSharp
entity.flagDestroy = true;
```