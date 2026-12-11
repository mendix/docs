---
title: "Project Related APIs"
linktitle: "Project related APIs"
url: /apidocs-mxsdk/apidocs/web-extensibility-api-11/projects/
---

## Introduction

This how-to describes the APIs that allow users to get information about the current project or document events.

## Prerequisites

{{% alert="info" %}}
If you are using Studio Pro 11.0–11.5 and your extension includes menus, your existing menu code will not work when you upgrade to Studio Pro 11.6. To restore full functionality and support, upgrade to the Extensibility API 11.6 and follow the steps in the [Migration Guide](/apidocs-mxsdk/apidocs/web-extensibility-api-11/migration-guide/).
{{% /alert%}}

This how-to uses the results of [Get Started with the Web Extensibility API](/apidocs-mxsdk/apidocs/web-extensibility-api-11/getting-started/). Complete that how-to before starting this one.

## Element Changes API

This API provides events that relate to elements (documents or entities).

* `documentsChanged` 
* `documentAdded`
* `elementsRenamed`

{{< expandable-table >}}

| Event                 | Description                                 | Payload                      |
|-----------------------|---------------------------------------------|------------------------------|
| `documentsChanged`    | Contains a list of changed documents.        | Array of `DocumentInfo`      |
| `documentAdded`       | A single document that was added.            | A single `DocumentInfo`      |
| `elementsRenamed`     | Contains a list of renamed elements.         | Array of `ElementRenameInfo` |

{{< /expandable-table >}}

### `DocumentInfo` Properties

{{< expandable-table >}}

| Property       | Type   | Description                                                                          |
|----------------|--------|--------------------------------------------------------------------------------------|
| `documentId`   | string | The ID of the document.                                                               |
| `documentType` | string | The type of the document (for example, `Microflows$Microflow` or `myExtension.MyBlobDocument`).  |
| `documentName` | string | The name of the document.                                                             |
| `moduleName`   | string | Optional name of the containing module.                                              |

{{< /expandable-table >}}

### `ElementRenameInfo` Properties

{{< expandable-table >}}

| Property       | Type        | Description                                          |
|----------------|-------------|------------------------------------------------------|
| `oldName`      | ElementName | The old name of the document.                         |
| `newName`      | ElementName | The new name of the document.                         |
| `documentType` | string      | The type of the document (for example, `Microflows$Microflow`).  |

{{< /expandable-table >}}

### `ElementName` Properties

{{< expandable-table >}}

| Property         | Type   | Description                                 |
|------------------|--------|---------------------------------------------|
| `qualifiedName`  | string | The qualified name of the document.          |
| `name`           | string | The name of the document.                    |

{{< /expandable-table >}}

These events are useful when working with [Consistency Checks](/apidocs-mxsdk/apidocs/web-extensibility-api-11/consistency-checks/) for Custom Blob Documents.

### How to Listen to an Event

```typescript
studioPro.app.projectChanges.addEventListener("documentsChanged", async ({ documents }) => {
    ...
}
studioPro.app.projectChanges.addEventListener("documentAdded", async ({ document }) => {
    ...
}
studioPro.app.projectChanges.addEventListener("elementsRenamed", async ({ elements }) => {
    ...
}
```

## Project Manager API

This API provides events and methods that relate to the current Studio Pro project.

* `projectOpened` 
* `projectClosing`
* `getProjectMetadata`

{{< expandable-table >}}

| Event                 | Description                                                | Payload           |
|-----------------------|------------------------------------------------------------|-------------------|
| `projectOpened`       | Triggers when the project is initialized.                   | `ProjectMetadata` |
| `projectClosing`      | Triggers when the project is closing, unloading extensions. | `ProjectMetadata` |

{{< /expandable-table >}}

### `ProjectMetadata` Properties

{{< expandable-table >}}

| Property       | Type   | Description                      |
|----------------|--------|----------------------------------|
| `projectId`   | string  | The ID of the project.            |
| `projectFile` | string  | The file path of the project.     |
| `projectName` | string  | The name of the project.          |
| `caption`     | string  | The description of the project.   |

{{< /expandable-table >}}

These events are useful when working with [Consistency Checks](/apidocs-mxsdk/apidocs/web-extensibility-api-11/consistency-checks/) for Custom Blob Documents.

### How to Listen to an Event

```typescript
studioPro.app.projectManager.addEventListener("projectOpened", async ({ project }) => {
    ...
}
studioPro.app.projectManager.addEventListener("projectClosing", async ({ project }) => {
    ...
}
```

### Getting the Current Project

This API provides a `getProjectMetadata` method that you can use whenever an extension needs to perform an action requiring an initialized project, such as [creating a blob document](/apidocs-mxsdk/apidocs/web-extensibility-api-11/custom-blob-document-api/#creating-a-document-from-code). It returns a `ProjectMetadata` object that can also be `null`.
