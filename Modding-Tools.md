The following are commonly used when modding, and it is recommended that you download them.

# 1. Any C# decompiler

We use a decompiler to browse the code for Monster Train 2, finding out how the game works at a deeper level, and determining existing functions that need to be patched. It is an essential tool for any modder.

Here are some options on a C# decompiler
* [dnSpy](https://github.com/0xd4d/dnSpy)
* [ILSpy](https://github.com/icsharpcode/ILSpy)
* [dotPeek](https://www.jetbrains.com/decompiler/)

Start up the decompiler. Navigate to the `MonsterTrain2_Data/Managed` folder and open up `Assembly-CSharp.dll` in it. This is the dll that contains all the code for the game. Later we'll talk about patching methods with Harmony; for now, just know that this is how you figure out *which* methods to patch.

If you spend some time looking around, you'll notice that the cards are nowhere to be found. There's no Frozen Lance in the code. That's because cards don't have their own classes; they're loaded from Unity assets. In order to view them, we'll need another program:

# 2. A Unity asset explorer

The unity asset explorer is essential for dumping data from the game. All of the game data can be found in an asset explorer. 

There's really only one good option for this right now, and it's [AssetStudio](https://github.com/aelurum/AssetStudio)

Using it's a bit unintuitive. Follow these instructions exactly.

1. Open AssetStudio
2. File -> Open Folder
3. Select the `MonsterTrain2_Data` folder and open it; it'll take a minute to load
4. Switch to the `Asset List` tab at the top
5. Search for a card. For example, Frozen Lance is called `StarterIceSpear`. Click it.
6. Another folder chooser will pop up with absolutely no explanation. **Choose the `Managed` folder.** If you don't, you'll have to close the whole program and go back to step 1.
7. You should now see all of Frozen Lance's data on the right side. If you only see a small stub, it's because you didn't choose the `Managed` folder.

# 3. Runtime Unity Editor

The Runtime Unity Editor by [ManlyMarco](https://github.com/ManlyMarco/RuntimeUnityEditor)

This is a BepInEx plugin. Install it as you would any other mod. Then, while in game, hit F12, and you should see a Unity GUI. This shows all the objects in the current scene. It's very convenient for both exploration and debugging.

> [!NOTE]  
> If nothing comes up when hitting F12. Edit the file `BepinEx/config/BepinEx.cfg` and set `HideManagerGameObject` to true

# 4. Any Dev Console mod

A dev console mod allows you options to modify game state, like giving yourself a specific card, artifact, etc. for testing. Pick one and try it out, I wouldn't recommend installing multiple without configurating them as some may use the same hotkey to activate.


* [Stoker](https://thunderstore.io/c/monster-train-2/p/MT2/Stoker)
* [Dev Cheat Screen](https://thunderstore.io/c/monster-train-2/p/PattyHoswell_reupload/Dev_Cheat_Screen/)
* [Dev Cheat Console](https://thunderstore.io/c/monster-train-2/p/PattyHoswell_reupload/Dev_Console/)

> [!NOTE]  
> Again if nothing comes up when hitting F12. Edit the file `BepinEx/config/BepinEx.cfg` and set `HideManagerGameObject` to true
