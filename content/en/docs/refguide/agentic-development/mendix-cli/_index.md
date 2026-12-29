---
title: "Agentic Development with Mendix CLI"
linktitle: "Mendix CLI"
url: /refguide/mendix-cli/
weight: 40
description: "Describes Mendix CLI, a command-line tool and MCP server that lets AI agents read, check, change, and build Mendix apps without Studio Pro."
cascade:
    - beta: true
no_list: false
description_list: true
---

{{% alert color="info" %}}
Mendix CLI is in Public Beta. For more information, see [Release Status](/releasenotes/release-status/).
{{% /alert %}}

## Introduction

When you work on a Mendix app without Studio Pro, you use an external AI agent, such as Claude Code or GitHub Copilot. The agent connects to Mendix CLI through the Mendix CLI MCP server, and works on your app through it. To work with Maia or with an external AI agent in Studio Pro, see [Mendix AI Assistance (Maia)](/refguide/mendix-ai-assistance/) and [Studio Pro MCP Server](/refguide/studio-pro-mcp-server/). To compare these approaches and see how to combine them, see the [Choosing Your Approach](/refguide/introduction-to-agentic-development/#choosing-your-approach) section of *Introduction to Agentic Development*.

Mendix CLI is a command-line tool that reads, checks, changes, and saves Mendix apps without Studio Pro. It puts the knowledge Studio Pro has of a valid Mendix model, such as its checks and its converters, in a tool that AI agents, scripts, and CI pipelines can use.

Mendix CLI holds your app as one model in memory. It refuses changes that the Mendix metamodel cannot represent and reports the consistency errors of each change. This lets an AI agent try a change, check the result, and then keep or drop it before anything is written to your app.

Mendix CLI is available in the following forms:

* **The `mendix` command** – Run commands in a terminal or a script. The `mendix legacy` group runs the commands of the Studio Pro [mx command-line tool](/refguide/mx-command-line-tool/) with the same output and exit codes, so you can use it in existing scripts.
* **An MCP server** – Connect an AI agent, such as Claude Code, GitHub Copilot, Codex, or Cursor, to your Mendix apps through the Model Context Protocol (MCP). The agent starts the server with `mendix mcp serve`.

{{% alert color="info" %}}
Use Mendix CLI to work on Mendix apps without Studio Pro. MxCLI is an open-source command-line tool that uses the Mendix Definition Language (MDL). It is the predecessor of Mendix CLI, the version that is Mendix Platform supported. MxCLI is not Platform supported. For a comparison of Mendix CLI, MxCLI, and other tools, see [Comparing Mendix CLI with Other Tools](/refguide/introduction-to-agentic-development/#comparing-tools).
{{% /alert %}}

## What You Can Do with Mendix CLI {#capabilities}

With Mendix CLI, you or your AI agent can do the following:

* Explore an app and explain its modules, entities, and logic
* Create an app, and add or change features, such as entities, pages, and microflows
* Check an app for errors, warnings, deprecations, and Best Practice recommendations
* Upgrade an app to a newer Mendix version
* Import and export modules and app packages
* Build a portable app package, and build and run an app locally

## How Mendix CLI Protects Your App {#safe-by-design}

Mendix CLI writes nothing to your app until you, or the agent, save it. Before it upgrades an app, it backs up the original into the `.mendix-cache/cli/upgrade/` folder of the app. Building and running an app never saves your changes.

Even so, work on a copy or a version control branch of an app you care about, and review changes before you commit them.

## Supported Mendix Versions {#supported-versions}

Each release of Mendix CLI holds an engine for each Mendix version it supports. Run `mendix --version` to see the versions your release can save, and the oldest version it can open.

Mendix CLI opens apps of Mendix 9.0 and above. It opens an app in the engine of the app's own Mendix version when the release holds one, so the app keeps its version when you save it. If the release has no engine for the app's version, the app opens read-only in the next engine up, and the first save upgrades it to that engine's version. After an upgrade, you can open the app only in Studio Pro of that version or above.

## Limitations {#limitations}

Mendix CLI has the following limitations:

* The checks of Mendix CLI do not yet cover everything Studio Pro checks. A clean result does not prove your app is valid. Open your app in Studio Pro to confirm.
* Mendix CLI does not support Studio Pro extensions yet, so results can differ from what you see in Studio Pro with extensions installed.
* Model checks do not replace tests. Test the behavior of your app in a running app against a development or test database.
* Mendix CLI does not search or download Marketplace modules. Download the module package (*.mpk*) yourself, and import it with `mendix legacy module-import`.
* To build and run an app, Mendix CLI needs the Mendix build tools and a Java Development Kit (JDK). For more information, see the [Setting Up Build Tools](/refguide/mendix-cli-install/#build-tools) section of *Install Mendix CLI*.
* Mendix CLI does not support changing the same app in Studio Pro and in Mendix CLI at the same time. This can lead to unexpected results. While an agent works on an app, close the app in Studio Pro, or use Studio Pro only to review it. Do not make changes in Studio Pro during this time.
* Mendix CLI does not start or stop the apps of a multi-app solution together. For a workaround, see the [Running Several Apps at the Same Time](/refguide/mendix-cli-command-reference/#several-apps) section of *Mendix CLI Command Reference*.

## Documents in This Category
