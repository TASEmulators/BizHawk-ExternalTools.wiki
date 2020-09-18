Looking to make your own external tool? All you need is a bit of C# experience and the following:
* .NET Core SDK 3.1
	* on Linux: usually `dotnet-sdk-3.1`, full instructions on [MSDN](https://docs.microsoft.com/en-gb/dotnet/core/install/sdk?pivots=os-linux)
	* on Windows: comes with VS2019, or can be [downloaded separately](https://dotnet.microsoft.com/download/dotnet-core/3.1), full instructions on [MSDN](https://docs.microsoft.com/en-gb/dotnet/core/install/sdk?pivots=os-windows)
* A C#/.NET IDE
	* On Windows, Microsoft's [Visual Studio 2019](https://visualstudio.microsoft.com/vs) is recommended for working with BizHawk. The Community edition is free for anyone with a Microsoft account.
	* On any platform, [JetBrains Rider](https://jetbrains.com/rider) (requires licence / product key) or [VS Code](https://code.visualstudio.com) may also be used.
	* You can theoretically use any IDE or text editor, vi for example, and build using the dotnet CLI. This is a bad idea for beginners.
* BizHawk
	* Building from source is optional, you only need the pre-built assemblies. 2.5.1 can be downloaded [here](https://github.com/TASVideos/BizHawk/releases/tag/2.5.1).

The rest of this guide is aimed at 2.5.1. You may be able to follow along while referencing an older version, but this is not recommended.

(Looking for the changelogs? They've moved [here](Partial-changelog-for-ApiHawk).)

# BizHawk 2.5/2.5.1

First, we need a new folder with *project* file in it. Calling your tool `MyTool`, create/move/rename stuff until it looks like this:
> Note for Windows users: If file extensions are hidden in File Explorer (as is the default) then you may end up with a file called `MyTool.csproj.txt`, which won't work.
```
MyTool
├─ BizHawk
│   └─ EmuHawk.exe
└─ src
    └─ MyTool.csproj
```

Paste this into `MyTool.csproj`:
```xml
<Project Sdk="Microsoft.NET.Sdk">
	<PropertyGroup>
		<LangVersion>8.0</LangVersion>
		<Nullable>enable</Nullable>
		<TargetFramework>net48</TargetFramework>
	</PropertyGroup>
	<ItemGroup>
		<PackageReference Include="Microsoft.NETFramework.ReferenceAssemblies" Version="1.0.0" PrivateAssets="all" />
		<Reference Include="System.Windows.Forms" />
		<Reference Include="BizHawk.Client.Common" HintPath="$(ProjectDir)../BizHawk/dll/BizHawk.Client.Common.dll" />
		<Reference Include="BizHawk.Client.EmuHawk" HintPath="$(ProjectDir)../BizHawk/EmuHawk.exe" />
		<Reference Include="BizHawk.Common" HintPath="$(ProjectDir)../BizHawk/dll/BizHawk.Common.dll" />
		<Reference Include="BizHawk.WinForms.Controls" HintPath="$(ProjectDir)../BizHawk/dll/BizHawk.WinForms.Controls.dll" />
	</ItemGroup>
	<Target Name="PostBuild" AfterTargets="PostBuildEvent">
		<Copy SourceFiles="$(OutputPath)$(MSBuildProjectName).dll" DestinationFolder="$(ProjectDir)../BizHawk/ExternalTools" />
	</Target>
</Project>
```