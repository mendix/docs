---
title: "App Explorer"
url: /refguide/app-explorer/
weight: 25
aliases:
    - /refguide/project-explorer/
---

## Introduction

The **App Explorer** shows the complete structure of your app including all documents inside the modules:

{{< figure src="/attachments/refguide/modeling/app-explorer/app-explorer.png" width="200" >}}

The **App Explorer** consists of the following:

* **App** folder – contains settings and documents that apply to your app as a whole (for more information, see [Apps](/refguide/app/))
* **Modules** – contain settings, a domain model, setup, and documents that apply to this module (for more information, see [Modules](/refguide/modules/)) 
    * **Domain model** – a model that describes the information (or data) used by your application in an abstract way; one module can have one domain model only 
    * **Document** – an individual file, for example, a [page](/refguide/pages/), [microflow](/refguide/microflows/), or a [scheduled event](/refguide/scheduled-events/)

## Performing Basic Functions {#basic-functions}

In the **App Explorer**, you can do the following:

* **Filter** – enter the name of a module, folder, or document into the **Filter** field to filter documents of the app and highlight entered text within the **App Explorer**. When filtering by a module or folder name, all content of matching modules and/or folders is displayed. In addition, while focused on the **Filter** field, it is possible to do the following:
    * Navigate the **App Explorer** using <kbd>↑</kbd> and <kbd>↓</kbd> keys 
    * Expand a folder or open a document by pressing <kbd>Enter</kbd> 
    * Clear the filter query by pressing <kbd>Esc</kbd>
* **Open a document** – double-click a document to open it
* **Select the active document** – click the icon in the upper-right corner of the **App Explorer** to view the active document in the **App Explorer** tree. By default, the active document is always selected so you can quickly see where the document you are editing is located. You can change this behavior in the **Edit** > **Preferences** dialog box.
* **Expand all documents** – click the down arrow in the upper-left corner of the **App Explorer** to expand all document and see the whole structure of your app
* **Collapse all documents** – click the right arrow in the upper-left corner of the **App Explorer** to collapse all documents
* **Expand or collapse an individual folder** – click the plus/minus icon or double-click the folder you want to expand or collapse 
* **Perform actions specific to the selected folder** – right-click the selected folder to see what functions you can perform. The list of functions depends on the folder. For example, when right-clicking the **System** module, you can only find usages of this module, while when right-clicking **MyFirstModule** you can add a page, add a microflow, rename the module, export the module package, copy/paste documents, and much more.
* **Show or hide private documents** – right-click a module and select **Show private documents** or **Hide private documents**. For more information, see the [Showing and Hiding Private Documents](/refguide/import-visibility/#show-private-documents) section in *Import Visibility*.

## Read More

* [Apps](/refguide/app/)
* [Modules](/refguide/modules/)
* [Security](/refguide/security/)
