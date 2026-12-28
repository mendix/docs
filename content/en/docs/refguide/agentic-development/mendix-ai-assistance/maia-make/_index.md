---
title: "Maia Make Capabilities"
url: /refguide/maia-make/
weight: 4
description: "Describes Maia Make capabilities in Mendix Studio Pro."
description_list: true
#If moving or renaming this doc file, implement a temporary redirect and let the respective team know they should update the URL in the product. See Mapping to Products for more details.
---

## Introduction

{{% alert color="info" %}}
Maia Make capabilities are available in Studio Pro 11.8 and above.

To use Maia Make capabilities, you need an internet connection. You must be signed in to Studio Pro unless you have configured a bring your own agent (BYO Agent).
{{% /alert %}}

Maia Make is a set of agentic development capabilities in Studio Pro that are available through a unified conversational interface. In one conversation, you can describe your requirements in natural language, and have Maia generate or modify any part of your app model, including domain models, pages, microflows, workflows, and translations. You can also ask Maia to explain existing documents, provide guidance, and integrate with external tools, such as Playwright and Figma, via MCP servers. 

Maia Make also supports story-based development, allowing you to generate app artifacts based on existing user stories. As an agent that works directly with your app model, Maia determines which documents to create or change based on your goals, its built-in capabilities, and the MCP tools you enable. When necessary, it asks clarifying questions to gather more information.

Maia creates and modifies regular Mendix documents that you can review in the Studio Pro editors and undo as needed. That makes Maia Make useful throughout the application lifecycle, from generating a first version of an app to refactoring and extending an existing one. For more information, see [Maia Across the Development Lifecycle](/refguide/maia-development-lifecycle/).

For guidance on writing effective prompts for Maia, refer to [Prompt Engineering](/agents/prompt-engineering/).

## Maia Make Capabilities Overview

### Supported Document Types

Maia Make can generate new documents, modify existing documents, and explain app documents and structures through a unified conversational interface. The following table lists all document types that Maia Make can work with and the Studio Pro version in which support for each document type was introduced:

{{< expandable-table >}}

| Document Type | Available in Maia Make from | Remarks |
| --- | --- | --- |
| [Domain model](/refguide/maia-for-domain-model/) | Studio Pro 11.8 | |
| [Pages](/refguide/maia-for-pages/) | Studio Pro 11.8 | In Studio Pro 11.15 and above, Maia can read document templates and generate a page from them. |
| Microflows | Studio Pro 11.8 | In Studio Pro 11.9 and above, Maia can delete flows and microflow objects, but cannot change activity types or replace complex configuration settings. In Studio Pro 11.8, Maia can change variable names, move objects, and reconnect flows for existing objects, but cannot delete objects or flows or change activity types. |
| [Workflows](/refguide/maia-for-workflows/) | Studio Pro 11.9 | |
| [OQL](/refguide/maia-for-oql/) | Studio Pro 11.9 | |
| View entities | Studio Pro 11.9 | |
| Enumerations | Studio Pro 11.9 | |
| Constants | Studio Pro 11.9 | |
| Modules | Studio Pro 11.9 | |
| Java actions | Studio Pro 11.9 | In Studio Pro 11.9 and above, Java actions are read-only and cannot be generated. In Studio Pro 11.16 and above, Java action documents and source code files can be generated and edited. |
| JavaScript actions | Studio Pro 11.9 | Explain-only in Studio Pro 11.9. Generation, adding parameters, and updating the associated JavaScript file available from Studio Pro 11.10. |
| Navigation | Studio Pro 11.11 | |
| Menu | Studio Pro 11.11 | |
| Data Transformers | Studio Pro 11.12 | |
| JSON Structures | Studio Pro 11.13 | |
| Change Data Capture | Studio Pro 11.14 | |
| Task Queues | Studio Pro 11.15 | |
| App Settings | Studio Pro 11.15 | |
| Security | Studio Pro 11.15 | |
| Import Mappings | Studio Pro 11.16 | Maia can create import mappings with a JSON structure as the source and map them automatically to new entities. Changing existing import mappings is not supported. |
| Export Mappings | Studio Pro 11.16 | Maia can create export mappings with a JSON structure as the source and map them automatically to new entities. Changing existing export mappings is not supported. |
| External Database Connector | Studio Pro 11.16 | |
| XML Schemas | Studio Pro 11.17 | |
| Nanoflows | Studio Pro 11.18 | |
| Rules | Studio Pro 11.18 | |
| Consumed OData services | Studio Pro 11.18 | Maia can create, read, and update consumed OData services. It supports metadata from a metadata URL or a file. It can also create external entities based on the entities in the metadata. Consuming an OData service from the Catalog is not supported. |

