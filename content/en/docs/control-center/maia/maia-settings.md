---
title: "Maia Settings"
url: /control-center/maia-settings/
description: "Describes the Maia Settings page in Control Center, where company administrators can manage Maia access, configure the LLM provider, and set usage limits for their organization."
weight: 10
---

## Maia Settings

The Maia **Settings** page allows company administrators to manage Maia access, the LLM configuration, and usage limits for their organization. These settings apply across Studio Pro, providing centralized control over Maia availability and company-wide usage.

## Page Tabs

The Maia **Settings** page consists of the tabs described in the following sections.

### General Tab {#general}

The **General** tab controls whether Maia is available for users in the company, and which LLM provider Maia uses.

{{< figure src="/attachments/control-center/maia/maia-settings-general.png" alt="General tab of Maia Settings, with the Maia access setting and the LLM Configuration section" >}}

#### Company Access

This setting gives company administrators a single control point for enabling or disabling Maia access across the organization.

##### When Enabled

When Maia access is enabled:

* Maia Make is available in Studio Pro
* Company and user usage limits are enforced according to the configured settings

##### When Disabled

When Maia access is disabled:

* Maia is unavailable for all users in the company
* The company-wide usage limit is automatically set to 0
* Individual user limits are preserved but remain inactive until Maia access is enabled again
* The **LLM Configuration** section is not visible

#### LLM Configuration {#llm-configuration}

This section allows company administrators to choose the LLM provider that Maia uses for the company. It is only visible when Maia access is enabled.

To configure the LLM provider, follow these steps:

1. Use the **Allow developers to change LLM configuration** toggle to decide whether developers can change the LLM provider and authentication settings. This is on by default.
2. Select a provider from the **LLM Provider** list:

    * **Mendix Platform** – the default provider, which requires no further configuration
    * **OpenAI Compatible** – a provider with an OpenAI-compatible API
    * **Amazon Bedrock** – models hosted in Amazon Bedrock

3. If you select **OpenAI Compatible** or **Amazon Bedrock**, enter the [provider settings](#provider-settings).
4. Click **Save**.

If several administrators change the configuration at the same time, the last saved version applies.

##### Provider Settings {#provider-settings}

The following settings are available for custom providers:

| Setting | Description | Available For |
| --- | --- | --- |
| **Display Name** | The name of the provider. | OpenAI Compatible, Amazon Bedrock |
| **Base URL** | The URL of the provider's API endpoint. | OpenAI Compatible, Amazon Bedrock |
| **Model ID** | The ID of the model that Maia uses. | OpenAI Compatible, Amazon Bedrock |
| **Authentication Mode** | The authentication method. OpenAI Compatible supports API key and Microsoft Entra ID. Amazon Bedrock supports API key only. | OpenAI Compatible, Amazon Bedrock |
| **Authority** | The `https` URL of your identity provider, including your tenant. | OpenAI Compatible with Entra ID |
| **Client ID** | The client ID of your app registration. | OpenAI Compatible with Entra ID |
| **Scope** | Optional. The permission to request from your server. | OpenAI Compatible with Entra ID |

{{% alert color="info" %}}
Do not enter API keys or other secrets on this page. Maia Settings does not store them.
{{% /alert %}}

For information on configuring a provider in Studio Pro, see the [Configuring a Custom AI Provider](/refguide/maia-make/#custom-provider) section of *Maia Make Capabilities*.

### Resources Tab {#resources}

The **Resources** tab allows company administrators to configure the default monthly Maia usage limit for users in the company.

{{< figure src="/attachments/control-center/maia/maia-settings-resources.png" alt="" >}}

#### Default Limit Per User

Company administrators can define the default Maia usage limit that applies to all company users without an individual custom limit.

The following options are available:

* **No Limit** – allows users to use Maia without a default monthly usage limit
* **Custom Limit** – sets a specific monthly Maia Units limit that applies to all users by default

When **Custom Limit** is selected, the company administrator can specify the number of Maia Units available to each user per month.

Setting the monthly limit to 0 blocks Maia access for users who are using the default limit.

Changes to the default limit do not affect users with an individually configured custom limit.
