PES PAUSE GATE  -  for SP Football Life 2027 (Sider)
====================================================

What it does
------------
No more pausing in the middle of an attack. Pressing START while the ball is in play
does nothing. START only opens the pause menu when the ball is dead: throw-in, goal kick,
corner, free kick, foul, goal, half time.

- Works in every match type: Exhibition, Custom League, cups, Master League...
- Outside matches (menus) every button works normally.
- Works with Xbox / XInput controllers.
- If START was swallowed, just press it again once the ball goes out.


Install (game closed)
---------------------
1. Copy the "SiderAddons" folder from this pack into your Football Life folder
   (the one that already has a SiderAddons folder with sider.ini). Say yes to merge folders.
   You get:
       SiderAddons\modules\pausegate.lua
       SiderAddons\pausegate\pestm_pause.dll

2. Open SiderAddons\sider.ini with Notepad. Under [sider] make sure these lines exist
   (most Football Life packs already have the first three):
       lua.enabled = 1
       luajit.ext.enabled = 1
       match-stats.enabled = 1
   and add this line next to the other lua.module lines (at the end of the list):
       lua.module = "pausegate.lua"

3. Start the game the usual way (through Sider).

Check that it works: after the game starts, SiderAddons\pausegate\pause_log.txt should say
"pause gate on". In a match, press START while the ball is in play: nothing happens.
Kick the ball out and press START: the pause menu opens.


Uninstall
---------
Delete the line  lua.module = "pausegate.lua"  from sider.ini
(or delete SiderAddons\pausegate\pestm_pause.dll).


Notes
-----
- No game files are changed. Everything happens in memory while the game runs.
- The "source" folder has the C++ source of the DLL, for anyone who wants to check
  or rebuild it:
    python -m ziglang c++ -target x86_64-windows-gnu -O2 -shared -std=c++17 pestm_pause.cpp -o pestm_pause.dll