{{< /expandable-table >}}

### Maia Make Standalone Capabilities

The following table lists Maia Make Standalone Capabilities and the Studio Pro version in which each capability was introduced:

{{< expandable-table >}}

| Capability | Description | Available in Maia Make from | Remarks |
| --- | --- | --- | --- |
| [Chat](/refguide/maia-chat/) | Answers questions about all aspects of Mendix development in the same chat in which you build. | Studio Pro 11.8 | Replaces Maia Chat, the earlier chat interface in Studio Pro. |
| [Maia Explain](/refguide/maia-explain/) | Explains the purpose and logic of existing documents. | Studio Pro 11.8 | Can be used directly in the chat interface, or in the App Explorer by right-clicking a document and clicking **Maia Explain**. |
| [Maia MCP Client](/refguide/maia-mcp/) | Connects Maia to external MCP servers, giving it access to third-party tools. | Studio Pro 11.8 | |
| [Studio Pro MCP Server](/refguide/studio-pro-mcp-server/) | Exposes Studio Pro as an MCP server for use by external AI tools. | Studio Pro 11.10 | |
| [Maia Web Fetch](/refguide/maia-web-fetch/) | Fetches and reads content from public websites and APIs. | Studio Pro 11.10 | |
| [Maia Agent Skills (SKILLS.md)](/refguide/maia-agent-skills/) | Extends Maia with reusable knowledge. | Studio Pro 11.11 | Maia can create and edit skills directly in chat, for both project-level and module-level skills, from Studio Pro 11.15. |
| [Maia Agent Instructions (AGENTS.md)](/refguide/maia-agent-instructions/) | Extends Maia with instructions to be followed with every prompt | Studio Pro 11.12 | |
| [Maia Plan Mode](/refguide/maia-plan-mode/) | Allows Maia to maintain implementation plans. | Studio Pro 11.16 | |
| [Tools API](/apidocs-mxsdk/apidocs/web-extensibility-api-11/tools-api/) | Lets a Studio Pro extension register custom tools that Maia can call. | Studio Pro 11.15 | |
| [Maia Chat API](/apidocs-mxsdk/apidocs/web-extensibility-api-11/maia-chat-api/) | Lets a Studio Pro extension fill in the Maia chat prompt, for the user to review or to send automatically. | Studio Pro 11.16 | |

{{< /expandable-table >}}

### Maia Make General Capabilities {#general-capabilities}

The following table lists the general capabilities of Maia Make and the Studio Pro version in which support for each capability was introduced:

{{< expandable-table >}}

