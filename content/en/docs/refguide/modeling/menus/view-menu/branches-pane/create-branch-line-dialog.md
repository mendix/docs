---
title: "Create Branch Line"
url: /refguide/create-branch-line-dialog/
description: "Describes the settings in the Create Branch Line dialog box, which you use to create a branch line from the Branches pane."
weight: 10
---

## Introduction

Use the **Create Branch Line** dialog box to create a new [branch line](/refguide/version-control/glossary/#branches) from the [Branches pane](/refguide/branches-pane/):

{{< figure src="/attachments/refguide/modeling/menus/version-control-menu/branch-line-manager-dialog/create-branch-line-dialog/create-branch-line.png" alt="Create Branch Line dialog box" class="no-border" width="550" >}}

To open the **Create Branch Line** dialog box, follow these steps:

1. Open the **Branches** pane by selecting **View** > **Branches**.
2. Select a branch in the grid.
3. Click **Create**, or right-click the branch and select **Create**.

After you create the branch line, Studio Pro asks whether you want to switch to it.

{{% alert color="info" %}}
In Studio Pro versions before 11.18, you open this dialog box from the **Branch Line Manager** instead. Select **Version Control** > **Manage Branch Lines**, and then click **New**. For Git, you can only create a new branch line when it is the current checked-out and open app. Otherwise, the **New** button is disabled.
{{% /alert %}}

For information on version control, see [Version Control](/refguide/version-control/).

## Create Branch From

**Create branch from** allows you to choose the development line you want to create the branch line from. You can choose one of the following options:

* <a id="main-line"></a>**Main line** – generally you would want to select *Main line* if you want to develop a large feature independently of the main line
* <a id="branch-line"></a>**Branch line** – allows you to create a branch line from another branch line
* <a id="tagged-version"></a>**Tagged version** – if you are doing maintenance on a deployed version you probably want to select a *tagged version*

## Revision

Select from which revision of the main line or a branch line you want to create a branch line. Often, you would want to choose the most recent version.

## Branch Line 

This setting is only available when you select [Branch line](#branch-line) in **Create branch from**. 

Select from which branch line you want to create another branch line. Mendix recommends making branch lines only from the main line but in some cases branching a branch line can be useful.

## Tagged Version

This setting is only available when you select [Tagged version](#tagged-version) in **Create branch from**.  

Select from which tagged version you want to create a branch line. Every time you create a deployment archive a tag is created so that you can always refer back to that version of the app.

## Branch Name

Enter a name for the new branch line.

{{% alert color="warning" %}}
While creating a branch, avoid using invalid characters such as `\`, `^`, `~`, `[`, `:`, `?`, `*`, `<space>`, or consecutive dots `..`. These characters are not permitted by Git and will automatically be replaced with a dash `-`.

Mendix also recommends not using other special characters such as `@`, `$`, and `#` as a best practice.
{{% /alert %}}

## Existing Branch Lines

Since branch line names must be unique, this option shows the existing branch lines, so that you do not accidentally create a branch line with the same name.

## Read More

* [Branches Pane](/refguide/branches-pane/)
* [Version Control](/refguide/version-control/)
