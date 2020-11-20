This wiki was created to showcase community-made '*external tools*' for EmuHawk (the [BizHawk](https://github.com/TASVideos/BizHawk) project's multi-system emulator). Join this Discord server to chat with other external tool and Lua script developers:

[![Discord | BizHawk Scripters' Forum](https://img.shields.io/badge/Discord-BizHawk_Scripters'_Forum-%237289DA.svg?logo=discord)](https://discord.com/channels/776920782584152134/776940861816438784/779275245755957288)

The other pages on this wiki are listed in the sidebar.

---

### ApiHawk

Using *ApiHawk*, EmuHawk's first and only real [API](https://en.wikipedia.org/wiki/Application_programming_interface), anyone can create a tool for automation, debugging, or something else that EmuHawk alone can't do.

If you've used the Lua Console for scripting, you'll be familiar with the functionality provided in ApiHawk. The Lua API combines ApiHawk with a Lua ⟺ .NET translation layer, and extra libraries to fill in some of the gaps in Lua's stdlib. By giving up the convenience of Lua scripts and writing an external tool instead, you gain access to the power of .NET's stdlib. You'll also find it easier to make a GUI without having to use the Lua wrapper over WinForms. The specifics of what makes a .NET assembly into an external tool will be covered in the quickstart guide.