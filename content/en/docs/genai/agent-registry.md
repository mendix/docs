---
title: "Agent Registry"
url: /agents/agent-registry/
description: "Presents an overview of the Mendix Agent Registry, where you can register, discover, and assign ownership to AI agents and MCP servers across your company."
weight: 70
beta: true
---

{{% alert color="info" %}}
The Agent Registry is currently in private beta for a limited group of customers on Mendix Public Cloud. If you want early access, describe your use case on the [Agent Registry interest page](https://agent-registry.home.mendix.com/index.html).
{{% /alert %}}

## Introduction

The Agent Registry gives you one place to see every agent and MCP server across your company, and who is accountable for each. Agents built with Mendix are registered automatically when they are deployed. Agents and MCP servers built on other platforms can be registered manually, so that they can be discovered and reused later.

Visibility is the first step toward governing, securing, and monitoring agents at scale. With the Agent Registry you can do the following:

* See which agents and MCP servers exist in your company, where they run, and what they are for
* Know who is accountable for each asset, and spot assets that have no owner yet
* Discover registered MCP servers in Studio Pro and add them to your app without looking up connection details

This document describes how to set up the Agent Registry, how to register assets, how ownership works, and what each role can do.

## Prerequisites

Before you start, make sure you have the following:

* Studio Pro 11.12.5 and above
* The [Agent Editor extension](https://marketplace.mendix.com/link/component/257918) version 2.10.0 and above, and all its dependencies in a compatible version. To verify this, in Studio Pro, go to **Extensions** > **Agent Editor** > **Compatibility**.
* Access to the Agent Registry for your company

    Companies without access to the registry only see a questionnaire to request access.

* A personal access token (PAT) with the following scopes, which you can generate in your [Mendix developer settings](https://user-settings.mendix.com/link/developersettings):

  * `mx:agent-registry:write` – Used to register assets in the Agent Registry. You need this token when you deploy to the cloud and want assets to be registered automatically.
  * `mx:agent-registry:read` – Used to fetch the registered agents and MCP servers and display them in Studio Pro.

If you are new to the [Agent Editor](/agents/agents-kit-2/reference-guide/agent-editor/), complete the first-time setup and create your first agent or published MCP service document. For links to relevant documentation and Academy content, go to **Extensions** > **Agent Editor** > **Onboarding**.

## Key Concepts

| Term | Description |
| --- | --- |
| Agent | An agent reasons, plans, and takes actions to complete a task. |
| MCP Server | A service that exposes tools and data that agents can discover and call. |
| Technical Owner | The person accountable for how the agent is built and maintained. |
| Business Owner | The person accountable for what the agent does and the outcomes it drives. |
| Unassigned | An asset that is registered without a Business Owner. It is not yet eligible for company-wide use. |
| Assigned | An asset for which the Business Owner has accepted the ownership and provided the business context. |
| Archived | An asset that is no longer in use. Archived assets are shown on the **Archived** tab. |

## Registering Assets {#registering}

You can register assets automatically or manually. When you register an asset manually, you become its Technical Owner. When an asset is registered automatically, the Technical Contact of the app becomes its Technical Owner. In both cases, the asset appears in the registry with the status **Unassigned**.

### Registering Agents Built in Studio Pro {#automatic}

Agents and published MCP services that you build in Studio Pro as documents can be registered automatically when the app starts.

To register them, perform the following steps:

1. Build your agent or published MCP service in Studio Pro as documents.
2. Deploy the app to a cloud node.
3. On the **Configure Environment** tab, set the following constants:

    * `AgentEditorCommons.AgentRegistry_EnableRegistration` – Set this to `true` to register the assets on app startup.
    * `AgentEditorCommons.AgentRegistry_Endpoint` – Keep the default value. Do not change it.
    * `AgentEditorCommons.AgentRegistry_PAT_Write` – Enter the PAT with the `mx:agent-registry:write` scope.

4. Start the app. The agents and published MCP services in the app are registered automatically. To verify this, check the logs generated on app startup.
5. Open the Agent Registry. Your assets appear in the **Overview** with the status **Unassigned**.
6. If your app has assets that were registered earlier but were removed from the project in the meantime, you can now find them in the **Archived** tab.

The following details are captured automatically:

| Field | Example |
| --- | --- |
| Asset Name | `ModuleName.AgentName` |
| Asset Type | Agent or MCP |
| Agent Type | Chat or Task |
| Application | The Mendix app the asset belongs to |
| Environment | The environment the asset was deployed to, such as Production |
| Platform | Mendix |
| Endpoint | The endpoint URL (only for MCP servers) |
| Integration Type | MCP |
| Technical Owner | The Technical Contact of the app |

You need to fill in the following details manually:

| Field | Who fills it in |
| --- | --- |
| Business Owner | The Technical Owner nominates a Business Owner, and the Business Owner accepts. |
| Business Context | The Business Owner |

{{% alert color="info" %}}
To be selected as a Business Owner, a person must have signed in to the Agent Registry app at least once.
{{% /alert %}}

### Registering External Agents and MCP Servers {#manual}

You can register agents and MCP servers that are built outside Mendix, for example, on AWS, Snowflake, or other platforms.

To register an external asset, perform the following steps:

1. Open the Agent Registry and click **Register Asset** in the upper-right corner.
2. Select the asset type: **Agent** or **MCP Server**.
3. Fill in the required fields and confirm.

The asset appears in the overview. If you did not nominate a Business Owner, the status is **Unassigned**. If you did, the Business Owner receives a task to review and approve the asset.

## Assigning Ownership {#ownership}

Assigning ownership turns an anonymous piece of software into an accountable asset.

* The **Technical Owner** makes sure the agent is built and maintained correctly.
* The **Business Owner** makes sure the agent continues to serve a real purpose, and is responsible for the outcomes it drives.

{{% alert color="info" %}}
Assign both a Technical Owner and a Business Owner to every agent. Without owners, no one can be contacted when an agent fails, and no one decides whether it should keep running.
{{% /alert %}}

### Technical Owner {#technical-owner}

The Technical Owner is the person accountable for how the agent is built and maintained. The Agent Registry sets the Technical Owner automatically at registration:

* For assets registered from a Mendix app, the Technical Owner is the Technical Contact of the app.
* For manually registered assets, the Technical Owner is the person who registers the asset.

### Business Owner {#business-owner}

The Business Owner is the person accountable for what the agent does and the outcomes it drives. Someone nominates a Business Owner, and the nominee then claims the asset. You can nominate a Business Owner in the following ways:

* The Technical Owner nominates a Business Owner during registration.
* The Technical Owner nominates a Business Owner after registration. To do so, open the asset, go to **Business details**, and click **Assign Owner** next to **Business Owner**. This option is available only while the asset has no Business Owner and no pending nomination.
* A Mendix Admin assigns a Business Owner to any asset of the company, either with the same option or in Control Center.

You can nominate yourself.

After the nomination, the nominee receives a notification and a task on the **My Tasks** page. To claim the asset, the nominee performs the following steps:

1. Open the asset and click **Review and Approve**.
2. Write the **Business Context**, which explains what the asset is used for.
3. Approve the asset.

The asset now has the status **Assigned**, and the Technical Owner is notified.

{{% alert color="info" %}}
Only the nominee can claim an asset. A Technical Owner can claim an asset only if they nominated themselves.
{{% /alert %}}

An asset without a Business Owner has the status **Unassigned**, and is flagged as needing attention, so gaps are easy to spot and close. Once the Business Owner has approved it, the status changes to **Assigned**.

### Reassigning Ownership {#reassign}

The Business Owner can nominate someone else. A Technical Owner can reassign the owner only while nobody has claimed the asset. A Mendix Admin can reassign the owner of any asset in the company.

## Exploring the Registry {#explore}

Every user in your company can find the Agent Registry item in the platform navigation. If your company has access to the registry, clicking it opens the registry. If not, you land on the interest page, where you can describe your use case to request access.

### Overview {#overview}

The **Overview** shows the non-archived assets of your company as cards. You can refine the list using the following options:

* **Type** – Show agents, MCP servers, or both.
* **Assigned to me** – Show only the assets that you own.
* **Search** – Search by free text.

The **Archived** tab shows the assets that have been archived.

### Asset Details {#details}

Click an asset to open its details page. The following details are displayed:

* **Name** and **Description**
* **Asset type** and **Status**
* **Location** and **Environment**
* **Technical contact**
* **Platform**
* **Endpoint** (only for MCP servers)
* **Business owner** and **Business context**

### My Tasks {#my-tasks}

The **My Tasks** page shows the tasks that are waiting for you:

* As a Technical Owner, you see your assets that have not been claimed yet.
* As a nominated Business Owner, you see the assets that were nominated to you.

### Editing and Archiving Assets {#edit-archive}

From the details page, you can edit and archive assets:

* **Edit** – Technical Owners and Mendix Admins can edit the metadata of manually registered assets. Business Owners and Mendix Admins can edit the Business Context.
* **Archive** – Technical Owners, Business Owners, and Mendix Admins can archive an asset that is no longer used. The asset moves to the **Archived** tab. If your app previously registered assets that were removed from the project in the meantime, those assets are archived automatically when you redeploy the app.

{{% alert color="info" %}}
Metadata of assets that were registered automatically from a Mendix app is captured at registration, and cannot be edited manually.
{{% /alert %}}

## Roles and Permissions {#roles}

The following table describes what each role can do in the Agent Registry:

{{< expandable-table >}}

| Action | User | Technical Owner | Business Owner | Mendix Admin |
| --- | --- | --- | --- | --- |
| Browse the overview and open asset details of your company | ✔ | ✔ | ✔ | ✔ |
| Register an agent or MCP server | ✔ | ✔ | ✘ | ✘ |
| Nominate a Business Owner | ✘ | ✔ (only while the asset has no owner and no nomination) | ✘ | ✔ (any asset of the company) |
| Claim an asset | ✘ | Only if nominated | ✔ (as nominee) | Only if nominated |
| Edit asset metadata (manually registered assets) | ✘ | ✔ | ✘ | ✔ |
| Edit Business Context | ✘ | ✘ | ✔ | ✔ |
| Reassign the owner | ✘ | Only while nobody has claimed the asset | ✔ (nominate someone else) | ✔ (any asset of the company) |
| Archive an asset | ✘ | ✔ | ✔ | ✔ |
| Receive a notification | ✘ | When the nominee approves | When nominated or reassigned | ✘ |

{{< /expandable-table >}}

{{% alert color="info" %}}
A user becomes the Technical Owner of an asset by registering it, or by being the Technical Contact the asset was registered under.
{{% /alert %}}

Mendix Admins only see and manage the assets of their own company. Platform administrators manage companies and users, and are not covered by this table.

## Discovering Assets in Studio Pro {#studio-pro}

You can see the agents and MCP servers that are registered in your company directly in Studio Pro.

1. Make sure that the constant `AgentEditorCommons.AgentRegistry_PAT_Read` has a value. Enter the PAT with the `mx:agent-registry:read` scope that you generated in [Prerequisites](#prerequisites).
2. Go to **Extensions** > **Agent Registry**.

A side pane opens with the registered agents and MCP servers of your company. When you find the MCP server that you need, add it to your app directly, without looking up connection details.

## Limitations {#limitations}

* Only agents and published MCP services that were created as documents with the Agent Editor extension are registered automatically. Agents that are created at runtime, and MCP servers that are created with toolbox actions, are not captured automatically. Register these manually.
* Only MCP servers can be added to a project from the Agent Registry side pane in Studio Pro. Agents are view-only.
* The Agent Registry is available for customers on Mendix Public Cloud only.

## Feedback {#feedback}

To share feedback, use the feedback widget in the Agent Registry app.
