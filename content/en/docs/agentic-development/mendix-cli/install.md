---
title: "Install Mendix CLI"
url: /agentic-development/mendix-cli/install/
weight: 10
description: "Describes how to install Mendix CLI, keep it up to date, and set up the build tools to build and run Mendix apps."
beta: true
---

{{% alert color="warning" %}}
Mendix CLI is in Public Beta. For more information, see [Release Status](/releasenotes/release-status/).
{{% /alert %}}

## Introduction

This how-to describes how to install the `mendix` command of Mendix CLI on macOS, Linux, or Windows. Mendix CLI reads, checks, changes, and saves apps without any other software. To build and run apps, you also need the Mendix build tools and a Java Development Kit (JDK).

This how-to shows you how to do the following:

* Install Mendix CLI, and update or uninstall it
* Set up the build tools to build and run apps

## Prerequisites

Before starting this how-to, make sure you have the following:

* macOS or Linux with `curl`, or Windows with Windows PowerShell 5.1 or PowerShell 7
* On Linux, OpenSSL 3 (`libssl.so.3`)

You do not need administrator rights.

{{% todo %}}The public download location of Mendix CLI is not confirmed yet. Replace the `<install-sh-url>` and `<install-ps1-url>` placeholders on this page, and update the download troubleshooting row, once it is.{{% /todo %}}

## Installing Mendix CLI on macOS or Linux {#install-macos-linux}

The install script downloads the release for your machine, checks it, and unpacks it to `~/.local/share/mendix-cli/cli`. It adds a link to `mendix` in `~/.local/bin`.

To install Mendix CLI, follow these steps:

1. In a terminal, run the install script:

    ```sh
    curl -fsSL <install-sh-url> | sh
    ```

    The script prints the release it installed and where. When `~/.local/bin` is not on your `PATH`, the script adds it to your shell profile, such as `~/.zprofile`. To leave your profile unchanged, add `-s -- --no-modify-path` after `sh`, and add the line the script prints to your profile yourself.

2. Open a new terminal, and check the installation:

    ```sh
    mendix --version
    ```

To update Mendix CLI, run the install script again. To uninstall Mendix CLI, run the script with `sh -s -- --uninstall`. Uninstalling keeps your settings in `~/.local/share/mendix-cli`.

## Installing Mendix CLI on Windows {#install-windows}

The install script downloads the release for your machine, checks it, unpacks it to `%LOCALAPPDATA%\mendix-cli\cli`, and adds that folder to your user `PATH`.

To install Mendix CLI, follow these steps:

1. In PowerShell, run the install script:

    ```powershell
    irm <install-ps1-url> | iex
    ```

2. Open a new terminal, and check the installation:

    ```powershell
    mendix --version
    ```

To update Mendix CLI, run the install script again. To uninstall Mendix CLI, run the following command. Uninstalling keeps your settings.

```powershell
& ([scriptblock]::Create((irm <install-ps1-url>))) -Uninstall
```

## Connecting Your AI Agents {#connect-agents}

To use Mendix CLI from an AI agent, register its MCP server with the agents on your machine:

```sh
mendix agents setup
```

Then restart each agent. For more information, see [Use Mendix CLI with External AI Agents](/agentic-development/mendix-cli/ai-agents/).

## Setting Up Build Tools {#build-tools}

The `mendix create-portable-package` and `mendix run-app` commands build your app with MxBuild and run it with the Mendix Runtime. All other commands work without build tools.

### Installing a JDK {#jdk}

Install a JDK of your app's Java version. To see the Java version of your app, run `mendix show-java-version <project>`. Mendix CLI does not download Java, and it does not use the JDK that comes with Studio Pro. For example, you can install Java 21 or 25 from [Eclipse Temurin](https://adoptium.net/temurin/releases/).

### Getting MxBuild and the Mendix Runtime {#mxbuild}

Mendix CLI uses the build tools of the Mendix version it writes. You can get them in the following ways:

* **Download them** – On Linux and Windows, run `mendix toolchain download`. This downloads MxBuild and the Mendix Runtime from the Mendix CDN (about 850 MB), checks them, and saves them for later builds. To download another version, add the version, as in `mendix toolchain download 11.17.0`.
* **Use an installed Studio Pro** – On macOS and Windows, install Studio Pro of the version Mendix CLI writes. The first build finds and saves it. After you install another Studio Pro, run `mendix toolchain find` to search again.
* **Name the build tools yourself** – Run `mendix toolchain set <path>` with the path of a Studio Pro installation.

{{% alert color="info" %}}
The Mendix CDN does not have MxBuild for macOS. On macOS, install Studio Pro.
{{% /alert %}}

To see which build tools Mendix CLI uses for each Mendix version, and why, run `mendix toolchain list`.

### Checking the Database {#database}

Mendix CLI runs your app with the database of the app's configuration named Default, or else the first configuration. With the built-in database, Mendix CLI stores the data in the `.mendix-cache/cli/run` folder of your app, and leaves the Studio Pro database as it is. Mendix CLI warns about other databases but does not block them, so use a development or test database, never a production database.

## Troubleshooting {#troubleshooting}

| Problem | Cause | Solution |
| --- | --- | --- |
| `mendix: command not found` after the install | The terminal was open before the install, or your shell reads another profile than the one the script changed. | Open a new terminal. If that does not help, add the line the script printed to the profile your shell reads. |
| `mendix --version` shows an older release | Another `mendix` comes first on your `PATH`. | Remove the other folder from your `PATH`. |
| The download fails | The release you asked for does not exist, or the download is blocked in your region. | Check the version you passed to the script. |
| A build or run reports missing build tools or Java | Mendix CLI found no build tools of the right version, or no JDK of your app's Java version. | Read the message, which names what is missing. Then follow the steps in [Setting Up Build Tools](#build-tools). |

## Read More

* [Mendix CLI Command Reference](/agentic-development/mendix-cli/command-reference/)
* [MxBuild](/refguide/mxbuild/)
