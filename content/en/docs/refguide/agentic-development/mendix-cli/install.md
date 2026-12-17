---
title: "Install Mendix CLI"
url: /refguide/mendix-cli/install/
weight: 10
description: "Describes how to install Mendix CLI, keep it up to date, and set up the build tools to build and run Mendix apps."
---

{{% alert color="info" %}}
Mendix CLI is in Public Beta. For more information, see [Release Status](/releasenotes/release-status/).
{{% /alert %}}

## Introduction

This how-to describes how to install the `mendix` command of Mendix CLI on macOS, Linux, or Windows. Mendix CLI reads, checks, changes, and saves apps without any other software. To build and run apps, you also need the Mendix build tools and a Java Development Kit (JDK).

This how-to shows you how to do the following:

* Install Mendix CLI with Studio Pro or with an install script, and update or uninstall it
* Set up the build tools to build and run apps

## Prerequisites

Before starting this how-to, make sure you have the following:

* To install with Studio Pro: The installer of Studio Pro 11.18 or above for macOS or Windows
* To install with a script: macOS or Linux with `curl`, or Windows with Windows PowerShell 5.1 or PowerShell 7
* On Linux: OpenSSL 3 (`libssl.so.3`)

You do not need administrator rights.

## Choosing How to Install {#choose}

You can install Mendix CLI in the following ways:

