This wiki was created to showcase community-made '*external tools*' made for EmuHawk (the [BizHawk](https://github.com/TASVideos/BizHawk) project's multi-system emulator).

Using ApiHawk, BizHawk's first and only [API](https://en.wikipedia.org/wiki/Application_programming_interface), anyone can create a tool for controlling or automating EmuHawk. If you've used the Lua Console for scripting, you'll be familiar with the functionality provided in ApiHawk. The Lua API combines ApiHawk with a Lua ⟺ .NET translation layer, and extra libraries to fill in some of the gaps in Lua's stdlib. By giving up the convenience of Lua scripts and writing an external tool instead, you gain access to the power of .NET's stdlib. You'll also find it easier to make a GUI without having to use the Lua wrapper over WinForms. The specifics of what makes a .NET assembly into an external tool will be covered in the quickstart guide.

The ext. tool development quick-start guide is [here](https://github.com/TASVideos/BizHawk-ExternalTools/wiki/Development-quickstart).

The full list of known tools is [here](https://github.com/TASVideos/BizHawk-ExternalTools/wiki/Catalog).