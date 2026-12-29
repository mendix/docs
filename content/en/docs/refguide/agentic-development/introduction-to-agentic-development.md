---
title: "Introduction to Agentic Development"
linktitle: "Introduction"
url: /refguide/introduction-to-agentic-development/
weight: 10
description: "Describes agentic development in Mendix and how to choose between Mendix CLI, Maia, and your own agent in Studio Pro to develop apps."
---

## Introduction

AI changes how teams build software. AI agents can now take a development goal, decide which steps are necessary, use tools, and change several parts of an app in one task. This way of working is called agentic development. It creates new questions for development teams, such as:

* How do you direct an agent? 
* How do you keep the quality of its output high? 
* How do you review its work? 
* What is the role of the developer?

This document describes what agentic development is, how to develop apps with Mendix CLI, Mendix AI Assistance (Maia), and your own agent in Studio Pro, and why model-driven development and agentic development reinforce each other. For an overview of all Maia capabilities, see [Maia Make Capabilities](/refguide/maia-make/).

## What Is Agentic Development {#what-is-agentic-development}

In agentic development, you give an AI agent a goal, and the agent carries out the development work to reach it. An agent has the following characteristics:

* It works toward a goal. You describe the outcome, for example, a new feature or a change to existing logic. The agent uses this information to determine which documents to create or change.
* The agent uses built-in capabilities and connected tools, such as MCP servers or web content, to get information and to make changes.
* It works across documents. One request can result in changes to the domain model, pages, and microflows together.
* The agent can ask clarifying questions before it continues.
* It works with context that you provide. The agent follows your instructions, conventions, and domain knowledge.

The developer directs the agent, provides context, and reviews the results, while the agent handles the actual implementation work.

Maia is the agent built into the Mendix Platform. In Studio Pro, [Maia Make](/refguide/maia-make/) works as an agent: it uses your app model as context, considers its built-in capabilities and your enabled MCP tools, and creates and changes regular Mendix documents. You can also use your own agent, either without Studio Pro through [Mendix CLI](/refguide/mendix-cli/), or in Studio Pro through the [Studio Pro MCP Server](/refguide/studio-pro-mcp-server/).

## Choosing Your Approach {#choosing-your-approach}

You can develop Mendix apps with agents in three ways:

