---
title: "Maia in Private Mendix Platform"
url: /private-mendix-platform/maia/
description: "Provides information on Maia options in Private Mendix Platform, and on how to configure and verify Maia with your own LLM provider."
weight: 20
---

## Introduction

Mendix AI Assistance (Maia) refers to Mendix Platform capabilities that leverage [artificial intelligence (AI)](https://www.mendix.com/glossary/artificial-intelligence-ai/) and [machine learning (ML)](https://www.mendix.com/glossary/machine-learning/) to assist developers in application development. Maia is designed to help development teams in modeling and delivering Mendix applications faster, more consistently, and with higher quality.

For an overview of how Maia supports each stage of the application lifecycle, see [Maia Across the Development Lifecycle](/refguide/maia-development-lifecycle/). Not all capabilities on that page are available in Private Mendix Platform. The following sections list the Studio Pro versions and the capabilities that are supported.

In Private Mendix Platform, you run the Maia services yourself and connect them to your own Large Language Model (LLM) provider account. This has the following consequences:

* The Maia services run in your Kubernetes cluster, in the same namespace as Private Mendix Platform.
* Maia uses the LLM provider, region, and models that you choose, under your own contract with that provider.
* Developers sign in with their Private Mendix Platform account. Private Mendix Platform checks who may use Maia.
* Maia requests from Studio Pro go to the Maia services in your cluster. The Maia services call the LLM provider with the provider's API key. Studio Pro never receives the key.

## Supported Versions {#supported-versions}

{{% alert color="warning" %}}
Maia in Private Mendix Platform is available only in Studio Pro 11: Studio Pro 11.6 MTS and Studio Pro 11.12 LTS. Studio Pro 9.24 and 10.24 cannot use the Maia services of Private Mendix Platform.
{{% /alert %}}

{{< expandable-table >}}

| Studio Pro | Maia in Private Mendix Platform | Maia services used | Minimum Private Mendix Platform version |
| --- | --- | --- | --- |
| 9.24 LTS | Not supported | – | – |
| 10.24 LTS | Not supported | – | – |
| 11.6 MTS | Supported | `maia-appgen` | 2.6 |
| 11.12 LTS | Supported, including the Maia Make chat | `maia-appgen` and `maia-llm-gateway` | 2.8 (2.8.2 for Studio Pro 11.12.8 and above) |

{{< /expandable-table >}}

For Studio Pro 11.12.8 and above, use Private Mendix Platform 2.8.2 or above. With earlier Private Mendix Platform versions, the Maia Make chat in Studio Pro 11.12.8 fails with *Model 'Claude Sonnet 5.5' is not supported*.

Use a Studio Pro patch version that your Private Mendix Platform release supports. Private Mendix Platform connects Studio Pro to its Maia services through the Studio Pro patch file, which it provides for the supported 11.6 and 11.12 patch versions. For more information, see [Connecting Studio Pro](#studio-pro).

## Maia Capabilities in Private Mendix Platform

Mendix AI Assistance (Maia) in Private Mendix Platform has the following capabilities:

Starting point for app creation:

* **Start with Maia** – a starting point in Studio Pro that helps you to start the app development process. Based on a required text description and an optional image or PDF, it generates an app that includes a domain model, data management overview pages, test data, and a tailored home page. For more information, see [Start with Maia](/refguide/start-with-maia/).
* **Maia Make** – a unified conversational interface in Studio Pro that groups all agentic development capabilities into a single chat experience. Start a conversation, describe what you need, and Maia generates the necessary app artifacts, such as a new domain model, pages, and microflows. You can also ask it to explain documents for you, including your app logic and pages. For more information, see [Maia Make Capabilities](/refguide/maia-make/).

Recommenders:

* **Best Practice Recommender** – helps you inspect your app against Mendix development best practice detecting and pinpointing development anti-patterns and, in some cases, automatically fixing them. For more information, see [Best Practice Recommender](/refguide/best-practice-recommender/).
* **UI Recommender** – helps you add new widgets to a page in Mendix Studio Pro without losing the context of what you are currently working on. For more information, see [UI Recommender](/refguide/ui-recommender/).
* **Workflow Recommender** – helps you model and configure workflows in Mendix Studio Pro. It gives you contextualized recommendations on the next best activity in your workflow based on context-related information. For more information, see [Workflow Recommender](/refguide/workflow-recommender/).

Generators:

* **Domain Models in Maia Make** – helps you generate new [domain models](/refguide/domain-model/), and explain and provide suggestions for existing domain models. For more information, see [Domain Models in Maia Make](/refguide/maia-for-domain-model/).
* **Pages in Maia Make** – helps you generate a [page](/refguide/page/). It helps you add and configure widgets based on a text input and an optional image. After a page is generated, you can continue in the same session to ask Maia for further improvements and explanations. For more information, see [Pages in Maia Make](/refguide/maia-for-pages/).
* **Workflows in Maia Make** – helps you generate a [Workflow](/refguide/workflows/). By providing a use case via text input or an image, Maia can help you start creating your workflows. For more information, see [Workflows in Maia Make](/refguide/maia-for-workflows/).
* **Validation Assist** – helps you build validation microflows in a more automated way using pre-built expressions. For more information, see [Validation Assist](/refguide/validation-assist/).

The following table shows which Private Mendix Platform service each capability uses:

{{< expandable-table >}}

| Capability | Studio Pro 11.6 | Studio Pro 11.12 | Private Mendix Platform service used |
| --- | --- | --- | --- |
| Start with Maia | Yes | Yes | `maia-appgen` (11.6 and 11.12) |
| Domain models and pages in Maia Make | Yes | Yes | 11.6: `maia-appgen`; 11.12: `maia-llm-gateway` |
| Workflows in Maia Make | Yes | Yes | 11.6: `maia-appgen`; 11.12: `maia-llm-gateway` |
| Maia Make chat (through the LLM Gateway) | No | Yes | `maia-llm-gateway` (11.12 only) |
| Best Practice, UI, and Workflow Recommenders | Yes | Yes | None: runs in Studio Pro |
| Validation Assist | Yes | Yes | None: runs in Studio Pro |

{{< /expandable-table >}}

In Studio Pro 11.6, Maia Make sends its requests to `maia-appgen`. In Studio Pro 11.12, Maia Make is an agent that sends every request to `maia-llm-gateway`, and only Start with Maia still uses `maia-appgen`. So for Studio Pro 11.12 you need both services, configured on the **Appgen** tab and the **LLM Gateway** tab of the Maia settings.

The following Maia capabilities are not available in Private Mendix Platform: Maia Chat, Maia Learn, Maia Explain, Logic Recommender, Maia for OQL, and Translation Generator.

## How Maia Works in Private Mendix Platform {#architecture}

The following diagram shows where each component runs and which connections are made. Each arrow starts at the component that opens the connection. 

* The developer workstation and the administrator's browser connect over HTTPS to the ingress controller of your cluster.
* The ingress routes three host names to Private Mendix Platform, `maia-appgen`, and `maia-llm-gateway` in the Private Mendix Platform namespace.
* Private Mendix Platform writes two configuration secrets, which the Maia services watch.
* The Maia services call your LLM provider over HTTPS with the API key.

{{< figure src="/attachments/private-platform/pmp-maia/diagram1.png" alt="Component diagram" class="no-border" >}}

{{< expandable-table >}}

| Component | Runs in | Purpose |
| --- | --- | --- |
| Studio Pro with the Private Mendix Platform patch file | Developer workstation | Sends Maia requests to the Maia services, using the developer's Private Mendix Platform sign-in |
| `mxplatform` (Private Mendix Platform) | Private Mendix Platform namespace | Provides the Maia settings page, signs developers in, writes the Maia configuration to Kubernetes Secrets, and generates the Studio Pro patch file |
| `maia-appgen` | Private Mendix Platform namespace | Serves app generation, such as Start with Maia |
| `maia-llm-gateway` | Private Mendix Platform namespace | Serves the Maia Make chat in Studio Pro 11.12 |
| Two Kubernetes Secrets | Private Mendix Platform namespace | Hold the LLM configuration, including the API key. The charts create them empty; Private Mendix Platform fills them when you save the Maia settings |
| LLM provider | Your provider account | Runs the language models |

{{< /expandable-table >}}

The following connections link the components to other elements:

* Studio Pro and the administrator's browser connect over HTTPS to your ingress controller.
* The `maia-appgen` and `maia-llm-gateway` components connect over HTTPS to your LLM provider, using the API key.
* The `maia-appgen` and `maia-llm-gateway` components connect to the OIDC endpoint of Private Mendix Platform (`https://<your Private Mendix Platform host>/oidc/`) to check the developer's sign-in.

## Installing Maia {#installing}

The following diagram shows the order of the setup steps:

{{< figure src="/attachments/private-platform/pmp-maia/checklist.png" alt="Setup steps" class="no-border" >}}

1. The LLM account owner prepares the LLM provider:

    * Account
    * Region
    * Access to models
    * API key for Maia
    * Endpoint (check that the cluster can reach the egress, proxy, and firewall)

2. Create DNS host names and TLS certificates for Maia Appgen and LLM Gateway.
3. Get the charts and images from `registry.mendix.com/maia`, with a Mendix Personal Access Token. For air-gapped, environments, mirror them into your own registry.
4. Install `maia-appgen` and `maia-llm-gateway` into the Private Mendix Platform namespace, setting the following properties:

    * Image
    * Ingress host and certificate
    * `MXASSIST_COPILOT_MXID3_URL`

5. Re-apply Private Mendix Platform.
6. Configure Maia in Private Mendix Platform.
7. Install Studio Pro with the patch file.
8. Verify the following:

    * Pods are running
    * Both health URLs answer
    * Secrets are not empty
    * Maia prompt in Studio Pro works

### Prerequisites {#prerequisites}

In addition to a working Private Mendix Platform installation, Maia needs the following:

* Two DNS host names for the Maia services, for example, `maia.example.com` and `llm-gateway.example.com`, that point to your ingress controller.
* HTTPS for each Maia host name. Private Mendix Platform always uses `https://` for the Maia URLs. You can store a TLS certificate as a `kubernetes.io/tls` Secret in the Private Mendix Platform namespace and reference it as `ingress.certSecret`, or terminate TLS at your load balancer. The developer workstations must trust the certificate.
* An ingress controller. The Maia charts default to the `nginx` Ingress class and set NGINX annotations for long request timeouts (600 seconds) and large request bodies, because LLM calls can take a long time and developers can attach files.
* Outbound network access from the cluster to your LLM provider's API endpoint, and from the Maia pods to the URL of your Private Mendix Platform.
* `runtimeAutomountServiceAccountToken: true` in the configuration of the Mendix Operator that manages Private Mendix Platform. Private Mendix Platform writes the Maia configuration Secrets with its service account. For more information, see [ServiceAccount Token Automount for Maia Integration](/private-mendix-platform/helmfile-installation/#serviceaccount-token-automount-for-maia-integration).
* Capacity for the Maia pods. By default, `maia-appgen` requests 500m CPU and 1 GiB memory, with limits of 1 CPU and 2 GiB. `maia-llm-gateway` sets no default requests or limits; set them to match your usage.
* An account with your LLM provider, access to the models that you want to use, and an API key. For more information, see [Changing the LLM Provider for Maia](#changing-the-llm-provider-for-maia).

The Maia components are released with each Private Mendix Platform version. You can find them in the [Private Mendix Platform Download Portal](/private-mendix-platform/download-portal/). The charts are in `registry.mendix.com/maia/charts/` and the images in `registry.mendix.com/maia/`.

{{< expandable-table >}}

| Private Mendix Platform | `maia-appgen` chart | `maia-appgen` image | `maia-llm-gateway` chart | `maia-llm-gateway` image |
| --- | --- | --- | --- | --- |
| 2.8.1 | 0.1.5 | 0.39.4 | 0.1.1 | 0.13.4 |
| 2.8.2 | 0.1.6 | 0.39.5 | 0.1.3 | 0.15.6 |
| 2.8.3 | 0.1.7 | 0.39.7 | 0.1.4 | 0.15.10 |

{{< /expandable-table >}}

### Installation Steps

{{< figure src="/attachments/private-platform/pmp-maia/diagram2.png" alt="Diagram showing what to install" class="no-border" >}}

The base installation of Private Mendix Platform is already present. You install the `maia-appgen` and `maia-llm-gateway` charts in the Private Mendix Platform namespace and then re-apply the mxplatform chart. You provide the ingress controller, DNS, TLS, the Operator setting, registry access, the LLM provider account, and Studio Pro with the patch file.

Install `maia-appgen` and `maia-llm-gateway` in the namespace where Private Mendix Platform runs. Studio Pro 11.6 needs only `maia-appgen`. Studio Pro 11.12 needs both. Use the installation method that you used for Private Mendix Platform:

* Interactive installer – see [Installing Maia for the Private Mendix Platform](/private-mendix-platform/interactive-installation/#maia).
* Helmfile – see [Maia-appgen](/private-mendix-platform/installation-reference/#maia-appgen) and [Maia-llm-gateway](/private-mendix-platform/installation-reference/#maia-llm-gateway) in the *Installation Reference*.
* Air-gapped environment – migrate the Maia images to your registry first, as described in [Install Private Mendix Platform for Air-Gapped Environments](/private-mendix-platform/air-gapped-installation/).

{{% alert color="warning" %}}
Install the Maia components before you apply Private Mendix Platform, or re-apply Private Mendix Platform after you install them. Private Mendix Platform finds the Maia components when it is applied. It then sets its Maia configuration (the Maia URLs and the names of the configuration Secrets) and creates the role bindings that allow it to write the Maia Secrets. If you install Maia afterward and do not re-apply Private Mendix Platform, the Maia settings page does not work. Helmfile applies the components in the right order for you.
{{% /alert %}}

Keep `serviceAccount.create` and `serviceAccount.automount` set to `true` in both charts, because the Maia services read their configuration Secret through the Kubernetes API. You can install only one release of each Maia chart per namespace.

Do not add your LLM API key to the installer or to any Helm values file. The charts have no setting for it. You enter the key in Private Mendix Platform, as described in [Configuring a Custom LLM for Maia](#configuring-a-custom-llm-for-maia).

## Changing the LLM Provider for Maia

Starting in Private Mendix Platform 2.6, you connect Maia to models of your choice. The quality of results has been verified on Claude Sonnet 4.5 and may vary for other providers and models. The following models have been tested for connectivity:

* Anthropic
    * Small text model – Claude Haiku 4.5
    * Large text model – Claude Opus 4.6
* [AWS Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/models-regions.html)
    * Small text model – Claude Haiku 4.5
    * Large text model – Claude Sonnet 4.5
    * Fallback model – Claude Sonnet 4.5
    * LLM Gateway model – Claude Sonnet 5.5
* [Azure](https://learn.microsoft.com/en-us/azure/ai-foundry/foundry-models/concepts/models-sold-directly-by-azure)
    * o3-mini
* OpenAI
    * GPT-5-Mini

The **LLM Gateway** tab, which serves the Maia Make chat in Studio Pro 11.12, supports AWS Bedrock only.

For AWS Bedrock, model access is granted per region. Use a long-term API key that you create only for Maia. Short-term AWS Bedrock API keys expire after at most 12 hours, and Private Mendix Platform does not renew them.

### Feature Comparison {#feature-comparison}

The following table shows which Maia capabilities are supported by various models.

{{< expandable-table >}}

| Maia Capability | AWS Bedrock | Anthropic | Azure | OpenAI |
| --- | --- | --- | --- | --- |
| **Pages in Maia Make** | Full support | Full support | Simple requests only | Simple requests only |
| **Domain Models in Maia Make** | Full support | Full support | Full support | Full support |
| **Workflows in Maia Make** | Full support | Full support | Simple requests only | Does not support workflow creation |
| **Start with Maia** | Full support | Full support | Full support | Full support |
| **Best Practice Recommender** | Full support | Full support | Full support | Full support |
| **UI Recommender** | Full support | Full support | Full support | Full support |
| **Workflow Recommender** | Full support | Full support | Full support | Full support |
| **Validation Assist** | Full support | Full support | Full support | Full support |

{{< /expandable-table >}}

In summary, Maia on AWS Bedrock and Anthropic models can handle complex requests with high accuracy and reliability. For Azure and OpenAI models, the output quality for some request types may be low or inconsistent.

### Configuring a Custom LLM for Maia

To configure Maia to use your own Large Language Model, perform the following steps:

1. Sign in to Private Mendix Platform as a user with [Company Administrator](/private-mendix-platform/reference-guide/admin/company/) access rights.
2. Switch to Admin Mode by clicking the profile picture in the upper-right corner of the screen and selecting **Switch to Admin Mode**.
3. In the left navigation menu, open the **Maia** settings page in the **Manage** section. For more information, see [Maia](/private-mendix-platform/admin-company/platform/#maia).
4. Configure the **Appgen** tab, as described in [Configuring the Appgen Tab](#appgen-tab).
5. For Studio Pro 11.12, configure the **LLM Gateway** tab, as described in [Configuring the LLM Gateway Tab](#llm-gateway-tab).

The **Appgen** tab and the **LLM Gateway** tab each store their own API key and are saved independently.

The provider, region, model IDs, and API key come from your LLM provider and are entered on the Maia page of Private Mendix Platform. The host names come from your DNS and are entered as ingress.hostName. The TLS certificates are stored as TLS Secrets and referenced as ingress.certSecret. The OIDC URL of Private Mendix Platform is set as MXASSIST_COPILOT_MXID3_URL in both charts. Versions and registry paths come from the Download Portal. The Studio Pro patch file comes from the home page of Private Mendix Platform.

{{< figure src="/attachments/private-platform/pmp-maia/diagram3.png" alt="A diagram showing where each value comes from" class="no-border" >}}

#### Configuring the Appgen Tab {#appgen-tab}

On the **Appgen** tab, fill out the following information:

* **Maia Appgen URL** – Enter the URL where `maia-appgen` is installed, for example, `https://maia.example.com`. If you enabled the ingress for `maia-appgen`, this field is filled in when you open the page for the first time.
* **LLM Provider** – Select your LLM provider: **Amazon Bedrock**, **Azure AI**, **Anthropic**, or **OpenAI**.
* **Amazon Bedrock Region** – Shown for AWS Bedrock only. Enter the region where you have model access, for example, `eu-central-1`.
* **Azure AI Endpoint** and **Azure AI Model Version** – Shown for Azure only. Both are required.
* **Small Text Model** and **Small Files Model** – Enter one of the following model IDs, depending on your chosen LLM:

    * For AWS Bedrock Claude models, enter `<your region prefix>.anthropic.claude-haiku-4-5-20251001-v1:0`
    * For Anthropic models, enter `claude-haiku-4-5-20251001`
    * For Azure models, enter `o3-mini`
    * For OpenAI models, enter `gpt-5-mini-2025-08-07`

* **Large Text Model**, **Large Files Model**, and **Fallback Model** – Enter one of the following model IDs, depending on your chosen LLM:

    * For AWS Bedrock Claude models, enter `<your region prefix>.anthropic.claude-sonnet-4-5-20250929-v1:0`
    * For Anthropic models, enter `claude-opus-4-6`
    * For Azure models, enter `o3-mini`
    * For OpenAI models, enter `gpt-5-mini-2025-08-07`

* **API Key** – Enter the key, or specify your secret source. For more information, see [Entering the API Key](#api-key).

Click **Save**. Private Mendix Platform checks the fields, writes the configuration to the `maia-appgen` configuration Secret, and updates the Studio Pro patch file.

{{% alert color="info" %}}
For AWS Bedrock Claude models, the region prefix is the same as for inference profile IDs, for example, `eu`. Enter the model IDs without a provider prefix such as `bedrock/`, because Private Mendix Platform adds it.
{{% /alert %}}

`maia-appgen` sends a `temperature` value with each request and requires the model to call a tool. On AWS Bedrock, use the Claude 4.5 models listed above. Newer Claude models, such as Claude Sonnet 5, Claude Sonnet 5.5, and Claude Haiku 5.5, reject these requests, and Maia fails with an error.

For AWS Bedrock, Private Mendix Platform 2.8 fills in default model IDs with the `eu` region prefix. The default **Fallback Model** is `eu.anthropic.claude-sonnet-4-20250514-v1:0`, which is not in the tested list. Replace it with the Claude Sonnet 4.5 model ID, change the prefix of all five model IDs if you use a region outside the EU, and click **Save**.

#### Configuring the LLM Gateway Tab {#llm-gateway-tab}

The **LLM Gateway** tab is used by Studio Pro 11.12 for the Maia Make chat. To configure it, perform the following steps:

1. In **Maia LLM Gateway URL**, enter the URL of `maia-llm-gateway`, for example, `https://llm-gateway.example.com`. If you enabled the ingress for `maia-llm-gateway`, this field is filled in when you open the page for the first time.
2. Click **Create** to add the model. The tab holds one model. If a model already exists, click **Edit** on it instead.
3. Fill out the following information:

    * **AWS Bedrock Region** – The region where you have model access
    * **Model ID** – The ID of the model, for example, `<your region prefix>.anthropic.claude-sonnet-5-5`
    * **API Key** – Enter the key, or specify your secret source

    Enter the region and the model ID without spaces before or after the value.

4. Click **Save**.

Studio Pro 11.12 does not send the Model ID to the LLM Gateway. It requests a fixed model name that is built into each Studio Pro version, for example *Claude Sonnet 4.6* in Studio Pro 11.12.4 and *Claude Sonnet 5.5* in Studio Pro 11.12.8, and *Claude Haiku 4.5* for small requests. Private Mendix Platform 2.8.2 and above registers the model that you configure under all of these names, so every supported Studio Pro 11.12 patch version uses the **Model ID** that you enter. Small requests are also sent to this model.

In Private Mendix Platform 2.8.1, the form shows a read-only **ID** field with the value *Claude Sonnet 4.6*. In Private Mendix Platform 2.8.2 and above, this field is hidden, and the **Provider** field is labeled **Provider (Amazon Bedrock only)**.

{{% alert color="warning" %}}
Each time you click **Save**, Private Mendix Platform rewrites the Maia configuration Secrets from the values on this page. Do not edit these Secrets in any other way, because your changes are overwritten.

Deleting the model on the **LLM Gateway** tab does not stop the LLM Gateway. The gateway keeps using the last configuration until it restarts. To stop it immediately, run `kubectl rollout restart deployment/maia-llm-gateway -n <your-namespace>` after you delete the model. To stop the key being used at all, revoke it at your provider.
{{% /alert %}}

#### Entering the API Key {#api-key}

Enter the API key on the **Appgen** tab and on the **LLM Gateway** tab. Private Mendix Platform stores the key encrypted in its database. Enter only the key value. Do not include a variable name, such as `export AWS_BEARER_TOKEN_BEDROCK=`, or quotes. An AWS Bedrock API key starts with `ABSK` (long-term key) or `bedrock-api-key-` (short-term key).

If you use an external secret store, the key names are listed in [Configuring External Secret Management with AWS Secret Manager](/private-mendix-platform/configure-aws-secret-manager/), [Azure Key Vault](/private-mendix-platform/configure-azure-key-vault/), and [HashiCorp Vault](/private-mendix-platform/configure-hashicorp-vault/). The **Appgen** tab and the **LLM Gateway** tab both use the Amazon Bedrock key name.

## Connecting Studio Pro {#studio-pro}

Studio Pro finds the Maia services through the Studio Pro patch file of Private Mendix Platform. When you save the Maia URLs, Private Mendix Platform adds them to the patch file: the **Maia Appgen URL** for Studio Pro 11.6 and 11.12, and the **Maia LLM Gateway URL** for Studio Pro 11.12. Studio Pro 9.24 and 10.24 do not receive Maia URLs.

Each developer must perform the following steps after the Maia settings are saved:

1. Sign in to Private Mendix Platform.
2. On the home page, download Studio Pro and the Studio Pro patch file. For more information, see [Installing Mendix Studio Pro](/private-mendix-platform/apps/#install-studio-pro).
3. Extract the patch file to the *modeler* directory in the Studio Pro installation directory, and let it replace the files.
4. Start Studio Pro and sign in with your Private Mendix Platform account.
5. Open the **Maia** pane in the upper-right corner of Studio Pro, or click **View** > **Maia**.

If an administrator changes a Maia URL, Private Mendix Platform generates a new patch file. Each developer must download and apply the new patch file.

{{% alert color="info" %}}
You do not need to configure an LLM provider in Studio Pro. The **Enable configuring a custom AI provider for Maia** option in Studio Pro is a separate feature that connects one workstation directly to a provider. It does not use the Maia services of Private Mendix Platform.
{{% /alert %}}

The following diagram shows how a Maia request travels and which credential is used at each step:

1. Studio Pro signs in to Private Mendix Platform and receives a token.
2. Studio Pro sends Maia Make requests to `maia-llm-gateway` and app generation requests to `maia-appgen`, using that token.
3. The Maia services check the token with Private Mendix Platform and call the LLM provider with the API key.
4. The answer returns to Studio Pro, which applies the changes to your local app.

{{< figure src="/attachments/private-platform/pmp-maia/request.png" alt="Request flow" class="no-border" >}}

## Verifying the Installation {#verifying}

To verify that Maia works, perform the following checks:

1. Check that the Maia pods are running:

    ```bash
    kubectl get pods -n <your-namespace> -l app.kubernetes.io/component=maia-appgen
    kubectl get pods -n <your-namespace> -l app.kubernetes.io/component=maia-llm-gateway
    ```

2. Check that both services respond through the ingress:

    ```bash
    curl https://maia.example.com/copilot/appgen/management/health
    curl https://llm-gateway.example.com/copilot/llm-gateway/management/health
    ```

3. After you save the Maia settings, check that the configuration Secrets are filled. The following commands print only the size of each configuration, not its content:

    ```bash
    kubectl get secret -n <your-namespace> -l app.kubernetes.io/component=maia-appgen -o jsonpath='{.items[*].data.config}' | wc -c
    kubectl get secret -n <your-namespace> -l app.kubernetes.io/component=maia-llm-gateway -o jsonpath='{.items[*].data.config}' | wc -c
    ```

    A value greater than zero means that Private Mendix Platform wrote the configuration.

4. In Studio Pro, open the **Maia** pane and enter a short request, for example, *Add an entity Customer with a name and an email address*.

{{% alert color="warning" %}}
The configuration Secrets contain your API key. Do not display them with `-o yaml`, `-o json`, or by decoding them.
{{% /alert %}}

## Troubleshooting {#troubleshooting}

{{< expandable-table >}}

| Symptom | Cause | Solution |
| --- | --- | --- |
| The installation fails with *env must contain MXASSIST_COPILOT_MXID3_URL with a non-empty value*. | The variable is missing. | Set `MXASSIST_COPILOT_MXID3_URL` for the component. |
| The installation fails with *image.registry is required*, *image.name is required*, or *image.tag is required*. | An image value is missing. | Set all three image values. |
| The installation fails with *Already installed in namespace*. | A release of the same chart already exists in the namespace. | Upgrade the existing release instead. |
| The Maia pods show `ImagePullBackOff`. | The cluster cannot pull the image. | Add a pull secret for `registry.mendix.com`, or correct the registry path of your copy. |
| The health URL does not respond or shows a certificate error. | The DNS record or the TLS Secret is missing or incorrect. | Check that the host name points to the ingress controller and that `ingress.certSecret` refers to a valid TLS Secret for that host name. |
| The Maia URLs are not filled in on the Maia page. | Private Mendix Platform was applied before the Maia components were installed. | Re-apply Private Mendix Platform. |
| Clicking **Save** shows *Failed to update. Check error logs.* | Private Mendix Platform cannot write the configuration Secret. | Make sure that `runtimeAutomountServiceAccountToken` is set to `true` and that the Private Mendix Platform pod was restarted afterward. Re-apply Private Mendix Platform so that it creates its role bindings. Check the Private Mendix Platform log. |
| Clicking **Save** shows *Invalid inputs* or *This field is required*. | A required field is empty. | Fill in all model fields, the API key, and the region or Azure fields. |
| On the **LLM Gateway** tab, saving a new model fails with *ID must be unique* (2.8.1), or clicking **Create** shows *An LLM Gateway model already exists* (2.8.2 and above). | The tab holds one model, and one already exists. | Click **Edit** on the existing model and change its values. |
| The Maia logs show *Invalid API Key format: Must start with pre-defined prefix*. | The API key field contains more than the key, for example a variable name or quotes. | Enter only the key value and click **Save**. |
| Maia worked, and then stopped working after some hours. | The API key expired, for example a short-term AWS Bedrock key. | Enter a valid key on both tabs and click **Save** on each. Use a long-term key. |
| The Maia logs show that a model *has reached the end of its life*. | The model is retired by the provider. | Enter a model that your provider still offers. |
| The `maia-appgen` logs show *tool_choice: type "tool" and "any" are not supported for this model*. | A model on the **Appgen** tab does not support a required tool call, for example Claude Sonnet 5.5. | Enter the Claude 4.5 models from [Configuring the Appgen Tab](#appgen-tab) and click **Save**. |
| The `maia-appgen` logs show *`temperature` is deprecated for this model*. | A model on the **Appgen** tab does not accept a temperature value, for example Claude Sonnet 5 or Claude Haiku 5.5. | Enter the Claude 4.5 models from [Configuring the Appgen Tab](#appgen-tab) and click **Save**. |
| The Maia pane is missing in Studio Pro, or Maia does not use your provider. | The patch file is not applied, it was downloaded before the Maia settings were saved, or the Studio Pro version is not supported. | Use a supported Studio Pro version (see [Supported Versions](#supported-versions)), download the patch file again, and extract it to the *modeler* directory. |
| The Maia Make chat shows *Model 'Claude Sonnet 5.5' is not supported by LiteLLMProvider. Supported models: Claude Sonnet 4.6*. | The Studio Pro version requests a model name that the LLM Gateway configuration does not contain, for example Studio Pro 11.12.8 with Private Mendix Platform 2.8.1. | Upgrade Private Mendix Platform to 2.8.2 or above. If you already run 2.8.2, click **Save** on the **LLM Gateway** tab, or restart Private Mendix Platform. |
| The Maia Make chat still works after the LLM Gateway model was deleted. | The LLM Gateway keeps its last configuration until it restarts. | Restart the `maia-llm-gateway` deployment. |
| The `maia-llm-gateway` logs show a connection or endpoint error for AWS Bedrock, and the settings look correct. | The region or Model ID has a space before or after it. | Retype **AWS Bedrock Region** and **Model ID** without spaces and click **Save**. |
| The Maia Make chat is not available in Studio Pro 11.6. | The LLM Gateway is used by Studio Pro 11.12. | Use Studio Pro 11.12 for the Maia Make chat. |
| Maia returns errors after you sign in. | The Maia services cannot check your sign-in, or cannot reach the provider. | Check `MXASSIST_COPILOT_MXID3_URL`, outbound access from the cluster, and the Maia logs. If the certificate of Private Mendix Platform is issued by a private certificate authority, set `MXASSIST_COPILOT_MXID3_SSL_CA_CERT` for `maia-llm-gateway`. |
| The Maia logs show provider errors, such as access denied or model not found. | The region, model ID, model access, or API key is incorrect. | Check the model access for that region in your provider console, and enter model IDs without a provider prefix. |
| Pages or workflows generated by Azure or OpenAI models are incomplete. | Some request types are not fully supported by these models. | Use AWS Bedrock or Anthropic Claude models. See [Feature Comparison](#feature-comparison). |

{{< /expandable-table >}}

To view the Maia logs, run the following commands:

```bash
kubectl logs -n <your-namespace> -l app.kubernetes.io/component=maia-appgen --tail=200
kubectl logs -n <your-namespace> -l app.kubernetes.io/component=maia-llm-gateway --tail=200
```

To share a Maia conversation with Mendix Support, in Studio Pro 11.12, go to **Help** > **Support Tools** > **Capture Maia Agent Session**.

## Security Considerations {#security}

* Create an API key that is used only by Maia, with the smallest set of permissions that your provider allows. This lets you rotate or revoke the key without affecting other systems.
* Do not store the API key in Helm values files, in version control, in tickets, or in screenshots.
* Only Company Administrators can change the Maia settings.
* Each Maia service can access only its own configuration Secret.
* Maia requests contain your prompt, any files that you attach, and the app context that Studio Pro sends. The Maia services send them to your LLM provider under the terms of your agreement with that provider. Review the data-retention and data-residency terms of your provider, and choose a region that matches your requirements.
* Private Mendix Platform does not rotate the API key. When you rotate the key at your provider, enter the new key on the **Appgen** tab and on the **LLM Gateway** tab, and click **Save** on each.

## Upgrading and Uninstalling {#upgrading}

Upgrade the Maia components together with Private Mendix Platform, to the versions of the new release. When you upgrade a Maia chart, the chart keeps the name and content of its configuration Secret. Do not delete the configuration Secrets between upgrades. For more information, see [Upgrading Private Mendix Platform](/private-mendix-platform/upgrade/).

After you upgrade Private Mendix Platform to 2.8.2 or above, you do not need to save the Maia settings again. Private Mendix Platform rewrites the LLM Gateway configuration each time it starts. If it cannot do this, it logs a warning in the `Maia` log node and starts normally. In that case, open the **LLM Gateway** tab, click **Edit** on the model, and click **Save**.

To uninstall Maia, follow the steps in [Uninstalling Maia](/private-mendix-platform/interactive-installation/#uninstalling-maia). Then remove the DNS records and TLS Secrets for the Maia host names, and revoke the API key at your LLM provider.

## Read More

* [Install Private Mendix Platform in GUI Mode](/private-mendix-platform/interactive-installation/)
* [Installation Reference](/private-mendix-platform/installation-reference/)
* [Private Mendix Platform Download Portal](/private-mendix-platform/download-portal/)
* [Maia Make Capabilities](/refguide/maia-make/)
* [Mendix AI Assistance (Maia)](/refguide/mendix-ai-assistance/)
