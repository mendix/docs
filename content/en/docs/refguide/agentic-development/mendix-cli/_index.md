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

{{% alert color="warning" %}}
Mendix CLI is in Public Beta. For more information, see [Release Status](/releasenotes/release-status/).
{{% /alert %}}

## Introduction

When you work on a Mendix app without Studio Pro, you use an external AI agent, such as Claude Code or GitHub Copilot. The agent connects to Mendix CLI through the Mendix CLI MCP server, and works on your app through it. To work with Maia or with an external AI agent in Studio Pro, see [Mendix AI Assistance (Maia)](/refguide/mendix-ai-assistance/) and [Studio Pro MCP Server](/refguide/studio-pro-mcp-server/).

Mendix CLI is a command-line tool that reads, checks, changes, and saves Mendix apps without Studio Pro. It puts the knowledge Studio Pro has of a valid Mendix model, such as its checks and its converters, in a tool that AI agents, scripts, and CI pipelines can use.

Mendix CLI holds your app as one model in memory. It refuses changes that the Mendix metamodel cannot represent and reports the consistency errors of each change. This lets an AI agent try a change, check the result, and then keep or drop it before anything is written to your app.

Mendix CLI is available in the following forms:

* **The `mendix` command** – Run commands in a terminal or a script. The `mendix` command accepts the command lines of the Studio Pro [mx command-line tool](/refguide/mx-command-line-tool/), so you can use it in existing scripts.
* **An MCP server** – Connect an AI agent, such as Claude Code, GitHub Copilot, Codex, or Cursor, to your Mendix apps through the Model Context Protocol (MCP). The agent starts the server with `mendix run-mcp-server`.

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

Each release of Mendix CLI holds an engine for each Mendix version it supports. Run `mendix metamodels` to see the versions your release supports.

Mendix CLI opens apps of Mendix 9.0 and above. It runs each command in the engine of the app's version, or in the nearest newer engine.

When an app is older than the engine, Mendix CLI opens it read-only. The first save upgrades the app to the engine's version. After that, you can open the app only in Studio Pro of that version or above.

## Limitations {#limitations}

Mendix CLI has the following limitations:

* The checks of Mendix CLI do not yet cover everything Studio Pro checks. A clean result does not prove your app is valid. Open your app in Studio Pro to confirm.
* Model checks do not replace tests. Test the behavior of your app in a running app against a development or test database.
* Mendix CLI does not search or download Marketplace modules. Download the module package (*.mpk*) yourself, and import it with `mendix module-import`.
* To build and run an app, Mendix CLI needs the Mendix build tools and a Java Development Kit (JDK). For more information, see the [Setting Up Build Tools](/refguide/mendix-cli/install/#build-tools) section of *Install Mendix CLI*.

## Documents in This Category
