---
title: "Mendix Cloud GenAI Resource Packs Release Notes"
linktitle: "Mendix GenAI Resources"
url: /releasenotes/genai-resource-packs/
description: "Describes changes and improvements made to Mendix Cloud GenAI Resource Packs."
weight: 25
numberless_headings: true
#This document is mapped to the landing page, update the link there if renaming or moving the doc file.
---

These release notes cover changes made to the [Mendix Cloud GenAI Resource Packs](/agents/mx-cloud-genai/resource-packs/).

## 2026

### December 10, 2026

#### Improvements

* You can now view the logs from the GenAI Resource Portal in the **Audit Logs** tab of Control Center. 

### December 3, 2026

#### Improvements

* We improved the visual design of the consumption graph.
* The **Guardrails** tab now also shows the message for blocked responses, in addition to the message for blocked prompts. For more information, see [Guardrails for Mendix Cloud GenAI Resources](/agents/mx-cloud-genai/guardrails/).

### November 26, 2026

#### New Features

* We introduced support for guardrails for text generation resources. For more information, see [Guardrails for Mendix Cloud GenAI Resources](/agents/mx-cloud-genai/guardrails/).
* Resource members can now turn on notifications to receive important emails about their resources. For more information, see [Consumption Limit Notifications](/agents/mx-cloud-genai/Navigate-MxGenAI/#consumption-limit-notifications).

### November 19, 2026

#### Improvements

* We improved file uploads for knowledge bases. You can now upload files up to 20 MB, which makes it easier to add larger documents and more content.

### November 5, 2026

#### New Features

* We introduced resource blocking for GenAI resources. Portal users can now see when a resource is blocked because its usage reached the overage threshold. For more information, see [Consumption Limit Notifications](/agents/mx-cloud-genai/Navigate-MxGenAI/#consumption-limit-notifications).

#### Improvements

* When you [provision a resource](/control-center/genai-resources-self-service/#provisioning-genai-resources), the cross region inference (CRI) settings now adjust to your region, so only the relevant options are shown. This applies to Company Admins.

### October 15, 2026

#### New Features

* We introduced consumption overage alerting for GenAI resources to keep you informed when resource consumption exceeds defined limits.

### October 1, 2026

#### New Features

* You can now set a **Technical Contact** for a Mendix GenAI resource.

### September 17, 2026

#### New Features

* We enabled multi-factor authentication (MFA) for **Keys Management** within a resource.

### September 10, 2026

#### Improvements

* Model are now clearly labeled in the **Model** dropdown, helping you identify deprecated and end-of-life models directly on the **Consumption** page.

#### Fixes

* We fixed an issue that made **Metadata** tags with a large number of characters difficult to view on the knowledge base resource **Content** page.

### August 13, 2026

#### New Features

* We introduced the **Created For** field on the resource **Settings** page. This field indicates the user for whom the resource is originally provisioned.

### July 23, 2026

#### Fixes

* We fixed an issue where entering the **Email address** field for invitations was case-sensitive, improving search reliability and user experience.

### July 16, 2026

#### New Features

* We added **Model** and **Key** drop-down menus to the **Token Consumption Monitor** page, allowing you to filter charts by model and resource key.

#### Fixes

* We fixed an issue where the available model versions for a resource were not sorted correctly. Model versions are now displayed in the correct order, making it easier to identify the available versions.
* We fixed an issue where searching the **Created for** field by email address was not consistently case-insensitive. Searches are now case-insensitive, improving search reliability.

### June 25, 2026

#### New Features

* We introduced multi-model support for Text Generation Resources. Company Admins can now [provision resources](/control-center/genai-resources-self-service/#provisioning-genai-resources) that support multiple models, and increase or decrease the capacity of existing resources.
* We introduced flexible pricing using [GenAI Units](/agents/mx-cloud-genai/Navigate-MxGenAI/#what-are-tokens-and-genai-units). Users can now view their GenAI Units balance, usage, and consumption metrics directly on the **Consumption** overview page.

### May 7, 2026

#### Fixes

* We fixed an issue where the Company Admin was not always able to view the external members added to a resource.
* We fixed a styling issue where the resource card content was not fully visible.

### April 9, 2026

#### New Features

* It is now possible to add external users to your resources, making collaboration across organizations easier.

### March 5, 2026

#### Fixes

* We fixed an issue where downgrading a GenAI resource plan was not possible.

### January 22, 2026

#### New Features

* It is now possible to downgrade the plan of a GenAI resource directly through self-service in the Control Center.

#### Fixes

* We fixed an issue where the active menu item in the left navigation of the [Mendix Cloud GenAI portal](https://genai.home.mendix.com/) was not highlighted in gray when selected.

### January 15, 2026

#### New Features

* It is now possible to upgrade the plan of a GenAI resource directly through self-service in the Control Center.

#### Fixes

* We fixed an issue where GenAI resource transaction entries in the **Cloud Resource Pack** column were not displayed in the **Cloud Tokens** overview of the Control Center **Entitlements**.
* We fixed an issue where the retrieval of users during new resource provisioning via self-service did not work as expected.

## 2025

### December 11, 2025

#### New Features

* Users can now change the model for Text Generation Resources, selecting only those available in the same region and supported by their subscription plan.

#### Fixes

* We fixed an issue that prevented the consumption page from loading in some cases.

### November 5, 2025

#### Improvements

* Users can now open GenAI resources directly in a new tab for easier access from the Control Center.
* The default **Cross Region Inference** (CRI) setting is now enabled when creating text generation resources.
* When creating a knowledge base resource, users can open the **Create Embeddings Resource** in a new tab to help prevent data loss.

### October 28, 2025

#### New Features

* We introduced new capabilities for Company Admins to manage GenAI resources directly within Control Center, including provisioning, deprovisioning, and an overview of all GenAI resources.

### October 9, 2025

#### New Features

* Admins can now view the **Last Used Date** for all configuration keys on the **Configuration Key Overview** page.

#### Improvements

* Users can now sort columns on the **Keys Management** page, making it easier to locate and manage configuration keys.
* We added an activity log to the **Content** page, improving traceability of updates and changes.
* Users will now receive a notification when attempting to upload a file to the knowledge base that does not contain text, reducing confusion and upload errors.
* Users can now track the token consumption by subscription period, improving visibility into usage patterns.
* The resource sorting on the new developer landing page now aligns with the regular resources overview, ensuring a more consistent user experience.

### September 1, 2025

#### New Features

* [Mendix GenAI Resource Packs](/agents/mx-cloud-genai/resource-packs/) are now generally available. They enable seamless integration of GenAI into your Mendix ecosystem by leveraging GenAI Models and Knowledge Bases. With these packs, you can accelerate advanced use cases such as Retrieval-Augmented Generation (RAG) and Agentic AI. You can access them through the [Mendix Cloud GenAI Portal](https://genai.home.mendix.com/).

#### Improvements

* We introduced a new landing page for the Mendix Cloud GenAI Portal, providing a more intuitive and streamlined experience to find and access GenAI resources.

#### Fixes

* We fixed an issue where uploading a file to the **Knowledge Base** in the Mendix Cloud GenAI Portal failed when creating a new collection.
