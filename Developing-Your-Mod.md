Congrats you have just gotten setup for developing your first mod. 

Let's talk about the structure of mods for Monster Train 2.

# Mod structure

Mods contain:

- **Code** — `.cs` (CSharp) files which are built into a `.dll`

- **Game Data** — `.json` files which get loaded by the framework. The `.json` file may reference things defined in code.

- **Assets** — images, textures, sounds, animations, etc. referenced by the `.json` files.

# Building

- If you edit any `.cs` file → recompile the mod with:
  
  `dotnet build -c Release --output ./dist` or simply Building if you are using Visual Studio.

- If you add/remove `.json` files → update the `AddMergedJsonFile` function call in `Plugin.cs`, then rebuild.

- If you edit `.json` or images only → rebuild not required just copy the modified files to the `BepinEx/plugins` folder for testing.

When in doubt just do a full rebuild.

# Committing Changes

<details><summary><strong>In Codespaces:</strong></summary>

1. Press `Ctrl+Shift+G` to open Source Control.

2. Commit and push your changes.

3. Make sure your mod builds successfully before committing.

</details>

<details><summary><strong>When building locally with Visual Studio:</strong></summary>

1. Use a Git client, like TortoiseGit or Git Bash

2. Make sure your mod builds successfully before pushing your code to GitHub.

</details>

# Easier Local Testing (Codespaces)

In Codespaces, zip and download your build:

`zip dist.zip -r dist`

Download `dist.zip` from your codespace.

Extract `dist.zip` into your local `BepInEx/plugins` folder.

> Don’t commit the zip file to GitHub.

---

Continue onto [Modding Tools](Modding-Tools)