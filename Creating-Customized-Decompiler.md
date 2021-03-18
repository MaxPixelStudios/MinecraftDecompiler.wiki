Different from user-defined decompilers, customized decompilers are Java classes that implement the ICustomizedDecompiler interface.
    
# Steps
## First
Create a Java class, then implements `ICustomizedDecompiler`. The customized decompiler is executed by the `decompile` method. Write your decompile logic in the `decompile` method.  
The `name` method returns a unique name to let MinecraftDecompiler know your customized decompiler name.  
The `getSourceType` method defines the input type your customized decompiler can accept.
### `ILibRecommendedDecompiler`
### `IExternalResourcesDecompiler`
  
## Second
Build your class files and put them in a jar.
  
## Third
Run MinecraftDecompiler with required options and "-d --customDecompiler <your customized decompiler name returned by `name` method> --customDecompilerJars <your jar location>" option