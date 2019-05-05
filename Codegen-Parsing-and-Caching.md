# Code Parsing and Caching

After your plugins have been configured and your pre-processors run, it's time to load your code.  There isn't actually a dedicated pipeline stage for this; all plugins are expected to call a function that either parses your code or loads a cached version.  

Here's how the process works.  In order for your plugin to parse your project and cache its parsed code for use by later plugins, it will need to implement `IConfigurable` ([[as previously described|Codegen-Configuration]]) and `ICachable`.  Generally your project will be parsed by a [[data provider|Codegen-Data-Providers]], but you can do so in a custom [[pre-processor|Codegen-Preprocessing]] if you'd like to.  We'll do that here.

## Parsing the Code



**This code requires the full version of Entitas.**

```csharp
using System.Collections.Generic;
using DesperateDevs.CodeGeneration;
using DesperateDevs.Serialization;
using DesperateDevs.Roslyn.CodeGeneration.Plugins;

public class MyCustomPlugin : IPreProcessor, ICachable
{
    public string name => "My Custom Plugin";
    public int priority => 0;
    public bool runInDryMode => true;
    public Dictionary<string, object> objectCache { get; set; }

    public void PreProcess()
    {
        // TODO: Not yet done writing this section
    }
}
```

## Accessing the Cache

Parsing source code is fairly slow, but it only has to be done once.  The Jenny pipeline provides a cache that is shared among all plugins.  To expose this cache to your plugin, implement the `ICachable` interface.  The default implementation of the `objectCache` property is almost certainly good enough, but you can provide your own if necessary.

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
