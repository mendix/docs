---
title: "Use Mendix CLI with External AI Agents"
linktitle: "External AI Agents"
url: /refguide/mendix-cli-ai-agents/
aliases:
    - /refguide/mendix-cli/ai-agents/
weight: 30
description: "Describes how to connect external AI agents to your Mendix apps through the Mendix CLI MCP server."
---

{{% alert color="info" %}}
Mendix CLI is in Public Beta. For more information, see [Release Status](/releasenotes/release-status/).
{{% /alert %}}

## Introduction

Mendix CLI includes an MCP server that gives AI agents access to your Mendix apps. With it, an agent such as Claude Code, GitHub Copilot, Codex, Google Antigravity, or Cursor can explore an app, change it, check it, and build and run it, without Studio Pro.

This how-to shows you how to do the following:

* Register the Mendix CLI MCP server with your AI agents
* Work with an agent on a Mendix app
* Register the MCP server by hand, or serve it over HTTP

## Prerequisites

Before starting this how-to, make sure you have the following:

* Mendix CLI installed – for more information, see [Install Mendix CLI](/refguide/mendix-cli-install/) or [Get Started with Mendix CLI](/refguide/mendix-cli-get-started/)
* An AI agent that supports MCP servers
* To build and run apps, the build tools and a Java Development Kit (JDK) – for more information, see the [Setting Up Build Tools](/refguide/mendix-cli-install/#build-tools) section of *Install Mendix CLI*

## How the MCP Server Works {#how-it-works}

The agent starts `mendix mcp serve` and talks to it over standard input and output. The server has the following tools:

* `read` – Runs a script on a temporary copy of the model. The agent uses it to explore and to try changes.
* `apply` – Runs a script as one transaction on the model.

The server changes the model in memory. Nothing is written to your app until the agent saves it. This lets the agent check its changes and show them to you before it saves.

The server teaches the agent how to work with Mendix apps through agent skills that it serves itself. The agent loads the skills it needs for a task.

## Registering the MCP Server {#register}

To register the MCP server with your AI agents, follow these steps:

1. In a terminal, run the following command:

    ```sh
    mendix agents setup
    ```

    The command finds the AI agents on your machine and registers the MCP server with each. For an agent that has its own registration command, it uses that command. For other agents, it changes only the `mendix` entry in the agent's configuration file. The command prints one line per agent. It also installs a `mendix` skill in the skills folder of each agent that documents one, and a skill of your own with the name `mendix` stays. Running it again changes nothing, except that it updates the skill when the skill has changed.

2. Restart each agent. For Claude Desktop, quit it fully and start it again, because closing its window is not enough.
3. If the agent asks, approve the `mendix` server.

To work with the registrations, use the following commands:

* `mendix agents list` – shows the agents Mendix CLI knows, whether each is on your machine, and what it registered
* `mendix agents setup --agents claude,codex` – registers the server with the agents you name only
* `mendix agents doctor` – checks that each registration runs this `mendix`, that its server answers, and that its skill is current, and names the fix if it does not
* `mendix agents remove` – removes what `mendix agents setup` registered and installed; add `--agents <names>` to remove it from the agents you name only

The server is registered without an app, so one registration serves all your apps. The agent opens the app you name in your request.

### Supported Agents {#supported-agents}

The `mendix agents` commands support the following agents. To choose agents with the `--agents` option, use the names in the second column.

| Agent | Name | Installs the `mendix` Skill |
| --- | --- | --- |
| Claude Code | `claude` | Yes |
| Claude Desktop | `claude-desktop` | No |
| Codex | `codex` | Yes |
| Cursor | `cursor` | Yes |
| GitHub Copilot (command line and Visual Studio Code) | `copilot` | Yes |
| Google Antigravity | `antigravity` | Yes |
| Mistral Vibe | `vibe` | Yes |
| OpenCode | `opencode` | Yes |
| Pi | `pi` | Yes |

To connect another agent that supports MCP servers, see [Registering the MCP Server by Hand](#register-manually).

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
| Run and test | "Build and run the saved Shop app against a test database. Test order entry and report failures or anything you cannot verify." |

Follow these practices when you work with an agent:

* Work on a copy or a version control branch of your app.
* Ask the agent to show you the changes and the check results before it saves.
* Save an upgrade apart from feature changes.
* Test changed behavior in a running app. Model checks do not replace tests.
* Open the app in Studio Pro to review the result before you commit it.
* Do not change the same app in Studio Pro and through the agent at the same time.

To give the agent your team's conventions, add an `AGENTS.md` file to your app folder. For more information, see [Agent Instructions (AGENTS.md)](/refguide/maia-agent-instructions/).

## Registering the MCP Server by Hand {#register-manually}

Register the server by hand when `mendix agents setup` does not know your agent, or when you want to change the registration. For example, for Claude Code, run the following command:

```sh
claude mcp add --scope user mendix -- mendix mcp serve
```

For agents that read a JSON configuration file, such as Claude Desktop and Cursor, add the following entry. Use the full path of `mendix`. Apps started from the Dock, the **Start** menu, or a desktop launcher do not always see the `PATH` of your shell. To get the full path, run `command -v mendix`, or `(Get-Command mendix).Source` in PowerShell.

```json
{ "mcpServers": { "mendix": { "command": "/full/path/to/mendix", "args": ["mcp", "serve"] } } }
```

To open one app when the server starts, add the path of the app after `mcp serve`.

To give the agent the `mendix` skill as well, run `mendix agents export-skill <folder>` with the skills folder of the agent.

## Serving the MCP Server over HTTP {#http}

You can start the server yourself and connect one or more agents to it over HTTP:

```sh
mendix mcp serve path/to/App.mpr --http
```

The server listens at `http://127.0.0.1:7337/mcp`, on your machine only. Use `--port` to choose another port.

Every request must send the header `Authorization: Bearer <token>`. The server gets the token from one of the following sources:

* The `--token` option
* The `MENDIX_MCP_TOKEN` environment variable
* The `mcp-token` file in `~/.local/share/mendix-cli`, or `%LOCALAPPDATA%\mendix-cli` on Windows, which the server creates when neither of the other sources provides a token

The server never prints the token.

For example, to connect Claude Code to a running server that uses the `mcp-token` file, run the following command on macOS or Linux. The command reads the token from the file, so the token does not end up in your shell history.

```sh
claude mcp add --scope user --transport http mendix http://127.0.0.1:7337/mcp --header "Authorization: Bearer $(cat ~/.local/share/mendix-cli/mcp-token)"
```

On Windows, run the following command in PowerShell:

```powershell
claude mcp add --scope user --transport http mendix http://127.0.0.1:7337/mcp --header "Authorization: Bearer $(Get-Content -Raw "$env:LOCALAPPDATA\mendix-cli\mcp-token")"
```

If you set the token with the `MENDIX_MCP_TOKEN` environment variable, use that variable in the header instead.

### Running the Server in the Background {#http-background}

On macOS and Linux, the HTTP server keeps running when you close the shell that started it. To stop it later, save its process ID when you start it:

```sh
mendix mcp serve path/to/App.mpr --http > mendix-mcp.log 2>&1 &
echo $! > mendix-mcp.pid
```

To stop the server, run the following command in the same folder:

```sh
kill "$(cat mendix-mcp.pid)"
```

If the agent started an app through the server, the app also keeps running when you close the shell, and it stops when you stop the server with `kill`.

On Windows, start the server in PowerShell with the following commands:

```powershell
$server = Start-Process -PassThru -WindowStyle Hidden mendix -ArgumentList 'mcp','serve','path/to/App.mpr','--http'
$server.Id
```

To stop the server, run `Stop-Process -Id <pid>` with the process ID that the second command shows. If the agent started an app, ask the agent to stop the app first, because this command ends the server without a cleanup.

## Other MCP Servers for Mendix {#other-mcp-servers}

You can use the [Studio Pro MCP Server](/refguide/studio-pro-mcp-server/) together with Mendix CLI. It lets an external agent use the capabilities of Maia in Studio Pro.

## Read More

* [Using Maia with External AI Agents](/refguide/maia-external-agents/)
* [Agent Skills (SKILLS.md)](/refguide/maia-agent-skills/)
* [Model Context Protocol](https://modelcontextprotocol.io/) – the open standard that connects AI agents to tools
* [Playwright CLI](https://github.com/microsoft/playwright-cli) – a third-party tool with agent skills that lets an agent test your running app in a browser
