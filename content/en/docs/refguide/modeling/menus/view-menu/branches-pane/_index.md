---
title: "Branches Pane"
url: /refguide/branches-pane/
weight: 15
description: "Describes the Branches pane in Mendix Studio Pro, which you use to create, delete, and switch branches."
---

## Introduction

The **Branches** pane lists the [branches](/refguide/version-control/glossary/#branches) of a version-controlled app. You can create, delete, and switch branches, search for a branch by name, copy a branch name, and show the history of a branch. Because the pane is dockable, you can keep it open while you continue to work in Studio Pro.

To open the pane, select **View** > **Branches**. You can also open the pane by selecting **Version Control** > **Manage Branch Lines** or by clicking the branch status button in the status bar.

{{% alert color="info" %}}
In Studio Pro 11.18 and above, the **Branches** pane replaces the [Branch Line Manager](/refguide/branch-line-manager-dialog/) dialog box.
{{% /alert %}}

{{< figure src="/attachments/refguide/modeling/menus/view-menu/branches-pane/branches-pane.png" alt="Branches pane with a toolbar containing Create, Delete, Switch, Search, Last refreshed, and Refresh, and a grid with the Name and Last Commit columns" class="no-border" >}}

The pane consists of a [toolbar](#toolbar) and a [grid](#grid).

## Toolbar {#toolbar}

The toolbar contains the following elements:

* **Create** – Opens the **Create Branch Line** dialog box to create a new branch, with the selected branch as the starting point. After you create the branch, Studio Pro asks whether you want to switch to it. For more information, see [Create Branch Line](/refguide/create-branch-line-dialog/).
* **Delete** – Deletes the selected branch after you confirm. This button is disabled if the selected branch is the main branch or the branch you currently have open.
* **Switch** – Opens the selected branch. Studio Pro may ask whether you want to download the branch first. It then closes the current app and opens the branch. This button is disabled if the selected branch is the branch you currently have open.
* **Search** – Filters the grid on the branch name. The search does not include the **Last Commit** column.
* **Last refreshed** – Shows the date and time the list of branches was last refreshed.
* **Refresh** – Fetches the latest branches from the version control server and updates the grid.

The **Create**, **Delete**, and **Switch** buttons are enabled only when you select a branch in the grid. These buttons are also disabled while the pane refreshes the list or runs an action.

Studio Pro shows an error message if you delete a branch that cannot be deleted, even though the **Delete** button is enabled. For example, you cannot delete the branch that Studio Pro manages for the app, or delete a branch while Git storage optimization is running.

## Grid {#grid}

The grid contains the following columns:

| Column | Description |
| --- | --- |
| **Name** | The name of the branch. |
| **Last Commit** | The date and time of the most recent commit on the branch. |

Click a column header to sort the grid by that column. Drag the edge of a column header to resize the column.

To switch to a branch, double-click it or select it and press <kbd>Enter</kbd>. This works only if the branch is not the one you currently have open.

### Context Menu {#context-menu}

Right-click a branch to open the context menu. It contains the following options:

* **Create** – Opens the **Create Branch Line** dialog box with the selected branch as the starting point.
* **Delete** – Deletes the selected branch after you confirm.
* **Switch** – Opens the selected branch.
* **Show history** – Shows the history of the selected branch in the [History](/refguide/history-dialog/) pane. If the History pane is not available for the app, Studio Pro shows a notification instead.
* **Copy branch name** – Copies the name of the selected branch to the clipboard.

## Special Cases

### Apps Without Version Control

If the app is not version-controlled, the grid is replaced with a message. The **Create**, **Delete**, and **Switch** buttons are disabled, and **Refresh** remains enabled. To start using version control, select **Version Control** > **Upload to Version Control Server**. For more information, see [Upload to Version Control Server](/refguide/upload-to-version-control-dialog/).

### Errors When Loading Branches

If the pane cannot load the branches, the grid is replaced with an error message. Click **Refresh** to try again.

If the pane loads the branches it already knows but cannot fetch the latest ones from the server (for example, when you are offline), it shows a notification that the list may be out of date.

### No Search Results

If no branch name matches the text in the **Search** box, the grid is replaced with the message "No branches match your search."

## Read More

* [Managing Branches in Studio Pro](/refguide/managing-branches/)
* [Version Control Menu](/refguide/version-control-menu/)
* [View Menu](/refguide/view-menu/)
