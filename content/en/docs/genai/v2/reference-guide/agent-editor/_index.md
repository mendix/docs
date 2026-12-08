---
title: "Agent Editor"
url: /agents/agents-kit-2/reference-guide/agent-editor/
linktitle: "Agent Editor"
description: "Agents Kit 2: Reference documentation for the Agent Editor module, which enables defining agents as version-controlled documents in Studio Pro."
aliases:
  - /agents/reference-guide/agent-editor/
  - /agents/genai-for-mx/agent-editor/
  - /appstore/modules/genai/genai-for-mx/agent-editor/
---

## Introduction

The [Agent Editor](https://marketplace.mendix.com/link/component/257918) module enables you to develop, test, and optimize GenAI use cases by creating [agents](/agents/glossary/#agent) that interact with large language models (LLMs).

With the Agent Editor module, you can define agents at design time in Studio Pro and manage their lifecycle as part of your app by leveraging existing platform capabilities such as Model documents, version control, and deployment capabilities. Define and develop agents locally, then deploy them directly to cloud environments using the app model.

Agent Editor is compatible with the Agent Commons module. Using this module, you can define and manage prompts, microflows (as tools), external Model Context Protocol (MCP) servers, knowledge bases, and large language models to build agentic patterns that support your business logic. Additionally, you can define variables that act as placeholders for data from the app session context. These placeholders are replaced with actual values when the end-user interacts with the app.

The Agent Editor module includes a Studio Pro extension that you can use to define GenAI agents as documents in the app model. The Agent Editor Commons module, which is installed as part of the same package, includes logic and activities to call these agents from microflows in a running app.

{{% alert color="info" %}}

Currently, Agent Editor supports two providers for text generation models: Mendix Cloud GenAI and Azure AI Foundry. For knowledge bases, it currently supports only Mendix Cloud GenAI. Support for other platforms, such as OpenAI and Amazon Bedrock, is planned for future releases.
{{% /alert %}}

### Typical Use Cases {#use-cases}

Typical use cases for Agent Editor include:

- Defining and maintaining agent behavior as part of the app model in Studio Pro, including prompts, models, tools, and knowledge bases.

- Building agentic patterns directly in a Mendix app that rely on LLM interactions, microflow tools, MCP services, and knowledge base retrieval, while keeping configuration close to the app logic.

- Supporting team-based development workflows where agent definitions are version-controlled, reviewed, tested locally, and deployed together with the app to cloud nodes.

### Features {#features}

Agent Editor helps teams design, test, and ship agents as part of their app lifecycle in Studio Pro.

Agent Editor provides the following features:

- Agent-specific Studio Pro documents for agent definitions and related dependencies, including text generation models, knowledge bases, and consumed MCP services.
- Prompt authoring with placeholder support, so runtime values from user or context objects can be injected during execution.
- Tool and knowledge base configuration directly in Agent Editor, including activation toggles for fast iteration and comparison.
- Built-in local test functionality from Studio Pro to validate prompts and agent behavior before release.
- Microflow integration through the **Call Agent** toolbox action under the **Agent Editor** category.
- Agent definitions as app-model documents under version control, making changes traceable and allowing rollback to previously committed states when needed.
- Deployment together with the app model, with environment-specific flexibility through constant overrides.
- Agentic development with Maia – Through conversation, you can set up all the building blocks your agent depends on (Models, Knowledge Bases, Consumed MCP Services, and microflow tools), create Published MCP Services to expose your app logic, and refine your agent's prompts and tool configuration. Maia can also install or update missing or incompatible Agents Kit modules to compatible Marketplace versions. This feature is available in Agent Editor version 2.5.1 and above.
- Agent evaluation (experimental) – You can test your agent systematically with test cases, review pass and fail results, and refine the system prompt based on suggestions. This feature is available in Agent Editor version 2.8.0 and above. For more information, see [Agent Evaluation](/agents/agents-kit-2/reference-guide/agent-editor/experimental-features/#evaluation).
- Exposing agents to external MCP clients through [Published MCP Services](#expose-agents), so Mendix apps or external resources can call them.

### Dependencies {#dependencies}

This page documents Agent Editor module versions [compatible with Agents Kit 2](/agents/agents-kit-2/#core-modules), so make sure to use an app running on Studio Pro 11.12 or above.

The following modules are required dependencies for the supported capabilities of Agent Editor and need to be installed:

- [Administration](https://marketplace.mendix.com/link/component/23513)
- [Agent Commons](https://marketplace.mendix.com/link/component/240371)
- [Atlas Core](https://marketplace.mendix.com/link/component/117187)
- [Community Commons](https://marketplace.mendix.com/link/component/170)
- [Conversational UI](https://marketplace.mendix.com/link/component/239450)
- [Data Widgets](https://marketplace.mendix.com/link/component/116540)
- [Encryption](https://marketplace.mendix.com/link/component/1011)
- [GenAI Commons](https://marketplace.mendix.com/link/component/239448)
- [MCP Client](https://marketplace.mendix.com/link/component/244893)
- [Nanoflow Commons](https://marketplace.mendix.com/link/component/109515)
- [Web Actions](https://marketplace.mendix.com/link/component/114337)

Depending on the LLM and Knowledge bases used in your setup, you need to install the corresponding provider module for the app logic to work.

- [Mendix Cloud GenAI Connector](https://marketplace.mendix.com/link/component/239449) for Mendix Cloud GenAI resources (text generation and knowledge bases)
- [OpenAI Connector](https://marketplace.mendix.com/link/component/220472) for Azure AI Foundry resources (text generation model deployments supporting chat completions)

If you configure [Published MCP services](#published-mcp-service) or [expose agents](#expose-agents), install the [MCP Server](https://marketplace.mendix.com/link/component/240380) module.

In addition, ensure the following widgets are available in your app:

- [Events Widget](https://marketplace.mendix.com/link/component/224259)
- [Markdown Viewer Widget](https://marketplace.mendix.com/link/component/230248)

## Installation {#installation}

If you are starting from a blank app or adding agent-editing functionality to an existing app, manually install the [Agent Editor](https://marketplace.mendix.com/link/component/257918) package from Mendix Marketplace. After downloading, you might see a warning asking for permission to add an extension to your app. Click **Trust module and enable extension** in the pop-up to install Agent Editor.

Before proceeding, ensure your app includes the latest versions of the required [dependencies](#dependencies). Follow the instructions in [Using Marketplace Content](/appstore/use-content/) to install Agent Editor.

If you have Agent Editor version 2.5.1 or above, you can ask Maia to check that your app's modules are compatible with Agents Kit 2. For example, you can ask, "Fix my Agents Kit" or "Make my app compatible." Maia reports the status of each module (compatible, incompatible, or missing) and installs or updates required modules to compatible Marketplace versions.

Installation adds two modules to your app:

- **Agent Editor** in the **Add-ons** folder. This module contains the Studio Pro extension that adds the new document types and editors.
- **Agent Editor Commons** in the **Marketplace modules** folder. This module contains the logic to call agents from microflows.

The detailed functionality of these modules is explained in the following sections of this page.

### First-Time Setup {#setup}

After installing the modules, complete the following setup before defining the model and Agent documents:

1. Exclude the `/agenteditor` folder from version control.
   In Studio Pro, go to **App** > **Show App Directory in Explorer**. In the file explorer, edit the `.gitignore` file and add `/agenteditor` on a new line. This folder contains log files and should not be tracked in Git.
2. Ensure the encryption key is configured in **App** > **Settings** > **Configuration** in Studio Pro.
   Ensure it is 32 characters long. For more information, see the [EncryptionKey Constant](/appstore/modules/encryption/#encryptionkey-constant) section of _Encryption_.
3. Configure startup import logic.
   Select `ASU_AgentEditor` as your [after-startup microflow](/refguide/runtime-tab/#after-startup) in **App** > **Settings** > **Runtime**. Alternatively, add it to your existing after-startup microflow.
4. Enable extension features by going to **View** > **Extensions**. Enable the following:
   - `runtime-configuration-private` permission for the extension to access private constant values that were set in Studio Pro app settings. The extension uses constant values to connect with LLM model providers or MCP servers.
   - `register-ai-tools` permission for Maia to be able to create, edit, and iterate on Mendix agents entirely through conversation in Studio Pro. This setting is only available in Agent Editor version 2.4.0 and above.

## Configuration {#configuration}

To use Agent Editor functionalities in your app, you must perform the following tasks in Studio Pro:

1. Define the model.
2. Define the agent with a prompt, context entity, and model settings.
3. Define and add tools and knowledge bases.
4. Test the agent.
5. Include the agent in the app logic.
6. Deploy the agent to cloud environments.
7. Improve the agent in the next iterations.

You can perform all the above manually in Studio Pro, or, if you have Agent Editor version 2.4.0 or above, with the assistance of Maia. Simply describe what you want to build and Maia will guide you through the configuration steps.

For a step-by-step tutorial, see [Create an Agent with Agent Editor](/agents/agents-kit-2/how-to/create-agent-with-agent-editor/).

### Defining the Model {#define-model}

With Agent Editor, you can define the model as a document in your app model. You can link this model to one or more agents in your app. Defining a Model document is mandatory. Without a Model document, the agent you configure in the next steps cannot run.

Currently, the Agent Editor supports text generation models provided by Mendix Cloud GenAI and Azure AI Foundry.

Model configuration is document-based and can be managed directly in Studio Pro:

- Add a Model document from the **App Explorer** at the module level. Right-click the module or folder where you want to create your Model document, select **Add other**, and find Model in the bottom section.
- Select the provider and follow the provider-specific configuration:

#### For Mendix Cloud GenAI {#define-model-mendix}

- Configure the **Model key** with a String constant that contains the key for a text generation resource. Obtain this key from the [Mendix Cloud GenAI Portal](https://genai.home.mendix.com).
- After you select the key, model metadata is imported and shown in the editor.
- Click **List Models** to validate the connectivity. A table shows the available models in the resource.

#### For Azure AI Foundry {#define-model-azure}

Select the **Authentication** type and configure the fields for that type:

- **API key** – Authenticate with an Azure API key.
  - Configure the **Project endpoint** and **API key**, each with a String constant. Obtain the **Project endpoint** and **API key** from the [Azure AI Foundry Portal](https://ai.azure.com/home). For more information, refer to [OpenAI Connector](/agents/agents-kit-2/reference-guide/external-connectors/openai/#azure-resource-name).
  - Click **List deployments** to validate the connectivity. A table shows all the available model deployments in the Azure AI resource. Note that only deployments that support chat completions are currently usable by Agents in a Mendix app.
- **Microflow** – Get the credentials from a microflow at runtime. Use this type when your organization requires other credentials than an API key, such as Microsoft Entra ID tokens, or when requests go through an API gateway, such as Azure API Management.
  - Configure the **Endpoint** with a String constant. The endpoint is the base URL in front of `/openai`, for example, `https://your-resource-name.openai.azure.com` or the URL of your API gateway. Do not use a project endpoint.
  - Select a **Credentials microflow** that returns the HTTP headers to authenticate requests. The microflow must return a list of `System.HttpHeader` objects and have either no input parameters or a single `OpenAIConnector.Configuration` parameter. For more information, see [Authenticating with a Microflow](/agents/agents-kit-2/reference-guide/external-connectors/openai/#get-credentials-microflow).
  - In the **Deployments** section, click **Add deployment** to add each deployment name that agents and evaluators can select. Enter each deployment name exactly as it appears in Azure. You can copy and paste the names directly from Azure. With this authentication type, deployments cannot be listed automatically.

  The playground in Studio Pro calls the credentials microflow without a signed-in user. If the microflow relies on credentials of the signed-in user, such as the user's Microsoft Entra token, testing the agent in the playground fails. To test in the playground, make the microflow return other credentials when no user is signed in, for example, an app token. Alternatively, test the agent in the running app as a signed-in user.

{{% alert color="info" %}}
The value you use for a constant in Studio Pro can be different from the value used in cloud environments. Constant values can be overridden per environment during deployment. For example, you can locally connect to a text generation resource using a different key than the one used for production.
{{% /alert %}}

### Defining the Agent With a Prompt, Context Entity, and Model Settings {#define-agent}

After defining the model, define the Agent document and configure the prompts and context. This configuration is mandatory for the agent to run.

Defining an agent is also document-based and can be configured using Agent Editor:

- Add an Agent document from the **App Explorer** at the module level. Right-click the module or folder where you want to create your Agent document, then select **Add other** > **Agent**.
- Select a **Model** document for the agent to call a text generation resource. Depending on the platform chosen, an additional drop-down list will appear to select a model version (Mendix Cloud GenAI) or deployment (Azure AI Foundry). Make sure the agent is set up to use a text generation model.
- Configure the **System prompt**. Additionally, define a **User prompt** for task-style execution. In both prompts, include placeholders with double braces (for example, `{{variable}}`).
- When you use placeholders, select a **Context entity** to resolve values at runtime. The placeholders used within the prompts must match the attribute names of the selected entity so that attribute values can be inserted instead of the placeholders at runtime.
- Optionally, adjust the **Model settings** as needed (maximum tokens, temperature, and TopP), based on the supported ranges of the model provider.

You can also check out template agents in the **USE_ME** folder of the **AgentEditorCommons** module.

For more information about prompts and prompt engineering, see [Prompt Engineering](/agents/prompt-engineering/).

Selecting a model is mandatory. You can save the document without it, but if the model configuration is incomplete, Studio Pro shows consistency errors. These errors block running the app locally, cloud deployment, and agent testing in later steps.

### Defining and Adding Tools and Knowledge Bases {#define-tools}

To extend the capabilities of your agent, you can add tools directly in Agent Editor. In Agent Editor, microflows and (external) MCP services can be added as tools to let the agent act dynamically and autonomously, or to access specific data based on input it determines. When the agent is invoked, it uses the function calling pattern to execute the required microflow by using the input specified in the model response. For more technical details about microflow tools and function calling behavior, see [Function Calling](/agents/function-calling/).

#### Configuring Consumed MCP Service {#define-mcp}

To use MCP tools, first create a consumed MCP service document in your module by selecting **Add other** > **Consumed MCP service** in the **App Explorer**.

In the consumed MCP service document, configure the following fields:

- **Endpoint**: This is the URL where the server can be reached. Create or select the String constant that contains your MCP endpoint.
- **Credentials microflow** (optional): Select this when the server requires authentication. The microflow must return a list of `System.HttpHeader` objects. Input parameters are not allowed.
- **Protocol version**: Select the version used by your server. Typical values are `v2025_03_26` for MCP servers that support streamable HTTP transport and `v2024_11_05` for SSE-type servers.

To validate the configuration, click **List tools** in the **Tools** section of the consumed MCP service document. If the connection succeeds, the list of exposed tools is shown.

In the consumed MCP service playground, authentication headers are used only to explore tools from Studio Pro and are not stored. Set up a credentials microflow to pass authentication headers at runtime.

#### Adding Tools to the Agent {#add-tools}

Add tools in the **Tools** section of Agent Editor by clicking **New** and selecting a tool type.

You can choose from the following tool types:

- **Microflow tool**: Select a microflow that returns a string. Provide a **Name** and **Description** so that the LLM can determine when to use the tool.
- **MCP tool**: Select a consumed MCP service in the tool configuration.

In Agent Editor, you can temporarily disable and re-enable tools using the **Active** checkbox. This is useful while iterating and testing the agent behavior with different tool combinations or descriptions. Only enabled tools are usable by the agent at runtime when called in the app.

Configure [tool choice](/agents/agents-kit-2/reference-guide/commons/#enum-toolchoice) to control how the agent behaves with regard to tool calling.

#### Configuring Knowledge Base Document {#define-knowledgebase}

Knowledge bases are configured as separate documents and can then be linked to agents.

To configure a knowledge base, create the document in your module by selecting **Add other** > **Knowledge base** in the **App Explorer**.

Currently, only Mendix Cloud GenAI knowledge bases are supported.

In the Knowledge base editor:

- Set the **Knowledge base key** by creating or selecting a String constant in your module.
- After you select the key, verify that the knowledge base details are imported and shown.
- Optionally, click **List collections** to test the connection and see the available collections from the knowledge base resource under **Configured Collections**.

#### Linking Knowledge Bases to the Agent {#add-knowledgebase}

To link a knowledge base to an agent, use the **Knowledge bases** section in Agent Editor and click **New**.

In the knowledge base entry:

- Select the configured knowledge base document in the **Knowledge base**.
- In **Collection**, select one of the available collections from the drop-down list. Alternatively, type or paste a collection name to reference a collection that does not exist yet.
- Provide **Name** and **Description** so the LLM can determine when to use this knowledge base. This serves the same purpose as naming tools.
- Optionally configure retrieval settings:
  - **Max results** controls the maximum number of chunks returned in a single retrieval.
  - **Min similarity** sets the cosine-similarity threshold between 0 and 1. Higher values (for example, 0.8) are stricter than lower values (for example, 0.2).

You can temporarily disable and re-enable knowledge base links using the **Active** checkbox. This helps when comparing retrieval behavior during rapid iteration. Only enabled knowledge bases are usable by the agent at runtime when called in the app.

{{% alert color="info" %}}
Currently, MCP tools support whole-server integration only. Selecting individual tools from the server is not yet supported.
{{% /alert %}}

### Testing the Agent {#test-agent}

Agent Editor provides a **Test** button to run test calls by using your local app at runtime.

Testing is available when the following conditions are met:

- The app model has no consistency errors in Studio Pro (as shown in the **Errors** pane).
- The app is running locally.
- The after-startup logic (mentioned in the [First-Time Setup](#setup) section) has run successfully.
- The text generation resource configured in the Model document is reachable. You can verify this by clicking **Test** on the Model document.

If you change the agent definition (for example, by updating the system prompt or adding or removing tools), restart the local app runtime before testing again. Agent Editor provides a UI indication for this, but Mendix recommends accounting for it explicitly while iterating.

When these conditions are met, you can use the test functionality to validate prompt behavior and configuration before integrating the agent into app logic.

If a call fails during testing, a generic error message is shown in the Agent Editor UI. Detailed error information is available in the running app console in Studio Pro (the **Console** pane), similar to errors you would inspect while testing the app itself.

{{% alert color="info" %}}
Streaming and user permissions for tools and knowledge bases can be configured, but these settings are not reflected in the playground in Studio Pro. They are applied at runtime when calling an agent defined in Studio Pro.
{{% /alert %}}

### Including the Agent in the App Logic {#call-agent}

Include an agent in the app logic by calling it from a microflow. Agent Editor provides **Call Agent** toolbox actions in the **Agent Editor** category:

- **Call Agent without History** focuses on single-call, task-style execution
- **Call Agent with History** supports conversational scenarios with multiple messages

When configuring the action, select the Agent document so that the right agent is called. If your prompts use variable placeholders, pass a context object to the action. This object must be of the selected context entity type so that placeholders can be resolved at runtime.

For **Call Agent without History**, you can optionally pass a `Request` object to set request-level values and a `FileCollection` object with files to send along with the user message to use vision or document chat capabilities. For **Call Agent with History**, the `Request` object is mandatory because it contains the previous messages from the conversation. Support for files and images depends on the underlying large language model. Refer to the documentation of the specific connector.

The output is a `GenAICommons.Response` object, aligned with the GenAI Commons and Agent Commons domain models and actions. You can use this object for further logic. Additionally, all agents created via the Agent Editor extension are integrated with other Mendix offerings, such as the [Token consumption monitor](/agents/agents-kit-2/reference-guide/conversational-ui/#snippet-token-monitor) or the [Traceability](/agents/agents-kit-2/reference-guide/conversational-ui/#traceability) feature from [ConversationalUI](/agents/agents-kit-2/reference-guide/conversational-ui/).

You can also invoke agents from workflows using the [AI Agent Task](/refguide/ai-agent-task/) element. The AI Agent Task calls a microflow that you configure. Inside that microflow, use one of the **Call Agent** toolbox actions described above to call the agent and return the result to the workflow.

### Including the Agent in a Conversational User Interface {#conversational-ui}

Pages and Snippets are building blocks for chat-type UI patterns that exist in the [ConversationalUI module](/agents/agents-kit-2/reference-guide/conversational-ui/). The central entity is the `ChatContext`, which represents a user-agent chat session. When using Agent Editor, to instantiate a new `ChatContext`, use the **New Chat for Agent** action in the microflow to open the chat page and pass the Agent document. Configure the Agent document as the input parameter for this action. For more information, see [Conversational UI patterns](/agents/agents-kit-2/reference-guide/conversational-ui/#chat-context-operations).

### Deploying the Agent to Cloud Environments {#deploy-agent}

Agents created with Agent Editor are documents in the app model. This means they are packaged and deployed together with the rest of the app whenever a deployment is performed.

Environment-specific flexibility is provided through constants. Values such as the model key, knowledge base key, or custom MCP endpoint can be overridden per app environment during the deployment process. For details, see [Environment Details: Constants](/developerportal/deploy/environments-details/#constants).

Agents created in Studio Pro (using Agent Editor) are visible in the Agent Commons UI, but they are not editable there.

### Improving the Agent in Next Iterations {#improve-agent}

To change any agentic logic, update the Agent documents (and related documents) in the app model in Studio Pro. Then deploy the app to the cloud node again so the changes can take effect.

Use version control to view and restore previous agent versions. This lets you inspect earlier committed states of the Agent document and related documents, compare changes over time, and restore configurations as needed.

## Configuring Published MCP Services {#published-mcp-service}

You can publish an MCP server from Agent Editor to expose tools from your app to external agents and other MCP clients. This configuration uses the [MCP Server module](/agents/agents-kit-2/reference-guide/mcp-modules/mcp-server/). For detailed information about securing an MCP server, see the MCP Server module documentation.

To create a published MCP service, right-click the module or folder where you want to create the document in the **App Explorer**, then select **Add other** > **Published MCP service**.

In the published MCP service document, configure the following fields:

- **Name**: Enter the name of the MCP service.
- **Version**: Enter a version for the MCP service in semantic versioning format. This defaults to `1.0.0`.
- **Endpoint**: Enter the path to append to the app URL. External MCP clients use this endpoint to connect to the service. The endpoint path may only contain lowercase letters, numbers, hyphens, underscores, and forward slashes.
- **Protocol version**: Select the MCP protocol version that connecting clients must support. This defaults to `v2025_03_26`.
- **Requires authentication**: Select whether MCP clients must be authenticated. Mendix recommends setting up authentication if the Mendix application is reachable outside of your local environment. If set to **No**, the MCP service is accessible to anyone without authentication. When authentication is required, select a microflow that authenticates incoming requests. The microflow input can only be `System.HttpRequest` and/or `MCPServer.McpServer`, and its output must be `System.User`. Return empty if authentication fails.
- **Authorization server URL**: Optionally, when authentication is required, enter the issuer URL of the OAuth authorization server where MCP clients obtain access tokens. Your authentication microflow must validate the tokens. For more information, see [Enable OAuth](/agents/agents-kit-2/reference-guide/mcp-modules/mcp-server/#oauth).
- **Scopes**: Optionally, when an authorization server URL is set, enter the scopes that MCP clients should request, separated by spaces.

To add tools, click **New** in the **Tools** section and configure the following fields:

- **Microflow**: Input parameters can only be primitives and/or `MCPServer.Tool`. The return type must be a String or `MCPServer.TextContent`.
- **Name**: The tool name must be unique within the same published MCP service. The tool name may only contain ASCII letters, numbers, underscores, hyphens, and dots.
- **Description**: A description of the tool so external agents can determine when to use it.
- **Title**: Optionally, provide a human-readable title for the tool for display purposes.
- **Schema**: Optionally, provide a schema that matches the microflow input parameters. If you leave the schema empty, it is extracted from the microflow's input parameters and all parameters are set as required.

### Exposing Agents {#expose-agents}

You can expose an agent through a published MCP service, so external MCP clients, such as other agent frameworks and Mendix apps, can send messages to it. Each exposed agent appears as one tool on the MCP server. A published MCP service can expose several agents, and you can expose one agent on several published MCP services.

To expose an agent, do the following:

1. Open the Agent document and, on the **Build** tab, click **Expose agent via MCP** in the header bar. Alternatively, right-click the Agent document in the **App Explorer** and select **Expose agent via MCP**.
2. Select an existing published MCP service document or create a new one.
   The document opens in a new tab with the **Add agent** dialog open and the agent and it's send message tool name prefilled.
3. Add a description, which explains what the agent does, so MCP clients can decide when to call it.
4. Click **OK**. The agent is added to the **Agents** table of the published MCP service document.

To remove an exposed agent, remove its entry from the **Agents** table of the published MCP service document. The agent stays exposed on other published MCP services.

Additionally, configure the endpoint, version, and authentication of the published MCP service as described in [Configuring Published MCP Services](#published-mcp-service). These settings apply to all agents on the document. After you change an exposed agent or its description, restart the app so the changes take effect.

{{% alert color="warning" %}}
All agents on a published MCP service share its authentication. Any caller who is authenticated for the service can call every agent on it. Expose agents with different sensitivity on separate published MCP services.
{{% /alert %}}

## Known Limitations {#limitations}

- Currently, Agent Editor supports Mendix Cloud GenAI and Azure AI Foundry for text generation models and Mendix Cloud GenAI for knowledge bases. Support for other providers, such as OpenAI and Amazon Bedrock, is planned for a future release.
- Support for Mac users is limited. Some functionalities might not work, such as doing a test call for Model documents. Mendix recommends using Studio Pro on Windows to use all features of Agent Editor.
- MCP tool support is limited to whole-server integration. Selecting individual tools from a consumed MCP service to be added to an agent is not yet supported. That also means that the tool choice option `Tool` can only refer to a microflow tool currently.
- Published MCP services support tools & agents only. Adding prompts is currently not supported.
- Exposed agents support only single-turn calls. Every call starts a new conversation, and streaming is not supported. A call is cut off after 30 seconds.
- Only agents defined in Studio Pro can be exposed via MCP.
- If a document referenced by an Agent document is excluded, Studio Pro shows a consistency error. These consistency errors may not be resolved automatically when you include the excluded document again. Resolve this by synchronizing the app directory (<kbd>F4</kbd>) or by making a small change in any agent-related document (for example, add a character to a system prompt and remove it again).
- The extension creates a `/agenteditor` log folder in the app directory. This folder is not excluded from version control automatically when you include the module from Marketplace. Add this folder to `.gitignore` manually, as described in the [First-time setup](#setup) section.
- Streaming and user permissions for tools and knowledge bases can be configured, but these settings are not reflected in the playground in Studio Pro. They are applied at runtime when calling an agent defined in Studio Pro.

## Troubleshooting {#troubleshooting}

### Testing the Agent From Studio Pro Results in an Error

This error is typically due to incorrect model configuration or an exception originating from the API call of the large language model. Check the **Console** pane in Studio Pro for detailed logs. Additionally, verify that the `ASU_AgentEditor` microflow is added to your after-startup logic as described in the [First-Time Setup](#setup) section, and that the app startup has completed fully.

If the agent uses an Azure AI Foundry model with the **Microflow** authentication type, check that the credentials microflow returns valid headers when no user is signed in. For more information, see the [For Azure AI Foundry](#define-model-azure) section.

### Testing the Agent From Studio Pro Is Disabled

Executing a test requires a running local app and synchronized Agent documents to the runtime. Make sure the app has been deployed locally after the last change in any agent-related document.

### The App Does Not Start Locally

This is often caused by validations executed in the after-startup logic. Ensure the encryption key is set and all model and knowledge base documents are correctly configured with valid constant values. Check the **Console** pane in Studio Pro for additional details.

### Errors Pane Shows “Extension Agent-Editor Failed To Complete Its Consistency Checks”

This is a known issue caused by internal timeouts. It is more likely to occur if there are many Agent documents as part of the project. Resolve this by synchronizing the project directory (<kbd>F4</kbd>), running the project locally, or by making a small change in any agent-related document (for example, add a character to a system prompt and remove it again). If it happens frequently, contact Mendix Support.

### Agent Documents Are Not Visible in Agent Commons UI

Agent documents created in Studio Pro are imported through after-startup logic. Verify that `ASU_AgentEditor` is configured as the after-startup microflow, or included in your existing after-startup microflow as described in the [First-Time Setup](#setup) section. After these configuration changes, restart the app.

### MCP Tools Cannot Be Listed or Called

If **List tools** fails, verify the consumed MCP service configuration: endpoint constant value, protocol version, and credentials microflow (when authentication is required). For technical details, the log files in the `/agenteditor` folder of the app directory can be inspected.

If possible, confirm that the target endpoint is reachable from the running app runtime. You can do this, for example, by temporarily configuring it manually in the [MCP Client module](/agents/agents-kit-2/reference-guide/mcp-modules/mcp-client/) and checking the **Console** pane in Studio Pro for logs.

If calling the tools fails at runtime while testing the agent, check the **Console** pane in Studio Pro for error logs.

### Knowledge Base Collections Are Not Listed for Mendix Cloud Knowledge Bases

If **List collections** does not return results, verify the **Knowledge base key** constant and confirm that the configured knowledge base resource is reachable.

### Placeholder Values Are Not Resolved During Calls

If prompts contain placeholders, ensure a context object is passed, and it matches the selected **Context entity**. Also, verify that variable names in the prompt match available attributes on that entity.

### Extension Is Not Loaded After Module Import from Marketplace

If you import Agent Editor for the first time and the options to create Agent, Model, Knowledge base, or Consumed MCP service documents do not appear, or if the extension is not listed under **View** > **Extensions**, restart Studio Pro.

If you previously used Agent Editor and now see an error such as `The parameter 'Agent' is of unknown type 'agenteditor.agent'.`, restart Studio Pro.

In both cases, confirm that the Agent Editor extension is loaded and enabled under **View** > **Extensions**.

### Maia Is Unable to Create or Edit Agents or Other Agent Editor Documents

You need Agent Editor version 2.4.0 and above to allow Maia to create or edit agent editor documents.

You must also give permission for Maia to be able to access the tools provided by this extension. You can enable this in Studio Pro **View** > **Extensions** and set the checkmark next to the `register-ai-tools` permission.

If this permission does not show up in the list of available permissions, delete the Agent Editor add-on module and download it again from Marketplace. When prompted about the Agent Editor Commons module, choose overwriting the existing module.
