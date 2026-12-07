---
title: "Use Mendix CLI with External AI Agents"
linktitle: "External AI Agents"
url: /agentic-development/mendix-cli/ai-agents/
weight: 30
description: "Describes how to connect external AI agents, such as Claude Code, GitHub Copilot, Codex, and Cursor, to your Mendix apps through the Mendix CLI MCP server."
beta: true
---

{{% alert color="warning" %}}
Mendix CLI is in Public Beta. For more information, see [Release Status](/releasenotes/release-status/).
{{% /alert %}}

## Introduction

Mendix CLI includes an MCP server that gives AI agents access to your Mendix apps. With it, an agent such as Claude Code, GitHub Copilot, Codex, Gemini CLI, or Cursor can explore an app, change it, check it, and build and run it, without Studio Pro.

This how-to shows you how to do the following:

* Register the Mendix CLI MCP server with your AI agents
* Work with an agent on a Mendix app
* Register the MCP server by hand, or serve it over HTTP

## Prerequisites

Before starting this how-to, make sure you have the following:

* Mendix CLI installed – for more information, see [Install Mendix CLI](/agentic-development/mendix-cli/install/) or [Get Started with Mendix CLI](/agentic-development/mendix-cli/get-started/)
* An AI agent that supports MCP servers
* To build and run apps, the build tools and a JDK – for more information, see the [Setting Up Build Tools](/agentic-development/mendix-cli/install/#build-tools) section of *Install Mendix CLI*

## How the MCP Server Works {#how-it-works}

The agent starts `mendix run-mcp-server` and talks to it over standard input and output. The server has the following tools:

* `read` – Runs a script on a copy of the model that is thrown away. The agent uses it to explore and to try changes.
* `apply` – Runs a script as one transaction on the model.

The server changes the model in memory. Nothing is written to your app until the agent saves it. This lets the agent check its changes and show them to you before it saves.

The server teaches the agent how to work with Mendix apps through agent skills that it serves itself. The agent loads the skills it needs for a task.

## Registering the MCP Server {#register}

To register the MCP server with your AI agents, follow these steps:

1. In a terminal, run the following command:

    ```sh
    mendix agents setup
    ```

    The command finds the AI agents on your machine and registers the MCP server with each. It uses the agent's own command where the agent has one, and otherwise changes only the `mendix` entry in the agent's configuration file. It prints one line per agent. Running the command again changes nothing.

2. Restart each agent. For Claude Desktop, quit it fully and start it again, because closing its window is not enough.
3. If the agent asks, approve the `mendix` server.

To work with the registrations, use the following commands:

* `mendix agents list` – shows the agents Mendix CLI knows, whether each is on your machine, and what it registered
* `mendix agents setup --agents claude,codex` – registers the server with the agents you name only
* `mendix agents doctor` – checks that each registration runs this `mendix` and that its server answers, and names the fix if it does not
* `mendix agents remove` – removes what `mendix agents setup` registered

The server is registered without an app, so one registration serves all your apps. The agent opens the app you name in your request.

## Working with an Agent {#work-with-agent}

Open your agent, and ask it to use Mendix CLI. Name the app you want to work on. The following table shows example requests.

| Task | Example Request |
| --- | --- |
| Understand an app | "Use Mendix CLI to explore `./Shop.mpr`. Summarize its modules, entities, and main user flows. Make no changes." |
| Create an app | "Use Mendix CLI to create a new Shop app. Ask about its users, security, and requirements first, then propose a small first feature. Show me the model and ask before saving." |
| Add a feature | "Add customer addresses and update the edit page. Follow existing conventions, check diagnostics, and show me the changes before saving." |
| Fix errors | "Inspect the findings for `Sales.Order`, explain the cause, and fix clear, safe issues. Show me the result before saving." |
| Upgrade an app | "Upgrade my app at `./Legacy.mpr`. Work on a copy, review the upgrade plan, and ask before saving. Report anything that still needs Studio Pro." |
| Create an app from requirements | "Read `prd.md` and create a new Mendix app from it in `./Shop`. List the roles, entities, pages, and microflows you plan, and ask me about anything unclear." |
| Run and test | "Build and run the saved Shop app against a test database. Test order entry and report failures or anything you could not verify." |

Follow these practices when you work with an agent:

* Work on a copy or a version control branch of your app.
* Ask the agent to show you the changes and the check results before it saves.
* Save an upgrade separately from feature changes.
* Test changed behavior in a running app. Model checks do not replace tests.
* Open the app in Studio Pro to review the result before you commit it.
* Do not change the same app in Studio Pro and through the agent at the same time.

To give the agent your team's conventions, add an `AGENTS.md` file to your app folder. For more information, see [Agent Instructions (AGENTS.md)](/refguide/maia-agent-instructions/).

## Registering the MCP Server by Hand {#register-manually}

Register the server by hand when `mendix agents setup` does not know your agent, or when you want to change the registration. For example, for Claude Code, run the following command:

```sh
claude mcp add --scope user mendix -- mendix run-mcp-server
```

For agents that read a JSON configuration file, such as Claude Desktop and Cursor, add the following entry. Use the full path of `mendix`, because an app started from the Dock, the **Start** menu, or a desktop launcher does not always see the `PATH` of your shell. To get the full path, run `command -v mendix`, or `(Get-Command mendix).Source` in PowerShell.

```json
{ "mcpServers": { "mendix": { "command": "/full/path/to/mendix", "args": ["run-mcp-server"] } } }
```

To open one app when the server starts, add the path of the app after `run-mcp-server`.

## Serving the MCP Server over HTTP {#http}

You can start the server yourself and connect one or more agents to it over HTTP:

```sh
mendix run-mcp-server path/to/App.mpr --http
```

The server listens at `http://127.0.0.1:7337/mcp`, on your machine only. Use `--port` to choose another port. Every request must send the header `Authorization: Bearer <token>`. The server takes the token from the `--token` option or the `MENDIX_MCP_TOKEN` environment variable. Otherwise, it creates a token and writes it to the `mcp-token` file in `~/.local/share/mendix-cli`, or `%LOCALAPPDATA%\mendix-cli` on Windows. The server never prints the token.

For example, to connect Claude Code to a running server, run the following command:

```sh
claude mcp add --scope user --transport http mendix http://127.0.0.1:7337/mcp --header "Authorization: Bearer <token>"
```

## Other MCP Servers for Mendix {#other-mcp-servers}

Mendix offers other MCP servers that you can use together with Mendix CLI:

* [Studio Pro MCP Server](/refguide/studio-pro-mcp-server/) – lets an external agent use the capabilities of Maia in Studio Pro
* [Maia Plan as MCP Server](/developerportal/maia-plan-mcp/) – gives an agent read-only access to the scope and solution of a Maia Plan project

## Read More

* [Using Maia with External AI Agents](/refguide/maia-external-agents/)
* [Agent Skills (SKILLS.md)](/refguide/maia-agent-skills/)
* [Model Context Protocol](https://modelcontextprotocol.io/) – the open standard that connects AI agents to tools
* [Playwright CLI](https://github.com/microsoft/playwright-cli) – a third-party tool with agent skills that lets an agent test your running app in a browser
