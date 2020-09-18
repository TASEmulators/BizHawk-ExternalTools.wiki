Looking to make your own external tool? All you need is a bit of C# experience and the following:
* .NET Core SDK 3.1
	* on Linux: usually `dotnet-sdk-3.1`, full instructions on [MSDN](https://docs.microsoft.com/en-gb/dotnet/core/install/sdk?pivots=os-linux)
	* on Windows: comes with VS2019, or can be [downloaded separately](https://dotnet.microsoft.com/download/dotnet-core/3.1), full instructions on [MSDN](https://docs.microsoft.com/en-gb/dotnet/core/install/sdk?pivots=os-windows)
* A C#/.NET IDE
	* On Windows, Microsoft's [Visual Studio 2019](https://visualstudio.microsoft.com/vs) is recommended for working with BizHawk. The Community edition is free for anyone with a Microsoft account.
	* On any platform, [JetBrains Rider](https://jetbrains.com/rider) (requires licence / product key) or [VS Code](https://code.visualstudio.com) may also be used.
	* You can theoretically use any IDE or text editor, vi for example, and build using the dotnet CLI. This is a bad idea for beginners.
* BizHawk
	* Building from source is optional, you only need the pre-built assemblies. If you don't have it already, the download pages are: [2.5.1](https://github.com/TASVideos/BizHawk/releases/tag/2.5.1), [2.4.2](https://github.com/TASVideos/BizHawk/releases/tag/2.4.2), [2.4](https://github.com/TASVideos/BizHawk/releases/tag/2.4)

Then follow the instructions for your chosen version of BizHawk. Jump to:
* [2.5/2.5.1](#bizhawk-25251)
* [2.5.2 dev builds](#bizhawk-252-dev-builds)
* [2.4.1/2.4.2](#bizhawk-241242)
* [2.3.3/2.4](#bizhawk-23324)
* ~~earlier versions~~ you're on your own for that

# BizHawk 2.5/2.5.1

If you'd prefer to learn by example, you can look at the [HelloWorld tool](https://github.com/TASVideos/BizHawk/tree/5b93ef14dc613417eb937c1f793dd2dfb851d717/ExternalToolProjects/HelloWorld) in the BizHawk repo.

(TODO: actual instructions to come --yoshi)

tl;dr of changes since 2.4.2:
* `IToolForm` (which `IExternalToolForm` inherits from) was changed so all the update callbacks are now consolidated. This should make it easier to manage once-per-frame processing. [commit 1](https://github.com/TASVideos/BizHawk/commit/ea634daa7c9499a8ecbdd5508340b4b46d9e82ba), [commit 2](https://github.com/TASVideos/BizHawk/commit/2c0d6dc32ef964f8aa02fbda343aa3f3802c6574)
* You can now ship dependencies! A `string[]` parameter `LoadAssemblyFiles` was added to `[ExternalTool]`, just put the filenames in there. Make sure your users put the extra assemblies in the ext. tool dir alongside your tool before they try loading it. [commit](https://github.com/TASVideos/BizHawk/commit/8c005e6ffab5c0cda8672cce789a5622d1ea6cfe)
* (no commits for these sorry, they're all over the place)
	* Rename API types:
		* `IComm` ⟹ `ICommApi`
		* `IEmu` ⟹ `IEmulationApi`
		* `IGameInfo` ⟹ `IGameInfoApi`
		* `IGui` ⟹ `IGuiApi`
		* `IInput` ⟹ `IInputApi`
		* `IInputMovie` ⟹ `IMovieApi`
		* `IJoypad` ⟹ `IJoypadApi`
		* `IMem` ⟹ `IMemoryApi`
		* `IMemEvents` ⟹ `IMemoryEventsApi`
		* `IMemorySaveState` ⟹ `IMemorySaveStateApi`
		* `ISaveState` ⟹ `ISaveStateApi`
		* `ISql` ⟹ `ISQLiteApi`
		* `ITool` ⟹ `IToolApi`
		* `IUserData` ⟹ `IUserDataApi`
	* Replace `ClientApi` with `IEmuClientApi` (which is an `IExternalApi`; a static `ClientApi` is still present to make migration easier).
	* Remove most of `ICommApi` (fmr. `IComm`), and expose the helper classes which were previously used in their implementations.
	* As usual, a bunch of types were moved around (mostly from `BizHawk.Client.EmuHawk` to `BizHawk.Client.Common`). You may have to update your `using`s or `<Reference/>`s.
* Add overloads for `IGuiApi.DrawImage`/`IGuiApi.DrawImageRegion` (fmr. `IGui.DrawImage`/`IGui.DrawImageRegion`) that take `Image`s instead of filenames. [commit](https://github.com/TASVideos/BizHawk/commit/e5efeb49acfe5130e07c086bf1f5a42d7c3ba9fc)
* `IMovieApi.Length` (fmr. `IInputMovie.Length`) now returns `int` instead of `double`. [commit](https://github.com/TASVideos/BizHawk/commit/f2f2de8bddc0cd333f4ee64769528746e52fadc2)
* Remove `IEmuClientApi.UnpauseEmulation` (fmr. `ClientApi.UnpauseEmulation`). It was a duplicate of `IEmuClientApi.Unpause`, so use that. [commit](https://github.com/TASVideos/BizHawk/commit/a74d657a2ae4473256e520aaa173821de3ae64cf)
* Rename `IEmuClientApi.SetExtraPadding` (fmr. `ClientApi.SetExtraPadding`) to `SetClientExtraPadding`. [commit](https://github.com/TASVideos/BizHawk/commit/a74d657a2ae4473256e520aaa173821de3ae64cf)
* Remove `IEmuClientApi.CloseEmulatorWithCode` (fmr. `ClientApi.CloseEmulatorWithCode`). `IEmuClientApi.CloseEmulator` now takes an optional exit code. [commit](https://github.com/TASVideos/BizHawk/commit/9d1dfd71a1ef6927ade5460d93e3eedc1540bef6)
* Remove `IEmuClientApi.RunningSystem` (fmr. `ClientApi.RunningSystem`). This probably won't affect anyone, as `IEmulationApi.GetSystemId` is more accurate and has been available for a while. [commit](https://github.com/TASVideos/BizHawk/commit/b77cd9a7bf96b3bba259ad877c2fe730993490d5)

# BizHawk 2.5.2 dev builds

**(Please bear in mind that changes to ApiHawk in dev builds may not make it into the next release.)**

If you'd prefer to learn by example, you can look at the [HelloWorld tool](https://github.com/TASVideos/BizHawk/tree/master/ExternalToolProjects/HelloWorld) in the BizHawk repo.

(TODO: actual instructions to come --yoshi)

tl;dr of changes since 2.5:
* Change signatures of some `IJoypadApi` methods to use `IDictionary<,>` instead of `Dictionary<,>`. [commit](https://github.com/TASVideos/BizHawk/commit/e77631922e6cc8b7767c474d01fe7105759b0500)
* Change signatures of some `IJoypadApi` methods to use `int?` instead of `float?` or `float`. [commit](https://github.com/TASVideos/BizHawk/commit/e77631922e6cc8b7767c474d01fe7105759b0500)

# BizHawk 2.4.1/2.4.2

If you'd prefer to learn by example, you can look at the [HelloWorld tool](https://github.com/TASVideos/BizHawk/tree/f95bcf0e1466156ea51ba12d4d334684d9effdf3/ExternalToolProjects/HelloWorld) in the BizHawk repo.

(TODO: actual instructions to come --yoshi)

tl;dr of changes since 2.4:
* meta: `BizHawk.Client.EmuHawk` and some other assemblies were updated from .NET Framework 4.6.1 to 4.8; however most are now .NET Standard 2.0 (this is only relevant if your VS installation is older and is missing the new targeting packs)
* some ApiHawk types changed namespace to either `BizHawk.Client.Common` or `BizHawk.Client.EmuHawk` (the `BizHawk.Client.ApiHawk` namespace and assembly was removed entirely): [commit 1](https://github.com/TASVideos/BizHawk/commit/a8170ca183a3bd08f3e2b9f55ffd6629be15e01a), [commit 2](https://github.com/TASVideos/BizHawk/commit/1ee131ed784c18d7d620864ea6d38c5546771faa)
* attributes are nicer; using a new attribute, IETFs can be called anything: [commit 1](https://github.com/TASVideos/BizHawk/commit/1fdb7a6fe23cd6c64b6127844880bc34654370f2), [commit 2](https://github.com/TASVideos/BizHawk/commit/593e1ef97d7e275550c4737ee11b3f555c97621e), [commit 3](https://github.com/TASVideos/BizHawk/commit/3afcf416e856482515f97c77eb49ff56f70484f2)
* IETFs can be in any namespace
* return type of `IEmu.PutSettings` was changed from `bool` to a flag-type enum `PutSettingsDirtyBits`
* return types of `IInput.GetMouse`, `IInputMovie.GetInput`, `IJoypad.Get`, `IJoypad.GetImmediate`, and `ISql.ReadCommand` now use `object` instead of `dynamic`
* return type of `IGui.GetPadding` was changed from `Padding` to `ValueTuple<int, int, int, int>`
* some bugs were fixed idk check the commit history

# BizHawk 2.3.3/2.4

If you'd prefer to learn by example, you can look at the [HelloWorld tool](https://github.com/TASVideos/BizHawk/tree/580fe04ad67569f1d3772cf8645e5bc6efccffed/ExternalToolProjects/HelloWorld) in the BizHawk repo (linked commit is from after 2.4, but before changes to ApiHawk, so it should work in 2.4).

(TODO: actual instructions to come, but I probably won't bother with this version as we're pretty good on the core regressions front --yoshi)