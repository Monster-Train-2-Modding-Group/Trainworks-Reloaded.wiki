Welcome to the Trainworks-Reloaded wiki!

# Guide for setting up your first mod

For the easiest setup experience (especially if you don't have Visual Studio setup or are not a programmer), we recommend using GitHub Codespaces, however you may do these steps locally by installing the command utilities and saving secrets as environment variables and edit with Visual Studio or another IDE.

**Note** A GItHub account (or rather an personal access token) is required to do these steps, as you gain access to the NuGet repository to downloaded dependencies, and the Visual Studio project in the Mod Template is preconfigured with those dependencies. Without a GitHub account you will have to setup a Visual Studio project manually which is outside the scope of this page. The benefits of this setup are ease of setup, automatic json validation on builds, and automated releases when you tag a commit with a [semvar](https://semver.org/) on github.

## Step 1: Create a Public Github Repository

1. Go on to Github and Register an Account if you do not already have one. 
2. Go to your GitHub account and click the + icon in the top right corner.
3. Select New repository.
4. Choose a suitable name for your repository (e.g., MyModProject).
5. Select **Public** as the visibility setting. **ENSURE the repository is public**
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

## Step 4: Setup Repository secrets
### If you are using a Github Codespace
1. In your GitHub Repo, go to Settings → Secrets and Variables → Codespaces → New repository secret
2. Create a new secret called GH_AUTH_TOKEN and assign it the token you just generated in step 3.

### Dependabot setup (Optional)
Dependabot will send PRs (on weekly basis) if any of the dependencies get updated, especially important in case a new patch or DLC drops.
1. In your GitHub Repo Go to Settings → Secrets and Variables → Dependabot → New repository secret
2. Create a new secret called DEPENDABOT_GITHUB_USERNAME and assign it to your Github username.
3. Create another secret called DEPENDABOT_GITHUB_TOKEN and assign it the token you just generated in step 3.

Skip to Step 6 if you don't wish to use a Github Codespace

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

**IMPORTANT** After completing the command, move the generated files out of the subfolder and into the root directory of your repository by running this command:
  - `mv ProjectDirectory/* .` 
Replace *ProjectDirectory* with whatever you named your project. Alternatively, you can just select the files from within the codespace and move them manually.

## Step 8: Rebuild github codespace container (If using Github Codespace)
Again skip this step if you aren't using a github codespace.

1. Access the VS Code Command Palette with Shift+Command+P (Mac) or Ctrl+Shift+P (Windows/Linux). Note that if you are using the Firefox browser the shortcut won't work instead press F1 and then View > Command Palette
2. Start typing "Rebuild" and select Codespaces: Rebuild Container.
3. The codespace will be rebuilt with the changes pulled in from our template repository. This step takes a minute and your codespace will restart.

## Step 9: Test Build
If you are running Visual Studio locally, open the solution file. Visual Studio may prompt you for a username/password. The username should be your Github account username, and the password should be the Personal Access Token you generated in step 3. Once setup you should be able to build the solution and the files will be in the usual place. You can run the command below for the codespace users in a terminal if you want. 

If you are in a codespace Run the following in the terminal in order to build your mod: 

```dotnet nuget update source --username $GITHUB_USER --password $GH_AUTH_TOKEN monster-train-packages --store-password-in-clear-text```

then

```dotnet build -c Release --output ./dist```

If everything works a dist folder is created (don't commit this folder) containing your mod. The Modding Template created from the cookiecutter step makes a basic mod that changes several aspects of the starter card Firestarter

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
2. You will also need the json files in the `dist/json` directory and all files in the `dist/textures` directory.
3. Copy the dll file to `C:\Program Files (x86)\Steam\steamapps\common\Monster Train 2\BepinEx\plugins`. 
4. Copy `json\plugin.json` and `json\globals.json` to `C:\Program Files (x86)\Steam\steamapps\common\Monster Train 2\BepinEx\plugins\json`
5. Copy `textures\gas.png` to `C:\Program Files (x86)\Steam\steamapps\common\Monster Train 2\BepinEx\plugins\textures`
5. Start the game and start a run with Pyreborne (Fenix) and if everything worked you should see his starter card has changed.

# Development workflow (actually developing the mod)

Be sure to check the tutorials section for a more in-depth guide on how to make content.

## Mod Setup

Mods in Monster Train 2 consists of **code** (Plugin.cs and other .cs files), **configuration** for game data (the json files in the json/ folder), and **assets** (images and other stuff in the textures/ folder).

1. Whenever you modify the .cs files you must recompile your mod (repeating Step 9 in the setup with the dotnet build).
2. Whenever you **add or remove** .json files that requires adding them to your Plugin.cs file on the `AddMergedJsonFile` line. This also means you need to recompile your mod as per 1. above. **Important** Be sure that you are editing the json files in the `MyModNameHere.Plugin/json` folder and not the `dist/json` folder as the latter will be overwritten when you build your mod.
3. Editing .json files or adding/removing assets does not require you to recompile the mod.

## Making commits

Everything in the codespace is in a github repository (if you don't know what a repository is there's several tutorials on that). In order to work with our pipelines the code must be committed to the repository. 

In the codespace press Ctrl+Shift+G to access the source control options. Here you can commit your code to the repository. Make sure the mod builds before doing this. You will need to learn how to commit your code to the repository in order for our pipelines to release your mod when you have completed it.

## Easier testing

For those working in the github codespace. It can get cumbersome having to copy every file everytime you make a build. You can easily zip up the dist folder and just download that and extract the zip folder to Bepinex/plugins on your computer.


This command will create a zip file for you just run this command in the terminal ```zip dist.zip -r dist```

Be sure not to commit the dist.zip file.

## End 
You are now set up and can develop your mod. Remember when testing your mod not to do anything online with mods enabled. You can delete the contents of the BepinEx plugins folder to remove the manually installed mods.

**IMPORTANT** Be sure to keep up to date with the Trainworks Reloaded releases [latest](https://github.com/Monster-Train-2-Modding-Group/Trainworks-Reloaded/releases/latest) for new features / bugfixes. If there is a new version released, be sure to update the dependencies in your csproj file

```<PackageReference Include="TrainworksReloaded.Base" Version="Version string here" />```

If you are in a codespace it should pull the new version next time you build.


# Release process
Only follow these steps when your mod is done and ready to be published, once you follow these steps the mod will be available to install via thunderstore.

## Step 0. Make sure you are using the latest version of our tools

1. Check Trainworks releases (and any dependencies) [latest](https://github.com/Monster-Train-2-Modding-Group/Trainworks-Reloaded/releases/latest) and make sure it matches the version specified in your csproj file.
2. Test against the latest version, be sure to check the `Bepinex/LogOutput.log` file and address any warning or error log messages related to your log.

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