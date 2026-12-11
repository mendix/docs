---
title: "Graph Studio Integration"
url: /agents/agents-kit-2/reference-guide/graph-studio-integration/
linktitle: "Graph Studio Integration"
description: "Agents Kit 2: Reference documentation for the Graph Studio Integration module, which connects agents in a Mendix app to Siemens Graph Studio graphmarts through the Model Context Protocol (MCP)."
---

## Introduction

The [Graph Studio Integration](https://marketplace.mendix.com/link/component/312366) module connects GenAI agents in your Mendix app to Siemens Graph Studio graphmarts through the [Model Context Protocol (MCP)](/agents/mcp/). Agents query the graph data with SPARQL, so end users of your app can chat about the data in a graphmart.

### Features

Graph Studio Integration has the following features:

* **Graph Studio MCP connection** – Agents connect to a Graph Studio instance through its MCP server, using Basic authentication. Once connected, agents run SPARQL queries against the graphmart to answer natural language questions.
* **Agent template** – `Agent_Graph_Template` is a preconfigured agent with settings for graph querying. It works with Mendix Cloud GenAI and Azure AI Foundry as model providers.
* **Evaluator template** – `GraphEvaluator` is an evaluator for [agent evaluation](/agents/agents-kit-2/reference-guide/agent-editor/experimental-features/#evaluation) in Agent Editor.
* **AI assistant skills** – Three skills help you set up the integration, describe the graphmart in the agent's system prompt, and generate evaluation test cases. Both [Maia](/refguide/maia-agent-skills/) and external AI assistants, such as Claude Code, can use them. For more information, see [AI Assistant Skills](#skills).

### Limitations {#limitations}

Graph Studio Integration has the following limitations:

* **One graphmart per agent** – The graphmart URI is part of the agent's system prompt, so each agent works with one graphmart.
* **Read-only access through the prompt only** – The agent's system prompt allows only SPARQL queries that read data, such as `SELECT` queries. The Graph Studio MCP server also supports write operations, such as `INSERT`, `UPDATE`, and `DELETE`, so read-only access isn't enforced technically. Use a Graph Studio account with read-only permissions.
* **One MCP tool** – The Graph Studio MCP server exposes one tool, named `tool`, for all graph operations. You can't enable or disable individual Graph Studio capabilities at the MCP level.
* **Basic authentication only** – The Graph Studio MCP server uses Basic authentication with a username and password.

### Prerequisites {#prerequisites}

Before using Graph Studio Integration, make sure you have the following:

* Access to a Siemens Graph Studio instance with one or more graphmarts that contain data, the URL of its MCP server, and the username and password of an account, preferably with read-only permissions
* Access to a text generation model (LLM) on Mendix Cloud GenAI or Azure AI Foundry

### Dependencies {#dependencies}

The Graph Studio Integration module is [compatible with Agents Kit 2](/agents/agents-kit-2/#components), so make sure to use an app running on Studio Pro 11.18 or above.

Graph Studio Integration requires the Agents Kit 2 modules, including [Agent Editor](/agents/agents-kit-2/reference-guide/agent-editor/) version 2.8.0 or above, so make sure they're installed in your app.

## Installation

Follow the instructions in [Using Marketplace Content](/appstore/use-content/) to install the [Graph Studio Integration](https://marketplace.mendix.com/link/component/312366) module, and add any required modules listed under [Dependencies](#dependencies).

The module ships the agent (`Agent_Graph_Template`) and the evaluator (`GraphEvaluator`) as templates, so they're excluded from the project and aren't linked to a model or an MCP service. You can copy them into a module of your own, or let the `graph-setup` skill do this for you.

## Configuration

You can set up the integration with the help of an AI assistant, or manually.

### Setting Up with an AI Assistant {#setup-assistant}

To set up the integration with an AI assistant, do the following:

1. Connect your AI assistant to the Graph Studio MCP server. For Maia, add the server in Maia's MCP settings, with Basic authentication. Without this connection, the assistant can't run queries against the graphmart later in the setup. For more information, see [Connecting AI Assistants to Graph Studio](#assistant-connections).
2. Ask Maia or an external AI assistant to use the `graph-setup` skill.
3. Follow the guided setup. The assistant checks each step before it continues.
4. Run the end-to-end test at the end of the setup to validate the integration.

### Setting Up Manually {#setup-manual}

To set up the integration manually, do the following:

1. Set the Graph Studio constants: `GraphStudio_Endpoint`, `Username`, and `Password`. Set the values in a configuration or per environment rather than in the constant defaults. For more information, see the [Constants](/refguide/configurations-tab/#constants) section of *Configurations Tab* and the [Constants](/developerportal/deploy/environments-details/#constants) section of *Environment Details*.
2. Create a consumed MCP service in your module that uses the `GraphStudio_Endpoint` constant and the `GetCredentials_GraphMCP` microflow, and test the connection in its playground. For more information, see [Configuring Consumed MCP Service](/agents/agents-kit-2/reference-guide/agent-editor/#define-mcp).
3. Configure a model document and its constants for your model provider, and test it.
4. Create an agent by duplicating `Agent_Graph_Template` into your module, and link it to your model and MCP service.
5. Run the `graphmart-discovery` skill to generate a summary of the graphmart schema. If you're experienced with Graph Studio, you can explore the schema yourself in Graph Studio instead.
6. Fill in the system prompt placeholders with information about your graphmart. For more information, see [Filling In the System Prompt](#system-prompt).
7. Test the agent in the playground.

### Authentication {#authentication}

The `GetCredentials_GraphMCP` microflow builds the Basic authentication header from the `Username` and `Password` constants at runtime. Credentials aren't stored in agent documents.

### Filling In the System Prompt {#system-prompt}

The system prompt of `Agent_Graph_Template` has three placeholders. Fill them in with information about your graphmart:

* `<GRAPHMART_URI>` – The URI of the graphmart that the agent queries. It appears several times in the prompt, so replace every occurrence with the same value.
* `<GRAPH_SUMMARY>` – A schema summary of the graphmart, with all classes and their instance counts, the relationships between classes, and the available properties. The agent uses it to build accurate SPARQL queries. The `graphmart-discovery` skill generates this summary.
* `<DOMAIN_GUIDANCE>` – Guidance for your domain and use case, such as what the data represents, common SPARQL `PREFIX` declarations, explanations of key classes and properties, how entities are labeled, and definitions of business terms that users refer to.

Mendix recommends filling in the placeholders with an AI assistant, such as Maia or Claude Code, using the module's skills. For example, you can send prompts like these to the assistant:

* "Set up an agent that connects to my Siemens Graph Studio environment."
* "I need an agent that has information about my graphmart."

## AI Assistant Skills {#skills}

The module includes three skills for setting up and working with the integration. Maia and external AI assistants, such as Claude Code, can use them.

### graph-setup {#graph-setup}

The `graph-setup` skill guides you through the whole setup, from the Graph Studio connection to end-to-end testing. It covers the following steps:

* Setting up the constants and credentials
* Smoke testing the MCP connection
* Configuring the model provider
* Creating an agent from the template
* Discovering the graphmart structure
* Filling in the system prompt with information about the graph
* Validating that the integration works

For example, send this prompt to the assistant: "Set up an agent that connects to my Siemens Graph Studio environment."

### graphmart-discovery {#graphmart-discovery}

The `graphmart-discovery` skill analyzes the graphmart and generates the schema summary for the `<GRAPH_SUMMARY>` placeholder in the agent's system prompt. It's an alternative to exploring the schema manually. The assistant must be connected to the Graph Studio MCP server to use this skill. For more information, see [Connecting AI Assistants to Graph Studio](#assistant-connections). The skill runs three SPARQL queries:

* Classes and their instance counts
* Relationships between classes
* Properties available on each class

For example, send this prompt to the assistant: "Give my agent information about the data in my graphmart."

### graph-evaluation {#graph-evaluation}

The `graph-evaluation` skill generates test cases for [agent evaluation](/agents/agents-kit-2/reference-guide/agent-editor/experimental-features/#evaluation) in Agent Editor. The assistant must be connected to the Graph Studio MCP server to use this skill. Through this connection, it retrieves the queries saved in the graphmart and runs them. Each test case pairs a question with a ground truth answer taken from the graph. The skill uses a copy of the `GraphEvaluator` template, linked to a model, in your agent's module.

For example, send this prompt to the assistant: "Create test cases for my graph agent from the queries in my graphmart."

### Connecting AI Assistants to Graph Studio {#assistant-connections}

Maia and external AI assistants can both use the skills to guide you through the setup, and to read and edit agent documents, including system prompts.

To run queries against Graph Studio, such as for the `graphmart-discovery` and `graph-evaluation` skills, Maia needs its own connection to the Graph Studio MCP server. Your app's consumed MCP service doesn't give Maia access. Add the Graph Studio MCP server in Maia's MCP settings, with an `Authorization` header that contains the Basic authentication credentials. For more information, see [Maia MCP](/refguide/maia-mcp/).

External AI assistants, such as Claude Code, work with Studio Pro through the Studio Pro MCP Server. They also need their own connection to the Graph Studio MCP server, for example in the `mcp.json` file in Visual Studio Code.

## Security Considerations {#security}

Follow these recommendations to keep the integration secure:

* **Store credentials in constants** – Store the Graph Studio credentials in the `Username` and `Password` constants. Don't set them as default values in the module. Instead, set them in a configuration when you run the app locally, and per environment when you deploy it. For local configurations, choose **Private** so the values aren't committed to the repository. In Mendix Cloud, set **Mask** to **Yes** to hide the values in the Mendix Portal. For more information, see the [Constants](/refguide/configurations-tab/#constants) section of *Configurations Tab* and the [Constants](/developerportal/deploy/environments-details/#constants) section of *Environment Details*.
* **Use read-only accounts** – Mendix recommends using a Graph Studio account with read-only permissions.
* **Keep credentials out of prompts** – Never include credentials in agent system prompts. Consumed MCP services retrieve the credentials at runtime with the credentials microflow configured in the service. For more information, see [Configuring Consumed MCP Service](/agents/agents-kit-2/reference-guide/agent-editor/#define-mcp). The `GetCredentials_GraphMCP` microflow in the Graph Studio Integration module is an example of this microflow.
* **Keep the read-only prompt instructions** – The agent's system prompt tells the agent to only read data. It also describes how to build the payload for the Graph Studio tool so that the agent runs only SPARQL queries that read data (`SELECT`, `ASK`, `CONSTRUCT`, and `DESCRIBE`) and no other action types.

## Read More

* [Agent Editor](/agents/agents-kit-2/reference-guide/agent-editor/)
* [MCP Client](/agents/agents-kit-2/reference-guide/mcp-modules/mcp-client/)
* [Maia Agent Skills](/refguide/maia-agent-skills/)
