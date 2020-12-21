
## Shell/Menu Localization / addme file
The localization system that Pandemic uses for SWBFII isn't great. On the PC  you typically use the following line to get the shell/menu system to load your strings:
```LUA
ReadDataFile("..\\..\\addon\\ABC\\data\\_LVL_PC\\core.lvl")
```
But this doesn't work on XBOX. Pandemic had to use a replacement 'core.lvl' (shipped in a different addon package) with the needed menu strings to get around this issue **[Super Lame]**. In our XBOX mod addme file I suggest wrapping the 'ReadDataFile' call above in an 'if(ScriptCB_GetPlatform() == "PC") statement.

For our strings to show up in the menus we used a Lua language feature that allows us to redefine the 'ScriptCB_getlocalizestr()' function used to localize strings in the menus. Here is the addme.lua file I used for the Christmas in Jinglin' town XBOX port:

https://github.com/BAD-AL/SWBF2_Xbox_mod_effort/blob/master/MapPorts/ChristmasInJingleTown/Lua/addme.lua

Your addme should look similar. 
