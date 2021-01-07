# Lua in SWBFII
There are 2 Lua environments in the SWBFII game.
1. The Menu/shell Lua space.
1. The 'ingame' Lua space.

## SWBFIUI Files containing Lua code
1. 'common.lvl' 
1. 'shell.lvl'
1. 'mission.lvl'
1. 'ingame.lvl'

## The menu/shell Lua space
The main 'interesting' script for the menu space is 'shell_interface.lua' (inside shell.lvl). On startup it looks like the game does the following (albeit from C++):
```LUA
StartShellLuaEnv()          -- this is not a 'Lua' call; this refers to C++ starting up the lua env
ReadDataFile("core.lvl")
ReadDataFile("common.lvl")  -- I'm not actually sure if 'core.lvl' or 'common.lvl' is read in first.
ReadDataFile("shell.lvl")
ScriptCB_DoFile("shell_interface")
AddMods()                   -- this is not a 'Lua' call; this refers to the C++ code looking for and adding the mods/DLC
``` 

## The ingame Lua space
The main 'interesting' script for the in-game lua space is 'game_interface.lua'. When starting a map it looks like the game does the following:
```LUA
StartGameLuaEnv()                          -- Not a Lua function, this refers to the operation of starting up the Lua env from the C++ code. 
mission_file   = GetMissionLVL()           -- Not a Lua function, this refers to the operation of finding the correct 'mission.lvl' file to load
mission_script = GetMissionScriptName()    -- Not a Lua function, this refers to the operation of finding out which script belongs to the mission
core_file      = GetMissionCoreLVL()       -- Not a Lua function, this refers to the operation of finding which 'core.lvl' file to load (for strings)
ingame_file    = GetInGameLVL()            -- Not a Lua function, this refers to the operation of finding which 'ingame.lvl' file to load
ReadDataFile(core_file)
ReadDataFile("common.lvl")
ReadDataFile(mission_file)
ScriptCB_DoFile(mission_script)
ReadDataFile(ingame_file)
ScriptCB_DoFile("game_interface")
```