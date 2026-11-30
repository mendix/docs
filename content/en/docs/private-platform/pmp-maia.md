---
title: "Maia in Private Mendix Platform"
url: /private-mendix-platform/maia/
description: "Describes how to install, configure, and verify Mendix AI Assistance (Maia) with your own LLM provider in Private Mendix Platform."
weight: 51
---

## Supported Versions {#supported-versions}

{{% alert color="warning" %}}
Maia in Private Mendix Platform is available only in **Studio Pro 11**: Studio Pro 11.6 MTS and Studio Pro 11.12 LTS. Studio Pro 9.24 and 10.24 cannot use the Maia services of Private Mendix Platform.
{{% /alert %}}

| Studio Pro | Maia in Private Mendix Platform | Maia services used | Minimum Private Mendix Platform version |
| --- | --- | --- | --- |
| 9.24 LTS | Not supported | – | – |
| 10.24 LTS | Not supported | – | – |
| 11.6 MTS | Supported | `maia-appgen` | 2.6 |
| 11.12 LTS | Supported, including the Maia Make chat | `maia-appgen` and `maia-llm-gateway` | 2.8 (2.8.2 for Studio Pro 11.12.8 and above) |

For Studio Pro 11.12.8 and above, use Private Mendix Platform 2.8.2 or above. With earlier Private Mendix Platform versions, the Maia Make chat in Studio Pro 11.12.8 fails with *Model 'Claude Sonnet 5.5' is not supported*.

| Capability | Studio Pro 11.6 | Studio Pro 11.12 | Private Mendix Platform service used |
| --- | --- | --- | --- |
| Start with Maia | Yes | Yes | `maia-appgen` (11.6 and 11.12) |
| Domain models and pages in Maia Make | Yes | Yes | 11.6: `maia-appgen`; 11.12: `maia-llm-gateway` |
| Workflows in Maia Make | Yes | Yes | 11.6: `maia-appgen`; 11.12: `maia-llm-gateway` |
| Maia Make chat (through the LLM Gateway) | No | Yes | `maia-llm-gateway` (11.12 only) |
| Best Practice, UI, and Workflow Recommenders | Yes | Yes | None: runs in Studio Pro |
| Validation Assist | Yes | Yes | None: runs in Studio Pro |

In Studio Pro 11.6, Maia Make sends its requests to `maia-appgen`. In Studio Pro 11.12, Maia Make is an agent that sends every request to `maia-llm-gateway`, and only Start with Maia still uses `maia-appgen`. So for Studio Pro 11.12 you need both services, configured on the **Appgen** tab and the **LLM Gateway** tab.

The following Maia capabilities are not available in Private Mendix Platform: Maia Chat, Maia Learn, Maia Explain, Logic Recommender, Maia for OQL, and Translation Generator.

