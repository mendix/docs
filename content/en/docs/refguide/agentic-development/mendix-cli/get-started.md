---
title: "Get Started with Mendix CLI"
linktitle: "Get Started"
url: /refguide/mendix-cli-get-started/
aliases:
    - /refguide/mendix-cli/get-started/
weight: 5
description: "Describes how to install Mendix CLI, connect an AI agent, and use the agent to explore, check, change, and run a Mendix app."
---

{{% alert color="info" %}}
Mendix CLI is in Public Beta. For more information, see [Release Status](/releasenotes/release-status/).
{{% /alert %}}

## Introduction

This how-to takes you from installing Mendix CLI to your first session with an AI agent. The examples use Claude Code, but other agents that support MCP servers, such as GitHub Copilot, Codex, and Cursor, work the same way.

This how-to shows you how to do the following:

* Install Mendix CLI and connect it to your AI agent
* Use the agent to explore, check, change, and save an app
* Build and run the app

## Prerequisites

Before starting this how-to, make sure you have the following:

* An AI agent that supports MCP servers, installed and signed in, such as Claude Code
* A Mendix app of Mendix 9 or above, or an empty folder to create an app in
* To build and run the app, the build tools and a Java Development Kit (JDK) of your app's Java version – for more information, see the [Setting Up Build Tools](/refguide/mendix-cli-install/#build-tools) section of *Install Mendix CLI*

{{% alert color="warning" %}}
Work on a copy or a version control branch of your app. Mendix CLI keeps the Mendix version of an app when the release holds an engine for it. When it does not, the first save upgrades the app to the next Mendix version it writes, and then you can open the app only in Studio Pro of that version or above.
{{% /alert %}}

## Installing and Connecting Mendix CLI {#install}

To install Mendix CLI and connect it to your agent, follow these steps:

1. Install Mendix CLI. If you install Studio Pro 11.18 or above on macOS or Windows, keep the **Mendix CLI** option of the installer selected. Otherwise, use an install script. For more information, see [Install Mendix CLI](/refguide/mendix-cli-install/).
2. Open a new terminal, and check the installation:

    ```sh
    mendix --version
    ```

3. Register the Mendix CLI MCP server with your agents:

    ```sh
    mendix agents setup
    ```

4. Restart your agent.
5. Check that the agent sees the server. In Claude Code, run `/mcp`. The list shows the `mendix` server as connected. If the agent asks you to approve the server, approve it.

If the server is missing, run `mendix agents doctor`. It checks each registration and its skill, and names the fix.

## Running Your First Session {#first-session}

Start your agent in the folder of your app, and send the following requests in order. Replace `App.mpr`, and the entity and page names, with the ones in your app.

1. Explore the app:

    > Use Mendix CLI to open `./App.mpr` and summarize its modules, entities, and main user flows.

2. Check the app:

    > Check the project and explain the five most serious findings.

    Compare the findings with the **Errors** pane in Studio Pro.

3. Change the app:

    > Add an Address entity with Street, City, and PostalCode, associate it with Customer, and add it to the Customer_NewEdit page. Show me the errors and the difference before you save.

    The agent applies each change as one transaction and reports the errors and warnings it caused, with the codes of Studio Pro.

4. Save the app:

    > Save the project.

    Nothing is written to your app until you ask the agent to save. Open the app in Studio Pro and review the change.

5. Build and run the app:

    > Build and run the app and tell me which accounts I can sign in with.

    Mendix CLI builds the saved app and runs it locally. For more information on the database it uses, see the [Checking the Database](/refguide/mendix-cli-install/#database) section of *Install Mendix CLI*.

{{% alert color="info" %}}
Do not change the same app in Studio Pro and through the agent at the same time. While the agent works on an app, close it in Studio Pro or use Studio Pro only to review it.
{{% /alert %}}

## Trying Larger Tasks {#larger-tasks}

When your first session works, try one of the following tasks.

### Upgrading an App {#upgrade}

Ask the agent to upgrade an app, and to show you the plan first:

> Upgrade `./Legacy.mpr` to the latest Mendix version that Mendix CLI supports. Show me the upgrade plan and ask before you save.

Before it saves the upgrade, Mendix CLI backs up the original app into the `.mendix-cache/cli/upgrade/` folder of the app. To see the plan from the command line without writing anything, run `mendix app convert -p ./Legacy.mpr --dry-run`. To upgrade to a particular version, add `--target-version <version>`.

### Creating an App from Requirements {#create-from-requirements}

Put a requirements document, such as `prd.md`, in an empty folder, and ask the agent to create an app from it:

> Read `prd.md` and create a new Mendix app from it in `./Shop`. List the roles, entities, pages, and microflows you plan, and ask me about anything unclear.

For a large document, ask the agent to build one area at a time.

## Read More

* [Use Mendix CLI with External AI Agents](/refguide/mendix-cli-ai-agents/)
* [Mendix CLI Command Reference](/refguide/mendix-cli-command-reference/)
