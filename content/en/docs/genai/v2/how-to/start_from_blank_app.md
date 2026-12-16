---
title: "Build a Chatbot from Scratch Using the Blank GenAI App"
url: /agents/agents-kit-2/how-to/blank-app/
linktitle: "Build a Chatbot Using the Blank GenAI App"
weight: 20
description: "Agents Kit 2: How to build a chatbot from the Blank GenAI App, including setting up the chat interface and configuring the connector for your LLM provider."
aliases:
    - /agents/how-to/blank-app/
    - /appstore/modules/genai/using-genai/blank-app/
    - /appstore/modules/genai/how-to/blank-app
---

## Introduction

This document explains how to build a chatbot from scratch using the [Blank GenAI App](https://marketplace.mendix.com/link/component/227934) from Mendix Marketplace. The app is a clean slate that has the essential Agents Kit modules preinstalled. Alternatively, you can begin with one of the other [Agents Kit starter apps](/agents/agents-kit-2/#starter-apps).

The following image shows the chatbot you will build:

{{< figure src="/attachments/genai/howto-blankapp/blank_genai_interface.jpg" alt="Chatbot interface in the running app, with a message history and a text box for entering messages" >}}

You can build the chatbot with Maia or by following the manual steps, and then configure the connector for your large language model (LLM) provider and test the chatbot.

By the end of this document, you will:

* Understand the core concepts of generative AI and its integration with the Mendix platform.
* Build a Mendix smart app using the Blank GenAI App and an LLM connector, with the help of Maia or manually.
* Develop a solid foundation for using generative AI capabilities to address common business use cases.

### Prerequisites

Before starting this guide, complete the following prerequisites:

* Be on Mendix Studio Pro 11.12 or higher.
* Be familiar with Studio Pro, microflows, and modules.
* Have access to an LLM provider, such as Mendix Cloud GenAI, OpenAI, or Amazon Bedrock. For more information, see [Configuring Your LLM Connector](#config).

### Important Modules

This guide uses the following modules, which are preinstalled in the Blank GenAI App:

* [GenAI Commons](/agents/agents-kit-2/reference-guide/commons/) – Provides pre-built operations and data structures that connect the chat to your LLM provider.
* [Conversational UI](/agents/agents-kit-2/reference-guide/conversational-ui/) – Provides the chat page and the microflow that you use to build the chatbot.
* The connector for your LLM provider, which you configure in [Configuring Your LLM Connector](#config).

## Building Your Chatbot

1. Open the Blank GenAI App in Studio Pro.
1. Set the `Encryption.EncryptionKey` constant to a random 32-character string in **App** > **Settings** > **Configurations** > **Constants**. For more information, see the [EncryptionKey Constant](/appstore/modules/encryption/#encryptionkey-constant) section of *Encryption*.
1. Choose how to build the chatbot:

    * [Build the chatbot with Maia](#maia) – Maia creates the page, microflow, and navigation item.
    * [Build the chatbot manually](#manual) – Follow the detailed steps yourself. Use them if you prefer to build the chatbot yourself or if Maia does not complete a step.

When the chatbot interface is complete, continue with [Configuring Your LLM Connector](#config).

### Building the Chatbot with Maia {#maia}

You can use [Mendix AI Assistance (Maia)](/refguide/mendix-ai-assistance/) to build the chatbot instead of following the steps in [Building the Chatbot Manually](#manual). Maia creates the page, microflow, and navigation item.

{{% alert color="warning" %}}
Do not paste API keys, passwords, or other secrets into the Maia chat. Maia sends your messages to an AI model provider.
{{% /alert %}}

1. In the upper-right corner of Studio Pro, click **Maia** ({{< icon name="sparkles" >}}), or select **View** > **Maia**, to open the Maia pane. Maia Make opens in the **Chat** tab.
1. Ask Maia to create the chat page. For example:

    ```text
    Create a full-screen chat page in my module using the ConversationalUI module.
    Reuse its chat context and the microflow that opens the page.
    ```

1. Ask Maia to set the system prompt for the behavior you want. For example:

    ```text
    In the microflow that opens the chat page, set the system prompt to
    "You are a travel advisor assistant providing travel tips and destination information."
    ```

1. Ask Maia to add the chat to the navigation. For example:

    ```text
    In the app navigation, configure Home to open the chat page.
    ```

Your chatbot interface is now set up, with a chat page, a system prompt, and a navigation item. Skip the [Building the Chatbot Manually](#manual) section and continue with [Configuring Your LLM Connector](#config) to get your app running.

### Building the Chatbot Manually {#manual}

You can build the chatbot manually using the **Conversational UI** module instead of using Maia. You create the page, microflow, and navigation item, and set the system prompt manually.

#### Creating a Page

Copy the `ConversationalUI_FullScreenChat` page from **ConversationalUI** > **USE_ME** > **Conversational UI** > **Pages** into your module, which in this example is named `MyFirstModule`. If you do not plan to change the page, you can use it directly without copying.

#### Configuring the Page Parameter and Chat Box Settings

The **ConversationalUI_FullScreenChat** page contains a data view that uses a `ChatContext` object as a parameter, so you cannot add it directly to the navigation. Use a template microflow instead:

1. Locate the pre-built microflow `ACT_FullScreenChat_Open` in **ConversationalUI** > **USE_ME** > **Conversational UI** > **Pages**. Right-click the microflow, select **Include in project**, and then copy it into your `MyFirstModule` module.
2. In the **Show page** activity of the microflow, set the page to `ConversationalUI_FullScreenChat` from your `MyFirstModule` module or the `ConversationalUI` module.

#### Customizing the System Prompt (Optional) {#changing-system-prompt}

To tailor your app's behavior, you can customize the [system prompt](/agents/prompt-engineering/#system-prompt) to make it more specific to your use case.

{{< figure src="/attachments/genai/howto-blankapp/blank_genai_systemprompt.png" alt="The ChatContext action in the ACT_FullScreenChat_Open microflow with the System prompt parameter" >}}

1. In your `MyFirstModule` module, open the `ACT_FullScreenChat_Open` microflow.
2. Locate the **ChatContext** action.
3. In this action, find the `System prompt` parameter, which has an empty value by default.
4. Update the `System prompt` value to reflect your desired behavior. For example:
    * For a customer service chatbot: "You are a helpful customer service assistant providing answers to common product questions."
    * For a travel advisor assistant: "You are a travel advisor assistant providing travel tips and destination information."
    * For a simple assistant: "You are an assistant."
5. Save the changes.

#### Configuring Navigation

In the app's **Navigation**, configure **Home** to call the `ACT_FullScreenChat_Open` microflow from your `MyFirstModule` module when a user clicks it.

## Configuring Your LLM Connector {#config}

Configure the connector for your LLM provider. Choose one of the following sections that matches your provider: [Mendix Cloud GenAI](#mendix-cloud-genai-configuration), [OpenAI](#openai-configuration), or [Amazon Bedrock](#amazon-bedrock-configuration).

{{% alert color="info" %}}
For the Google Gemini and Mistral connectors, see their reference guides: [Google Gemini](/agents/agents-kit-2/reference-guide/external-connectors/gemini/) and [Mistral](/agents/agents-kit-2/reference-guide/external-connectors/mistral/). To use your own connector, see [Build Your Own GenAI Connector](/agents/agents-kit-2/how-to/byo-connector/).
{{% /alert %}}

### Mendix Cloud GenAI Configuration

Follow these steps to configure the Mendix Cloud GenAI Resource Packs for your app. For more background information, see the [Configuration](/agents/agents-kit-2/mx-cloud-genai/mxgenai-connector/#configuration) section of *Mendix Cloud GenAI Connector*.

1. Run the app locally.
2. Configure the Mendix Cloud GenAI settings:
    * In the running app, click **Settings** ({{< icon name="cog" >}}) and open **Mendix Cloud Configuration**.
    * Click **Import key** and paste the key from the Mendix Portal. For more information, see [Navigate through the Mendix Cloud GenAI Portal](/agents/mx-cloud-genai/Navigate-MxGenAI/).
3. Test the configuration:
    * Find the configuration you created, and click **More Options** ({{< icon name="three-dots-menu-horizontal-filled" >}}) > **Test Key** on the right side of the row.
    * If an error occurs, check the **Mendix Console** for details on resolving it.

### OpenAI Configuration

Follow these steps to configure OpenAI for your app. The OpenAI connector supports both the OpenAI platform and Microsoft Foundry. For more information, see the [Configuration](/agents/agents-kit-2/reference-guide/external-connectors/openai/#configuration) section of *OpenAI*.

1. Run the app locally.
2. Configure the OpenAI settings:
    * In the running app, click **Settings** ({{< icon name="cog" >}}) and open **OpenAI Configuration**.
    * Click **New** and provide the following details:
        * **Display name** – A reference name to identify this configuration (for example, "My OpenAI Configuration").
        * **API type** – Choose **Azure OpenAI** or **OpenAI**.
        * **Endpoint** – The endpoint URL of your selected API type.
        * **Authentication type** – The way your API calls are authorized, if the selected API type offers a choice.
        * **Token / API key** – The credential for your API call.
    * Click **Save**. A dialog box opens for adding deployed models.
    * Click **Add new model** and provide the following details (optional for the OpenAI API type):
        * **Display name** – A reference name for the deployed model (for example, "GPT-4 Conversational").
        * **Deployment name** – The deployed model (for example, `gpt-4o`).
        * **Output modality** – The type of output. If you select **Text**, also configure the following:
            * **Supports system prompt** – Whether the model supports system prompts.
            * **Supports conversations with history** – Whether the model can use earlier messages in the chat as context.
            * **Supports function calling** – Whether the model can call functions during the conversation based on the user input.
            * **Supports streaming** – Whether the model can return its response in parts as it is generated.
        * **Input modality** – The type of input.
        * **Azure API Version** – The version of the API you use (for example, `2024-10-21`).
        * **Is active** – Whether the deployed model is active and available in the app.
    * Click **Save** to store your configuration.
3. Test the configuration:
    * Find the configuration you created, click **More Options** ({{< icon name="three-dots-menu-horizontal-filled" >}}) on the right side, and select **Test**.
    * In the **Test configuration** dialog box, select the deployed model and click **Test**.
    * If an error occurs, check the **Mendix Console** for more details on resolving the issue.

### Amazon Bedrock Configuration

Follow these steps to configure Amazon Bedrock for your app. For more information, see the [Configuration](/agents/agents-kit-2/reference-guide/external-connectors/bedrock/#configuration) section of *Amazon Bedrock*.

1. Set up AWS credentials:
    * In Studio Pro, go to **App** > **Settings** > **Configurations**.
    * Open the **Constants** tab and add the following constants. This example uses static credentials. For more information about temporary credentials, see the [Implementing Temporary Credentials](/appstore/modules/aws/aws-authentication/#session) section of *AWS Authentication*.
        * `AWSAuthentication.AccessKey` – The access key from the Amazon Bedrock console.
        * `AWSAuthentication.SecretAccessKey` – The secret access key from the Amazon Bedrock console.
    * Save your changes.
2. Run the app locally.
3. Configure the Bedrock settings:
    * In the running app, click **Settings** ({{< icon name="cog" >}}) and open **Amazon Bedrock Configuration**.
    * Click **New/Edit** and provide the following details:
        * **Region** – The AWS Region where your Bedrock service is hosted.
        * **Use Static Credentials** – Enable this option if you use the static AWS credentials configured in the app.
    * Click **Save & Sync Data** to apply your changes.

{{% alert color="info" %}}
If you encounter issues while using the Amazon Bedrock connector, see the [Troubleshooting](/agents/agents-kit-2/reference-guide/external-connectors/bedrock/#troubleshooting) section of *Amazon Bedrock*.
{{% /alert %}}

## Testing and Troubleshooting {#testing-and-troubleshooting}

Before testing your app, complete the Mendix Cloud GenAI, OpenAI, or Amazon Bedrock configuration. Otherwise, you will get the following error: "ChatContext_Create_SetActionMicroflow: DeployedModel is required."

To test the chatbot, click **Home** to open the chatbot interface. Start interacting with your chatbot by typing in the chat box.

If you encounter an error about allowed roles, go to the **Properties** pane and update the **Navigation** > **Visible for** setting to include the appropriate user roles.

If a different error occurs, check the **Mendix Console** in Studio Pro for details to help resolve the issue.
