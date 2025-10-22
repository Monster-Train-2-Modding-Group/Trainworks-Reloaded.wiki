<<<<<<< HEAD
Welcome to the Trainworks-Reloaded wiki!

# Guide for setting up your first mod

Whether you want to work locally in **Visual Studio** or use **GitHub Codespaces** in the cloud, this guide walks you through setup, testing, and releasing your first mod.

> 💡 **Recommendation:**  
> If you’re new to programming or don’t have Visual Studio and Python installed, use **GitHub Codespaces**.  
> It includes everything you need and requires no local setup.

---

## Prerequisites

- A **GitHub account** (required for NuGet package access and automated builds / releasing)
- Basic familiarity with Git/GitHub (optional but helpful)

> [!IMPORTANT]
> 
> Without a GitHub account, you’ll need to manually set up a Visual Studio project along with all of the dependencies — that’s outside the scope of this guide.

---

## Step 1: Create a Public Github Repository

1. Go to [GitHub](https://github.com) and log in or sign up.
2. Click the **+** icon in the top-right → **New repository**.
3. Choose a name (e.g. `MyModProject`).
4. Set **Visibility** to **Public** (this is required).
5. Check **“Initialize with a README”** (Important if you are planning on using a GitHub Codespace).
6. Click **Create repository**.



## Step 2: Create a Thunderstore Account and Namespace

1. Go to [Thunderstore.io](https://thunderstore.io).
2. Sign up and log in.
3. Navigate to **Settings → Teams → Create Team**.
4. Create your namespace and **save the name** — you’ll need it later.



## Step 3: Generate a GitHub Personal Access Token (PAT)

We’ll use this token to authenticate with GitHub Packages.

1. On GitHub, go to  
   **Profile → Settings → Developer Settings → Personal Access Tokens → Tokens (classic)**
2. Click **Generate new token (classic)** with the following permissions:
   - ✅ `read:packages`
   - ✅ `public_repo`
3. Copy and store your token securely — you’ll need it in the next step.

## Step 4: Add Repository Secrets

<details><summary><strong>For GitHub Codespaces</strong></summary>

1. Go to your repo’s **Settings → Secrets and Variables → Codespaces → New repository secret**  
   
   Add:
   - `GH_AUTH_TOKEN` → your Personal Access Token
2. Go to your repo’s **Settings → Secrets and Variables → Actions → New repository secret** 
   
   Add:
   - `GH_AUTH_TOKEN` → your Personal Access Token

</details>

<details><summary><strong>For Local Visual Studio Users</strong></summary>

1. Go to your repo’s **Settings → Secrets and Variables → Actions → New repository secret**
   
   Add:
   
   `GH_AUTH_TOKEN` → your Personal Access Token

 </details>

#### (Optional) Dependabot Setup

To get Pull Requests from Dependabot in case any of the dependencies change:

1. Go to **Settings → Secrets and Variables → Dependabot → New repository secret**
2. Add:
   - `DEPENDABOT_GITHUB_USERNAME` → your GitHub username  
   - `DEPENDABOT_GITHUB_TOKEN` → your Personal Access Token  

## Step 5: Open Your Development Environment

<details>
<summary>Option 1: GitHub Codespaces</summary>

1. On your repository page, click **Code → Open with Codespaces → New Codespace**

2. Wait for setup to finish (it may take a minute).

If you added or changed Codespace secrets *after* creating the Codespace, rebuild the container (see Step 8).

</details>

<details>
<summary>Option 2: Local Visual Studio</summary>

1. Clone your repository:
   
   `git clone https://github.com/<YourUsername>/<YourRepo>.git`

2. Open a terminal in the directory where you cloned your repository.

</details> 

## Step 6: Install Cookiecutter

Cookiecutter is a program that generates your mod’s project structure from our template.

- **In Codespaces:**
  
  `pip install cookiecutter`

- **Locally (requires a Python installation):**  
  Run the same command in your terminal.

## Step 7: Generate Your Mod from our Template

Run this in your terminal:

```bash
cookiecutter https://github.com/Monster-Train-2-Modding-Group/Mod-Template.git
```

* When prompted for a **Namespace**, use the one from Thunderstore.

* Make sure there are no spaces in your mod project name.

After the command completes, move the generated project files to your repo's root by running this command.

```bash
mv ProjectDirectory/{*,.*} . 2>/dev/null
```

Replace `ProjectDirectory` with your project name.

## Step 8: (Codespaces Only) Rebuild the Container

1. Open the **Command Palette**:
   
   - Windows/Linux: `Ctrl+Shift+P`
   
   - macOS: `Cmd+Shift+P`
   
   - (In Firefox, use `F1` instead)

2. Search for **“Rebuild Container”** and run it.  
   Your Codespace will rebuild with updated secrets and dependencies.

## Step 9: Test Build

<details>
<summary>Visual Studio (Local)</summary>

1. Open the `.sln` file.

2. When prompted, log in with:
   
   - **Username:** your GitHub username
   
   - **Password:** your Personal Access Token

3. Build the solution.  
   Output files will appear in the `bin/Debug/netstandard2.1/` folder.

</details>
<details>
<summary>Codespaces</summary>

Run the following command:

```bash
=======
Welcome to the Trainworks-Reloaded wiki!

# Guide for setting up your first mod

Whether you want to work locally in **Visual Studio** or use **GitHub Codespaces** in the cloud, this guide walks you through setup, testing, and releasing your first mod.

> 💡 **Recommendation:**  
> If you’re new to programming or don’t have Visual Studio and Python installed, use **GitHub Codespaces**.  
> It includes everything you need and requires no local setup.

---

## Prerequisites

- A **GitHub account** (required for NuGet package access and automated builds / releasing)
- Basic familiarity with Git/GitHub (optional but helpful)

> [!IMPORTANT]
> 
> Without a GitHub account, you’ll need to manually set up a Visual Studio project along with all of the dependencies — that’s outside the scope of this guide.

---

## Step 1: Create a Public Github Repository

1. Go to [GitHub](https://github.com) and log in or sign up.
2. Click the **+** icon in the top-right → **New repository**.
3. Choose a name (e.g. `MyModProject`).
4. Set **Visibility** to **Public** (this is required).
5. Check **“Initialize with a README”** (Important if you are planning on using a GitHub Codespace).
6. Click **Create repository**.



## Step 2: Create a Thunderstore Account and Namespace

1. Go to [Thunderstore.io](https://thunderstore.io).
2. Sign up and log in.
3. Navigate to **Settings → Teams → Create Team**.
4. Create your namespace and **save the name** — you’ll need it later.



## Step 3: Generate a GitHub Personal Access Token (PAT)

We’ll use this token to authenticate with GitHub Packages.

1. On GitHub, go to  
   **Profile → Settings → Developer Settings → Personal Access Tokens → Tokens (classic)**
2. Click **Generate new token (classic)** with the following permissions:
   - ✅ `read:packages`
   - ✅ `public_repo`
3. Copy and store your token securely — you’ll need it in the next step.

## Step 4: Add Repository Secrets

### For GitHub Codespaces

1. Go to your repo’s **Settings → Secrets and Variables → Codespaces → New repository secret**  
   
   Add:
   - `GH_AUTH_TOKEN` → your Personal Access Token
2. Go to your repo’s **Settings → Secrets and Variables → Actions → New repository secret** 
   
   Add:
   - `GH_AUTH_TOKEN` → your Personal Access Token

### For Local Visual Studio Users

1. Go to your repo’s **Settings → Secrets and Variables → Actions → New repository secret**
   
   Add:
   
   `GH_AUTH_TOKEN` → your Personal Access Token

#### (Optional) Dependabot Setup

To get Pull Requests from Dependabot in case any of the dependencies change:

1. Go to **Settings → Secrets and Variables → Dependabot → New repository secret**
2. Add:
   - `DEPENDABOT_GITHUB_USERNAME` → your GitHub username  
   - `DEPENDABOT_GITHUB_TOKEN` → your Personal Access Token  

## Step 5: Open Your Development Environment

<details>
<summary>Option 1: GitHub Codespaces</summary>

1. On your repository page, click **Code → Open with Codespaces → New Codespace**

2. Wait for setup to finish (it may take a minute).

If you added or changed Codespace secrets *after* creating the Codespace, rebuild the container (see Step 8).

</details>

<details>
<summary>Option 2: Local Visual Studio</summary>

1. Clone your repository:
   
   `git clone https://github.com/<YourUsername>/<YourRepo>.git`

2. Open a terminal in the directory where you cloned your repository.

</details> 

## Step 6: Install Cookiecutter

Cookiecutter is a program that generates your mod’s project structure from our template.

- **In Codespaces:**
  
  `pip install cookiecutter`

- **Locally (requires a Python installation):**  
  Run the same command in your terminal.

## Step 7: Generate Your Mod from our Template

Run this in your terminal:

```bash
cookiecutter https://github.com/Monster-Train-2-Modding-Group/Mod-Template.git
```

* When prompted for a **Namespace**, use the one from Thunderstore.

* Make sure there are no spaces in your mod project name.

After the command completes, move the generated project files to your repo's root by running this command.

```bash
mv ProjectDirectory/{*,.*} . 2>/dev/null
```

Replace `ProjectDirectory` with your project name.

## Step 8: (Codespaces Only) Rebuild the Container

1. Open the **Command Palette**:
   
   - Windows/Linux: `Ctrl+Shift+P`
   
   - macOS: `Cmd+Shift+P`
   
   - (In Firefox, use `F1` instead)

2. Search for **“Rebuild Container”** and run it.  
   Your Codespace will rebuild with updated secrets and dependencies.

## Step 9: Test Build

<details>
<summary>Visual Studio (Local)</summary>

1. Open the `.sln` file.

2. When prompted, log in with:
   
   - **Username:** your GitHub username
   
   - **Password:** your Personal Access Token

3. Build the solution.  
   Output files will appear in the `bin/Debug/netstandard2.1/` folder.

</details>
<details>
<summary>Codespaces</summary>

Run the following command:

```bash
>>>>>>> d4889c8484d35f47e0badf92cf0fbd47fcd6d269
dotnet nuget update source --username $GITHUB_USER --password $GH_AUTH_TOKEN monster-train-packages --store-password-in-clear-text
dotnet build -c Release --output ./dist
```

If successful, you will see a new `dist/` folder containing your compiled mod.

</details>

---

# Testing your mod

## Step 1: BepinEx setup.

1. Download BepinEX from [BepInEx Releases](https://github.com/BepInEx/BepInEx/releases) get the proper file based on you OS and architecture (most likely the file containing win_x64).

2. Extract into your game directory:
   
   `C:\Program Files (x86)\Steam\steamapps\common\Monster Train 2`

3. Run the game once to initialize BepInEx.

4. (Optional, but Highly Recommended) Enable console logging in `BepInEx\config\BepInEx.cfg`

## Step 2: Install Trainworks Reloaded

1. Download the [latest release](https://github.com/Monster-Train-2-Modding-Group/Trainworks-Reloaded/releases/latest).

2. Extract it into: ``` ...\Monster Train 2\BepInEx\plugins\Trainworks```

## Step 3: Install Conductor

1. Download the [latest release](https://github.com/Monster-Train-2-Modding-Group/Conductor/releases/latest).

2. Extract it into `...\Monster Train 2\BepInEx\plugins\Conductor`

## Step 4: Copy Your Mod Files

From your `dist/` folder:

| Source          | Destination                 |
| --------------- | --------------------------- |
| `<ModName>.dll` | `BepInEx\plugins\`          |
| `json\*`        | `BepInEx\plugins\json\`     |
| `textures\*`    | `BepInEx\plugins\textures\` |

Then launch the game.  
Start a run with *Pyreborne* and Champion *Fenix* and you should see a modified **Firestarter** card if everything worked correctly.


The exact modifications

1. Firestarter should cost 0 ember to play
2. It has the **Consume** keyword
3. It only deals 5 damage
4. It has it card art replaced
5. Card description text was updated to reflect these changes.

---

# Development workflow

Mods contain:

- **Code** — `.cs` (CSharp) files which are built into a `.dll`

- **Game Data** — `.json` files which get loaded by the code.

- **Assets** — images and textures referenced by the `.json` files.

### Building

- If you edit any `.cs` file → recompile the mod with:
  
  `dotnet build -c Release --output ./dist`

- If you add/remove `.json` → update the `AddMergedJsonFile` function call in `Plugin.cs`, then rebuild.

- If you edit `.json` or images only → rebuild not required just copy the modified files to the `BepinEx/plugins` folder for testing.

### Committing Changes

In Codespaces:

1. Press `Ctrl+Shift+G` to open Source Control.

2. Commit and push your changes.

3. Make sure your mod builds successfully before committing.

> GitHub Actions will use these commits for automated releases later.

When building locally with Visual Studio:

1. Use a Git client, like TortoiseGit or Git Bash

2. Make sure your mod builds successfully before pushing your code to GitHub.



### Easier Local Testing (Codespaces)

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