* **With Studio Pro** – On macOS and Windows, the Studio Pro installer can install Mendix CLI for you. For more information, see [Installing Mendix CLI with Studio Pro](#install-studio-pro).
* **With an install script** – On macOS, Linux, and Windows, run an install script in a terminal. Use this way when you do not install Studio Pro, such as on Linux or on a CI/CD runner.

Both ways install Mendix CLI in the same place, and you can update it with the install script either way.

## Installing Mendix CLI with Studio Pro {#install-studio-pro}

From Studio Pro 11.18, the Studio Pro installer for macOS and Windows has an option to install Mendix CLI. The option is selected by default. On macOS, it is the **Mendix CLI** package on the **Installation Type** step.

When the option is selected, the installer downloads the latest release of Mendix CLI, installs it for your user account, and adds the `mendix` command to your `PATH`. It needs an internet connection.

If Mendix CLI is already installed, the installer leaves it alone. To replace a copy that the installer or the install script installed earlier, also select **Update Mendix CLI**. This option is cleared by default.

If the installer cannot install Mendix CLI, Studio Pro is still installed, and the installer log names the command to install Mendix CLI later.

After the install, do the following:

1. Open a new terminal, and check the installation:

    ```sh
    mendix --version
    ```

2. To use Mendix CLI from an AI agent, register it with your agents, as described in [Connecting Your AI Agents](#connect-agents).

{{% alert color="info" %}}
IT administrators can turn off the option in an unattended install. On Windows, pass `/MERGETASKS="!mendixcli"` to the installer. On macOS, change the choice with `installer -applyChoiceChangesXML`.
{{% /alert %}}

## Installing Mendix CLI with a Script on macOS or Linux {#install-macos-linux}

The install script downloads the release for your machine, checks it, and unpacks it to `~/.local/share/mendix-cli/cli`. It adds a link to `mendix` in `~/.local/bin`.

To install Mendix CLI, follow these steps:

1. In a terminal, run the install script:

    ```sh
    curl -fsSL https://artifacts.rnd.mendix.com/mendix-cli/channels/install.sh | sh
    ```

    The script prints the release it installed and where. When `~/.local/bin` is not on your `PATH`, the script adds it to your shell profile, such as `~/.zprofile`. To leave your profile unchanged, add `-s -- --no-modify-path` after `sh`, and add the line the script prints to your profile yourself.

2. Open a new terminal, and check the installation:

    ```sh
    mendix --version
    ```

After the installation, you can do the following tasks:

* To update Mendix CLI, run `mendix update`. To check for a newer release without installing it, run `mendix update --check`. You can also run the install script again.
* To install a specific release, run the install script and add `-s -- --version <version>` after `sh`, as in `sh -s -- --version 0.9.0-beta`.
* To uninstall Mendix CLI, run the script with `sh -s -- --uninstall`. Uninstalling keeps your settings in `~/.local/share/mendix-cli`.

## Installing Mendix CLI with a Script on Windows {#install-windows}

The install script downloads the release for your machine, checks it, unpacks it to `%LOCALAPPDATA%\mendix-cli\cli`, and adds that folder to your user `PATH`.

To install Mendix CLI, follow these steps:

1. In PowerShell, run the install script:

    ```powershell
    irm https://artifacts.rnd.mendix.com/mendix-cli/channels/install.ps1 | iex
    ```

2. Open a new terminal, and check the installation:

    ```powershell
    mendix --version
    ```

To update Mendix CLI, run `mendix update`, or run the install script again. To install a specific release, run the script as a script block with the `-Version` option:

```powershell
& ([scriptblock]::Create((irm https://artifacts.rnd.mendix.com/mendix-cli/channels/install.ps1))) -Version 0.9.0-beta
```

To uninstall Mendix CLI, run the same command with `-Uninstall` in place of `-Version 0.9.0-beta`. Uninstalling keeps your settings.

## Connecting Your AI Agents {#connect-agents}

To use Mendix CLI from an AI agent, register its MCP server with the agents on your machine:

```sh
mendix agents setup
```

Then restart each agent. The command also installs a `mendix` skill for each agent that has a documented skills folder. For more information, see [Use Mendix CLI with External AI Agents](/refguide/mendix-cli/ai-agents/).

## Setting Up Build Tools {#build-tools}

The `mendix app build`, `mendix app run`, and `mendix app test` commands build your app with MxBuild. The `run` and `test` commands also start it with the Mendix Runtime. You do not need build tools to read, check, change, or save an app.

### Installing a JDK {#jdk}

Install a JDK of your app's Java version. To see the Java version of your app, run `mendix legacy show-java-version <project>`. Mendix CLI does not download Java, and it does not use the JDK that comes with Studio Pro. Apps of Mendix 11.16 and above can run on Java 21 or 25, and older apps need Java 21. You can install them from [Eclipse Temurin](https://adoptium.net/temurin/releases/).

### Getting MxBuild and the Mendix Runtime {#mxbuild}

Mendix CLI uses the build tools of the Mendix version of your app. You can get them in the following ways:

* **Download them** – On Linux and Windows, run `mendix toolchain download <version>` with your app's Mendix version, as in `mendix toolchain download 11.16`. This downloads MxBuild and the Mendix Runtime (about 850 MB) from the Mendix content delivery network (CDN), checks the download, and saves it for later builds. Without a version, the command downloads the build tools of the latest Mendix version that your release supports.
* **Use an installed Studio Pro** – On macOS and Windows, install Studio Pro of your app's Mendix version. The first build finds and saves it. A saved choice wins over a newer installation, so after you install another Studio Pro, run `mendix toolchain find` to search again.
* **Name the build tools yourself** – Run `mendix toolchain set <path>` with the path of a Studio Pro installation.

{{% alert color="info" %}}
The Mendix CDN does not have MxBuild for macOS. On macOS, install Studio Pro.
{{% /alert %}}

To see which build tools Mendix CLI uses for each Mendix version, and why, run `mendix toolchain list`.

### Checking the Database {#database}

Mendix CLI runs your app with the database of the configuration named Default, or the first configuration if there is none. With the built-in database, Mendix CLI stores the data in the `.mendix-cache/cli/run` folder of your app and leaves the Studio Pro database as it is.

Mendix CLI warns about other databases but does not block them. Use a development or test database, never a production database.

## Troubleshooting {#troubleshooting}

| Problem | Cause | Solution |
| --- | --- | --- |
| `mendix: command not found` after the install | The terminal was open before the install, or your shell reads another profile than the one the script changed. | Open a new terminal. If that does not help, add the line the script printed to the profile your shell reads. |
| `mendix --version` shows an older release | Another `mendix` comes first on your `PATH`. | Remove the other folder from your `PATH`. |
| `403` from `artifacts.rnd.mendix.com` | The download host does not have the release you asked for, or it blocks downloads from your country. | Open `https://artifacts.rnd.mendix.com/mendix-cli/channels/beta.json` in a browser. If it opens, check the version you passed to the script. If it also returns `403`, the host blocks your country. |
| `mendix --version` takes minutes on Windows | Microsoft Defender scans `mendix.exe` when it starts, because the Windows binaries are not signed yet. | Move Mendix CLI to a [Dev Drive](https://learn.microsoft.com/windows/dev-drive/): Uninstall it, set the `MENDIX_HOME` environment variable to a folder on the Dev Drive, and run the install script again in a new terminal. If you do not have a Dev Drive, ask your IT department to exclude the Mendix CLI folder from scanning. |
| A build or run reports missing build tools or Java | Mendix CLI found no build tools of the right version, or no JDK of your app's Java version. | Read the message, which names what is missing. Then follow the steps in [Setting Up Build Tools](#build-tools). |

### Reporting a Problem {#report-problem}

Report problems with Mendix CLI in the [Mendix CLI issue tracker](https://github.com/mendix/mendix-cli/issues) on GitHub. Include the output of `mendix --version` and the command that failed.

## Read More

* [Mendix CLI Command Reference](/refguide/mendix-cli/command-reference/)
* [MxBuild](/refguide/mxbuild/)
