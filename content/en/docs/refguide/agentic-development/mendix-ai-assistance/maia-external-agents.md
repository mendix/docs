---
title: "Using Maia with External AI Agents"
linktitle: "External AI Agents"
url: /refguide/maia-external-agents/
weight: 6
description: "Describes how Maia works with external AI agents, AI coding assistants, MCP servers, and custom AI providers, and how to combine these options."
---

## Introduction

Many development teams use AI tools alongside Studio Pro, such as AI coding assistants, their own AI agents, or a company-approved AI provider. Maia and Studio Pro are designed to work with these tools by using open standards, including the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/introduction), the [AGENTS.md](https://agents.md) format, and the [Agent Skills](https://agentskills.io/) format.

This document describes how to use these tools with Maia in Studio Pro. To use your own agent without Studio Pro, see [Agentic Development with Mendix CLI](/refguide/mendix-cli/). To compare Mendix CLI, Maia, and your own agent in Studio Pro, see the [Choosing Your Approach](/refguide/introduction-to-agentic-development/#choosing-your-approach) section of *Introduction to Agentic Development*.

## Integration Options {#integration-options}

The table below lists the integration options available. Each option connects Maia and external AI tools in a different direction:

{{< expandable-table >}}

| Option | Direction | When to Use | Available From |
| --- | --- | --- | --- |
| [Maia MCP Client](/refguide/maia-mcp/) | Maia uses tools from external MCP servers. | When a conversation requires information or actions from other systems, such as design assets or a source code platform. | Studio Pro 11.8 |
| [Studio Pro Terminal](/refguide/studio-pro-mcp-server/#terminal) | You run an external AI agent inside Studio Pro, and Studio Pro connects it to your app. | When you want to use your own coding agent, such as Claude Code, without leaving Studio Pro. This is the recommended way to bring your own agent (BYO Agent). | Studio Pro 11.18 |
| [Studio Pro MCP Server](/refguide/studio-pro-mcp-server/) | External AI agents use Maia capabilities in Studio Pro. | When working with an AI agent or AI coding assistant that runs outside Studio Pro to create and modify Mendix documents. | Studio Pro 11.10 |
| [Custom AI provider](/refguide/maia-make/#custom-provider) | Maia uses your LLM provider. | When an organization requires a specific LLM provider or uninterrupted access to Maia without Maia Units. This is also known as bring your own LLM (BYO LLM). | Studio Pro 11.12 |
| [Agent Instructions](/refguide/maia-agent-instructions/) and [Agent Skills](/refguide/maia-agent-skills/) | Shared context for Maia and other agents. | When all agents need to follow the same conventions and use the same domain knowledge. Both follow industry standards, making them compatible with any agentic tool that supports these standards. | Studio Pro 11.11 (Agent Skills), Studio Pro 11.12 (Agent Instructions) |

{{< /expandable-table >}}

You can combine these options. For example, you can use a custom AI provider for Maia in Studio Pro, and connect Maia to an external MCP server at the same time.

## Bring Your Own Agent {#byo-agent}

Bring your own agent (BYO Agent) lets you use an external AI agent, such as an AI coding assistant, with the same capabilities as Maia in Studio Pro. These agents can do everything that Maia can do in Studio Pro, such as generating and changing domain models, pages, and microflows. Studio Pro shows the changes in real time.

You can bring your own agent in the following ways:

* Run the agent in the Studio Pro terminal – In Studio Pro 11.18 and above, open the terminal with **View** > **Terminal** and start your agent there. 

    Studio Pro connects the agent to the app that is open through the Studio Pro MCP Server, so you do not have to configure the connection yourself. The MCP Server must be enabled. This is the recommended way. For more information, see the [Running an Agent in the Studio Pro Terminal](/refguide/studio-pro-mcp-server/#terminal) section of *Studio Pro MCP Server*.
    
* Connect an agent that runs outside Studio Pro – Enable the [Studio Pro MCP Server](/refguide/studio-pro-mcp-server/) and connect your agent to it. Use this option when your agent does not run in a terminal, for example, an agent in your IDE.

{{% alert color="info" %}}
In Studio Pro 11.10, the MCP Server cannot generate pages. For more information, see the [Limitations](/refguide/studio-pro-mcp-server/#limitations) section of *Studio Pro MCP Server*.
{{% /alert %}}

This approach has the following benefits:

* You can work from one tool. If you already use an AI agent for other parts of your work, such as code, documentation, or tickets, you can also use it for your Mendix app.
* The agent uses Maia capabilities to change your app. It works with Mendix documents, such as domain models and microflows.
* You review the changes in the Studio Pro editors and in the **Errors** pane, in the same way as changes from Maia in Studio Pro.
* Agent instructions and agent skills follow the `AGENTS.md` and Agent Skills standards. They work with Maia and with other agentic tools, so your external agent can use the same conventions as Maia.

The Studio Pro MCP Server runs locally on your workstation, so you do not need to be signed in to Studio Pro to use it. Mendix platform MCP servers require authentication with your Mendix account.

When you use an external agent, the agent uses tokens from your own LLM provider account. Usage and billing are managed by your LLM provider, not by Mendix.

To get started, see the [Running an Agent in the Studio Pro Terminal](/refguide/studio-pro-mcp-server/#terminal) and [Enabling the MCP Server](/refguide/studio-pro-mcp-server/#enabling-the-mcp-server) sections of *Studio Pro MCP Server*.

## Bring Your Own LLM {#byo-llm}

By default, Maia uses the Mendix platform AI service. This is the recommended option. It requires no configuration and includes Mendix platform optimizations.

If you configure a custom AI provider, [Maia Make](/refguide/maia-make/) sends its requests to the provider you select, such as Amazon Bedrock or an OpenAI-compatible endpoint. Custom AI provider settings are per developer and local to your workstation. You configure your provider once, and Maia uses it for all your apps. The settings are not committed to version control. Some Mendix platform optimizations may not be available with a custom provider.

To configure a custom AI provider, see the [Configuring a Custom AI Provider](/refguide/maia-make/#custom-provider) section of *Maia Make Capabilities*.

Bring your own LLM and bring your own agent are different options. With your own LLM, you keep working in the **Maia** pane, and only the model behind Maia changes. With your own agent, you work in the interface of that agent, and it uses its own model.

## Use Your Own Agent Without Studio Pro {#mendix-cli}

You can also use your own agent without Studio Pro. Mendix CLI, which is in Public Beta, has its own MCP server. Through it, an agent can explore, change, check, build, and run an app that is not open in Studio Pro.

An agent can use both the Mendix CLI MCP server and the Studio Pro MCP Server. Tell the agent which of the two to use, and do not change the same app through both at the same time. For more information, see [Use Mendix CLI with External AI Agents](/refguide/mendix-cli/ai-agents/).

## Extend Maia with External Tools {#extend-maia}

The [Maia MCP Client](/refguide/maia-mcp/#) lets Maia call tools from remote MCP servers during a conversation. For example, Maia can look up design assets or interact with a source code platform. Studio Pro includes a catalog of preset servers. In Studio Pro 11.17 and below, it also includes a preset connection to the Mendix Marketplace. In Studio Pro 11.18 and above, Maia has built-in Marketplace tools instead.

Tools from a new server are disabled by default, so you can choose which tools Maia has access to and enable only the ones you need.

## Example: From Plan to Implementation with an External Agent {#example}

The following example shows how you can combine the options. 

A team plans an app in Mendix Portal and uses an AI coding assistant to implement the stories in Studio Pro.

1. Create a plan in [Maia Spec](/developerportal/maia-spec/). Review the generated scope and the specs, then connect to Jira or to the Mendix planning tool.
2. Open the app in Studio Pro and [enable the Studio Pro MCP Server](/refguide/studio-pro-mcp-server/#enabling-the-mcp-server). Start your AI coding assistant in the [Studio Pro terminal](/refguide/studio-pro-mcp-server/#terminal), or connect it to the MCP Server from another tool.
3. Add an [AGENTS.md](/refguide/maia-agent-instructions/) file with your team conventions, such as naming rules and the modules that the agent must not change. Agent instructions guide the agent, but they do not enforce restrictions, so check the result in step 5.
4. In your AI coding assistant, ask the agent to get one story from the plan and implement it in a specific module.
5. Review the result in Studio Pro. Check the changed documents and the **Errors** pane, and run [Best Practice Recommender](/refguide/best-practice-recommender/).
6. Test the functionality and commit the changes.

Repeat steps 4 to 6 for each story. Implement one story at a time so each change stays small enough to review.

## Security and Control {#security-and-control}

Keep the following points in mind when you connect external AI tools:

* Authentication – The Studio Pro MCP Server runs locally and does not require you to be signed in to Studio Pro. Mendix platform MCP servers require authentication with your Mendix account.
* Agent permissions – When you start an agent in the Studio Pro terminal, Studio Pro starts it in protected mode by default. Protected mode uses the most restrictive sandbox and approval settings that the agent supports.
* Credentials – Store personal access tokens and API keys securely, for example, in environment variables. Do not commit them to version control.
* Tool access – Enable only the MCP tools Maia needs. Tools from new servers are disabled by default.
* Web access – Maia asks for your approval before it fetches web content. For more information, see [Maia Web Fetch](/refguide/maia-web-fetch/).
* Data – When you use an external agent or a custom AI provider, your prompts and project context go to that provider. Check that the provider meets the data requirements of your organization. For information on the services that Maia uses by default, see the [Maia Third-Party Services](/refguide/mendix-ai-assistance/#maia-third-party-services) section of *Mendix AI Assistance (Maia)*.
* Review – Changes from an external agent are regular changes to your app. Review all changes before you commit them.

## Read More

* [Studio Pro MCP Server](/refguide/studio-pro-mcp-server/)
* [Agentic Development with Mendix CLI](/refguide/mendix-cli/)
* [Maia MCP Client](/refguide/maia-mcp/)
* [Introduction to Agentic Development](/refguide/introduction-to-agentic-development/)
* [Mendix AI Assistance (Maia)](/refguide/mendix-ai-assistance/)
