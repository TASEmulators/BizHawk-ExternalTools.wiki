<!-- TODO a template project w/ Flake -->
Looking to make your own external tool? All you need is a bit of C# experience and the following:
- .NET Core SDK 10.0
	- on Linux: usually `dotnet-sdk-10.0`, full instructions on [Microsoft Learn](https://learn.microsoft.com/en-gb/dotnet/core/install/linux)
	- on Windows: comes with VS2026, or can be [downloaded separately](https://dotnet.microsoft.com/download/dotnet/10.0), full instructions on [Microsoft Learn](https://learn.microsoft.com/en-gb/dotnet/core/install/windows?tabs=net80#install-with-windows-installer)
- A C#/.NET IDE
	- On Windows, Microsoft's [Visual Studio 2026](https://visualstudio.microsoft.com/vs/) is recommended for working with BizHawk. The Community edition is free for anyone with a Microsoft account.
	- On any platform, [JetBrains Rider](https://www.jetbrains.com/rider/) (free with account) or [VS Code](https://code.visualstudio.com) may also be used.
	- You can theoretically use any IDE or text editor, vi for example, and build using the dotnet CLI. This is a bad idea for beginners.
- BizHawk
	- Building from source is optional, you only need the pre-built assemblies (from the [2.10 release page](https://github.com/TASVideos/BizHawk/releases/2.10)).

It's theoretically possible to use [F#](https://github.com/TASEmulators/BizHawk/tree/ext-tool-fsharp) or VB.NET instead of C#. No-one's been foolish enough to try yet. (Except me, see F# link --yoshi)

The rest of this guide is aimed at 2.10. You may be able to follow along while referencing an older version, but this is not recommended.

Jump to:
- [Setup](#setup)
- [Compilation workflow](#compilation-workflow)
- [Entry point](#entry-point)
- [Using the APIs](#using-the-apis)
- [Working example](#working-example)
- [Hacks](#hacks)

# Setup

First, you need a new folder with a *project* file in it. Let's call the tool `MyTool`—create/move/rename stuff until it looks like the below:
> Note for Windows users: If file extensions are hidden in File Explorer (as is the default) then you may end up with a file called `MyTool.csproj.txt`, which won't work.
```
MyTool
├─ BizHawk
│   ├─ dll
│   │   ├─ BizHawk.Common.dll
│   │   └─ ... (other stuff)
│   ├─ ExternalTools
│   │   └─ ... (probably empty)
│   ├─ EmuHawk.exe
│   └─ ... (other stuff)
└─ src
    ├─ MyTool.csproj
    └─ ... (other stuff you'll add in a minute)
```

Write this to `MyTool.csproj` (this will not be explained in this guide):
```xml
<Project Sdk="Microsoft.NET.Sdk">
	<PropertyGroup>
		<CheckForOverflowUnderflow>true</CheckForOverflowUnderflow>
		<LangVersion>12.0</LangVersion>
		<Nullable>enable</Nullable>
		<TargetFramework>net48</TargetFramework>
	</PropertyGroup>
	<PropertyGroup Condition=" '$(BIZHAWK_HOME)' == '' ">
		<BIZHAWK_HOME>$(ProjectDir)../BizHawk/</BIZHAWK_HOME><!-- if building EmuHawk from source, point to e.g. `$(ProjectDir)../BizHawk/output/` -->
	</PropertyGroup>
	<PropertyGroup Condition=" '$(BIZHAWK_DATA_HOME)' == '' ">
		<BIZHAWK_DATA_HOME>$(BIZHAWK_HOME)</BIZHAWK_DATA_HOME><!-- ignore this; on NixOS these are different dirs -->
	</PropertyGroup>
	<ItemGroup>
		<PackageReference Include="Microsoft.NETFramework.ReferenceAssemblies" Version="1.0.3" PrivateAssets="all" />
		<Reference Include="System.Windows.Forms" />
		<Reference Include="BizHawk.Bizware.Graphics" HintPath="$(BIZHAWK_HOME)dll/BizHawk.Bizware.Graphics.dll" />
		<Reference Include="BizHawk.Client.Common" HintPath="$(BIZHAWK_HOME)dll/BizHawk.Client.Common.dll" />
		<Reference Include="BizHawk.Client.EmuHawk" HintPath="$(BIZHAWK_HOME)EmuHawk.exe" />
		<Reference Include="BizHawk.Common" HintPath="$(BIZHAWK_HOME)dll/BizHawk.Common.dll" />
		<Reference Include="BizHawk.Emulation.Common" HintPath="$(BIZHAWK_HOME)dll/BizHawk.Emulation.Common.dll" />
		<Reference Include="BizHawk.WinForms.Controls" HintPath="$(BIZHAWK_HOME)dll/BizHawk.WinForms.Controls.dll" />
	</ItemGroup>
	<Target Name="PostBuild" AfterTargets="PostBuildEvent">
		<Copy SourceFiles="$(OutputPath)$(MSBuildProjectName).dll" DestinationFolder="$(BIZHAWK_DATA_HOME)ExternalTools" />
	</Target>
</Project>
```

If you intend to use Git, turn `MyTool` into a repo now. Add `/src/bin` and `/src/obj` to `.gitignore`. You can also add `/BizHawk` if you don't want to check that in.

# Compilation workflow

You can now open `MyTool.csproj` in your IDE and let it build up various caches. Though there are no source files in your project, you should be able to build an empty assembly.

On Linux, you can use this simple shell script that does both steps (write this to `MyTool/build_and_run.sh` and `chmod +x`):
```sh
#!/usr/bin/env sh
set -e
cd "$(dirname "$0")/src"
dotnet build
exec ../BizHawk/EmuHawkMono.sh --open-ext-tool-dll=MyTool "$@"
```

On Windows, build with your IDE, or from the command-line with `dotnet build` (in `MyTool\src`). Then, run with `.\EmuHawk.exe --open-ext-tool-dll=MyTool` (in `MyTool\BizHawk`).

You can add a rom path after the `--open-ext-tool-dll` argument if you need one loaded for testing. Or, you could enable `File` > `Recent ROM` > `Autoload ROM`.

> Note: If you build and run now, EmuHawk should open with **no extra window**. After the next step, doing the same should open EmuHawk **and an extra window**.

# Entry point

The way EmuHawk finds ext. tools is by going through each assembly (`.dll` file) in the `ExternalTools` dir, and looking for classes which **inherit the interface `IExternalToolForm` and have the `[ExternalTool]` attribute**. That looks like this (write to `MyTool/src/MyToolForm.cs`):
```csharp
namespace Net.MyStuff.MyTool;

using BizHawk.Client.Common;

[ExternalTool("MyTool")] // this appears in the Tools > External Tools submenu in EmuHawk
public sealed class MyToolForm : IExternalToolForm {
	// ...
}
```
That's technically the only requirement, but because it's inconvenient to reimplement things, there are helpers for you to use.
First of all, you can create a window with WinForms, the UI framework used in EmuHawk, and it will be recognised.
```csharp
namespace Net.MyStuff.MyTool;

using System.Windows.Forms;

using BizHawk.Client.Common;

[ExternalTool("MyTool")]
public sealed class MyToolForm : Form, IExternalToolForm {
	// ...
}
```
If you've copied this into your IDE you'll have noticed that this is still missing implementations for `IToolForm` (`IExternalToolForm`'s parent interface).
We have a class `ToolFormBase` which provides default implementations, and does a few other things:
```csharp
namespace Net.MyStuff.MyTool;

using BizHawk.Client.Common;
using BizHawk.Client.EmuHawk;

[ExternalTool("MyTool")]
public sealed class MyToolForm : ToolFormBase, IExternalToolForm {
	protected override string WindowTitleStatic // required when superclass is ToolFormBase or FormBase
		=> "MyTool";

	// ...
}
```
`ToolFormBase` inherits `Form` so it still participates in WinForms.

> The rest of this guide assumes that your tool inherits just `ToolFormBase` and `IExternalToolForm`, as in the above example. You are free to add interfaces as necessary, but if you change superclass, members of `ToolFormBase` will obviously not be usable. The most common problem will be a missing "update" method. You can reimplement these—see [the source for `ToolFormBase.UpdateValues`](https://github.com/TASVideos/BizHawk/blob/c5e6aadb0e4cf697385d29c2a481a3ae0017145e/src/BizHawk.Client.EmuHawk/tools/ToolFormBase.cs#L35-L55)—or move the relevant code into `UpdateValues`.

Whichever superclass you pick, WinForms UI elements can be created programmatically:
```csharp
namespace Net.MyStuff.MyTool;

using System.Drawing;
using System.Windows.Forms;

using BizHawk.Client.Common;
using BizHawk.Client.EmuHawk;

[ExternalTool("MyTool")]
public sealed class MyToolForm : ToolFormBase, IExternalToolForm {
	protected override string WindowTitleStatic
		=> "MyTool";

	public MyToolForm() {
		ClientSize = new Size(480, 320);
		SuspendLayout();
		Controls.Add(new Label { AutoSize = true, Text = "Hello, world!" });
		ResumeLayout(performLayout: false);
		PerformLayout();
	}
}
```
...or (on Windows only) using a WYSIWYG editor in VS2026 or Rider:
```csharp
namespace Net.MyStuff.MyTool;

using System.Windows.Forms;

using BizHawk.Client.Common;
using BizHawk.Client.EmuHawk;

[ExternalTool("MyTool")]
public sealed partial class MyToolForm : ToolFormBase, IExternalToolForm {
	protected override string WindowTitleStatic
		=> "MyTool";

	public MyToolForm()
		=> InitializeComponent(); // defined in MyToolForm.Designer.cs, an auto-generated file made by the WinForms Designer
}
```

And note that either way, `Control`s must be assigned to fields if you want to read from / write to them. This includes in `Restart()` (read on).
You may find the `Control`s in the `BizHawk.WinForms.Controls` assembly useful when designing your UI, especially when trying to create "responsive" layouts programmatically.
No further help with WinForms will be given in this guide. Its API reference is [here on MSDN](https://learn.microsoft.com/en-us/dotnet/api/system.windows.forms?view=netframework-4.8).

If you have experience with the Lua API, you may be wondering where the main `frameadvance` loop is. Initialisation code, anything that would be before the main loop in Lua, goes in either the constructor or `Restart`, and code which should run once per frame goes in `UpdateAfter`:
```csharp
public MyToolForm() { // this is the constructor for the MyToolForm class
	// executed once ever
}

public override void Restart() {
	// executed once after the constructor, and again every time a rom is loaded or reloaded
}

protected override void UpdateAfter() {
	// executed after every frame (except while turboing, use FastUpdateAfter for that)
}
```

The paradigm shifts from Lua (apart from the language differences) are knowing where to put initialisation code (can't use APIs from the constructor, read on) and, if you need to port `forms.*` etc. calls to WinForms, reworking UI events to work across threads.

> As of 2.10, the full execution order when loading an ext. tool is:
> - `Activator.CreateInstance` / default constructor
> - `Form.Owner` prop setter
> - `ServiceInjector.UpdateServices` (`[RequiredService]`/`[OptionalService]` props)
> - `ApiInjector.UpdateApis` (`[RequiredApi]`/`[OptionalApi]` props)
> - setters of props inherited from `FormBase`/`ToolFormBase`
> - `IToolFormAutoConfig` stuff
> - `[ConfigPersist]` stuff
> - `IToolForm.Restart`
> - `Form.Show`

Along with `[ExternalTool]`, you can apply one of the `[ExternalToolApplicability.*]` attributes to disallow your tool from being used with systems or roms it wasn't intended for. There's also `[ExternalToolEmbeddedIcon]` for displaying an icon in the External Tools menu—check [the HelloWorld sample](https://github.com/TASVideos/BizHawk/tree/2.10/ExternalToolProjects/HelloWorld) for how to use that.

# Using the APIs

There are over a dozen APIs available, mostly the same as in Lua. In .NET, these are represented as interfaces. Use your IDE's autocomplete to explore the APIs (start from `ApiContainer`), or check BizHawk's source.
EmuHawk will try to pass your tool an object which inherits the API interface when you apply the `[OptionalApi]` attribute to a mutable property:
```csharp
[OptionalApi]
public IEmulationApi? _maybeEmulationAPI { get; set; }

public override void Restart()
	=> lblLoadedGame.Text = _maybeEmulationAPI?.GetGameInfo()?.Name ?? "(no game info available)"; // where `lblLoadedGame` is a `Label`, initialised in the constructor
```
If you instead use the `[RequiredApi]` attribute, EmuHawk will refuse to load your tool if it fails to fulfil the API. That only happens when something goes wrong, so it's easier to just assume everything is working:
```csharp
[RequiredApi]
public IEmulationApi? _maybeEmulationAPI { get; set; }

private IEmulationApi EmulationAPI
	=> _maybeEmulationAPI!; // you could also inline this, using the `!` operator everywhere, just remember that a null value means the constructor hasn't finished (these props are set after the ctor) or something has gone wrong

public override void Restart()
	=> lblLoadedGame.Text = EmulationAPI.GetGameInfo()?.Name ?? "(no game info available)";
```
And doing this for every API you want to use would be annoying, so to save you the trouble there's an `ApiContainer` which holds all of them:
```csharp
// don't need [RequiredApi]
public ApiContainer? _maybeAPIContainer { get; set; }

private ApiContainer APIs
	=> _maybeAPIContainer!;

public override void Restart()
	=> lblLoadedGame.Text = APIs.Emulation.GetGameInfo()?.Name ?? "(no game info available)";
```

> In case you missed it: `[RequiredApi]`/`[OptionalApi]` properties don't get an object assigned to them until **after the constructor** has finished. The same is true of `ApiContainer` properties.
> Uncaught `NullReferenceException`s in the ctor are probably because you overlooked this.
> If you need to make API calls to initialise your UI, simply do that in `Restart`.

# Working example

The purpose of this tool is to automatically create savestates at the start of each level while playing *Super Mario Bros.* (SMB1).

```csharp
namespace Net.MyStuff.SMBAutosaveTool;

using System.Drawing;
using System.Windows.Forms;

using BizHawk.Client.Common;
using BizHawk.Client.EmuHawk;
using BizHawk.Emulation.Common;

[ExternalTool("SMB Autosave")]
[ExternalToolApplicability.RomList(
	VSystemID.Raw.NES,
	"EA343F4E445A9050D4B4FBAC2C77D0693B1D0922", // U
	"AB30029EFEC6CCFC5D65DFDA7FBC6E6489A80805")] // E
public sealed class SMBAutosaveToolForm : ToolFormBase, IExternalToolForm {
	public ApiContainer? _maybeAPIContainer { get; set; }

	private readonly Label _lblLevel = new() { AutoSize = true };

	private string _prevLevel = "1-1";

	private int? _prevSlot = null;

	private ApiContainer APIs
		=> _maybeAPIContainer!;

	protected override string WindowTitleStatic
		=> "SMB Autosave";

	public SMBAutosaveToolForm() {
		ClientSize = new Size(480, 320);
		SuspendLayout();
		Controls.Add(_lblLevel);
		ResumeLayout(performLayout: false);
		PerformLayout();
	}

	private string ReadLevel() {
		var bytes = APIs.Memory.ReadByteRange(0x075CL, 9);
		return bytes[8] is 0 or 0xFF
			? _prevLevel // in the main menu
			: $"{bytes[3] + 1}-{bytes[0] + 1}";
	}

	public override void Restart() {
		_prevLevel = "1-1"; // ReadLevel returns this when in the main menu, need to reset it
		_lblLevel.Text = $"You are in World {ReadLevel()}";
		APIs.EmuClient.StateLoaded += (_, _) => _prevLevel = ReadLevel(); // without this, loading a state would cause UpdateAfter to save a state because the level would be different
	}

	protected override void UpdateAfter() {
		var level = ReadLevel();
		if (level == _prevLevel) return; // no change, short-circuit
		// else the player has just gone to the next level
		var nextSlot = ((_prevSlot ?? 0) + 1) % 10;
		APIs.SaveState.SaveSlot(nextSlot);
		//TODO can the UX be improved here? read on...
		_lblLevel.Text = $"You are in World {level}, load slot {nextSlot} to restart";
		if (_prevSlot is not null) _lblLevel.Text += $" or {_prevSlot} to go back to {_prevLevel}";
		_prevSlot = nextSlot;
		_prevLevel = level;
	}
}
```

If you build and run that as-is, you might notice that it doesn't change which slot is selected for quick-loading (as shown in the status bar). That's not exposed in any of the APIs (at time of writing), which means you'll need to resort to hacks.

# Hacks

If your tool form inherits `FormBase` or `ToolFormBase`, it has a `Config` property which holds the global config. Using that, you can read the value of every config option, and even write some of them.
For example, writing `Config.SaveSlot` will let the autosave tool change which slot the quick-load hotkey uses. But it won't update the status bar, which brings us to...

If your tool form inherits `ToolFormBase`, it has a `MainForm` property that you can use to do some miscellaneous things with EmuHawk. One of these is the `IMainFormForTools.SetMainformMovieInfo` method, which *will* update the status bar, but we can do better. This is where the hacks really begin. By *casting* `MainForm` (the property) to `MainForm` (the type), more methods are accessible. The one we want is `UpdateStatusSlots`, which is called by `SetMainformMovieInfo` to update just the save slot display.

With these two hacks, the SMB autosave is fully-functional.
```csharp
protected override void UpdateAfter() {
	// ...
	APIs.SaveState.SaveSlot(nextSlot);

	Config!.SaveSlot = nextSlot;
	((MainForm) MainForm).UpdateStatusSlots();

	_lblLevel.Text = $"You are in World {level}, load slot {nextSlot} to restart";
	// ...
}
```

And finally, if there's some EmuHawk functionality that you can't find in any of the `ToolFormBase` props, you can try accessing their `private` methods by reflection. That's out of the scope of this guide, but it would look something like this:
```csharp
typeof(MainForm).GetMethod("TakeScreenshotClientToClipboard")!.Invoke(MainForm, Array.Empty<object?>());
```