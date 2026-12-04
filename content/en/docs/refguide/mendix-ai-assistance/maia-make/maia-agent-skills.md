---
title: "Agent Skills (SKILLS.md)"
linktitle: "Agent Skills"
url: /refguide/maia-agent-skills/
weight: 95
description: "Describes how to create and manage agent skills that equip Maia with domain-specific knowledge, applied automatically whenever relevant."
#If moving or renaming this doc file, implement a temporary redirect and let the respective team know they should update the URL in the product. See Mapping to Products for more details.
---

## Introduction

{{% alert color="info" %}}
This feature is part of [Maia Make](/refguide/maia-make/) and was introduced in Studio Pro 11.11.

To use Agent Skills, you need an internet connection and must be signed in to Studio Pro. If you are using the [MCP Server](/refguide/studio-pro-mcp-server/#enabling-the-mcp-server) to bring your own agent (BYO Agent), you do not need to be signed in to Studio Pro.
{{% /alert %}}

Agent Skills are modular, reusable instructions that extend an agent's capabilities with domain-specific knowledge, giving it the context, workflows, and guidance it needs to work the way your team works. These generic concepts are technically compatible with any agent.

{{% alert color="info" %}}
These agent skills can be used with any agent. The Mendix platform includes Maia by default, so this document uses Maia as an example because it provides a streamlined setup.
{{% /alert %}}

Instead of typing the same context into every chat, you define agent skills once, and Maia applies them automatically whenever relevant. This eliminates the need to repeat the same guidance across conversations. 

Use agent skills to equip Maia with the domain knowledge and conventions it needs, whether those are company-wide standards or team-specific workflows. For example, a skill that captures your company's Mendix naming conventions lets Maia apply them consistently whenever it generates entities, attributes, or microflows, without you having to mention them each time.

From Studio Pro 11.12, Maia supports not only project-level skills, but also skills for all application modules. These skills are exportable together with the module in which they are kept and can help you split your skills better.

Starting from Studio Pro 11.15, you can also ask Maia to create new agent skills and edit existing ones directly in the chat, for both project-level skills and module-level skills, instead of managing `SKILL.md` files yourself.

{{% alert color="info" %}}
Agent skills are not supported for Add-on and Solution modules.
{{% /alert %}}

For guidance on writing effective skills, see [Best Practices for Skill Creators](https://agentskills.io/skill-creation/best-practices) and [Optimizing Skill Descriptions](https://agentskills.io/skill-creation/optimizing-descriptions) in the [Agent Skills documentation](https://agentskills.io/).

## Writing Agent Skills with Maia {#maia-managed-skills}

Since Studio Pro 11.15, you do not need to manually create or edit `SKILL.md` files to manage your agent skills. Instead, you can ask Maia, directly in the chat, to create a new skill or edit an existing one, for both project-level skills and module-level skills.

For example, you can ask Maia the following:

* Create a skill that documents our naming conventions for entities and attributes.
* Add a section about error handling to the <your-skill> skill.
* Update the description of the <your-skill> skill in the <YourModule> module.
* Turn the retry and logging pattern I have just implemented in this microflow into a reusable skill.

The last example highlights a common use case: while working with Maia on a task, you can ask it to capture the conventions or decisions from that session into a skill, so the same guidance can be reused in future sessions.

Maia automatically syncs the changes it makes to a skill, so they take effect immediately in your current chat session.

## Creating an Agent Skill Manually {#creating-a-skill}

To create a new agent skill in Studio Pro, follow these steps:

1. In the **App Explorer**, find either the **Maia** node under **App** for project-level skills, or the **Maia** node under a module if you want to add skills for a module.
1. Expand this node to **Maia** > **skills**.
1. Right-click **skills** and click **Add** > **Skill**.
1. Enter a name for the skill.

Studio Pro creates the `SKILL.md` file. You can now add the skill content.

In Studio Pro 11.15 and above, you can see a full overview of the agent skills in your app in the **Skills** tab of the **Maia Settings** pane.

### SKILL.md Format {#skill-md-format}

Each `SKILL.md` file must include YAML frontmatter at the top, followed by the skill content in Markdown:

```yaml
---
name: your-skill
description: Applies company-wide naming conventions for entities, attributes, and microflows.
---

Write your skill instructions here in plain Markdown. Use the `references/` subdirectory
to add supplementary content and refer to it from here as needed.

See [my-reference](references/my-reference.md) for details.
```

{{< expandable-table >}}

| Field | Required | Description |
| --- | --- | --- |
| `name` | Yes | Must match the skill's parent directory name exactly. For full naming rules, see [Agent Skills Specification](https://agentskills.io/specification#name-field). |
| `description` | Yes | See [Agent Skills Specification](https://agentskills.io/specification#description-field). |

{{< /expandable-table >}}

The `name` field must match the skill's parent directory name exactly. A mismatch prevents the skill from loading. For example, if the skill directory is `skillssource/your-skill/`, the `name` field must be `your-skill`.

### Directory Structure {#directory-structure}

Skills are stored in the `skillssource/` directory at the root of your application directory. You can also manage skills directly in the file system, for example, to copy in skills from another project. After making changes in the file system, go to **App** > **Synchronize App Directory** (keyboard shortcut: <kbd>F4</kbd>) to make the changes visible in Studio Pro. 
You can also sync the changes by clicking the **Sync** button in the **Maia skills** overview pane.

Project-level skills are stored directly under the `skillssource` directory:

```
skillssource/
  your-skill/
    SKILL.md
    references/
      GLOSSARY.md
      NOTES.md
```

Skills for particular modules are stored under the `_modules` subdirectory:

```
skillssource/
  _modules/
    <module_name>/
      your-skill/
        SKILL.md
        references/
          GLOSSARY.md
          NOTES.md
```

## Adding Reference Files {#reference-files}

Reference files let you keep your skill focused by moving supplementary content into separate documents, such as a glossary of domain terms, a data dictionary, or detailed architecture notes. Maia accesses reference file content on demand, only when relevant to your request.

To add a reference file to a skill, follow these steps:

1. In the **App Explorer**, under **Maia** > **skills** (either under **App** or for a particular module), right-click the skill you want to add a reference to.
2. Click **Add** > **Reference**.
3. Enter a name for the reference file.

For more information on how skills and reference files load, and when they apply, see [Agent Skills Specification](https://agentskills.io/specification#progressive-disclosure).

## How Agent Skills Work

At the start of each chat session, Maia becomes aware of all agent skills in your project. As you work, Maia picks up the relevant skill content automatically. You do not need to reference or invoke skills explicitly.

Make sure to provide an informative description of a skill, as it is the primary information Maia uses to decide whether to read it.

If you manually add or edit a skill while a session is active, those changes take effect the next time you start a chat.

## Skill Overview {#skill-overview}

From Studio Pro 11.12, Maia lets you list all registered agent skills. Click the **Skills** button next to
**Add** in the Maia input area to open the **Skills** pane. The pane shows whether each skill has loaded
successfully, including any error message, references found, and the module the skill belongs to.

{{< figure src="/attachments/refguide/mendix-ai-assistance/maia-make/maia-agent-skills/skills-pane.png" alt="" width="400px">}}

Updates to skills, whether you add a new skill or change an existing one, appear only after you start a new session.
To apply the updated skills immediately, click the **Sync** button in the **Skills** pane.

## Limitations {#limitations}

* Only Markdown files are supported as reference files. Files in other formats are ignored.
* Changes you make to skills take effect the next time you start a chat.

## Read More

* [Maia Make Capabilities](/refguide/maia-make/)
* [Mendix AI Assistance (Maia)](/refguide/mendix-ai-assistance/)
* [Chat with Maia](/refguide/maia-chat/)
* [Best Practices for Skill Creators](https://agentskills.io/skill-creation/best-practices) – guidance on writing effective skill content
* [Agent Skills Specification](https://agentskills.io/specification) – the full specification for the agent skills format
