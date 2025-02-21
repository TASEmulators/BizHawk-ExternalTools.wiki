These Lua scripts deserve a special mention, even though they're not ext. tools:
- [ScriptHawk](https://github.com/Isotarge/ScriptHawk) by [Isotarge](https://github.com/Isotarge)
- [Bizhawk Shuffler 2](https://github.com/authorblues/bizhawk-shuffler-2) by [authorblues](https://github.com/authorblues)
- [Multi-game Death Counter](https://github.com/tomcss/bizhawk-deathcounter) by [tomcss](https://github.com/tomcss)
- [BizHawkMarioKart64](https://github.com/weatherton/BizHawkMarioKart64) by [weatherton](https://github.com/weatherton)
- [Ironmon-Tracker](https://github.com/besteon/Ironmon-Tracker) (gen. III) by [besteon](https://github.com/besteon)
- [NDS-Ironmon-Tracker](https://github.com/Brian0255/NDS-Ironmon-Tracker) (gen. IV+V) by [Brian0255](https://github.com/Brian0255)
- [OoT Randomizer Multiworld](https://github.com/TestRunnerSRL/bizhawk-co-op) (netplay) by [TestRunner](https://github.com/TestRunnerSRL)
- [N64 Graphical Input Display](https://github.com/theballaam96/BizInputs) by [theballaam96](https://github.com/theballaam96)
- [PokeLua](https://github.com/Real96/PokeLua) (gen. I through V) by [Real96](https://github.com/Real96)
- [BizHawkLua](https://bitbucket.org/Wyst3r/bizhawklua) (N64 Goldeneye and Perfect Dark) by [Wyst3r](https://bitbucket.org/Wyst3r/)

Some libraries (sets of functions to be used in your own scripts):
- [TAStudio Output Logger Framework](https://tasvideos.org/UserFiles/Info/638757645500544857) by [TASeditor](https://github.com/c7fab)
- Mentioning [ScriptHawk](https://github.com/Isotarge/ScriptHawk) again because that's built around a common library. Part of that is a separate file `LibScriptHawk.lua` which can be used without the rest.
- [json.lua](https://github.com/rxi/json.lua) is a general-use JSON implementation in pure Lua. As EmuHawk's API doesn't include JSON functions, you should use this if you need to communicate with another program using JSON.