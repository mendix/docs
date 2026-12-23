---
title: "Substitute Features for Add-On and Solution Modules"
linktitle: "Substitute Features for Add-On and Solution Modules"
url: /refguide/substitute-features/
description: "Describes the features that replace add-on and solution modules and how to migrate to them as a consumer or publisher."
weight: 35
---

## Introduction

Add-on and solution modules are deprecated as of Mendix 11.18 and will be removed as of Mendix 13. Other features and capabilities replace them, as described in this document.

The following features and capabilities replace the deprecated add-on and solution module concepts: 

1. Access control replacements:

    1. Private documents and domain model elements *(available in Mendix 11.18 and above)* – Publishers can mark documents, entities, attributes, and associations as **Private**. Private elements cannot be referenced from outside the module, and a consistency error occurs if they are *(will be available in a Mendix 11.18 patch release)*. Private elements are hidden by default, though consumers can toggle to inspect them. Solution modules receive an exception so core functionality works.
    2. Module lock *(available in Mendix 11.18 and above)* – To prevent accidental edits, modules are imported as **Locked** by default. Consumers must explicitly unlock them to modify them.

2. Replacement for the **USE_ME** folder *(available in Mendix 11.16 and above)* – The **Setup** node is a formal replacement for the **USE_ME** folder. Publishers can use the **Setup** node to add shortcuts to documents that form the public API of their module. For more information on the **Setup** node, see [Setup](/refguide/setup/).

3. Module integrity and updates:

    1. Retaining customizations on update *(available in Mendix LTS version 11.12 patch versions 3 and above)* – When you update a Marketplace module, a merge algorithm with conflict resolution automatically retains consumer customizations instead of overwriting them. Entities that publishers rename no longer cause data loss.
    2. Module integrity check *(future release)* – An integrity check validates whether the current state of a module is still the same as the original package, provided that the original package is available for comparison. The check ignores the modifications that Studio Pro makes to the module when converting it to newer versions.

{{% alert color="info" %}}
There is no replacement for the intellectual property (IP) protection that add-on and solution modules provide. To protect your IP, use legal frameworks, traditional coding solutions (for example, Java), or both.
{{% /alert %}}

## Migration Steps and Dependencies

### Consumer

If you consume an add-on module or use a solution that contains solution modules, you can keep using and updating them throughout Mendix 12. 

When your publisher provides an open version (a regular app module) of the add-on module you are using, you can replace it in Mendix 11.18 and above. To do so, right-click the App Explorer and select **Import module package**.

{{% alert color="warning" %}}
Replacing an add-on module with an app module before Mendix 11.18 results in data loss.
{{% /alert %}}

### Publisher

If you publish an add-on module or a solution template that contains solution modules, you can continue exporting new versions throughout Mendix 11. From Mendix 12, you can no longer export new versions without converting them to app modules. 

For more information, see the [Converting an Add-On or Solution Module to a Regular App Module](#convert-modules) section below.

### Converting an Add-On or Solution Module to a Regular App Module {#convert-modules}

You can convert your add-on module to an app module in [Module Settings](/refguide/module-settings/#module-type). 

{{% alert color="warning" %}}
Replacing an add-on module with an app module before Mendix 11.18 results in data loss.
{{% /alert %}}

#### Changing Modules from Immutable to Locked

Previously, an add-on module was distributed as an *.mxmodule* file. You sideloaded this file in Studio Pro, so the module was immutable for consumers.

In Mendix 11.18 and above, modules are automatically **Locked** when you import them. To change a locked module, consumers must explicitly unlock it. They must also confirm that they understand they may lose the publisher's support when they make changes to the module.

To adopt the new feature, no action is required. When consumers import a regular app module, it is automatically imported in the **Locked** state.

#### Changing from Usable Documents to Private Documents and the Setup Node

Previously, an add-on module hid all documents that were not marked as **Usable**. For a small set of document types (like microflows), the publisher could mark them as **Usable**. The consumer then saw only the signature (parameters and return type), while the implementation stayed hidden.

In Mendix 11.18 and above, publishers can mark documents as **Private**. Private documents are hidden by default, like hidden files on your operating system. You can unhide and inspect them. The counterpart to private documents is public documents when consumers are able to use the document or element in their apps (for example, you can mark some entities and their attributes as public). For more information on private and public documents and elements, see [Import Visibility](/refguide/import-visibility/).

With the  **Setup** node a publisher can indicate the public API of their module. This covers a wider range of document types than the **Usable** concept supported. For more information, see [Setup](/refguide/setup/).

To adopt the new feature, change the module type from **Add-on** to **App module**. Studio Pro then automatically marks all documents that were not specifically marked as **Usable** as **Private**. For the other documents, Mendix recommends adding shortcuts in the **Setup** node for the entry points of your module. 

#### Changing from Hidden Implementation to Visible Implementation

Previously, an add-on module hid the implementation of **Usable** documents, and documents not marked as **Usable** were not shown at all. In app modules, the implementation of all documents is visible. Consumers have limited discoverability of **Private** documents, but they can ultimately see everything.

If hiding certain internals is essential for your use case, Mendix recommends rewriting this logic in Java and including it as a library. Compiled Java can still be decompiled. A library raises the barrier to inspecting your logic, but it does not protect it.
