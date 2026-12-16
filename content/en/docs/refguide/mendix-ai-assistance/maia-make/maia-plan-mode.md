---
title: "Maia Plan Mode"
linktitle: "Plan Mode"
url: /refguide/maia-plan-mode/
weight: 95
description: "Describes how to use the planning features in Maia agent."
---

## Introduction

{{% alert color="info" %}}
This feature is part of [Maia Make](/refguide/maia-make/) and was introduced in Studio Pro 11.16.

To use Plan Mode, you need an internet connection and must be signed in to Studio Pro. This feature is not available when using the Studio Pro MCP server mode. Instead, you should use the native planning features of the agent that connects to Studio Pro.
{{% /alert %}}

Maia Plan Mode helps you plan the implementation of an entire app or a large feature before making changes. Maia creates a plan that you can review and edit before starting implementation.

You can also use the plan to track progress and continue implementation in a new chat session.

## Creating a Plan

When you ask Maia to implement an entire app or a large feature that spans several documents or modules, it asks whether you want to enter Plan Mode.

If you agree, Maia reads the open app, gathers the context needed for your request, and writes an implementation plan. In Plan Mode, Maia can only read the open app and write planning documents.

### Intent, Spec, and Plan {#intent-spec-plan}

{{% alert color="info" %}}
Intent and spec documents are available in Studio Pro 11.18 and above.
{{% /alert %}}

For a clear request, Maia writes only a plan. For an unclear request, Maia first asks you questions, and then writes the following documents, one at a time:

1. `intent.md` – Describes what you want and why, without a solution.
2. `spec.md` – Describes the requirements, each with an ID, and the design decisions for one part of the intent.
3. `plan.md` – Describes how to implement one spec.

One intent can have several specs, and each spec has its own plan. If an intent and a spec already exist, Maia builds the plan from them.

Each document has a status of draft, approved, or rejected. You must approve a document before Maia writes the next one. If you ask Maia to change an approved document, its status returns to draft, and Maia asks for your approval again.

{{% alert color="info" %}}
Intent and spec documents in Plan Mode are not related to [Maia Spec](/developerportal/maia-spec/) in the Developer Portal.
{{% /alert %}}

Maia stores the documents as Markdown files in the `maia/plans` folder in your application directory. By default, it uses the following layout:

* `maia/plans/<plan-name>/intent.md`
* `maia/plans/<plan-name>/<spec-name>/spec.md`
* `maia/plans/<plan-name>/<spec-name>/plan.md`

A plan without an intent or spec is stored as `maia/plans/<plan-name>/plan.md`. Maia also works with other layouts in the `maia/plans` folder, including a layout described in your [agent instructions](/refguide/maia-agent-instructions/).

## Reviewing and Implementing a Plan

After creating a document, Maia asks you to review it. To review the plan and start implementation, follow these steps:

1. In the **App Explorer**, expand **App** > **Maia** > **Plans** and select the plan.
2. Review the plan and make any necessary changes, either manually or by asking Maia. Save any manual changes before proceeding.
3. When you are satisfied with the plan, confirm Maia's request to exit Plan Mode and start implementation.

## Tracking Progress

The plan remains available in your application after Maia implements part or all of it. To pause implementation and continue in a new session, follow these steps:

1. Stop Maia during implementation.
2. Ask Maia to record the progress made in the plan.
3. Start a new chat session and ask Maia to continue implementing the plan.

## Manually Entering Plan Mode

Maia's chat interface now includes the **Plan Mode** button, which you can click to enter Plan Mode manually. This signals to Maia that you are planning to implement a larger feature. While in Plan Mode, Maia can read your app and create an implementation plan.

{{< figure src="/attachments/refguide/mendix-ai-assistance/maia-make/maia-plan-mode/maia-plan-mode.png" width="400" >}}

## Limitations

* Only Maia can create plans. You can edit a plan after Maia creates it.
* Maia cannot delete plans, so plans must be deleted manually.

## Read More

* [Maia Make Capabilities](/refguide/maia-make/)
* [Mendix AI Assistance (Maia)](/refguide/mendix-ai-assistance/)
* [Maia Chat](/refguide/maia-chat/)
* [AI-native SDLC Playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)
