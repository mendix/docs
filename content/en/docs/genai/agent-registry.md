---
title: "Agent Registry"
url: /agents/agent-registry/
weight: 30
description: "Describes the Agent Registry, which gives you one inventory of the agents and MCP servers across your company and shows who owns each one."
---

{{% alert color="info" %}}
The Agent Registry is currently in private beta.
{{% /alert %}}

## Introduction

The Agent Registry is a governed inventory of the agentic assets in your Mendix environment, such as agents and Model Context Protocol (MCP) servers. Agents are built inside apps, so people outside the team that built them often cannot see them. The Agent Registry shows what is running across your apps and who is accountable for each asset.

Use the Agent Registry to do the following:

* See which agents and MCP servers run in your production apps.
* Find out who owns each asset, and see which assets have no business owner yet.
* Register agents and MCP servers that were built outside Mendix.
* Review changes to the registry in the centralized audit trail.

For background on the technologies, see [GenAI Agents](/agents/agents/) and [Model Context Protocol (MCP)](/agents/mcp/).

{{% todo %}}
Confirm the private beta scope and the release in which the Agent Registry becomes available to all companies.
{{% /todo %}}

## Roles {#roles}

The Agent Registry distinguishes the following roles:

* **Platform Owner** – Is accountable for the platform across apps and teams. The Platform Owner uses the registry to see all registered assets and to assign or reassign owners.
* **Technical Owner** – Is the developer or team that built and maintains the asset. The Technical Owner is set when the asset is registered, and nominates a Business Owner.
* **Business Owner** – Is the person or team accountable for the business outcomes of the asset. The Business Owner reviews the asset, adds business context, and claims ownership.

{{% todo %}}
Confirm how these roles map to permissions in the product, and which user roles can see the registry in the private beta.
{{% /todo %}}

## Registering Assets {#registering-assets}

Assets enter the registry in one of the following ways:

* **Automatic registration** – When you deploy an app that contains an agent or a published MCP service, the registry registers the asset. You do not need to take any extra steps. The user who deploys the app becomes the Technical Owner.
* **Manual registration** – You can register existing MCP servers and agents manually in the portal. This includes agents that run on other platforms, such as AWS or Snowflake. Only MCP servers can be published.

Registration does not depend on ownership. An asset is registered even when no Business Owner is assigned yet.

{{% todo %}}
Describe the steps and labels for manual registration, including how to register an external agent. Add a screenshot.
{{% /todo %}}

When you deploy an app again and an agent or published MCP service no longer exists in the app, the registry archives the missing asset.

{{% todo %}}
Describe how to remove a manually added asset.
{{% /todo %}}

## Ownership {#ownership}

Every asset has two kinds of owner. The Technical Owner is set automatically at registration. The Business Owner is assigned afterward.

The registry flags assets without a Business Owner as **Unassigned**, so that owners and administrators can see where accountability is missing. To close the gap, the following happens:

1. The Technical Owner nominates a Business Owner.
2. The Business Owner reviews the asset and adds business context.
3. The Business Owner claims ownership of the asset.

{{% todo %}}
Replace the steps above with the actual UI steps and labels, and confirm the asset statuses shown in the product. The sources list different status names.
{{% /todo %}}

## Finding the Registry {#finding-the-registry}

The Agent Registry is available from the platform navigation and from Control Center. Users from companies that are part of the private beta open the registry. Users from other companies see a page where they can show their interest in the Agent Registry.

{{% todo %}}
Add the navigation path to the registry in the platform navigation and in Control Center, and describe what users without access see. Add a screenshot.
{{% /todo %}}

## Browsing the Registry {#browsing}

The registry has an overview page and a details page for each asset. The overview lists the registered agents and MCP servers, and the details page shows the information stored for one asset.

{{% todo %}}
Describe the overview and details pages: the available views, the filters, and the fields shown for an asset. Add screenshots.
{{% /todo %}}

## Audit Trail {#audit-trail}

The Agent Registry writes changes to the centralized audit trail. Company admins and Platform Owners can use it to review what changed and who made the change.

{{% todo %}}
Describe which registry events are logged and where to view them.
{{% /todo %}}

## Read More

* [GenAI Agents](/agents/agents/) – Concepts and patterns for agents in Mendix.
* [Model Context Protocol (MCP)](/agents/mcp/) – How MCP servers and clients work in Mendix.
* [Control Center](/control-center/) – The Mendix Control Center, used for governance of your company.
