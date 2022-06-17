## Event flags
The souls games associate a number with certain in-game events. An in-game event can be anything, from unlocking a bonfire or killing a boss, each item in the world has a flag associated with it. The state of each flag is also stored in the save file.

By far the most flags are not useful in the context of autosplitter. They are used internally in the game to signal technical information from different parts of the game's scripting and coding to make everything work. They might be used to signal the player dying, or be requesting timers to start, etc. So the trick is to find flags that are useful for autosplitting.

By far the most flags can be found by looking at the game's parameters. This is how I find the item pickups, bosses and bonfires for most games. There are multiple tools that can be used to look at the game's parameters. I can recommend [Yapped](https://github.com/vawser/Yapped-Rune-Bear) for this, which may require unpacking the games files with [UXM](https://github.com/JKAnderson/UXM/).

## Soulinjectee
If the flag you want can't be found via yapped, you can use a DLL injection tool (cheat engine has this functionality) and inject a DLL that I wrote. This DLL will detect what game is running (currently supports DS2 scholar/DS3/Sekiro/ER) and finds the SetEventFlag function. It will then log the EventFlagId before letting the game toggle the flag. 

## Cheat engine example
Download soulinjectee from this specific release: https://github.com/FrankvdStam/SoulSplitter/releases/tag/1.0.30  
After attaching to the game, go to memory view, open tools and click "inject dll"  

![image](https://user-images.githubusercontent.com/37239092/172950011-0b283d03-8d94-441f-9d48-33c580638bb1.png)

Navigate to soulinjectee.dll and select it. Cheat engine will ask you if you want to execute a function of the dll, which you can answer with no.  

![image](https://user-images.githubusercontent.com/37239092/172950218-10f4dd7f-81b8-4233-a395-114bc73ba441.png)

When all is done correct, you will see a console window appear, with some debug information on it.  

![image](https://user-images.githubusercontent.com/37239092/172950349-9dec59ef-e027-4862-a0bf-070e0adbf9d3.png)

After that, when you interact with the game world, you will see event flags being written by the game.  

![image](https://user-images.githubusercontent.com/37239092/172950581-8bce52d4-5dca-4e2e-bc06-023960227a53.png)

The date & time is logged, along with the event flag ID and the value the flag is receiving - 0 disables and 1 enables the flag.