Use a Studio Pro patch version that your Private Mendix Platform release supports. Private Mendix Platform connects Studio Pro to its Maia services through the Studio Pro patch file, which it provides for the supported 11.6 and 11.12 patch versions. For more information, see [Connecting Studio Pro](#studio-pro).

## Introduction

Mendix AI Assistance (Maia) refers to Mendix Platform capabilities that use [artificial intelligence (AI)](https://www.mendix.com/glossary/artificial-intelligence-ai/) to help you model and deliver Mendix apps faster. In Studio Pro, you describe what you need in plain language, and Maia creates or changes app documents, such as the domain model, pages, microflows, and workflows. You review the changes in the regular Studio Pro editors and commit or undo them like any other change.

This document explains how Maia works in Private Mendix Platform, what you need to install, which values you need and where to get them, and how to configure Private Mendix Platform and Studio Pro so that your developers can use Maia.

### How Maia in Private Mendix Platform Differs from Mendix Cloud

In Private Mendix Platform, you run the Maia services yourself and connect them to your own Large Language Model (LLM) provider account (bring your own LLM). This has the following consequences:

* The Maia services run in your Kubernetes cluster, in the same namespace as Private Mendix Platform.
* Maia uses the LLM provider, region, and models that you choose, under your own contract with that provider.
* Developers sign in with their Private Mendix Platform account. Private Mendix Platform checks who may use Maia.
* Maia requests from Studio Pro go to the Maia services in your cluster. The Maia services call the LLM provider with the provider's API key. Studio Pro never receives the key.

### Maia Capabilities in Private Mendix Platform

Maia in Private Mendix Platform has the following capabilities:

* **Start with Maia** – generates an app with a domain model, data management pages, test data, and a tailored home page, based on a text description and an optional image or PDF. For more information, see [Start with Maia](/refguide/start-with-maia/).
* **Maia Make** – a conversational interface in Studio Pro that generates and explains app documents, including domain models, pages, and workflows. For more information, see [Maia Make Capabilities](/refguide/maia-make/).
* **Best Practice Recommender**, **UI Recommender**, and **Workflow Recommender** – for more information, see [Best Practice Recommender](/refguide/best-practice-recommender/), [UI Recommender](/refguide/ui-recommender/), and [Workflow Recommender](/refguide/workflow-recommender/).
* **Validation Assist** – for more information, see [Validation Assist](/refguide/validation-assist/).

For the capabilities per Studio Pro version, see [Supported Versions](#supported-versions).

## Architecture {#architecture}

The following diagram shows where each component runs and which connections are made. Each arrow starts at the component that opens the connection.

{{< figure src="/attachments/private-platform/pmp-maia/07-where-everything-runs.png" alt="Where everything runs: the developer workstation and the administrator's browser connect over HTTPS to the ingress controller of your cluster. The ingress routes three host names to Private Mendix Platform, maia-appgen, and maia-llm-gateway in the Private Mendix Platform namespace. Private Mendix Platform writes two configuration Secrets, which the Maia services watch. The Maia services call your LLM provider over HTTPS with the API key." class="no-border" >}}

Maia in Private Mendix Platform consists of the following components:

| Component | Runs in | Purpose |
| --- | --- | --- |
| Studio Pro with the Private Mendix Platform patch file | Developer workstation | Sends Maia requests to the Maia services, using the developer's Private Mendix Platform sign-in |
| `mxplatform` (Private Mendix Platform) | Private Mendix Platform namespace | Provides the Maia settings page, signs developers in, writes the Maia configuration to Kubernetes Secrets, and generates the Studio Pro patch file |
| `maia-appgen` | Private Mendix Platform namespace | Serves app generation, such as Start with Maia |
| `maia-llm-gateway` | Private Mendix Platform namespace | Serves the Maia Make chat in Studio Pro 11.12 |
| Two Kubernetes Secrets | Private Mendix Platform namespace | Hold the LLM configuration, including the API key. The charts create them empty; Private Mendix Platform fills them when you save the Maia settings |
| LLM provider | Your provider account | Runs the language models |

The following connections cross a boundary:

* Studio Pro and the administrator's browser connect over HTTPS to your ingress controller.
* `maia-appgen` and `maia-llm-gateway` connect over HTTPS to your LLM provider, using the API key.
* `maia-appgen` and `maia-llm-gateway` connect to the OIDC endpoint of Private Mendix Platform (`https://<your Private Mendix Platform host>/oidc/`) to check the developer's sign-in.

## Prerequisites {#prerequisites}

### Versions

* A supported combination of Private Mendix Platform and Studio Pro. For more information, see [Supported Versions](#supported-versions).
* The Maia components that belong to your Private Mendix Platform release, as listed in the Download Portal. The examples in this document use the 2.8.2 versions:

    | Private Mendix Platform | `maia-appgen` chart | `maia-appgen` image | `maia-llm-gateway` chart | `maia-llm-gateway` image |
    | --- | --- | --- | --- | --- |
    | 2.8.1 | 0.1.5 | 0.39.4 | 0.1.1 | 0.13.4 |
    | 2.8.2 | 0.1.6 | 0.39.5 | 0.1.3 | 0.15.6 |

### Infrastructure

* A working Private Mendix Platform installation.
* An ingress controller. The Maia charts default to the `nginx` Ingress class and set NGINX annotations for long request timeouts (600 seconds) and large request bodies, because LLM calls can take a long time and developers can attach files.
* Two DNS host names for the Maia services, for example `maia.example.com` and `maia-llm.example.com`, that point to your ingress controller.
* HTTPS for each Maia host name. Private Mendix Platform always uses `https://` for the Maia URLs. You can store a TLS certificate as a `kubernetes.io/tls` Secret in the Private Mendix Platform namespace and reference it in the Ingress, or terminate TLS at your load balancer. The developer workstations must trust the certificate.
* Outbound network access from the cluster to your LLM provider's API endpoint, and from the Maia pods to the URL of your Private Mendix Platform.
* Permission for Private Mendix Platform to use the Kubernetes API. Private Mendix Platform writes the Maia configuration Secrets with its service account. Make sure that the `OperatorConfiguration` of the Mendix Operator that manages Private Mendix Platform contains `runtimeAutomountServiceAccountToken: true`. For more information, see [Advanced Deployment Settings](/developerportal/deploy/private-cloud-cluster/#advanced-deployment-settings).
* Access to the images and charts in `registry.mendix.com/maia/`, or a copy of them in your own registry. To pull them, you need a Mendix personal access token with the `mx:registry:access` scope. For more information, see [Private Mendix Platform Download Portal](/private-mendix-platform/download-portal/).
* Capacity for the Maia pods. By default, `maia-appgen` requests 500m CPU and 1 GiB memory, with limits of 1 CPU and 2 GiB. `maia-llm-gateway` sets no default requests or limits; set them to match your usage.

### LLM Provider

* An account with one of the following providers: Amazon Bedrock, Anthropic, Azure AI, or OpenAI.
* Access to the models that you want to use, in the region that you want to use. In Amazon Bedrock, model access is granted per region. For the **Appgen** tab, use the models listed in [Model IDs](#model-ids).
* An API key that you create only for Maia. For Amazon Bedrock, use a long-term API key. Short-term Amazon Bedrock API keys expire after at most 12 hours, and Private Mendix Platform does not renew them.

{{% alert color="info" %}}
The quality of results has been verified on Claude Sonnet 4.5. With Azure and OpenAI models, the output quality for some request types may be low or inconsistent. For details, see [Feature Comparison](#feature-comparison).
{{% /alert %}}

### Roles

| Role | Responsibility |
| --- | --- |
| Kubernetes administrator | Installs the charts in the Private Mendix Platform namespace, configures the Mendix Operator, and re-applies Private Mendix Platform |
| Network or DNS administrator | Creates the DNS records and the TLS certificates |
| LLM provider account owner | Grants model access, creates the API key, and manages cost and quotas |
| Private Mendix Platform [Company Administrator](/private-mendix-platform/reference-guide/admin/company/) | Configures the Maia settings page |
| Developer | Installs Studio Pro and the patch file, and uses Maia |

## Overview of the Setup {#overview}

The following diagram shows the order of the setup steps and who performs each step.

{{< figure src="/attachments/private-platform/pmp-maia/11-setup-checklist-flow.png" alt="Setup steps: 1 prepare the LLM provider, 2 create the DNS names and TLS certificates, 3 get the charts and images, 4 install maia-appgen and maia-llm-gateway, 5 re-apply Private Mendix Platform, 6 configure Maia in Private Mendix Platform, 7 install Studio Pro with the patch file, 8 verify." class="no-border" >}}

## Installing Maia {#installing}

### What You Install

{{< figure src="/attachments/private-platform/pmp-maia/08-what-to-install.png" alt="What to install: the base installation of Private Mendix Platform is already present. You install the maia-appgen and maia-llm-gateway charts in the Private Mendix Platform namespace and then re-apply the mxplatform chart. You provide the ingress controller, DNS, TLS, the Operator setting, registry access, the LLM provider account, and Studio Pro with the patch file." class="no-border" >}}

Install both Maia charts in the namespace where Private Mendix Platform runs. Each chart creates the following resources:

* A Deployment and a Service on port 8080
* A service account, and a Role that gives that service account access to the chart's own configuration Secret only
* An empty configuration Secret (`appgen-llm-config` or `llm-gateway-config`)
* If you enable the ingress, an Ingress for your host name. `maia-appgen` also creates a second Ingress that routes the path `/chat/v1/apps` to `/copilot/appgen/v1/generate`.

After you install the charts, re-apply Private Mendix Platform. Private Mendix Platform then finds the Maia components, sets its Maia configuration (the Maia URLs and the names of the Secrets), and creates the role bindings that allow it to write the Maia Secrets.

{{% alert color="warning" %}}
Install the Maia charts before you re-apply Private Mendix Platform. If you install Maia after Private Mendix Platform and do not re-apply it, Private Mendix Platform does not detect Maia.
{{% /alert %}}

You can install only one release of each Maia chart per namespace. Keep `serviceAccount.create` and `serviceAccount.automount` set to `true`, because the Maia services read their configuration through the Kubernetes API.

### Getting the Charts and Images

To get the Maia charts and images, perform the following steps:

1. In the [Private Mendix Platform Download Portal](https://privateplatform.mendix.com/), go to **Artifact Management**, select your Private Mendix Platform version, and find `maia-appgen` and `maia-llm-gateway`.
2. Sign in to the registry with your personal access token:

    ```bash
    helm registry login registry.mendix.com -u pat -p <your-personal-access-token>
    ```

3. Pull the charts:

    ```bash
    helm pull oci://registry.mendix.com/maia/charts/maia-appgen --version 0.1.6
    helm pull oci://registry.mendix.com/maia/charts/maia-llm-gateway --version 0.1.3
    ```

4. If your cluster cannot pull from `registry.mendix.com`, copy the images `registry.mendix.com/maia/maia-appgen:0.39.5` and `registry.mendix.com/maia/maia-llm-gateway:0.15.6` to your own registry. If you use the interactive installer, you can use the `installer init migrate` command.

### Creating the TLS Secrets

If you terminate TLS at the Ingress, create a TLS Secret for each Maia host name in the Private Mendix Platform namespace, or let your certificate manager create them:

```bash
kubectl create secret tls maia-appgen-tls --cert=<appgen-cert-file> --key=<appgen-key-file> -n <your-namespace>
kubectl create secret tls maia-llm-gateway-tls --cert=<gateway-cert-file> --key=<gateway-key-file> -n <your-namespace>
```

### Installing with the Interactive Installer

To install Maia with the interactive installer, perform the following steps:

1. Run `./installer component -n=<your-namespace>`, where `<your-namespace>` is the namespace of Private Mendix Platform.
2. In the **Components at PMP ns** section, select **Maia**, and then configure the following settings:

    * **Image Prefix** – The registry and repository where the `maia-appgen` image is located
    * **Image Name** – The image name, for example, `maia-appgen`
    * **Image Tag** – The image tag, for example, `0.39.5`
    * **Enable Ingress** – Enable the ingress
    * **MXASSIST_COPILOT_MXID3_URL** – The OIDC URL of Private Mendix Platform, in the format `https://<your Private Mendix Platform host>/oidc/`

3. Select **Maia LLM Gateway**, and configure the same settings for the `maia-llm-gateway` image.
4. Run `./installer platform -n=<your-namespace>` to re-apply Private Mendix Platform. For more information, see [Adding Additional Components After Installing the Private Mendix Platform](/private-mendix-platform/interactive-installation/#adding-components).

### Installing with Helmfile

If you install Private Mendix Platform with Helmfile, add the following to your state values file, next to your other components:

```yaml
maia-appgen:
  enable: true
  image:
    name: maia/maia-appgen
    tag: "0.39.5"
  env:
    - name: MXASSIST_COPILOT_MXID3_URL
      value: "https://pmp.example.com/oidc/"
  ingress:
    enable: true
    className: nginx
    hostName: maia.example.com
    certSecret: maia-appgen-tls

maia-llm-gateway:
  enable: true
  image:
    name: maia/maia-llm-gateway
    tag: "0.15.6"
  env:
    - name: MXASSIST_COPILOT_MXID3_URL
      value: "https://pmp.example.com/oidc/"
  ingress:
    enable: true
    className: nginx
    hostName: maia-llm.example.com
    certSecret: maia-llm-gateway-tls
```

The images use the registry and pull secrets that you set in `global.imageRegistry`. When you run `helmfile apply`, Helmfile installs the Maia components before it applies `mxplatform`, and enables the Maia integration of `mxplatform` automatically. For more information, see [Installation Reference](/private-mendix-platform/installation-reference/).

### Installing with Helm

If you manage the charts with Helm directly, create a values file for each chart. The following example is for `maia-appgen`. The file for `maia-llm-gateway` is the same, with its own image name, host name, and TLS Secret:

```yaml
image:
  registry: registry.mendix.com/maia
  name: maia-appgen
  tag: "0.39.5"
imagePullSecrets:
  - name: <your-pull-secret>
env:
  - name: MXASSIST_COPILOT_MXID3_URL
    value: "https://pmp.example.com/oidc/"
ingress:
  enable: true
  className: nginx
  hostName: maia.example.com
  certSecret: maia-appgen-tls
```

Install both charts in the Private Mendix Platform namespace:

```bash
helm upgrade --install maia-appgen ./maia-appgen-0.1.6.tgz -n <your-namespace> -f values-appgen.yaml
helm upgrade --install maia-llm-gateway ./maia-llm-gateway-0.1.3.tgz -n <your-namespace> -f values-gateway.yaml
```

Then re-apply the `mxplatform` chart with the following values added:

```yaml
maiaEnabled: true
maiaLlmEnabled: true
maiaIngress:
  enable: true
  hostName: maia.example.com
maiaLlmIngress:
  enable: true
  hostName: maia-llm.example.com
```

If the certificate of your Private Mendix Platform is issued by a private certificate authority, the Maia services must trust that certificate authority. For `maia-llm-gateway`, add the CA certificate as the `MXASSIST_COPILOT_MXID3_SSL_CA_CERT` environment variable, in PEM format.

{{% alert color="warning" %}}
Do not add your LLM API key to any Helm values file. The charts have no setting for it. You enter the key in Private Mendix Platform, as described in [Configuring Maia](#configuring).
{{% /alert %}}

## Configuration Values {#values}

The following diagram shows where each value comes from and where you enter it.

{{< figure src="/attachments/private-platform/pmp-maia/09-where-each-value-comes-from.png" alt="Where each value comes from: the provider, region, model IDs, and API key come from your LLM provider and are entered on the Maia page of Private Mendix Platform. The host names come from your DNS and are entered as ingress.hostName. The TLS certificates are stored as TLS Secrets and referenced as ingress.certSecret. The OIDC URL of Private Mendix Platform is set as MXASSIST_COPILOT_MXID3_URL in both charts. Versions and registry paths come from the Download Portal. The Studio Pro patch file comes from the home page of Private Mendix Platform." class="no-border" >}}

| Value | Description | Where you get it | Where you enter it | Example |
| --- | --- | --- | --- | --- |
| Image registry, name, and tag | The location of the Maia images | Download Portal, **Artifact Management** | Helm `image` values or installer | `registry.mendix.com/maia`, `maia-appgen`, `0.39.5` |
| `MXASSIST_COPILOT_MXID3_URL` | The OIDC endpoint of Private Mendix Platform | The URL of your Private Mendix Platform followed by `/oidc/` | Environment variables of both charts | `https://pmp.example.com/oidc/` |
| Host names | DNS names for `maia-appgen` and `maia-llm-gateway` | Your DNS administrator | `ingress.hostName` of each chart | `maia.example.com`, `maia-llm.example.com` |
| TLS Secrets | The certificate and key for each host name | Your certificate authority or certificate manager | `ingress.certSecret` of each chart | `maia-appgen-tls` |
| **Maia Appgen URL** | The URL of `maia-appgen` | `https://` followed by the `maia-appgen` host name | Maia page, **Appgen** tab | `https://maia.example.com` |
| **Maia LLM Gateway URL** | The URL of `maia-llm-gateway` | `https://` followed by the gateway host name | Maia page, **LLM Gateway** tab | `https://maia-llm.example.com` |
| **LLM Provider** | Your LLM provider | Your choice | Maia page, **Appgen** tab | Amazon Bedrock |
| **Amazon Bedrock Region** | The AWS region where you have model access | AWS Management Console | Maia page, **Appgen** tab and **LLM Gateway** entries | `eu-central-1` |
| **Azure AI Endpoint** and **Azure AI Model Version** | Your Azure AI endpoint and API version | Azure portal | Maia page, **Appgen** tab | `https://<your-resource>.openai.azure.com/` |
| Model IDs | The five model slots for app generation, and the model for the LLM Gateway | Your LLM provider console | Maia page | See [Model IDs](#model-ids) |
| **API Key** | The key that the Maia services use to call your provider | Your LLM provider console | Maia page, on both the **Appgen** tab and the **LLM Gateway** tab | `<your-api-key>` |

## Configuring Maia in Private Mendix Platform {#configuring}

To configure Maia, perform the following steps:

1. Sign in to Private Mendix Platform as a user with [Company Administrator](/private-mendix-platform/reference-guide/admin/company/) access rights.
2. Switch to Admin Mode by clicking the profile picture in the upper-right corner of the screen and selecting **Switch to Admin Mode**.
3. In the left navigation menu, open the **Maia** settings page in the **Manage** section.

The page has two tabs: **Appgen** and **LLM Gateway**.

### Configuring the Appgen Tab

On the **Appgen** tab, fill out the following information:

* **Maia Appgen URL** – The URL of `maia-appgen`, for example, `https://maia.example.com`. If you enabled the ingress for `maia-appgen`, this field is filled in when you open the page for the first time.
* **LLM Provider** – Select **Amazon Bedrock**, **Azure AI**, **Anthropic**, or **OpenAI**.
* **Amazon Bedrock Region** – Shown for Amazon Bedrock only. Enter the region where you have model access. The default value is `eu-central-1`.
* **Azure AI Endpoint** and **Azure AI Model Version** – Shown for Azure AI only. Both are required.
* **Small Text Model**, **Small Files Model**, **Large Text Model**, **Large Files Model**, and **Fallback Model** – All five are required. For the values, see [Model IDs](#model-ids).
* **API Key** – Enter the key. For more information, see [Entering the API Key](#api-key).

Click **Save**. Private Mendix Platform checks the fields, writes the configuration to the `maia-appgen` configuration Secret, and updates the Studio Pro patch file.

### Configuring the LLM Gateway Tab

On the **LLM Gateway** tab, perform the following steps:

1. In **Maia LLM Gateway URL**, enter the URL of `maia-llm-gateway`, for example, `https://maia-llm.example.com`. If you enabled the ingress for `maia-llm-gateway`, this field is filled in when you open the page for the first time.
2. Click **Create** to add the model. The **LLM Gateway** tab holds one model. If a model already exists, click **Edit** on it instead.
3. Fill out the following information:

    * **AWS Bedrock Region** – The region where you have model access
    * **Model ID** – The ID of the model, for example, `<your region prefix>.anthropic.claude-sonnet-5-5`
    * **API Key** – Enter the key

    Enter the region and the model ID without spaces before or after the value.

4. Click **Save**.

The **Appgen** tab and the **LLM Gateway** tab each store their own API key and are saved separately.

The **LLM Gateway** tab uses Amazon Bedrock, and it holds one model. The **Model ID** that you enter determines which model is called.

Studio Pro 11.12 does not send the Model ID to the LLM Gateway. It requests a fixed model name that is built into each Studio Pro version, for example *Claude Sonnet 4.6* in Studio Pro 11.12.4 and *Claude Sonnet 5.5* in Studio Pro 11.12.8, and *Claude Haiku 4.5* for small requests. Private Mendix Platform 2.8.2 and above registers the model that you configure under all of these names, so every supported Studio Pro 11.12 patch version uses the **Model ID** that you enter. Small requests are also sent to this model, which can cost more than a small model would.

In Private Mendix Platform 2.8.1, the form shows a read-only **ID** field with the value *Claude Sonnet 4.6*. In Private Mendix Platform 2.8.2 and above, this field is hidden, and the **Provider** field is labeled **Provider (Amazon Bedrock only)**.

{{% alert color="warning" %}}
Each time you click **Save**, Private Mendix Platform rewrites the Maia configuration Secrets from the values on this page. Do not edit these Secrets in any other way, because your changes are overwritten.
{{% /alert %}}

{{% alert color="warning" %}}
Deleting the model on the **LLM Gateway** tab does not stop the LLM Gateway. The gateway keeps using the last configuration until it restarts. To stop it immediately, run `kubectl rollout restart deployment/maia-llm-gateway -n <your-namespace>` after you delete the model. To stop the key being used at all, revoke it at your provider.
{{% /alert %}}

### Model IDs {#model-ids}

Enter the model IDs without a provider prefix. Private Mendix Platform adds the prefix itself.

#### Models for the Appgen Tab

`maia-appgen` sends a `temperature` value with each request and requires the model to call a tool. Use models that accept both. For Amazon Bedrock, use the Claude 4.5 models in the following table. Newer Claude models, such as Claude Sonnet 5, Claude Sonnet 5.5, and Claude Haiku 5.5, reject these requests, and Maia fails with an error. For the error messages, see [Troubleshooting](#troubleshooting).

The following models have been tested:

| Field | Amazon Bedrock | Anthropic | Azure AI | OpenAI |
| --- | --- | --- | --- | --- |
| **Small Text Model** and **Small Files Model** | `<your region prefix>.anthropic.claude-haiku-4-5-20251001-v1:0` | `claude-haiku-4-5-20251001` | `o3-mini` | `gpt-5-mini-2025-08-07` |
| **Large Text Model** and **Large Files Model** | `<your region prefix>.anthropic.claude-sonnet-4-5-20250929-v1:0` | `claude-opus-4-6` | `o3-mini` | `gpt-5-mini-2025-08-07` |
| **Fallback Model** | `<your region prefix>.anthropic.claude-sonnet-4-5-20250929-v1:0` | `claude-opus-4-6` | `o3-mini` | `gpt-5-mini-2025-08-07` |

For Amazon Bedrock Claude models, the region prefix is the same as for inference profile IDs, for example, `eu`. A regional inference profile keeps requests within that geography. Use models that your provider still offers: a model that has reached its end of life returns an error.

For Amazon Bedrock, Private Mendix Platform 2.8 fills in default model IDs with the `eu` region prefix. The default **Fallback Model** is `eu.anthropic.claude-sonnet-4-20250514-v1:0`, which is not in the tested list. Replace it with the Claude Sonnet 4.5 model ID from the table, change the prefix of all five model IDs if you use a region outside the EU, and click **Save**.

#### Model for the LLM Gateway Tab

The **LLM Gateway** tab has its own **Model ID**, which is used for the Maia Make chat in Studio Pro 11.12. You can enter a different model there than on the **Appgen** tab.

The following model has been tested:

| Field | Amazon Bedrock |
| --- | --- |
| **Model ID** | `<your region prefix>.anthropic.claude-sonnet-5-5` |

The **LLM Gateway** tab supports Amazon Bedrock only, so there are no columns for other providers.

### Entering the API Key {#api-key}

Enter the API key on the **Appgen** tab and on the **LLM Gateway** tab. Private Mendix Platform stores the key encrypted in its database.

Enter only the key value. Do not include a variable name, such as `export AWS_BEARER_TOKEN_BEDROCK=`, or quotes. An Amazon Bedrock API key starts with `ABSK` (long-term key) or `bedrock-api-key-` (short-term key).

## Connecting Studio Pro {#studio-pro}

Studio Pro finds the Maia services through the Studio Pro patch file of Private Mendix Platform. When you save the Maia URLs, Private Mendix Platform adds them to the patch file: the **Maia Appgen URL** for Studio Pro 11.6 and 11.12, and the **Maia LLM Gateway URL** for Studio Pro 11.12. Studio Pro 9.24 and 10.24 do not receive Maia URLs.

Each developer must perform the following steps after the Maia settings are saved:

1. Sign in to Private Mendix Platform.
2. On the home page, download Studio Pro and the Studio Pro patch file.
3. Install Studio Pro. For more information, see [Installing Studio Pro](/refguide/install/#install).
4. Extract the patch file to the *modeler* directory in the Studio Pro installation directory, and let it replace the files.
5. Start Studio Pro and sign in with your Private Mendix Platform account.
6. Open the **Maia** pane in the upper-right corner of Studio Pro, or click **View** > **Maia**.

For more information, see [Installing Mendix Studio Pro](/private-mendix-platform/apps/#install-studio-pro).

{{% alert color="info" %}}
If an administrator changes a Maia URL, Private Mendix Platform generates a new patch file. Each developer must download and apply the new patch file.
{{% /alert %}}

{{% alert color="info" %}}
You do not need to configure an LLM provider in Studio Pro. The **Enable configuring a custom AI provider for Maia** option in Studio Pro is a separate feature that connects one workstation directly to a provider. It does not use the Maia services of Private Mendix Platform.
{{% /alert %}}

### Request Flow

The following diagram shows how a Maia request travels and which credential is used at each step.

{{< figure src="/attachments/private-platform/pmp-maia/10-request-path.png" alt="Request flow: Studio Pro signs in to Private Mendix Platform and receives a token. It sends Maia Make requests to maia-llm-gateway and app generation requests to maia-appgen, using that token. The Maia services check the token with Private Mendix Platform and call the LLM provider with the API key. The answer returns to Studio Pro, which applies the changes to your local app." class="no-border" >}}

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
    curl https://maia-llm.example.com/copilot/llm-gateway/management/health
    ```

3. After you save the Maia settings, check that the configuration Secrets are filled. The following command prints only the size of each configuration, not its content:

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

| Symptom | Cause | Solution |
| --- | --- | --- |
| The Helm installation fails with *env must contain MXASSIST_COPILOT_MXID3_URL with a non-empty value*. | The variable is missing. | Add `MXASSIST_COPILOT_MXID3_URL` to the `env` values of the chart. |
| The Helm installation fails with *image.registry is required*, *image.name is required*, or *image.tag is required*. | An image value is missing. | Set all three image values. |
| On the **LLM Gateway** tab, saving a new model fails with *ID must be unique* (2.8.1), or clicking **Create** shows *An LLM Gateway model already exists* (2.8.2 and above). | The tab holds one model, and one already exists. | Click **Edit** on the existing model and change its values. |
| The Helm installation fails with *Already installed in namespace*. | A release of the same chart already exists in the namespace. | Upgrade the existing release instead. |
| The Maia pods show `ImagePullBackOff`. | The cluster cannot pull the image. | Add a pull secret for `registry.mendix.com`, or correct the registry path of your copy. |
| The health URL does not respond or shows a certificate error. | The DNS record or the TLS Secret is missing or incorrect. | Check that the host name points to the ingress controller and that `ingress.certSecret` refers to a valid TLS Secret for that host name. |
| The Maia URLs are not filled in on the Maia page. | Private Mendix Platform was applied before the Maia charts were installed. | Re-apply Private Mendix Platform. |
| Clicking **Save** shows *Failed to update. Check error logs.* | Private Mendix Platform cannot write the configuration Secret. | Make sure that `runtimeAutomountServiceAccountToken` is set to `true` and that the Private Mendix Platform pod was restarted afterward. Re-apply Private Mendix Platform so that it creates its role bindings. Check the Private Mendix Platform log. |
| Clicking **Save** shows *Invalid inputs* or *This field is required*. | A required field is empty. | Fill in all model fields, the API key, and the region or Azure fields. |
| The Maia logs show *Invalid API Key format: Must start with pre-defined prefix*. | The API key field contains more than the key, for example a variable name or quotes. | Enter only the key value on the Maia page and click **Save**. |
| Maia worked, and then stopped working after some hours. | The API key expired, for example a short-term Amazon Bedrock key. | Enter a valid key on both tabs and click **Save** on each. Use a long-term key. |
| The Maia logs show that a model *has reached the end of its life*. | The model is retired by the provider. | Enter a model that your provider still offers. |
| The `maia-appgen` logs show *tool_choice: type "tool" and "any" are not supported for this model*. | A model on the **Appgen** tab does not support a required tool call, for example Claude Sonnet 5.5. | Enter the models from [Models for the Appgen Tab](#model-ids) on the **Appgen** tab and click **Save**. |
| The `maia-appgen` logs show *`temperature` is deprecated for this model*. | A model on the **Appgen** tab does not accept a temperature value, for example Claude Sonnet 5 or Claude Haiku 5.5. | Enter the models from [Models for the Appgen Tab](#model-ids) on the **Appgen** tab and click **Save**. |
| The Maia pane is missing in Studio Pro, or Maia does not use your provider. | The patch file is not applied, it was downloaded before the Maia settings were saved, or the Studio Pro version is not supported. | Use a supported Studio Pro version (see [Supported Versions](#supported-versions)), download the patch file again, and extract it to the *modeler* directory. |
| The Maia Make chat shows *Model 'Claude Sonnet 5.5' is not supported by LiteLLMProvider. Supported models: Claude Sonnet 4.6*. | The Studio Pro version requests a model name that the LLM Gateway configuration does not contain, for example Studio Pro 11.12.8 with Private Mendix Platform 2.8.1. | Upgrade Private Mendix Platform to 2.8.2 or above. If you already run 2.8.2, click **Save** on the **LLM Gateway** tab, or restart Private Mendix Platform. |
| The Maia Make chat still works after the LLM Gateway model was deleted. | The LLM Gateway keeps its last configuration until it restarts. | Restart the `maia-llm-gateway` deployment. |
| The `maia-llm-gateway` logs show a connection or endpoint error for Amazon Bedrock, and the settings look correct. | The region or Model ID has a space before or after it. | Retype **AWS Bedrock Region** and **Model ID** without spaces and click **Save**. |
| The Maia Make chat is not available in Studio Pro 11.6. | The LLM Gateway is used by Studio Pro 11.12. | Use Studio Pro 11.12 for the Maia Make chat. |
| Maia returns errors after you sign in. | The Maia services cannot check your sign-in, or cannot reach the provider. | Check `MXASSIST_COPILOT_MXID3_URL`, outbound access from the cluster, and the Maia logs. |
| The Maia logs show provider errors, such as access denied or model not found. | The region, model ID, model access, or API key is incorrect. | Check the model access for that region in your provider console, and enter model IDs without a provider prefix. |
| Pages or workflows generated by Azure or OpenAI models are incomplete. | Some request types are not fully supported by these models. | Use Amazon Bedrock or Anthropic Claude models. See [Feature Comparison](#feature-comparison). |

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

When you upgrade a Maia chart, the chart keeps the name and content of its configuration Secret. Do not delete the configuration Secrets between upgrades.

After you upgrade Private Mendix Platform to 2.8.2 or above, you do not need to save the Maia settings again. Private Mendix Platform rewrites the LLM Gateway configuration each time it starts. If it cannot do this, it logs a warning in the `Maia` log node and starts normally. In that case, open the **LLM Gateway** tab, click **Edit** on the model, and click **Save**.

To uninstall Maia, perform the following steps:

1. Run the following commands:

    ```bash
    helm uninstall maia-appgen -n <your-namespace>
    helm uninstall maia-llm-gateway -n <your-namespace>
    ```

2. Re-apply Private Mendix Platform.
3. Remove the DNS records and TLS Secrets for the Maia host names.
4. Revoke the API key at your LLM provider.

## Feature Comparison {#feature-comparison}

The following table shows which Maia capabilities are supported by the various providers:

| Maia Capability | Amazon Bedrock | Anthropic | Azure | OpenAI |
| --- | --- | --- | --- | --- |
| **Pages in Maia Make** | Full support | Full support | Simple requests only | Simple requests only |
| **Domain Models in Maia Make** | Full support | Full support | Full support | Full support |
| **Workflows in Maia Make** | Full support | Full support | Simple requests only | Does not support workflow creation |
| **Start with Maia** | Full support | Full support | Full support | Full support |
| **Best Practice Recommender** | Full support | Full support | Full support | Full support |
| **UI Recommender** | Full support | Full support | Full support | Full support |
| **Workflow Recommender** | Full support | Full support | Full support | Full support |
| **Validation Assist** | Full support | Full support | Full support | Full support |

## Frequently Asked Questions {#faq}

### Which LLM Providers Can I Use?

You can use Amazon Bedrock, Anthropic, Azure AI, or OpenAI for app generation. In Private Mendix Platform 2.8, the LLM Gateway, which serves the Maia Make chat, supports Amazon Bedrock only.

### Which Models Should I Use?

The quality of results has been verified on Claude Sonnet 4.5. On the **Appgen** tab, use the Claude 4.5 models, because newer Claude models reject the requests of `maia-appgen`. For the tested model IDs, see [Model IDs](#model-ids).

### Does Studio Pro Receive My LLM API Key?

No. Studio Pro uses the developer's Private Mendix Platform sign-in. Only the Maia services in your cluster hold the API key.

### Where Are Maia Requests Processed?

Studio Pro sends Maia requests to the Maia services in your cluster. The Maia services send them to the LLM provider and region that you configured.

### Can I Use Maia with Studio Pro 10.24?

No. Maia in Private Mendix Platform requires Studio Pro 11.6 or 11.12. For more information, see [Supported Versions](#supported-versions).

### Can Each Developer Use a Different Provider?

No. All developers use the configuration that the Company Administrator saves on the Maia page.

## Read More

* [Install Private Mendix Platform in GUI Mode](/private-mendix-platform/interactive-installation/)
* [Installation Reference](/private-mendix-platform/installation-reference/)
* [Private Mendix Platform Download Portal](/private-mendix-platform/download-portal/)
* [Private Mendix Platform User Guide](/private-mendix-platform/user-guide/)
* [Maia Make Capabilities](/refguide/maia-make/)
* [Mendix AI Assistance (Maia)](/refguide/mendix-ai-assistance/)
