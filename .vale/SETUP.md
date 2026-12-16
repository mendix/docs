# Vale Setup Guide

Vale is configured but needs to be installed locally before you can use it in VS Code. This guide walks you through setup.

## Why Install Locally?

* **Immediate feedback** – See violations as you write, not after pushing.
* **Faster iteration** – Fix issues before creating a PR.
* **More feedback** – See suggestions and warnings locally on the entire file; the GitHub Action is configured to show only errors and warnings (not suggestions) on changed lines (not the entire file).
* **LLM integration** – If you're using Claude to edit locally, it picks up on issues flagged by Vale, which results in more consistent enforcement. You can also use Claude to efficiently evaluate and fix the flagged Vale issues.

**Note:** Even without local installation, your PRs will be checked automatically by a GitHub Action: [.github/workflows/vale.yml](../.github/workflows/vale.yml).

## Installation

### For macOS

1. Download [Homebrew](https://brew.sh/) if you don't already have it.
2. In your terminal, run the following command:
   
   ```bash
   brew install vale
   ```

### For Windows

1. On https://github.com/vale-cli/vale/releases, download the Windows version from Assets.
2. Right-click the zip file and select **Extract All**.
3. Open PowerShell and run:

   ```powershell
   # Create a bin directory for your tools
   mkdir $HOME\.local\bin -Force
   
   # Move vale.exe there (adjust the path if you extracted it elsewhere)
   Move-Item $HOME\Downloads\vale_*_Windows_64-bit\vale.exe $HOME\.local\bin
   
   # Add to PATH
   $currentPath = [Environment]::GetEnvironmentVariable("Path", "User")
   [Environment]::SetEnvironmentVariable("Path", "$currentPath;$HOME\.local\bin", "User")
   ```

## Post-Installation

After installing Vale:

1. **Verify the installation worked:**

   ```bash
   vale --version
   ```

   Vale 3.20 or later is required. If you have an older version, see [Updates](#updates).

2. **Sync the Microsoft Style Guide rules:**

   Navigate to the root of your docs repository (for example, `cd ~/docs`), then run:

   ```bash
   vale sync
   ```

   This downloads Microsoft's style pack to `.vale/styles/Microsoft/`.

   If you get a `Runtime error: No sources provided` error, verify that there is a `.vale.ini` file in the root of the docs repository (and that you are also in the root of the docs repository).

3. **Install VS Code extension:**
   - Install the [Vale VS Code extension](https://marketplace.visualstudio.com/items?itemName=ChrisChinchilla.vale-vscode).
   - Restart VS Code.
   - Open any `.md` file in `content/en/docs/`.
      - Violations show as squiggly underlines in the file and appear in the **Problems** tab in the bottom pane.
      - Many Vale rules support automatic fixes—hover over an underlined issue and click **Quick Fix** or click the light bulb icon next to flagged text in the **Problems** tab.
      - Save changes to rerun the linter.
   - If you are getting too many alerts, you can adjust the following settings:
      - To see only the active file's alerts, click the **More Filters** icon in the **Problems** tab and select **Show Active File Only**.
      - From the VS Code **Extensions** pane, open the Vale Linter settings and change **Min Alert Level** from `Inherited` to `Warning`. This prevents suggestion-level alerts from showing up.
4. **If you have open PRs without the Vale configuration files:** Merge `development` into your branch.

## Updates

To update the rules, merge `development` into your branch and run `vale sync` in the root of the docs repository. The Microsoft rules are maintained in https://github.com/vale-cli/Microsoft, and `.vale.ini` pins the version that `vale sync` installs.

To update Vale, run `brew upgrade vale` on macOS. On Windows, download the latest version from [the releases page](https://github.com/vale-cli/vale/releases) and replace `vale.exe`. Vale 3.20 or later is required.