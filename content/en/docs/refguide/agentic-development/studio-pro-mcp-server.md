---
title: "Studio Pro MCP Server"
url: /refguide/studio-pro-mcp-server/
weight: 30
description: "Describes the features in Studio Pro MCP Server."
#If moving or renaming this doc file, implement a temporary redirect and let the respective team know they should update the URL in the product. See Mapping to Products for more details.
---

## Introduction

{{% alert color="info" %}}
This feature is available from Studio Pro 11.10.

To use Studio Pro MCP Server, you need an internet connection. The MCP Server runs locally on your workstation, so you do not need to be signed in to Studio Pro to use it. To use Mendix platform MCP servers, you need to authenticate with your Mendix account.
{{% /alert %}}

Studio Pro MCP Server enables bring your own agent (BYO Agent) capabilities, allowing you to use Maia's capabilities directly from external clients, including AI coding assistants, agents, and other MCP-based LLM tools.

In Studio Pro 11.18 and above, you can also run your agent in the Studio Pro terminal. Studio Pro then connects the agent to the MCP Server for you. For more information, see [Running an Agent in the Studio Pro Terminal](#terminal).

It has the following highlights:

* Full Maia feature parity – The MCP Server exposes the same capabilities that Maia offers within Studio Pro. The exception is [Maia Plan Mode](/refguide/maia-plan-mode/). Use the planning features of your own agent instead.
* Live updates – Any changes made through Maia via the MCP Server are reflected in real time within Studio Pro.

For an overview of how Maia works with external AI tools, see [Using Maia with External AI Agents](/refguide/maia-external-agents/). To use your own agent without Studio Pro, see [Agentic Development with Mendix CLI](/refguide/mendix-cli/).

{{% alert color="info" %}}
When you connect external agents or AI tools to Studio Pro's MCP Server, those tools consume tokens from your own LLM provider account each time they interact with Maia. Because these requests occur outside of the Mendix environment, usage and billing details are managed through your LLM provider's dashboard rather than within Mendix.
{{% /alert %}}

## How It Works {#how-it-works}

The Studio Pro MCP Server runs on your workstation as part of Studio Pro. It works in the following way:

1. You enable the MCP Server in Studio Pro and start your agent in the [Studio Pro terminal](#terminal). Studio Pro connects it to the MCP Server.

    Alternatively, you connect an external client to the MCP Server on `localhost`.

2. Your external client sends a request to its own LLM, which decides to use one of the tools the MCP Server exposes.
3. The MCP Server carries out the request with Maia capabilities on the app that is open in Studio Pro.
4. Studio Pro shows the changes in real time. You can review them in the regular editors and in the **Errors** pane.

The external client works with Mendix documents, such as domain models and microflows, through the tools the MCP Server exposes.

## Use Cases {#use-cases}

Use the Studio Pro MCP Server in the following situations:

* You use an AI coding assistant for other work, such as code in other repositories, documentation, or tickets. With the MCP Server, you can use the same assistant for your Mendix app.
* Your agent has access to other MCP servers. The agent can use information from these sources, then change your app through the Studio Pro MCP Server.
* You need an alternative to Maia Units. Requests from an external client use your own LLM provider account. For more information, see the [Maia Usage Limits](/refguide/mendix-ai-assistance/#maia-usage) section of *Mendix AI Assistance (Maia)*.

## Running an Agent in the Studio Pro Terminal {#terminal}

{{% alert color="info" %}}
This feature is generally available from Studio Pro 11.18. In Studio Pro 11.17, it is available as a public beta.
{{% /alert %}}

The Studio Pro terminal is a pane in Studio Pro where you can run your own coding agent, such as Claude Code, GitHub Copilot, or Codex. When you start an agent in the terminal, Studio Pro connects it to the app that is open through the MCP Server. You do not have to configure the connection yourself, but the MCP Server must be enabled. The agent can do everything that Maia can do in Studio Pro.

You can also use the terminal on its own, without an agent, as a regular command-line terminal.

To run an agent in the Studio Pro terminal, follow these steps:

1. Install the command-line interface (CLI) of your agent on your workstation and sign in to it.
2. Open your app in Studio Pro.
3. Make sure the MCP Server is enabled. For more information, see [Enabling the MCP Server](#enabling-the-mcp-server).
4. Go to **View** > **Terminal**.
5. In the terminal, start your agent.
6. Describe what you want to build or change.

Studio Pro shows the changes the agent makes in real time. Review them in the editors and in the **Errors** pane.

The agent uses your own agent subscription or LLM provider account, not Maia Units.

### Protected Mode {#protected-mode}

When you start an agent in the Studio Pro terminal, Studio Pro starts the agent in protected mode by default. Protected mode uses the most restrictive sandbox and approval settings that the agent supports.

## Enabling the MCP Server {#enabling-the-mcp-server}

The MCP Server must be enabled for every agent, both for agents in the [Studio Pro terminal](#terminal) and for agents that run outside Studio Pro.

To enable the MCP Server, go to **Preferences** > **AI** > **MCP Server** and select **Enable MCP Server**. You can also configure the port in this menu.

### Connecting External Clients {#connecting-external-clients}

After you enable the MCP Server, you can connect external MCP clients to it. You can use any AI coding assistant, agent, or other tool that supports MCP servers over HTTP.

To connect an external client, in the settings of your tool, set the following properties:

* Connection type – **HTTP** (streamable HTTP)
* Server URL – `http://localhost:<port>/mcp`, where `<port>` is the port shown in **Preferences > AI > MCP Server**

You only need to do this for agents that run outside Studio Pro, for example, in your IDE. Studio Pro connects agents in the [Studio Pro terminal](#terminal) for you. 

## Working Practices {#working-practices}

The following practices help you get reliable results when using an external client:

* Give the agent context. [Agent Instructions (AGENTS.md)](/refguide/maia-agent-instructions/) and [Agent Skills (SKILLS.md)](/refguide/maia-agent-skills/) follow industry standards, so they work with Maia and other agentic tools. Use them to share your conventions with every agent that works on the app.
* Keep requests small. Ask for one feature or one story at a time so you can review each change.
* Check the changed documents and the **Errors** pane before you continue with the next request.
* Commit the changes to version control when you have reviewed and tested them.

For more practices, see the [Working Practices for Agentic Development](/refguide/introduction-to-agentic-development/#working-practices) section of *Introduction to Agentic Development*.

## Limitations

The following limitations apply only to Studio Pro 11.10:

* The MCP Server cannot generate pages.
* Web fetch is blocking – When a web fetch tool call is performed by the MCP Client, the operation awaits user approval in Studio Pro. For more information, see [Maia Web Fetch](/refguide/maia-web-fetch/).

## Read More

* [Using Maia with External AI Agents](/refguide/maia-external-agents/)
* [Maia Make Capabilities](/refguide/maia-make/)
* [Maia MCP Client](/refguide/maia-mcp/)
* [Mendix AI Assistance (Maia)](/refguide/mendix-ai-assistance/)
* [Chat with Maia](/refguide/maia-chat/)
