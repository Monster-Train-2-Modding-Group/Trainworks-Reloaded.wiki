Welcome to the Trainworks-Reloaded wiki!

---

# Development workflow

## Mod structure

Mods contain:

- **Code** — `.cs` (CSharp) files which are built into a `.dll`

- **Game Data** — `.json` files which get loaded by the code.

- **Assets** — images and textures referenced by the `.json` files.

## Building

- If you edit any `.cs` file → recompile the mod with:
  
  `dotnet build -c Release --output ./dist`

- If you add/remove `.json` → update the `AddMergedJsonFile` function call in `Plugin.cs`, then rebuild.

- If you edit `.json` or images only → rebuild not required just copy the modified files to the `BepinEx/plugins` folder for testing.

## Committing Changes

<details><summary><strong>In Codespaces:</strong></summary>

1. Press `Ctrl+Shift+G` to open Source Control.

2. Commit and push your changes.

3. Make sure your mod builds successfully before committing.

</details>

<details><summary><strong>When building locally with Visual Studio:</strong></summary>

1. Use a Git client, like TortoiseGit or Git Bash

2. Make sure your mod builds successfully before pushing your code to GitHub.

</details>

## Easier Local Testing (Codespaces)

In Codespaces, zip and download your build:

`zip dist.zip -r dist`

Download `dist.zip` from your codespace.

Extract `dist.zip` into your local `BepInEx/plugins` folder.

> 🚫 Don’t commit the zip file to GitHub.

---

# Releasing Your Mod

Once your mod is ready for Thunderstore:

## Step 1: Verify Tools and Dependencies

1. Check that your `csproj` file matches the [latest Trainworks Reloaded release](https://github.com/Monster-Train-2-Modding-Group/Trainworks-Reloaded/releases/latest) and [latest Conductor release](https://github.com/Monster-Train-2-Modding-Group/Conductor/releases/latest)

2. Update `thunderstore.toml` and verify the version of Trainworks-Reloaded and Conductor are the latest versions.

3. Rebuild your mod if there were any changes to the dependencies

4. Test your mod in-game and check `BepInEx\LogOutput.log` for warning or error messages.

## Step 2: Add Thunderstore Service Account

1. Go to **Thunderstore → Settings → Teams → Your Team → Service Accounts → Add Service Account**

2. Copy the generated token.

3. In your GitHub repo → **Settings → Secrets and Variables → Actions**, add:
   
   - `TCLI_AUTH_TOKEN` → Thunderstore token
   
   - `GH_AUTH_TOKEN` → GitHub token

## Step 3: Publish Your Mod

1. Update `thunderstore.toml`:
   
   ```toml
   versionNumber = "1.0.0"
   ```
   
   Replace `"1.0.0"` with the version number you wish.
   
   Double check to make sure the dependencies are correct.

2. Commit your changes to `thunderstore.toml`.

3. Tag your release
   
   ```bash
   git tag 1.0.0
   git push origin tag 1.0.0
   ```
   
   Replacing `1.0.0` with the version you chose previously.

4. GitHub Actions will automatically build and publish to Thunderstore.
   
   > If the Action fails, share the run link in the Shiny Shoe Discord `#mt2-modding` channel for assistance.

5. If successful the Github Action will create a release. Check the releases in your GitHub repository and edit the release that was created b the action as the latest release. Optionally edit the release notes.

---

# Done!

You now have:

- ✅ A working modding environment (local or cloud)

- ✅ Automated builds and packaging

- ✅ Easy Thunderstore publishing

Keep Trainworks Reloaded and Conductor up to date in your `.csproj` file:

```xml
<PackageReference Include="TrainworksReloaded.Base" Version="X.Y.Z" />
<PackageReference Include="Conductor" Version="X.Y.Z" />
```

And in `thunderstore.toml`

```toml
MT2-Trainworks_Reloaded = "X.Y.Z"
Conductor-Conductor = "X.Y.Z"
```

Replacing `"X.Y.Z"` with the latest version for each package.

Next time you build in Visual Studio or Codespaces, it will automatically pull the referenced package versions.