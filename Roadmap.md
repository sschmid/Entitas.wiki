# Planned or in development

- New Code Generator to generate files, even when the solution does not compile
- Blueprints (similar to Prefabs) / Easy-to-use automated serialization of components
- Support properties in components
- Simplify project structure
- Update VisualDebugging to also use new entity component pools
- Generate Indexer class for fast lookups for fields in components tagged with [IndexKey]

```csharp
public class NameComponent {
  [IndexKey]
  public string value;
}

var entity = pool.GetEntityWithNameValue("Player1");
```

# Research
- Further improve entity memory footprint with custom data structures