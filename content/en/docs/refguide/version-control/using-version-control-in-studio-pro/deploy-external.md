---
title: "Working with External Tools"
url: /refguide/version-control-external-tools/
weight: 80
description: "Describes how to work external tools to deploy packages."
---

## Introduction

Studio Pro takes care of some file management automatically. If you add or remove custom widgets, they are automatically added or removed from version control too. Some files and directories (for example, deployment and releases directories) are automatically ignored so that they are not committed to version control.

We advise you to always commit and update/pull inside Studio Pro, because, in this way, useful metadata is added to your revisions. Studio Pro has ways to recover from external updates or merges but it is best to not depend on that.

### External Tools {#external-tools}

If you are doing more advanced changes to files, like adding Java actions or resources to your app, you will have to install a separate tool on your computer and perform some operations yourself: you can use [TortoiseGit](https://tortoisegit.org/) (can be downloaded for free).

{{% alert color="info" %}}
Studio Pro adds metadata on the Mendix version of your app to each revision when you commit or create a branch. Therefore, when committing or merging using third-party tools, it may no longer be possible to deploy to Mendix Cloud. To deploy again, make a new commit in Studio Pro. For more information, see [Commit Metadata](#commit-metadata).
{{% /alert %}}

{{% alert color="warning" %}}
Manually modifying files belonging to the  [*.mpr* storage format](/refguide/version-control/glossary/#mpr-format) such as the *.mpr* file or the *mprcontents* directory (for example, when resolving file conflicts through third-party tooling), will lead to a corrupted state. To recover from a corrupted state a previous commit will need to be restored.
{{% /alert %}}

{{% alert color="warning" %}}
Studio Pro automatically performs the necessary post-processing steps when you download a Git clone through its user interface. Using the Git command line to create a Git clone or using a clone created by a third-party tool in Studio Pro is not supported.
{{% /alert %}}

### Commit Metadata {#commit-metadata}

When you commit in Studio Pro, it attaches metadata to the commit as a [Git note](https://git-scm.com/docs/git-notes) in the `refs/notes/mx_metadata` ref. Git notes are stored separately from the commit, so the metadata does not change the commit itself. When you push, Studio Pro first pushes the branch and then pushes the `refs/notes/mx_metadata` ref. When you pull or fetch, Studio Pro also fetches this ref.

Studio Pro stores your app model as binary files and keeps extra information about each commit in this note. Regular Git tools, such as the Git command line or third-party Git clients, do not know how to interpret this information. They show which files changed, but not which Mendix documents, such as microflows and pages, changed.

The metadata is a JSON object that contains the following information:

* The Mendix version used to create the commit. This version is required to create a deployment package from the commit in Studio Pro, to deploy the commit to Mendix Cloud, and to show its Mendix version in Team Server in the [Mendix Portal](/developerportal/). The History pane in Studio Pro also uses it to show where the Mendix version changed.
* The documents that changed in the commit, such as microflows and pages. The [History pane](/refguide/history-dialog/) uses this to show which documents were added, modified, moved, or deleted.

When you commit outside Studio Pro, for example with the Git command line or a third-party Git tool, no metadata is added. Such a commit has the following limitations:

* You cannot create a deployment package from it, deploy it to Mendix Cloud, or see its Mendix version in Team Server.
* The **History** pane does not show which documents changed in it or where the Mendix version changed.

Studio Pro does not add metadata to existing commits. To get a commit with metadata, do one of the following:

* Make a new commit in Studio Pro on top of the commit without metadata. The new commit gets metadata and you can deploy it, but the earlier commit still has no metadata.
* Attach the metadata to the existing commit yourself, as described in the [Adding Metadata Manually](#add-metadata) section below.

#### Metadata Fields

The following table describes the metadata fields. Only `ModelerVersion` needs a real value: without it, you cannot deploy the commit. Other fields only affect the details shown in the **History** pane, so you can leave their values empty (`""` or `[]`). Always include the keys themselves, because other versions of Studio Pro and other tools may expect them. Also include a `SolutionVersion` key and leave its value empty. You can omit `IntegrityCheckPassed`.

| Field | Value Required | Description |
| --- | --- | --- |
| `ModelerVersion` | Yes (critical) | The version of Studio Pro that was used to create the commit, for example `11.12.6`. Studio Pro only creates a deployment package if this version matches the version of Studio Pro you are using. |
| `BranchName` | No (can be empty) | The name of the branch. Studio Pro leaves this empty for the main branch. |
| `ModelChanges` | No (can be empty) | A list of changed documents. Each entry has a `Status` (`Added`, `Modified`, `Moved`, or `Deleted`), `UnitID`, `UnitType`, `UnitName`, and `Module`. The **History** pane uses this list to show detailed history. |
| `RelatedStories` | No (can be empty) | A list of related stories. Each entry has an `ID` and a `Title`. |
| `MPRFormatVersion` | No (can be empty) | The [MPR storage format](/refguide/version-control/glossary/#mpr-format) of the app: `Version1` or `Version2`. |
| `IntegrityCheckPassed` | No (can be omitted) | Whether the app passed the integrity check before the commit. |

{{% alert color="warning" %}}
If a key is missing, Studio Pro might not be able to read the metadata and might treat the commit as if it has no Mendix version. Include every key, even when its value is empty.
{{% /alert %}}

#### Example

The following example shows the metadata for a commit on the main branch in which the `ACT_Order_Process` microflow was modified and the `Order_Overview` page was added:

```json
{
  "BranchName": "",
  "ModelerVersion": "11.12.6",
  "ModelChanges": [
    {
      "Status": "Modified",
      "UnitID": "3f2a1c9e-5b7d-4e8a-9c1f-2d6b8a4e7c30",
      "UnitType": "Microflows$Microflow",
      "UnitName": "ACT_Order_Process",
      "Module": "Orders"
    },
    {
      "Status": "Added",
      "UnitID": "8b4e2d7a-1c9f-4a3e-b6d5-7e0f9a2c1b84",
      "UnitType": "Forms$Page",
      "UnitName": "Order_Overview",
      "Module": "Orders"
    }
  ],
  "RelatedStories": [],
  "MPRFormatVersion": "Version2"
}
```

The following example has a value only for `ModelerVersion`. Studio Pro can read the Mendix version from it, but the **History** pane does not show which documents changed:

```json
{
  "BranchName": "",
  "ModelerVersion": "11.12.6",
  "ModelChanges": [],
  "RelatedStories": [],
  "SolutionVersion": "",
  "MPRFormatVersion": ""
}
```

#### Adding Metadata Manually {#add-metadata}

{{% alert color="warning" %}}
The metadata is an internal part of how Studio Pro works with Git, not a public API. Mendix can change its location or format in any release without notice. Do not build tools that depend on it.
{{% /alert %}}

To attach metadata to a commit that was made outside Studio Pro, save the JSON to a file and run the following commands:

```text
# attach the metadata to the commit
git notes --ref=mx_metadata add --force -F metadata.json <commit-sha>

# push the metadata to the remote repository
git push origin refs/notes/mx_metadata
```

The `--force` option replaces any existing note on the commit. A regular `git push` does not push Git notes, so you must push the `refs/notes/mx_metadata` ref explicitly.

### Authenticating to Team Server {#authenticating}

When using external tools, you might be asked to authenticate separately to Team Server.

Connecting to Git is done using a personal access token (PAT). For more information on how to create a PAT, see the [Personal Access Tokens](/portal/user-settings/#pat) section of *Mendix Profile*.

To connect to Git, you need to use the following URL and credentials:

* URL: `https://git.api.mendix.com/<your AppID>.git`
* Username: your Mendix account username (alternatively, you can use the word *pat* as your username)
* Password: the PAT you created – the PAT must include the scopes `mx:modelrepository:repo:write`, `mx:modelrepository:repo:read`, and/or `mx:modelrepository:write` under *Model Repository*

### Adding and Deleting Files and Directories

If you add or delete files (or directories) using Windows Explorer, Studio Pro automatically adds or deletes these from version control too. A folder is no longer tracked if all the files in the folder are removed.

Make sure you use the **Export** feature of TortoiseGit if you are copying a directory that is already under version control in your app.

### Branching and Deploying

If you perform branching outside of Studio Pro, you will not be able to immediately deploy to Mendix Cloud. That is because Studio Pro adds metadata about the Mendix version of your app to each revision when you commit or create a branch, which is needed by the Mendix Cloud deployment. Branching outside of Studio Pro means that metadata is missing from your branch, thus your app cannot successfully be deployed.

To fix this, make a small new commit on your branch in Studio Pro (for example, changing a documentation field). Studio Pro adds the metadata that Mendix Cloud deployment requires to this new commit, so you can deploy it. The earlier commits on the branch still have no metadata.

### Reverting Accidental Studio Pro App Model Upgrade

When working in different apps with different Studio Pro versions, you may one day find yourself with an app model upgraded and committed to a newer Studio Pro version, while the rest of your team is not yet ready to upgrade. 

To revert this version upgrade of the app model, use the Git tool of your preference to revert the change.

### Integrating Git in a Build Pipeline

When building deployment packages in a pipeline outside the Mendix platform, you will need to retrieve a specific commit from the Git server. To avoid downloading the full repository every time you can use a clone with limited depth (*shallow clone*). With a minimal amount of data to retrieve, the operation is a lot faster and takes less toll on the version control server.

You can use the commands below to download a shallow clone. Note that they should only be used to download a single revision, as Studio Pro is not compatible with working on a shallow clone.

```text
# make a new blank repository in the current directory
git init

# add a remote
git remote add origin url://to/source/repository

# fetch a commit (or branch or tag) of interest with limited history
git fetch --depth 1 origin <sha1-of-commit-of-interest>

# reset this repository's master branch to the commit of interest
git reset --hard FETCH_HEAD
```
