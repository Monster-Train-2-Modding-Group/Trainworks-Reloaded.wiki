Highly recommended to follow these steps the Mod-Template comes with automatic release of your mod to Thunderstore when you create a push a git tag to your repo. This guide shows you how to setup your github repo for automatic release.

Only follow these steps once your mod is ready for Thunderstore:

# Step 1: Verify Tools and Dependencies

1. Check that your `csproj` file matches the [latest Trainworks Reloaded release](https://github.com/Monster-Train-2-Modding-Group/Trainworks-Reloaded/releases/latest) and [latest Conductor release](https://github.com/Monster-Train-2-Modding-Group/Conductor/releases/latest)

2. Update `thunderstore.toml`.

    1. Verify the versions of Trainworks-Reloaded and Conductor under `[package.dependencies]` are the latest versions.
    
    2. Change `websiteUrl` to a link to your github repository. (Please ensure you do this for folks to easily find a place to submit bugs/feedback).

    3. Under `[publish.categories]`: Please list the categories to place your mod under. To see the categories available [link](https://thunderstore.io/api/experimental/community/monster-train-2/category/). It will return JSON with all of the data. The portion you should note is the `results` list. The `slug` value is what you would include in the list. i.e for a mod to show up in the `Meme` category the slug for it is `meme`. This would correspond to `{"name":"Meme","slug":"meme"}`

3. Make an icon for your mod to replace `icon.png`. It should be 256x256.

4. Rebuild your mod if there were any changes to the dependencies

5. Test your mod **extensively** in-game and check `BepInEx\LogOutput.log` for warning or error messages. In addition check the Shiny Shoe log files located in: `C:\Users\[username]\AppData\LocalLow\Shiny Shoe\MonsterTrain2\` and example logfile.log. Ensure both log files are of reasonable file size (they should never be over a few megabytes in size). If they are large then please examine the log file and/or reduce logging (you shouldn't be logging messages during any combat functions).


# Step 2: Add Thunderstore Service Account

1. Go to **Thunderstore → Settings → Teams → Your Team → Service Accounts → Add Service Account**

2. Copy the generated token.

3. In your GitHub repo → **Settings → Secrets and Variables → Actions**, add:
   
   - `TCLI_AUTH_TOKEN` → Thunderstore token
   
   - `GH_AUTH_TOKEN` → GitHub token (back from the Mod setup guide, this should already be present)

# Step 3: Publish Your Mod

1. Update `thunderstore.toml` with your intended version number:
   
   ```toml
   versionNumber = "0.1.0"
   ```
   
   Replace `"0.1.0"` with the version number you wish. Make a note of this version number as it is needed for the following steps.
   
   Double check to make sure the dependencies are correct.

2. In Changelog.md Add a section again replacing `0.1.0` with the version number chosen above

```markdown
## v0.1.0
- Added X feature
- Added Y feature
- Fixed Z bug
```

3. Commit your changes to `thunderstore.toml` and Changelog.md.

4. Tag your release
   
   ```bash
   git tag 0.1.0
   git push origin tag 0.1.0
   ```
   
   Again replace `0.1.0` with the version you chose previously.

5. GitHub Actions will automatically build and publish to Thunderstore.
   
   > If the Action fails, share the run link in the Shiny Shoe Discord `#mt2-modding` channel for assistance.

6. If successful the Github Action will create a release. Check the releases in your GitHub repository and edit the release that was created by the action as the latest release. Optionally edit the release notes.

7. If this is the first release, it may take a few minutes before your mod appears in [Thunderstore](https://thunderstore.io/c/monster-train-2/).

8. Congrats you have successfully uploaded a mod to thunderstore.