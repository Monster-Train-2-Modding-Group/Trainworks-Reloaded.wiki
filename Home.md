Welcome to the Trainworks-Reloaded wiki!

# Guide for setting up your first mod

For the easiest setup experience, we highly recommend using GitHub Codespaces, however you may do these steps locally by installing the command utilities and saving secrets as environment variables and edit with Visual Studio or another IDE.

## Step 1: Create a Public Github Repository

1. Go on to Github and Register an Account if you do not already have one. 
2. Go to your GitHub account and click the + icon in the top right corner.
3. Select New repository.
4. Choose a suitable name for your repository (e.g., MyModProject).
5. Select Public as the visibility setting.
6. Be sure to Initialize the github repo with a README file if you intend on using a github codespace to develop. 

## Step 2: Create a Thunderstore Account and Namespace

1. Go to thunderstore.io.
2. Click Sign Up and create an account.
3. Once your account is created, log in and create a Namespace for your mods. Go to Settings → Teams → Create Team 
4. Save your Namespace name, as you'll need it during the cookiecutter setup.

## Step 3: Generate a Personal Access Token
We need to Generate a Personal Access Token in order to provide access to Github Packages Repository

1. On Github, Click on your Profile, Go to Settings → Developer Settings → Personal Access Tokens.
2. Generate a new token (classic) with the following permissions:
- read:packages
- public_repo
3. Copy the generated token securely.

## Step 4: Setup Codespace secrets
1. In your GitHub Repo, go to Settings → Secrets and Variables → Codespaces → New repository secret
2. Create a new secret called GH_AUTH_TOKEN and assign it the token you just generated in step 2.

## Step 5: Open Your Codespace
If your codespace is open before making the Codespace Secrets, Rebuild it to get the new secret variable.

1. Go to the Code tab in your repository.
2. Click Open Codespace.

## Step 6: Install Cookiecutter
Locate your Codespace terminal, run:
`pip install cookiecutter`

## Step 7: Run Cookiecutter
Run the following command to set up your mod template:
`cookiecutter https://github.com/Monster-Train-2-Modding-Group/Mod-Template.git`

- During Setup:
    - It will prompt you for a Namespace on Thunderstore. Use the Namespace you created earlier. If you skip this step, you may need to customize the pipelines and thunderstore.toml later.
- After completing the command, move the generated files out of the subfolder and into the root directory of your repository. (You should be able to select the files in the right and copy them into the root directory).

## Step 8: Rebuild github codespace container
Again skip this step if you aren't using a github codespace.

1. Access the VS Code Command Palette with Shift+Command+P (Mac) or Ctrl+Shift+P (Windows/Linux).
2. Start typing "Rebuild" and select Codespaces: Rebuild Container.
3. The codespace will be rebuilt with the changes pulled in from our template repository. This step takes a minute and your codespace will restart.

## Step 9: Test Build
Run the following in the terminal in order to build your mod:

```dotnet nuget update source --username $GITHUB_USER --password $GH_AUTH_TOKEN monster-train-packages --store-password-in-clear-text```

then

```dotnet build -c Release --output ./dist```

If everything works a dist folder is created (don't commit this folder) containing your mod. The Modding Template created from the cookiecutter step makes a mod that changes several aspects of the starter card Firestarter

1. Firestarter costs 0 ember to play
2. It has the consume keyword
3. It deals 5 damage
4. It has it card art replaced
5. Card description text was updated to reflect the changes.

# Testing your mod

## Step 1: BepinEx setup.
1. For manually testing your mod, it requires installing BepinEx. Download that from [here](https://github.com/BepInEx/BepInEx/releases)
2. Copy the contents of that zip file to `C:\Program Files (x86)\Steam\steamapps\common\Monster Train 2`
3. Run Monster Train 2 one to get Bepinex configs loaded.
4. You may wish to check `C:\Program Files (x86)\Steam\steamapps\common\Monster Train 2\BepinEx\config\BepInEx.cfg` which contains configuration for BepinEx. I at least would recommend enabling the console in the `Logging.Console` section. Additionally if anything goes wrong note the `LogOutput.log` file which contains all of the logs if you missed them in the Console.

## Step 2: Trainworks reloaded setup.

1. Be sure to download the [latest release](https://github.com/Monster-Train-2-Modding-Group/Trainworks-Reloaded/releases/latest)
2. Extract the contents to `C:\Program Files (x86)\Steam\steamapps\common\Monster Train 2\BepinEx\plugins\Trainworks`

## Step 3: Running the game with manually installed mods
1. If you are using a github codespace right click on dist/<ModName>.dll and download it. This is your compiled Plugin that defines your mod. You only need to rebuild this when adding/removing json files in the Plugin.cs file or whenever you edit this file (or add other .cs files to the project).
2. You will also need the json files in the dist/json directory.
3. Copy the dll file to `C:\Program Files (x86)\Steam\steamapps\common\Monster Train 2\BepinEx\plugins`. 
4. Copy `plugin.json` and `globals.json` to `C:\Program Files (x86)\Steam\steamapps\common\Monster Train 2\BepinEx\plugins\json`
5. Start the game and start a run with Pyreborne (Fenix) and if everything worked you should see his starter card has changed.

## End

You are now set up and can develop your mod. Remember not to do anything online with mods enabled. You can delete the contents of the BepinEx plugins folder to remove the manually installed mods.


# Release process
Only follow these steps when your mod is done and ready to be published, once you follow these steps the mod will be available to install via thunderstore.

## Step 1. Prepare your Mod for Publishing

1. Go to thunderstore.io, go to Settings → Teams → Your Team → Service Accounts
2. Add a Service Account
3. Give it a Nickname
4. Save the generated token.
5. In your GitHub Repo, go to Settings → Secrets and Variables → Actions → New repository secret
6. Create a secret named TCLI_AUTH_TOKEN with the value of the generated token.
7. Create another secret named GH_AUTH_TOKEN with the value of the token generated in step 2. If you don't have it it was used as a codespace secret in step 4.

## Step 2. Releasing your Mod
1. Choose a Semvar Version. https://semver.org/
2. Edit `thunderstore.toml` and update versionNumber to match your version. Be sure to properly edit dependencies if you are depending on another mod.
3. Create a Git Tag, either through github.com or by using `git tag <version>` and then `git push origin tag <version>`
4. Github Actions should automatically run and publish to thunderstore.io

If the github action fails feel free to send a link to the failed run in the Shiny Shoe discord #mt1-modding (or equivalent) channel.