Looking to make your own external tool? All you need is a bit of C# experience and the following:
* .NET Core SDK 5.0
	* on Linux: usually `dotnet-sdk-5.0`, full instructions on [MSDN](https://docs.microsoft.com/en-gb/dotnet/core/install/linux)
	* on Windows: comes with VS2019, or can be [downloaded separately](https://dotnet.microsoft.com/download/dotnet/5.0), full instructions on [MSDN](https://docs.microsoft.com/en-gb/dotnet/core/install/windows#download-and-manually-install)
* A C#/.NET IDE
	* On Windows, Microsoft's [Visual Studio 2019](https://visualstudio.microsoft.com/vs) is recommended for working with BizHawk. The Community edition is free for anyone with a Microsoft account.
	* On any platform, [JetBrains Rider](https://jetbrains.com/rider) (requires license / product key) or [VS Code](https://code.visualstudio.com) may also be used.
	* You can theoretically use any IDE or text editor, vi for example, and build using the dotnet CLI. This is a bad idea for beginners.
* BizHawk
	* Building from source is optional, you only need the pre-built assemblies. 2.6.2 can be downloaded [here](https://github.com/TASVideos/BizHawk/releases/tag/2.6.2).

The rest of this guide is aimed at 2.6.2. You may be able to follow along while referencing an older version, but this is not recommended.
Jump to:
* [Setup](#setup)
* [Compilation workflow](#compilation-workflow)

(Looking for the changelogs? They've moved [here](Partial-changelog-for-ApiHawk).)

# Setup

First, you need a new folder with a *project* file in it. Let's call the tool `MyTool`—create/move/rename stuff until it looks like the below:
> Note for Windows users: If file extensions are hidden in File Explorer (as is the default) then you may end up with a file called `MyTool.csproj.txt`, which won't work.
```
MyTool
├─ BizHawk
│   ├─ dll
│   │   ├─ BizHawk.Common.dll
│   │   └─ ... (other stuff)
│   ├─ EmuHawk.exe
│   └─ ... (other stuff)
└─ src
    └─ MyTool.csproj
```

Write this to `MyTool.csproj` (this will not be explained in this guide):
```xml
<Project Sdk="Microsoft.NET.Sdk">
	<PropertyGroup>
		<LangVersion>9.0</LangVersion>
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

If you intend to use Git, turn `MyTool` into a repo now. Add `/src/bin` and `/src/obj` to `.gitignore`. You can also add `/BizHawk` if you don't want to check that in.

# Compilation workflow

You can now open `MyTool.csproj` in your IDE and let it build up various caches.
> Note for Rider users: At time of writing, the latest version of Rider generates ".NET Native" run configurations when importing projects. These only work if the project targets .NET Core, but ext. tools do not. Remove the configuration(s) and create a "Native Executable" configuration that calls a shell script like the one below.

There are no source files in your project, but you can build and run now if you want.

On Linux, you can use this simple shell script that does both steps (write this to `MyTool/build_and_run.sh`):
```sh
#!/bin/sh
cd "$(dirname "$0")/src" && dotnet build && ../BizHawk/EmuHawkMono.sh --mono-no-redirect --open-ext-tool-dll=MyTool
```

On Windows, build with your IDE or with `dotnet build` on the command-line. Then, run with `.\EmuHawk.exe --open-ext-tool-dll=MyTool`. TODO that's for batch, IIRC pwsh is the same --yoshi

# asdfasdf

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Windows.Forms;

using BizHawk.Client.Common;
using BizHawk.WinForms.Controls;

namespace Net.MyStuff.MyTool
{
	[ExternalTool("MyTool")]
	public sealed class MyToolForm : Form, IExternalToolForm
	{
		[RequiredApi]
		public ICommApi? _maybeCommAPI { get; set; }

		[RequiredApi]
		public IEmuClientApi? _maybeClientAPI { get; set; }

		[RequiredApi]
		public IEmulationApi? _maybeEmuAPI { get; set; }

		[RequiredApi]
		public IGameInfoApi? _maybeGameInfoAPI { get; set; }

		[RequiredApi]
		public IGuiApi? _maybeGuiAPI { get; set; }

		[RequiredApi]
		public IMemoryApi? _maybeMemAPI { get; set; }

		private ApiContainer? _apis;

		private ApiContainer APIs => _apis ??= new ApiContainer(new Dictionary<Type, IExternalApi>
		{
			[typeof(ICommApi)] = _maybeCommAPI ?? throw new NullReferenceException(),
			[typeof(IEmuClientApi)] = _maybeClientAPI ?? throw new NullReferenceException(),
			[typeof(IEmulationApi)] = _maybeEmuAPI ?? throw new NullReferenceException(),
			[typeof(IGameInfoApi)] = _maybeGameInfoAPI ?? throw new NullReferenceException(),
			[typeof(IGuiApi)] = _maybeGuiAPI ?? throw new NullReferenceException(),
			[typeof(IMemoryApi)] = _maybeMemAPI ?? throw new NullReferenceException()
		});

		public MyToolForm()
		{
			ClientSize = new Size(640, 480);
			Text = "Hello, world!";
			SuspendLayout();
			Controls.Add(new LabelEx { Text = "loaded" });
			ResumeLayout();
		}

		public bool AskSaveChanges() => true;

		public void Restart() {}

		public void UpdateValues(ToolFormUpdateType type)
		{
			if (type != ToolFormUpdateType.PreFrame && type != ToolFormUpdateType.FastPreFrame) return;
			//TODO do stuff
		}
	}
}
```

As of 2.5.2, the execution order when loading an ext. tool is: `Activator.CreateInstance` / default constructor, `Form.Owner` prop setter, `ApiInjector.UpdateApis` (`[RequiredService]`/`[OptionalService]` props), `ServiceInjector.UpdateServices` (`[RequiredApi]`/`[OptionalApi]` props), setters of props inherited from `ToolFormBase`, `IToolFormAutoConfig` stuff, `[ConfigPersist]` stuff, `Form.Restart`, `Form.Show`