* [Mendix CLI](/refguide/mendix-cli/) – Your own AI agent works on your app files through Mendix CLI, without Studio Pro.
* [Maia](/refguide/mendix-ai-assistance/) – The agent built into Studio Pro works on the app that you have open. You can use Maia with the Mendix platform AI service or with [your own LLM](/refguide/maia-external-agents/#byo-llm).
* [Your own agent in Studio Pro](/refguide/maia-external-agents/#byo-agent) – Your own AI agent works on the app that you have open in Studio Pro. You run it in the built-in [Studio Pro terminal](/refguide/studio-pro-mcp-server/#terminal), or connect it from another tool through the [Studio Pro MCP Server](/refguide/studio-pro-mcp-server/).

All three create and change regular Mendix documents. You can switch between them, because the result is always an app that you can open in Studio Pro.

{{% alert color="info" %}}
Mendix CLI is in Public Beta. For more information, see [Release Status](/releasenotes/release-status/).
{{% /alert %}}

### When to Use Each Approach {#when-to-use}

Use the following table to choose a starting point:

| Situation | Recommended Approach |
| --- | --- |
| You work in Studio Pro and want to start without extra setup. | Maia |
| Your organization requires a specific LLM provider, or you need an alternative to Maia Units, and you work in Studio Pro. | Maia with your own LLM |
| You already work in an AI agent, and do not need to see each change in Studio Pro as it happens. | Mendix CLI |
| You work on Linux, or want to check, upgrade, or build apps in a script or CI/CD pipeline. | Mendix CLI |
| You want to use your own AI agent, and see its changes in the Studio Pro editors as it makes them. | Your own agent in the Studio Pro terminal |
| Your own AI agent runs in another tool, such as your IDE, and you have the app open in Studio Pro. | Your own agent through the Studio Pro MCP Server |

### Comparing the Approaches {#compare}

The following table shows how the approaches differ:

{{< expandable-table >}}

| Aspect | Mendix CLI | Maia | Your Own Agent in Studio Pro |
| --- | --- | --- | --- |
| Where you work | In your AI agent, on macOS, Linux, or Windows | In the **Maia** pane of Studio Pro | In the Studio Pro terminal, or in another tool with the app open in Studio Pro |
| Setup | [Install Mendix CLI](/refguide/mendix-cli-install/) and register it with your agent | Sign in to Studio Pro. For your own LLM, [configure a custom AI provider](/refguide/maia-make/#custom-provider). | [Enable the MCP Server](/refguide/studio-pro-mcp-server/#enabling-the-mcp-server). Studio Pro connects agents in the terminal for you. You connect other agents yourself. |
| How changes reach your app | Changes stay in memory until you or the agent saves them | Changes appear in the open app. In Studio Pro 11.15 and above, Maia saves the documents it changes. | Changes appear in the open app in real time |
| Planning | Ask your agent for a plan | [Maia Plan Mode](/refguide/maia-plan-mode/) | Use the planning features of your agent. Maia Plan Mode is not available. |
| Review | Differences and check results in your agent, then the app in Studio Pro | Studio Pro editors, the **Errors** pane, and the list of changed documents in the **Maia** pane | Studio Pro editors and the **Errors** pane |
| LLM usage | Your agent subscription or LLM provider account | Maia Units, or your own LLM provider account | Your agent subscription or LLM provider account |
| Availability | Public Beta, for apps of Studio Pro 9 and above | Studio Pro 11.8 and above. <br> Your own LLM: Studio Pro 11.12 and above. | MCP Server: Studio Pro 11.10 and above. <br> Terminal: Studio Pro 11.18 and above. |

{{< /expandable-table >}}

## How Agents Change the Way You Work in Studio Pro {#changes-in-studio-pro}

With agents, you spend less time building each document by hand in Studio Pro, and more time directing and reviewing. The editors stay the same, and you can still model any part of your app yourself. The following table shows what agents add to each step:

{{< expandable-table >}}

| Step | What You Can Do | Available From |
| --- | --- | --- |
| Start | Type your first prompt for Maia on the **Welcome** page, and attach files or a story. The **Start with Maia** starting point is no longer available in Studio Pro 11.18 and above. | Studio Pro 11.18 |
| Plan | Let Maia write an implementation plan that you review before it changes your app. For an unclear request, Maia first writes an intent and a spec. | Studio Pro 11.16 (plans), Studio Pro 11.18 (intents and specs) |
| Build | Give one goal that affects several documents, such as the domain model, pages, and microflows. Use Maia or your own agent. | Studio Pro 11.8 (Maia), Studio Pro 11.10 (your own agent) |
| Refine | Hover over or select a widget on a page, and use the button that appears to change that widget with Maia. | Studio Pro 11.18 |
| Run and test | Ask Maia to run your app and read its logs, and to test the running app in the browser. | Studio Pro 11.15 (run), Studio Pro 11.16 (browser tests) |
| Review | See what Maia changed inside each document in the **Changes** pane before you commit. | Studio Pro 11.16 |

{{< /expandable-table >}}

Your own AI agent, when connected to Studio Pro, can use the same capabilities as Maia, except for Plan Mode. For the document types that Maia supports, see the [Supported Document Types](/refguide/maia-make/#supported-document-types) section of *Maia Make Capabilities*.

Mendix CLI adds a way of working in which you do not need Studio Pro while the agent builds. Studio Pro is then the place where you review the app, refine it, and confirm that it is valid.

## Developing an App with Each Approach {#develop-with-each}

The steps below describe a development cycle for each approach. In each cycle, you work on one feature at a time, on a version control branch. For practices that apply to all approaches, see [Working Practices for Agentic Development](#working-practices).

### Developing with Mendix CLI {#develop-mendix-cli}

To develop a feature with Mendix CLI, follow these steps:

1. [Install Mendix CLI](/refguide/mendix-cli-install/), run `mendix agents setup`, and restart your agent.
2. Close the app in Studio Pro.
3. Start your agent in the folder of your app. Ask it to use Mendix CLI to explore the app and to propose a plan for the feature.
4. Ask the agent to make the changes, and to show you the differences and the check results before it saves.
5. When you agree with the changes, ask the agent to save them.
6. Ask the agent to build and run the app against a development or test database, and test the feature.
7. Open the app in Studio Pro, review the changed documents, and check the **Errors** pane. The checks of Mendix CLI do not yet cover everything that Studio Pro checks.
8. Commit the changes.

For example requests, see [Get Started with Mendix CLI](/refguide/mendix-cli-get-started/).

### Developing with Maia {#develop-maia}

To develop a feature with Maia, follow these steps:

1. Open your app in Studio Pro and open the **Maia** pane. To use your own LLM, first [configure a custom AI provider](/refguide/maia-make/#custom-provider).
2. For a large feature, turn on [Plan Mode](/refguide/maia-plan-mode/), and review the plan before Maia implements it. For a small change, describe the change directly.
3. Add context, such as a user story, a design, or the documents to change.
4. Let Maia apply the changes, and answer its clarifying questions.
5. Review the changed documents and the **Errors** pane. Undo or refine what you do not want.
6. Ask Maia to run the app and test the feature in the browser, and test it yourself.
7. Review the **Changes** pane and commit the changes.

### Developing with Your Own Agent in Studio Pro {#develop-own-agent}

To develop a feature with your own agent in Studio Pro, follow these steps:

1. Open your app in Studio Pro and [enable the MCP Server](/refguide/studio-pro-mcp-server/#enabling-the-mcp-server).
2. Go to **View** > **Terminal** and start your agent. If your agent runs in another tool, [connect it to the MCP Server](/refguide/studio-pro-mcp-server/#connecting-external-clients) instead.
3. Use the planning features of your agent to agree on a plan for the feature.
4. Ask the agent to implement the plan, one part at a time. Follow the changes in the Studio Pro editors.
5. Check the changed documents and the **Errors** pane after each part.
6. Run the app and test the feature.
7. Commit the changes.

### Combining the Approaches {#combine}

You can use different approaches for different parts of the work. For example, you can create a first version of an app from a requirements document with Mendix CLI, and then open the app in Studio Pro to refine its pages with Maia.

Keep the following points in mind when you combine approaches:

* Use one approach at a time on the same app. Do not change an app in Studio Pro and through Mendix CLI at the same time. This also applies to an agent in the Studio Pro terminal that has access to Mendix CLI.
* Commit before you switch. This gives you a clear point to return to.
* Check the Mendix version. If your release of Mendix CLI does not support the version of your app, the first save upgrades the app. After that, you can open the app only in Studio Pro of the new version or above. For more information, see the [Supported Mendix Versions](/refguide/mendix-cli/#supported-versions) section of *Agentic Development with Mendix CLI*.
* Give every agent the same conventions. For Studio Pro, project-level [agent instructions](/refguide/maia-agent-instructions/) are in `skillssource/AGENTS.md`. For Mendix CLI, add an `AGENTS.md` file to your app folder.

### Comparing Mendix CLI with Other Tools {#comparing-tools}

There are several tools for working on your Mendix app, and some have similar names. The following table compares the tools by what they are, how they work on your app, and their status:

| Tool | What It Is | How It Works on Your App | Status |
| --- | --- | --- | --- |
| [Studio Pro Terminal](/refguide/studio-pro-mcp-server/#terminal) | A pane in Studio Pro that runs your own AI agent, such as Claude Code. Studio Pro connects the agent to the open app. This is the recommended way to bring your own agent (BYO Agent). | Each change appears in the Studio Pro editors as the agent makes it. | Studio Pro 11.18 and above |
| [Studio Pro MCP Server](/refguide/studio-pro-mcp-server/) | A server in Studio Pro that an external AI agent, running outside Studio Pro, connects to. | Each change appears in the Studio Pro editors as the agent makes it. | Studio Pro 11.10 and above |
| [Mendix CLI](/refguide/mendix-cli/) | The recommended tool for working on Mendix apps without Studio Pro. It is a command-line tool and MCP server from Mendix that you run with the `mendix` command. | Works without Studio Pro. It writes nothing to your app until you or the agent saves the changes. | Public Beta. It has Mendix Platform support. |
| MxCLI | An open-source command-line tool that you run with the `mxcli` command. It is the predecessor of Mendix CLI. | Works without Studio Pro. It reads and changes your app with commands in the Mendix Definition Language (MDL). | It does not have Mendix Platform support. |
| [mx command-line tool](/refguide/mx-command-line-tool/) | A command-line tool that comes with Studio Pro. | Runs one command at a time, such as `check` or `convert`, in scripts. | Part of Studio Pro |

To work on Mendix apps without Studio Pro, use Mendix CLI instead of MxCLI. MxCLI is the predecessor of Mendix CLI, and it does not have Mendix Platform support.

## How Agentic Development Changes Software Delivery {#agentic-changes-delivery}

In traditional software delivery, a large part of the effort goes into producing the app, such as writing code and modeling each element by hand. Agentic development changes where the effort goes:

* From producing to specifying – The quality of an agent's output depends on how clearly you describe the intended behavior. Provide clear requirements, user stories, and acceptance criteria to help the agent implement the feature as expected.
* From producing to reviewing – Agent output can contain mistakes. Review every change to verify that it meets the requirements and works correctly within the app.
* From single steps to complete tasks – An agent can apply changes to several parts of an app in one task. Define the scope of the task clearly and provide sufficient context and constraints to guide the changes.
* From individual knowledge to shared context – An agent relies on the context provided to it. Document team conventions, architecture decisions, and domain knowledge to get more consistent results.

These shifts apply to all forms of software development. The way a platform represents an app determines how well a team can work with agents within these shifts.

## Why Model-Driven Development Matters for Agents {#model-driven-for-agents}

In Mendix, an app is a model. The model consists of documents with a defined structure, such as [domain models](/refguide/domain-model/), [pages](/refguide/page/), [microflows](/refguide/microflows/), and [workflows](/refguide/workflows/). The [Mendix Runtime](/refguide/runtime/) runs this model. This approach has specific advantages when an agent builds or changes an app.

### A Higher Level of Abstraction

Model elements describe an app at a higher level than code. For example, a [Retrieve](/refguide/retrieve-objects/) activity in a microflow describes a complete data retrieval, including its source and its constraints. When an agent generates a model, it works at this level.

### Built-in Validation

Studio Pro continuously checks the model for [consistency errors](/refguide/consistency-errors/). This check applies to every document, whether you or an agent created it. For example, if a generated microflow refers to an attribute that does not exist, the **Errors** pane shows the error immediately. You do not have to run the app to find this type of mistake. 

In Studio Pro 11.12.1 and above, you can ask Maia to explain or solve a consistency error from the **Errors** pane.

Mendix CLI also reports the consistency errors of each change, so an agent can check its work without Studio Pro. These checks do not yet cover everything Studio Pro checks, so open the app in Studio Pro to confirm the result.

### Visual Review

Agents create standard model documents that you can review in the same editors you use to create them. For example, review a generated microflow as a diagram, a generated page in the page editor, and a generated domain model in the domain model editor.

### Platform-Provided Foundations

The Mendix Platform provides many foundations of an app, such as the runtime, data persistence, and the [security](/refguide/security/) model. An agent creates the parts that are specific to your app, such as entities, pages, and logic. These parts build on the same platform foundations as documents that you model yourself. These platform foundations reduce the time it takes to build [trusted, compliant applications](https://mendix.com/trust).

### One Shared Language for People and Agents

Developers, business analysts, and agents all work with the same model documents. A user story in Mendix Portal can become a domain model and pages in Studio Pro. An explanation from Maia refers to the same microflows and entities that you see in the **App Explorer**. This shared language reduces the gap between what is asked, what is built, and what is reviewed.

## How Agents Strengthen Model-Driven Development {#agents-for-model-driven}

Agents also make model-driven development stronger. Maia helps in the following areas:

* Starting – Maia generates a first version of an app, a module, or a document. You do not start from an empty model.
* Learning – New developers can learn Mendix concepts and ask questions in the [Maia Make chat](/refguide/maia-chat/) while they model.
* Understanding – [Maia Explain](/refguide/maia-explain/) describes the purpose and details of existing logic and pages. This helps when you take over an app that someone else built.
* Repetitive work – Maia creates overview pages, validation logic, translations, and similar repetitive parts. You can focus on the parts that need your expertise.
* Consistency – [Agent instructions](/refguide/maia-agent-instructions/) and [agent skills](/refguide/maia-agent-skills/) let Maia and other agents apply your team conventions, such as naming rules, every time they create a document.
* Quality – [Best Practice Recommender](/refguide/best-practice-recommender/) detects anti-patterns in the model and helps you fix them.

## The Role of the Developer {#role-of-developer}

Agents complement professional developers; they do not replace them. An agent can create documents and carry out tasks, but it relies on the context developers provide to understand business requirements, users, and quality standards. In agentic development, the developer directs the work, and the development team remains responsible for the app.

The following table shows how the work is divided:

{{< expandable-table >}}

| Activity | Developer | Maia |
| --- | --- | --- |
| Requirements | Defines the problem, the scope, and the acceptance criteria. | Helps turn an idea into a scope, epics, and user stories. |
| Architecture | Decides on the module structure, integrations, and data model. | Proposes domain models and explains existing documents. |
| Building | Gives goals and context, reviews and refines generated documents, and models parts by hand when needed. | Creates and changes documents, and recommends next steps in the editors. |
| Review | Checks each generated or changed document, and decides what to keep. | Shows the list of changed documents, and explains its changes on request. |
| Quality and security | Owns the quality, security, and performance of the app. | Detects anti-patterns and helps solve consistency errors. |
| Delivery | Commits the changes, and deploys and operates the app. | Summarizes logs and organizes feedback for the next iteration. |

{{< /expandable-table >}}

## From Assistance to Agents {#levels}

Maia offers a range of capabilities, from assistance with single steps to agentic work. Each level gives Maia more responsibility for a task. At each level, you review and approve the result.

{{< expandable-table >}}

| Level | What Maia Does | Examples |
| --- | --- | --- |
| Guidance | Answers questions and explains concepts or existing documents. Maia does not change your app. | <ul><li>[Chat with Maia](/refguide/maia-chat/)</li><li>[Maia Learn](/refguide/maia-learn/)</li><li>[Maia Explain](/refguide/maia-explain/)</li></ul> |
| Recommendation | Suggests the next step in the editor that you have open, or detects issues in your app model. You decide which suggestion to apply. | <ul><li>[Logic Recommender](/refguide/logic-recommender/)</li><li>[UI Recommender](/refguide/ui-recommender/)</li><li>[Workflow Recommender](/refguide/workflow-recommender/)</li><li>[Best Practice Recommender](/refguide/best-practice-recommender/)</li></ul> |
| Generation | Creates or changes one or more documents based on your request. | <ul><li>[Start with Maia](/refguide/start-with-maia/)</li><li>[Maia Make](/refguide/maia-make/)</li></ul> |
| Agentic development | Carries out a goal that involves several steps or documents. It can ask clarifying questions and use tools, such as external MCP servers or web content. | <ul><li>[Maia Make](/refguide/maia-make/) with [Maia MCP Client](/refguide/maia-mcp/) and [Maia Web Fetch](/refguide/maia-web-fetch/)</li><li>Your own agent with [Mendix CLI](/refguide/mendix-cli/)</li><li>Your own agent in the [Studio Pro terminal](/refguide/studio-pro-mcp-server/#terminal) or through the [Studio Pro MCP Server](/refguide/studio-pro-mcp-server/)</li></ul> |

{{< /expandable-table >}}

Choose the level that fits the task. For a small change in a microflow, a recommendation is often faster than a conversation. For a new feature that affects several documents, give the goal to Maia Make or to your own agent.

## Working Practices for Agentic Development {#working-practices}

The following practices help you get reliable results from Maia and other agents, and keep control of your app.

### Start with Clear Intent

Describe the outcome you want and the context in which it is used. If you work with user stories, use them as input. Maia Make supports story-based development and can generate app artifacts from existing user stories. For larger initiatives, use [Maia Spec](/developerportal/maia-spec/) to define the scope and solution before you build.

For guidance on how to write effective prompts, see [Prompt Engineering](/agents/prompt-engineering/) and the [Best Practices](/refguide/maia-make/#best-practices) section of *Maia Make Capabilities*.

### Give the Agent the Right Context

Maia uses your app model as context. You can add more context in the following ways:

* Documents – Add the relevant microflows or pages to the conversation with the `@` option, or from the **App Explorer**.
* Attachments – Attach images, PDFs, Markdown documents, or user stories.
* Agent instructions – Use [AGENTS.md](/refguide/maia-agent-instructions/) files for context that applies to every conversation in a project or module, such as company conventions.
* Agent skills – Use [agent skills](/refguide/maia-agent-skills/) for knowledge that applies only in certain situations, such as your microflow conventions.

Agent instructions and agent skills follow industry standards, so they work with Maia and with other agentic tools.

### Work in Small Steps

Agents give faster and more reliable results for focused, well-scoped goals. Split a large feature into smaller requests, for example, first the domain model, then the pages, then the logic. Review the result of each step before you continue.

### Review Every Change {#review-every-change}

After Maia completes a request, review the result:

1. Open each document in the list of changed items above the chat box.
2. Check the documents in their editors.
3. Check the **Errors** pane for consistency errors.
4. If a change is not what you want, ask Maia to fix it. You can also undo the change per document or for all documents, and refine your request.

You can also ask Maia to explain its changes. Review changes from your own agent in Studio Pro in the same way, in the Studio Pro editors and the **Errors** pane. When you use Mendix CLI, ask the agent to show you the differences and the check results before it saves, and then review the app in Studio Pro.

### Use Version Control as a Safety Net

Commit your work before you give an agent a large task. Commit the changes after you have reviewed them. This gives you a clear point to return to. For more information, see [Version Control](/refguide/version-control/).

### Check Quality Continuously

Run [Best Practice Recommender](/refguide/best-practice-recommender/) on generated documents in the same way as on documents that you model yourself. Test the generated functionality before you deploy it.

### Capture Team Knowledge

When you correct an agent for the same reason more than once, write the correction down as an agent instruction or an agent skill. In Studio Pro 11.15 and above, you can ask Maia to create or edit a skill directly in the chat. Because agent instructions and agent skills follow industry standards, other agentic tools that your team uses can apply the same knowledge. Skills and instructions are stored in the `skillssource` directory of your app, so they stay with the app instead of with one developer. Module-level skills are also exported together with their module.

## Read More

* [Agentic Development with Mendix CLI](/refguide/mendix-cli/)
* [Mendix AI Assistance (Maia)](/refguide/mendix-ai-assistance/)
* [Studio Pro MCP Server](/refguide/studio-pro-mcp-server/)
* [Maia Across the Development Lifecycle](/refguide/maia-development-lifecycle/)
* [Using Maia with External AI Agents](/refguide/maia-external-agents/)
* [Maia Make Capabilities](/refguide/maia-make/)
