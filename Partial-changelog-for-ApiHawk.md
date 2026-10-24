2.11.1 to 2.11.2 dev (*note: changes to ApiHawk in dev builds may not make it into the next release*):
- meta: The .NET 10 SDK is now required for working with BizHawk. The VS installer will automatically include this with VS2026 updates.
- (TODO)

2.11 to 2.11.1
- (TODO)

2.10 to 2.11:
- Renamed `ICommApi.HTTP.ExecPost` to `ExecPostAsForm`. [commit](https://github.com/TASEmulators/BizHawk/commit/08dd34f42bc3419fcc7821af1be0ae0cc931bcd4)
- Relaxed type of `ICommApi.HTTP.Post`'s `content` param, and added an optional param `bool sendAdvanceRequest`. [commit 1](https://github.com/TASEmulators/BizHawk/commit/88c54d11b6d888182cac96f54679db9a68a34e56), [commit 2](https://github.com/TASEmulators/BizHawk/commit/41547824aa29eef70229ea0e2abdd75d36ab2091)

2.9.1 to 2.10:
- meta: The .NET 8 SDK is now required for working with BizHawk. The VS installer will automatically include this with VS2022 updates.
- Fix confusing failures when an `ApiContainer` prop is accidentally marked with `[RequiredApi]`/`[OptionalApi]`. [commit](https://github.com/TASEmulators/BizHawk/commit/4b454a675a557996212b7b62dd3ba9476fe08d8b)
- Ext. tools now receive `ToolFormUpdateType.General` events regularly while paused (and while unpaused! you should have been checking the enum anyway). [commit](https://github.com/TASEmulators/BizHawk/commit/5eb2cd8cb128928fc4fd9af00010a5d74c99adcd)
	- If you're subclassing `ToolFormBase`, this will have no impact on your existing code, but you can choose to override `GeneralUpdate` to make use of it.
- Fix signature of `IMemoryApi.WriteFloat` (the `value` param is now `float` and not `double`—the implementation was converting it to a `float` anyway). [commit](https://github.com/TASEmulators/BizHawk/commit/60366c13b5c9ef66f174b50d6efbc0e053514c0d)
- Add an overload `IGuiApi.WithSurface(DisplaySurfaceID, Action<IGuiApi>)` and deprecate the old one. [commit](https://github.com/TASEmulators/BizHawk/commit/1bc1f1b3d20c7364322f4f2251a7998691e37478)
	- For the time being, there will be no difference between using the lambda parameter as instructed, and discarding it and continuing to make calls to whatever `IGuiApi` instance you were using.
- Remove the deprecated `IGameInfoApi` library. [commit](https://github.com/TASEmulators/BizHawk/commit/155ea9ac7976965aa1d7f8366a2434a4552df266)
- Remove the deprecated attributes `[RomWhitelist]`, `[SingleRom(CoreSystem, string)]`, and `[SingleSystem(CoreSystem)]`. [commit](https://github.com/TASEmulators/BizHawk/commit/64a6700cc7f234e5bfeeb5e2a77503ae129111bd)
- Rewrite most of `GuiApi` (the implementation of `IGuiApi`). Parity with the old implementation is a goal, but there may be bugs. TODO link commit(s)

2.9 to 2.9.1:
- (no changes)

2.8 to 2.9:
- Change return type of `IEmulationApi.GetRegisters` and `IMovieApi.GetHeader` from `Dictionary` to `IReadOnlyDictionary`, and change return type of `IMovie.GetComments` and `IMovie.GetSubtitles` from `List` to `IReadOnlyList`. [commit](https://github.com/TASEmulators/BizHawk/commit/5f3199acf3d44c090000841f391b19c07cb77ac9)
- Remove useless yield methods from `IEmulationApi`. [commit](https://github.com/TASEmulators/BizHawk/commit/64505fd23ea7834dc4ae1424bac0c48b9dcd7623)
- Merge `IGameInfoApi` into `IEmulationApi`. `IGameInfoApi` will remain with a deprecation warning for a while. [commit](https://github.com/TASEmulators/BizHawk/commit/b82ac3e2def8288fd4b7f392401bd19139a3c97e)
- Deprecate constructors for `ExternalToolApplicability.*` attributes which take a `CoreSystem` enum in favour of new overloads which take a `string`. [commit](https://github.com/TASEmulators/BizHawk/commit/9bdf043f36e1e28d90c0039e1301cee88dd53850)
	- You should use the constants in `VSystemID.Raw`, like in the HelloWorld sample (see linked commit), rather than string literals.
- Rename `RomWhitelist` to `RomList`. [commit](https://github.com/TASEmulators/BizHawk/commit/f1162d491244986a39ec49fcda0b8f96877f7d21)
- Change return type of `IEmulationApi.Disassemble` to `(string, int)` tuple. [commit](https://github.com/TASEmulators/BizHawk/commit/eb4e8d6cd777873bc26e553c4c2cbea70000ee6b)
- Change `SocketServer.SendScreenshot` to include the same length prefix in its sent message as `SendString`. [commit](https://github.com/TASEmulators/BizHawk/commit/c49a8d338c231eabb3c9fac23690684faecd2db7)
- Add `IUserDataApi.Keys`. [commit](https://github.com/TASEmulators/BizHawk/commit/cba206efeca261f3b26d51aaeb87fa634ca6b08c)
- Change the return type of `IMemoryApi.ReadByteRange` from `List<byte>` to `IReadOnlyList<byte>`, the type of the `memoryblock` param of `IMemoryApi.WriteByteRange` from `List<byte>` to `IReadOnlyList<byte>`, and the return type of `IMemoryApi.GetMemoryDomainList` from `List<string>` to `IReadOnlyCollection<string>`. [commit](https://github.com/TASEmulators/BizHawk/commit/1bdff05442f85e8618997d9e3f66cb774763a0a5)
- Change the return type of `IEmuClientApi.LoadState`, `IEmuClientApi.OpenRom`, `ISaveStateApi.Load`, and `ISaveStateApi.LoadSlot` from `void` to `bool`. [commit 1](https://github.com/TASEmulators/BizHawk/commit/ec6fe5fcf18b48f85b81ed80b00220392290537b), [commit 2](https://github.com/TASEmulators/BizHawk/commit/3f4aee0154b05fcc3da36695d7ecd43f4a3859f0)
- Deprecate IGuiApi.DrawText in favour of new method PixelText (to match Lua). [commit](https://github.com/TASEmulators/BizHawk/commit/6387291e37e9dafde17bdc56a04f86c3e3bca3d1)
- Change `ApiContainer.MemoryEvents` and `ApiContainer.MemorySaveState` to return `null` instead of throwing if the loaded core doesn't support the necessary features. [commit](https://github.com/TASEmulators/BizHawk/commit/2fca4282a9332da32eaa267d3e1bd9f22a1cd62d)

2.7 to 2.8:
- meta: The .NET 6 SDK is now required for working with BizHawk. The VS installer will automatically include this with VS2019 updates.
- Use `int?` in `IJoypadApi.SetAnalog` overloads (instead of `object`) to match `Set` overloads. [commit](https://github.com/TASEmulators/BizHawk/commit/e621b878b832c636344b706b8985cc413756e78d)
- Add optional `duration` param to `IGuiApi.AddMessage` (overrides config for a single call). [commit](https://github.com/TASEmulators/BizHawk/commit/267f48eebde6da92846f8e8805efde0a2e27b639)
- Add `IInputApi.GetPressedButtons`, deprecating `IInputApi.Get`. [commit](https://github.com/TASEmulators/BizHawk/commit/1f8d6e0022680051f2636d0005848013facd7a78)
- Add `IInputApi.GetPressedAxes`. [commit](https://github.com/TASEmulators/BizHawk/commit/1f8d6e0022680051f2636d0005848013facd7a78)
- Change return type of `IInputApi.GetMouse` from `Dictionary` to `IReadOnlyDictionary`. [commit](https://github.com/TASEmulators/BizHawk/commit/1f8d6e0022680051f2636d0005848013facd7a78)

2.6.3 to 2.7:
- Add `IEmuClientApi.GetApproxFramerate`. [commit](https://github.com/TASEmulators/BizHawk/commit/98ee0d446f046fc2361ea20c7041310acec2d353)
- Encode screenshots as JPEG if file extension is `".jpg"`. [commit](https://github.com/TASEmulators/BizHawk/commit/1e65515f63a2e284ce0d81519565a41b1f496e8b)
- Add `VSystemID.Raw` class (to complement the `CoreNames` class). You can use it when applying `[ExternalToolApplicability.*]` to your tool, or when calling `IEmulationApi.GetSystemId`. [commit](https://github.com/TASEmulators/BizHawk/commit/4a4d8fe7518475a19d49e27932df78a1068e5bec)
- Replace `Dictionary`/`IDictionary` with `IReadOnlyDictionary` in these methods' signatures: `IGameInfo.GetOptions`, `IJoypadApi.Get`, `IJoypadApi.GetImmediate`, `IJoypadApi.GetWithMovie`, `IJoypadApi.Set`, `IJoypadApi.SetAnalog`, and `IMovieApi.GetInput`. [commit](https://github.com/TASEmulators/BizHawk/commit/fcd7a474357b69e15f7d729d54d80a6b97ce7d22)
- Merged various `IGameInfoApi` methods into a single `IGameInfo? GetGameInfo()` which then has the same properties exposed. [commit](https://github.com/TASEmulators/BizHawk/commit/73af92b57939d09fd83fee466a6c8f7c2d5973ea)

2.6.2 to 2.6.3:
- Add `ICommApi.MMF.ReadBytesFromFile`. [commit](https://github.com/TASVideos/BizHawk/commit/e79d33bcfdd9dac596dce0d60bf7c8621d92ce62)
- Allow using most of `ICommApi.MMF` w/o passing `--mmf` on the command-line. [commit](https://github.com/TASVideos/BizHawk/commit/457ff87481d7551043d48908a46703df9f84931f)

2.6.1 to 2.6.2:
- Remove methods `IEmuClientApi.GetInput` and `IEmuClientApi.SetInput`. If you were using these, you may find a lot of missing types when updating. `IInputApi` (host) and `IJoypadApi` (virtual), which were the preferred choice, are now the only public APIs for input. [commit](https://github.com/TASVideos/BizHawk/commit/c11d410fb7a7f2534d6e2ff8398d30dba0e93ff2)
- Change encoding used by `SocketServer` from ASCII to UTF-8. [commit](https://github.com/TASVideos/BizHawk/commit/45488f2667496b38a6c69086eab7c44776f8d2f3)
- Add params to `SocketServer.SendString` and `SocketServer.ReceiveMessage` for overriding the default encoding. [commit](https://github.com/TASVideos/BizHawk/commit/45488f2667496b38a6c69086eab7c44776f8d2f3)
- Change `SocketServer.SendString` to prefix the sent message with length, and change `SocketServer.ReceiveMessage` (now renamed `ReceiveString`) to expect the same. [commit](https://github.com/TASEmulators/BizHawk/commit/b1602dae06c6f7446f2d9ca3e6b81860638aaca5)
	- You can still use `SocketServer.SendBytes` to send arbitrary messages, though at that point you might as well ditch the whole wrapper. It's only needed for Lua.
	- `SocketServer.SendScreenshot` was missed, so it **does not** prefix the **sent** message with length, though it **does** expect the **received** message to be prefixed.
- Refactor some `abstract` properties in `IToolForm` (superinterface of `IExternalToolForm`). [commit](https://github.com/TASVideos/BizHawk/commit/838f571e0b9e4ca546663cdb41d9a4b3a4a3edd4)
	- This is to make the semantics of "hidden"/"background" tools clearer. If you plan making your tool run in the background, look to the sole example of RAM Watch (in the linked commit).
	- If your tool has `EmuHawk.ToolFormBase` as a supertype, no change is required.

2.6 to 2.6.1:
- (no changes)

2.5.2 to 2.6:
- meta: The .NET 5 SDK is now required for working with BizHawk. The VS installer will automatically include this with VS2019 updates.
- Add get-only prop `IToolApi.AvailableTools` of type `IEnumerable<Type>`. [commit](https://github.com/TASVideos/BizHawk/commit/939cd1bcaf35f2597b8e7d59cad63a9370411bef)
- Allow disabling frame skip by passing `0` to `IEmuClient.FrameSkip`. [commit](https://github.com/TASVideos/BizHawk/commit/a1ccac4d67a4baf6d7aaf415522e30963573ef95)
- Remove parameter from internal-use method `IEmuClient.OnRomLoaded`, and remove internal-use method `IEmuClient.UpdateEmulatorAndVP`. [commit](https://github.com/TASVideos/BizHawk/commit/a393c7d3684f6570e25bcb7301fc80d96a770fa4)
- Allow ext. tools to have a single prop `ApiContainer? _apiContainer` which is set by EmuHawk, so multiple `[RequiredApi]` props can be replaced with one. [commit](https://github.com/TASVideos/BizHawk/commit/d4349aefd4b4f1dc8522ad08deb30e58ed360889)
- Change `Type IToolApi.GetTool()` to `IToolForm IToolApi.GetTool()` (it now returns the tool instance as expected, instead of the type). [commit](https://github.com/TASVideos/BizHawk/commit/a5fd5f5d78b6afb9b19545c73e49955395518ce2)
- Add get-only prop `IMemoryApi.MainMemoryName` of type `string`. As the main memory domain isn't always the first one, using this prop will guarantee using the correct domain (this brings feature-parity with Lua as the `mainmemory` lib has always done this). [commit](https://github.com/TASVideos/BizHawk/commit/90c0214d5ea09108d79f39b5f42fd6f2f1a69479)
- Removed `ClientApi` (the static one). Make sure you're using an *instance* of `IEmuClientApi`! [commit](https://github.com/TASVideos/BizHawk/commit/db7150642a0385e5a97cc891fb85c2380b4f9ca5)
- Removed `[BizHawkExternalTool]` and `[BizHawkExternalToolUsage]` (previously deprecated in favour of `[ExternalTool]` and `[ExternalToolApplicability.*]`). [commit](https://github.com/TASVideos/BizHawk/commit/b8a072012146078f7af247152a3be1e3913e6ffb)
- Added an enum param to most `IGuiApi` methods, which is the surface on which to draw. Passing this for *every draw call* is a bit annoying though, so there's also... [commit](https://github.com/TASVideos/BizHawk/commit/7749d02382d1c9e682cbd28ff3dd3240e5b91227)
- Added `IGuiApi.WithSurface`, which takes an enum (the surface) and an `Action` (put your draw calls in here, leaving the surface as the default `null`). [commit](https://github.com/TASVideos/BizHawk/commit/7749d02382d1c9e682cbd28ff3dd3240e5b91227)
- Deprecated `IGuiApi.DrawNew`, `IGuiApi.DrawFinish`, and `IGuiApi.HasGUISurface`. [commit](https://github.com/TASVideos/BizHawk/commit/7749d02382d1c9e682cbd28ff3dd3240e5b91227)

2.5.1 to 2.5.2:
- (no changes)

2.5 to 2.5.1:
- Change signatures of some `IJoypadApi` methods to use `IDictionary<,>` instead of `Dictionary<,>`. [commit](https://github.com/TASVideos/BizHawk/commit/99440b609527dd535b1c8c20119fd9662e26bc7a)
- Change signatures of some `IJoypadApi` methods to use `int?` instead of `float?` or `float`. [commit](https://github.com/TASVideos/BizHawk/commit/99440b609527dd535b1c8c20119fd9662e26bc7a)

2.4.2 to 2.5:
- `IToolForm` (which `IExternalToolForm` inherits from) was changed so all the update callbacks are now consolidated. This should make it easier to manage once-per-frame processing. [commit 1](https://github.com/TASVideos/BizHawk/commit/ea634daa7c9499a8ecbdd5508340b4b46d9e82ba), [commit 2](https://github.com/TASVideos/BizHawk/commit/2c0d6dc32ef964f8aa02fbda343aa3f3802c6574)
- You can now ship dependencies! A `string[]` parameter `LoadAssemblyFiles` was added to `[ExternalTool]`, just put the filenames in there. Make sure your users put the extra assemblies in the ext. tool dir alongside your tool before they try loading it. [commit](https://github.com/TASVideos/BizHawk/commit/8c005e6ffab5c0cda8672cce789a5622d1ea6cfe)
- (no commits for these sorry, they're all over the place)
	- Rename API types:
		- `IComm` ⟹ `ICommApi`
		- `IEmu` ⟹ `IEmulationApi`
		- `IGameInfo` ⟹ `IGameInfoApi`
		- `IGui` ⟹ `IGuiApi`
		- `IInput` ⟹ `IInputApi`
		- `IInputMovie` ⟹ `IMovieApi`
		- `IJoypad` ⟹ `IJoypadApi`
		- `IMem` ⟹ `IMemoryApi`
		- `IMemEvents` ⟹ `IMemoryEventsApi`
		- `IMemorySaveState` ⟹ `IMemorySaveStateApi`
		- `ISaveState` ⟹ `ISaveStateApi`
		- `ISql` ⟹ `ISQLiteApi`
		- `ITool` ⟹ `IToolApi`
		- `IUserData` ⟹ `IUserDataApi`
	- Replace `ClientApi` with `IEmuClientApi` (which is an `IExternalApi`; a static `ClientApi` is still present to make migration easier).
	- Remove most of `ICommApi` (fmr. `IComm`), and expose the helper classes which were previously used in their implementations.
	- As usual, a bunch of types were moved around (mostly from `BizHawk.Client.EmuHawk` to `BizHawk.Client.Common`). You may have to update your `using`s or `<Reference/>`s.
- Add overloads for `IGuiApi.DrawImage`/`IGuiApi.DrawImageRegion` (fmr. `IGui.DrawImage`/`IGui.DrawImageRegion`) that take `Image`s instead of filenames. [commit](https://github.com/TASVideos/BizHawk/commit/e5efeb49acfe5130e07c086bf1f5a42d7c3ba9fc)
- `IMovieApi.Length` (fmr. `IInputMovie.Length`) now returns `int` instead of `double`. [commit](https://github.com/TASVideos/BizHawk/commit/f2f2de8bddc0cd333f4ee64769528746e52fadc2)
- Remove `IEmuClientApi.UnpauseEmulation` (fmr. `ClientApi.UnpauseEmulation`). It was a duplicate of `IEmuClientApi.Unpause`, so use that. [commit](https://github.com/TASVideos/BizHawk/commit/a74d657a2ae4473256e520aaa173821de3ae64cf)
- Rename `IEmuClientApi.SetExtraPadding` (fmr. `ClientApi.SetExtraPadding`) to `SetClientExtraPadding`. [commit](https://github.com/TASVideos/BizHawk/commit/a74d657a2ae4473256e520aaa173821de3ae64cf)
- Remove `IEmuClientApi.CloseEmulatorWithCode` (fmr. `ClientApi.CloseEmulatorWithCode`). `IEmuClientApi.CloseEmulator` now takes an optional exit code. [commit](https://github.com/TASVideos/BizHawk/commit/9d1dfd71a1ef6927ade5460d93e3eedc1540bef6)
- Remove `IEmuClientApi.RunningSystem` (fmr. `ClientApi.RunningSystem`). This probably won't affect anyone, as `IEmulationApi.GetSystemId` is more accurate and has been available for a while. [commit](https://github.com/TASVideos/BizHawk/commit/b77cd9a7bf96b3bba259ad877c2fe730993490d5)

2.4 to 2.4.2:
- meta: `BizHawk.Client.EmuHawk` and some other assemblies were updated from .NET Framework 4.6.1 to 4.8; however most are now .NET Standard 2.0 (this is only relevant if your VS installation is older and is missing the new targeting packs)
- some ApiHawk types changed namespace to either `BizHawk.Client.Common` or `BizHawk.Client.EmuHawk` (the `BizHawk.Client.ApiHawk` namespace and assembly was removed entirely): [commit 1](https://github.com/TASVideos/BizHawk/commit/a8170ca183a3bd08f3e2b9f55ffd6629be15e01a), [commit 2](https://github.com/TASVideos/BizHawk/commit/1ee131ed784c18d7d620864ea6d38c5546771faa)
- attributes are nicer; using a new attribute, IETFs can be called anything: [commit 1](https://github.com/TASVideos/BizHawk/commit/1fdb7a6fe23cd6c64b6127844880bc34654370f2), [commit 2](https://github.com/TASVideos/BizHawk/commit/593e1ef97d7e275550c4737ee11b3f555c97621e), [commit 3](https://github.com/TASVideos/BizHawk/commit/3afcf416e856482515f97c77eb49ff56f70484f2)
- IETFs can be in any namespace
- return type of `IEmu.PutSettings` was changed from `bool` to a flag-type enum `PutSettingsDirtyBits`
- return types of `IInput.GetMouse`, `IInputMovie.GetInput`, `IJoypad.Get`, `IJoypad.GetImmediate`, and `ISql.ReadCommand` now use `object` instead of `dynamic`
- return type of `IGui.GetPadding` was changed from `Padding` to `ValueTuple<int, int, int, int>`
- some bugs were fixed idk check the commit history