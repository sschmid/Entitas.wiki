# Anatomy of a Jenny Plugin

Jenny plugins are implemented as classes that implement at least one of the following interfaces (all of which are available in `DesperateDevs.CodeGeneration`):

- [[IPreProcessor|Codegen-Preprocessing]]
- [[IDataProvider|Codegen-Data-Providers]]
- [[ICodeGenerator|Codegen-Generation]]
- [[IPostProcessor|Codegen-Postprocessing]]
- [[IDoctor|Codegen-Doctors]]

These interfaces all extend the `ICodeGenerationPlugin` interface,

Most likely, plugins will also implement one or both of:

- [[IConfigurable|Codegen-Configuration]] (available in `DesperateDevs.Serialization`)
- [[ICachable|Codegen-Parsing-and-Caching]] (available in `DesperateDevs.CodeGeneration`)

## `ICodeGenerationPlugin`

All of the interfaces previously listed except for `IConfigurable` and `ICachable` implement `ICodeGenerationPlugin`, which is declared like so:

```csharp
using System;

namespace DesperateDevs.CodeGeneration
{
    public interface ICodeGenerationPlugin
    {
        string name { get; }

        int priority { get; }

        bool runInDryMode { get; }
    }
}
```