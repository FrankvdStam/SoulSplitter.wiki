# Elden Ring

Currently Elden Ring is only supported with Easy Anti-Cheat disabled. I don't test if any of this works with it enabled, but people have told me that it doesn't work, so just assume that it has to be disabled. 

To disable Easy Anti-Cheat, navigate to "Steam\steamapps\common\ELDEN RING\Game" and create a new text file called "steam_appid.txt" without quotes, and set it's contents to "1245620" without quotes. Launching the game from "Steam\steamapps\common\ELDEN RING\Game\eldenring.exe" will run elden ring without EAC, launching the game from steam will have EAC enabled. Disabling EAC will also disable online play.

There are 2 timing methods available for Elden Ring. There is in game time and real time attack with load removal. Both have support for auto-start. There is no official timing method for speedruns yet, these two methods are provided for testing, until the community decides upon a method. 

This only applies to version 0.0.5 and is no longer the case in 0.0.6:
Currently, the timing method setting in the user interface does not do anything, unless set to none. The plugin will output both times to livesplit for now, so that you can add two timers to your layout, one using real time and one using in game time. This will allow you to compare the results. The plugin will pause and unpause livesplit's timer to simulate the load removal. This has the unfortunate side effect of not allowing you to split during a load screen, because the timer is paused. This will be resolved once an official timing method is chosen, and the need to compare the two types is no longer needed.