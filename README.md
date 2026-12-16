# DefinitionComposer
Application for composing Reconfigurable Rulebook Definition files.

## Building with BabelFish

Use Visual Studio MSBuild with the .NET Framework 4.8.1 targeting pack. By default, both Debug and Release restore Scopos.BabelFish.Core at the version set by `BabelFishCoreVersion` in `Directory.Build.props`.

For development, check out BabelFish alongside DefinitionComposer and create an untracked `Directory.Build.local.props` next to the solution.

```xml
<Project>
  <PropertyGroup>
    <UseLocalBabelFish>true</UseLocalBabelFish>
  </PropertyGroup>
</Project>
```

Reload the solution after changing the override. Select Debug and start DefinitionComposer to hit breakpoints in the BabelFish project in Solution Explorer.

The solution includes the sibling BabelFish project in both configurations. To build for server testing with the pinned package even when the local override is enabled, run this from a Visual Studio Developer PowerShell.

```powershell
msbuild DefinitionComposer.csproj -restore -p:Configuration=Release -p:UseLocalBabelFish=false
```
