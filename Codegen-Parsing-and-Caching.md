# Code Parsing and Caching

After your plugins have been configured and your pre-processors run, it's time to load your code.  There's no dedicated pipeline stage for this; all plugins are expected to call a function that either parses your code or loads a cached version.  Here's how that works.

## Caching

Parsing source code is fairly slow.  But the Jenny pipeline provides a cache that is shared among all plugins.  To use it, ensure your plugins implement `ICachable` and use the default property implementation of `objectCache`, like so:

```csharp
using System.Collections.Generic;
using DesperateDevs.CodeGeneration;

public class MyCustomPlugin : ICodeGenerationPlugin, ICachable
{
    public Dictionary<string, object> objectCache { get; set; }
    // Other methods and properties omitted for brevity
}
```

The cache is mostly used for reading the parsed project, but can be used to store the results of any expensive computation.  To access the cached project, use the `PluginUtil` class in the `DesperateDevs.Roslyn.CodeGeneration.Plugins` namespace like so:

**TODO** Finish this section