| Capability | Description | Available in Maia Make from | Remarks |
| --- | --- | --- | --- |
| Story-based development | Generates app artifacts based on existing user stories to support story-driven development workflows. | Studio Pro 11.8 | |
| Attach files | Allows you to provide PDFs and images as input to help Maia better understand your requirements. | Studio Pro 11.8 | In Studio Pro 11.12 and above, you can attach Markdown files. In Studio Pro 11.16 and above, you can attach CSV, JSON, XML, YAML, HTML, and Excel files. In Studio Pro 11.17 and above, you can attach XSD files. Attached files are available to Maia for the rest of the session. |
| Adding documents as context | Lets you add relevant documents to provide Maia with additional context. | Studio Pro 11.8 | |
| Editing existing documents | Enables Maia to modify existing documents, including renaming elements. | Studio Pro 11.8 | |
| Removing elements | Allows Maia to remove elements from documents to support more advanced refactoring tasks. | Studio Pro 11.9 | |
| Undo support | Allows you to undo Maia-generated changes on a per-document basis. | Studio Pro 11.9 | |
| Folder structure support | Organizes new documents into existing folders and follows your established folder hierarchy when generating content. | Studio Pro 11.10 | Not supported for pages. |
| Themes and styling | Allows Maia to modify theme variables, create custom styling, and manage design properties. | Studio Pro 11.12 | |
| Explain and solve consistency errors | Allows you to use Maia to explain or solve problems by right-clicking the item in the **Errors** pane. | Studio Pro 11.12.1 | |
| Translations | Allows Maia to create and update translations in your app. | Studio Pro 11.15 | |
| Run the app | Allows Maia to start and stop your app, check its status, and read its logs. | Studio Pro 11.15 | |
| Tool permissions | Maia asks for your permission before it runs tools that access external resources or make changes. | Studio Pro 11.15 | You can allow a tool once, for the current session, or always. Studio Pro remembers **Always Allow** choices across restarts. |
| Automatic saving | Maia saves the documents it changes, so you do not need to save them manually. | Studio Pro 11.15 | |
| Delete documents | Allows Maia to delete documents in your app. | Studio Pro 11.16 | Maia asks for your permission first. You cannot undo a deletion. |
| UI testing | Allows Maia to test the running app in the browser. | Studio Pro 11.16 | Testing needs to be done in Edge or Chrome. Maia uses Playwright, which is included in Studio Pro. To see the browser window while Maia tests your app, select **Show the Playwright window when Maia tests the app** in [Preferences](/refguide/preferences-dialog/#ai-tab). |
| Marketplace tools | Allows Maia to use Mendix Marketplace functionality during chat. | Studio Pro 11.18 | In Studio Pro 11.17 and below, Maia uses a preset Marketplace connection in the [Maia MCP Client](/refguide/maia-mcp/#mendix-marketplace-preset). |

{{< /expandable-table >}}

## Using Maia Make Capabilities

Maia Make capabilities are enabled by default. You can disable them in Studio Pro **Preferences**, via the **Maia** tab.

To access the conversational interface and Maia Make capabilities, in the upper-right corner of Studio Pro, click the **Maia** pane.

{{< figure src="/attachments/refguide/mendix-ai-assistance/maia-make/maia-make-interface.png" max-width=40% alt="Maia Make interface" >}}

Alternatively, you can click **View** on the Studio Pro top bar and select **Maia** to open the interface.

In Studio Pro 11.18 and above, you can also start from the **Welcome** page. Type your first prompt for Maia, attach files or a story, and turn on **Plan Mode** if needed. When you send the prompt, Maia continues the conversation in the **Maia** pane.

{{% alert color="info" %}}
In Studio Pro 11.7 and below, the **Chat** tab is only used for [Maia Chat](/refguide/maia-chat/) where you can ask questions about all aspects of Mendix.

In Studio Pro 11.17 and below, there is also the **Learn** tab under the **Maia** pane. It is a separate Maia capability that is not part of Maia Make capabilities. The **Learn** tab is not available in Studio Pro 11.18 and above. For more information, see [Maia Learn](/refguide/maia-learn/).
{{% /alert %}}

### Maia Make Capabilities Interface Overview

The conversational interface includes the following features.

#### New Chat

Clicking **New Chat** allows you to clear the messages and start a new conversation that does not reference your current chat.

{{< figure src="/attachments/refguide/mendix-ai-assistance/maia-make/maia-make-capabilities/new-chat.jpg" width="250px" alt="" >}}

#### Maia Usage {#maia-usage-button}

{{% alert color="info" %}}
This feature is available in Studio Pro 11.18 and above.
{{% /alert %}}

The usage button shows the percentage of Maia Units that you have used. Click it to see how many Maia Units you have used and have left, and when they reset. The button is only visible when Maia uses the Mendix-provided connection. For more information, see [Maia Usage Limits](/refguide/mendix-ai-assistance/#maia-usage).

{{< figure src="/attachments/refguide/mendix-ai-assistance/maia-make/maia-make-capabilities/maia-usage.jpg" width="250px" alt="The Maia usage button in the chat toolbar and the open pop-up window with used and remaining Maia Units" >}}

#### Settings

The Settings button ({{% icon name="cog" %}}) allows you to manage your MCP Servers, agent skills, and export your Maia agent session. It also allows you to view and manage your tool permissions. You can configure permissions to **Always Allow** or allow only in the current session.

{{< figure src="/attachments/refguide/mendix-ai-assistance/maia-make/maia-make-capabilities/maia-settings.jpg" width="250px" alt="" >}}

##### Configure MCP Connections 

In Studio Pro 11.14 and below, the ({{% icon name="plug" %}}) button allows you to connect external [MCP](https://modelcontextprotocol.io/introduction) servers to Maia, giving it access to third-party tools during chat. 

In Studio Pro 11.15 and above, the ({{% icon name="plug" %}}) button is removed and you can find the **MCP Servers** option in **Settings**. 

{{< figure src="/attachments/refguide/mendix-ai-assistance/maia-make/maia-make-capabilities/configure.jpg" width="250px" alt="" >}}

For more information on how to configure MCP connections, see [Maia MCP Client](/refguide/maia-mcp/).

#### Add File to Maia Chat

**Add file to Maia Chat** (@ icon) allows you to add certain logic or pages to Maia as context. You can also access this option by right-clicking the documents (microflows or pages) in the **App Explorer**, where it appears in the context menu.

{{< figure src="/attachments/refguide/mendix-ai-assistance/maia-make/maia-make-capabilities/add-files.jpg" width="250px" alt="" >}}

#### Add

**{{% icon name="paperclip" %}} Add** allows you to attach images, PDFs, or user stories to help Maia understand your requirements better.

{{< figure src="/attachments/refguide/mendix-ai-assistance/maia-make/maia-make-capabilities/add.jpg" width="250px" alt="" >}}

#### Plan Mode

{{% alert color="info" %}}
This feature is available for Studio Pro 11.16 and above.
{{% /alert %}}

Click **Plan Mode** to enter Plan Mode manually. This tells Maia that you are planning to implement a larger feature. In Plan Mode, Maia can read your app and create an implementation plan.

{{< figure src="/attachments/refguide/mendix-ai-assistance/maia-make/maia-plan-mode/maia-plan-mode.png" width="400" alt="" >}}

For more information. see [Maia Plan Mode](/refguide/maia-plan-mode/).

#### Skills

The **Skills** button opens the **Skills** tab of the **Maia Settings** pane and gives you a full overview of the agent skills in your app. This button only appears when you add an agent skill to your app.

{{< figure src="/attachments/refguide/mendix-ai-assistance/maia-make/maia-make-capabilities/skills.jpg" width="250px" alt="" >}}

#### Changed List

A list of items added or changed by Maia appears above the chat box. Click an entry to open the relevant document. To undo all changes, click **Undo all**. To undo a single change, click the undo button on the right side of that item.

{{< figure src="/attachments/refguide/mendix-ai-assistance/maia-make/maia-make-capabilities/changed-list.png" width="250px" alt="" >}}

#### Clarifying Questions

{{% alert color="info" %}}
This feature is available for Studio Pro 11.12 and above.
{{% /alert %}}

When Maia needs more information, it asks clarifying questions through a dedicated UI to improve the quality of its response.

## Reviewing and Controlling Maia Changes {#reviewing-changes}

Maia changes regular documents in your app. You stay in control of these changes in the following ways:

* Changed list – After each request, the [Changed List](#changed-list) shows the documents that Maia added or changed. Select an entry to open the document in its editor.
* Consistency checks – Studio Pro checks the documents that Maia creates or changes for consistency errors. In Studio Pro 11.12.1 and above, you can right-click an item in the [Errors](/refguide/errors-pane/) pane to ask Maia to explain or solve it.
* Undo – In Studio Pro 11.9 and above, you can undo Maia changes per document or for all documents.
* Version control – Maia changes are part of your local changes, so you decide when to commit them. In Studio Pro 11.16 and above, the **Changes** pane shows what Maia changed inside each document. For more information, see [Version Control](/refguide/version-control/).
* Settings – You can disable Maia Make capabilities in Studio Pro [Preferences](/refguide/preferences-dialog/#ai-tab) on the **AI** tab.

For practices that help you review and control AI-generated changes, see the [Working Practices for Agentic Development](/refguide/introduction-to-agentic-development/#working-practices) section of *Introduction to Agentic Development*.

## Save a Maia Session {#save-maia-session}

A Maia session contains your conversation history and context, which can help analyze Maia's responses and behavior for troubleshooting or support purposes. To save a Maia session, go to **Help** > **Support Tools** > **Capture Maia Agent Session**.

In Studio Pro 11.9 - 11.11, this option is found at **Help** > **Support Tools** > **Dump Maia Agent Session**.

## Configuring a Custom AI Provider {#custom-provider}

By default, Maia uses the Mendix platform's AI service. You can configure Maia to use your own LLM provider instead (also known as bring your own LLM or BYO LLM).

{{% alert color="info" %}}
Configuring a custom AI provider is available in Studio Pro 11.12 and above.
{{% /alert %}}

To enable custom LLM provider configuration, follow these steps:

1. Open the Studio Pro settings.
2. In the **Preferences** dialog box that opens, go to the **New Features** tab.
3. Select the **Enable configuring a custom AI provider for Maia** checkbox, then click **OK**.

After enabling this feature, a **Settings** ({{% icon name="cog" %}}) icon appears in the upper-right corner of the Maia pane.

{{% alert color="info" %}}
Mendix recommends using the same model that Maia Make uses by default. For the current model, see the [Maia Third-Party Services](/refguide/mendix-ai-assistance/#maia-third-party-services) section in *Mendix AI Assistance (Maia)*.
{{% /alert %}}

### Provider Configuration {#provider-configuration}

Custom AI provider settings are per developer and local to your workstation. You configure your provider once, and Maia uses it for all your apps. The settings are not committed to version control.

#### Mendix Platform {#mendix-platform}

The Mendix platform AI service is the default, recommended option and requires no configuration. Some Mendix platform optimizations may not be available if you use a custom LLM provider instead.

#### Amazon Bedrock {#amazon-bedrock}

To configure Amazon Bedrock as your LLM provider, follow these steps:

1. Click **Settings** ({{% icon name="cog" %}}) in the Maia pane.
2. Select **Amazon Bedrock** from the **LLM Provider** list.
3. Create an API key in AWS, then enter the **Base URL** and your **API Key**. Studio Pro stores the API key securely across sessions.
4. Enter the **Model ID**. You can find available model IDs in your AWS Bedrock console. 
5. Click **Save Config**.

#### OpenAI Compatible {#openai-compatible}

To configure an OpenAI-compatible provider, follow these steps:

1. Click **Settings** ({{% icon name="cog" %}}) in the Maia pane.
2. Select **OpenAI Compatible** from the **LLM Provider** list.
3. Enter the **Base URL** for your API endpoint.
4. Enter the **Model ID**.
5. Optional: Enter your **API Key**. Studio Pro stores this key securely across sessions.
6. Click **Save Config**.

In Studio Pro 11.17 and above, the **Authentication Mode** list lets you choose between **API Key** and **Sign in with Microsoft Entra ID**. For the second option, see the [Signing In with Microsoft Entra ID](#openai-entra-id) section below.

##### Signing In with Microsoft Entra ID {#openai-entra-id}

In Studio Pro 11.17 and above, you can connect Maia to an OpenAI-compatible model that is protected by Microsoft Entra ID, such as Azure AI Foundry. You sign in with your Microsoft account, so you do not need an API key.

{{% alert color="info" %}}
This option has only been tested with Azure AI Foundry.
{{% /alert %}}

Before you start, make sure you have a public client application registration in Microsoft Entra ID that supports authentication redirection to `http://localhost`. You need the client ID of the application, and your tenant ID or domain name.

To configure the connection, follow these steps:

1. Click **Settings** ({{% icon name="cog" %}}) in the Maia pane.
2. Select **OpenAI Compatible** from the **LLM Provider** list.
3. Select **Sign in with Microsoft Entra ID** from the **Authentication Mode** list.
4. Enter the **Base URL** of your server. It must start with `https://`, for example, `https://<resource>.services.ai.azure.com/openai/v1`.
5. Enter the **Model ID**.
6. Enter the **Authority**. This is `https://login.microsoftonline.com/` followed by your tenant ID or domain name.
7. Enter the **Client ID**. This is the **Application (client) ID** of your app registration.
8. Check the **Scope**. Change it only if your server needs a different permission.
9. Click **Save Config**. You must save the settings before you can sign in.
10. Click **Sign in**, and complete the sign-in with your Microsoft account in your browser. To stop, click **Cancel sign-in**.

When the sign-in succeeds, the settings show that you are signed in. To sign out, click **Sign out**.

#### Testing the Connection {#test-connection}

In Studio Pro 11.17 and above, you can check that Maia can reach your provider before you save the settings.

To test the connection, enter the settings for your provider and click **Test connection**. Maia shows whether the connection works or the error that it receives.

### LLM Gateway Configuration for Private Mendix Platform

[Private Mendix Platform](/private-mendix-platform/) provides an environment where you can develop and deploy your applications within your own enterprise security boundary to ensure the highest levels of data security and compliance. Because Private Mendix Platform instances are hosted within the enterprise firewall, selecting an LLM provider other than the default [Mendix Platform](#mendix-platform) requires you to also configure the LLM Gateway URL.

{{< figure src="/attachments/private-platform/pmp-llm-gateway.png" alt="" >}}

The LLM Gateway URL is configured during the installation or upgrade of Private Mendix Platform. For more information, see [Installing Maia for Private Mendix Platform](/private-mendix-platform/interactive-installation/#maia).

## Best Practices {#best-practices}

### Text Input 

To achieve optimal results, provide context about your app or the document you are working on by describing its main use cases, customer needs, or other relevant details. The more Maia knows about what you are building, the more tailored and accurate the generated results will be.

#### Providing Context

Below are some examples of prompts you can use as a starting point:

* The app will help users...
* This module handles...
* Customers need to be able to...
* The page will be used to...
* Generate a workflow for a process that...
* This feature allows users to...

#### Editing and Improving

Below are examples of prompts you can use to ask Maia to make further edits or request explanations and suggestions for improving a document:

* Can you explain the function and purpose of this document?
* I want an area on the page where users can...
* Remove the ... widget.
* How can I make this page more user-friendly or visually appealing?
* Could you identify any potential issues with this document and recommend solutions?
* Can you give me suggestions to improve this workflow?

### Image Input

The image size is limited to 512 KB. Make sure to select a clear image to help Maia better understand your request. For example, you can provide a screenshot, a photo, a design mock-up, or a close-up picture of a drawing. Avoid heavily compressed or low-quality images, as these may result in the loss of important details.

Keep in mind that Maia analyzes only the structure of the image. Maia does not change the theming of your app, such as the color scheme. This can cause some differences between the provided image and the generated page.

### Microflows, Nanoflows, and Rules {#logic-best-practices}

When generating microflows, nanoflows, or rules, consider the following additional guidelines:

* **Be specific:** Clearly describe the desired outcome and the steps involved. For example, instead of using *Create a user*, use *Create a new user object, set its name attribute to 'John Doe', and commit it*.
* **Use keywords:** Incorporate terms relevant to activities, such as *create object*, *retrieve*, *change object*, *show message*, *loop*, or *decision*. This can help with correct generation.
* **Provide context:** If your logic interacts with existing entities or attributes, mention them in your text input.

### Workflows {#workflows-best-practices}

You can provide a BPMN image representing employee onboarding alongside your text input. Maia can analyze the image, rework it using Mendix Workflows terminology, and generate the corresponding activities. Use text input alongside the image to specify any differences. For example, "Generate a workflow based on this BPMN image, but make sure it waits before sending an email to the new employee."

## Read More

* [Mendix AI Assistance (Maia)](/refguide/mendix-ai-assistance/)
* [Introduction to Agentic Development](/refguide/introduction-to-agentic-development/)
* [Maia Across the Development Lifecycle](/refguide/maia-development-lifecycle/)
* [Using Maia with External AI Agents](/refguide/maia-external-agents/)
