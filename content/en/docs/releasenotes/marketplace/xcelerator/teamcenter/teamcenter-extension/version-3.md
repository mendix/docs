---
title: "Teamcenter Extension Version 3 Release Notes"
linktitle: "3"
url: /releasenotes/marketplace/teamcenter-extension/3/
weight: 20
description: "Provides the release notes for version 3 of Teamcenter Extension."
---

## 3.3.0

**Release Date:** March 6, 2025

{{% button color="accent" href="https://marketplace.mendix.com/link/component/225544" text="Go to Marketplace" title="Download Teamcenter Extension from the Marketplace" %}}

**Requirements:** Studio Pro 10.12.6 or higher

### New Features

##### Relate Workspace Objects

We added the feature to generate a microflow to relate two WorkspaceObjects or specializations thereof and the corresponding domain model. The resulting microflow implements the Create Relation action from the TcConnector.

### Improvements

* We improved the error handling in the extension to better guide the user when something goes wrong.
* We improved the user experience for the Get Datasets for Item Revision and Attach Dataset to Item Revision integrations by including a background job.
* We included minor UI improvements.
* We added the possibility to filter on type in the properties/relations/references side panel.

### Fixes

* We fixed an issue where canceling the start of an integration prevented you from starting the same integration a second time without first performing another action in the extension.
* We fixed an issue where canceling a validation of an integration was not correctly displayed in the UI.
* We fixed an issue where you could edit or duplicate an integration when no target module was configured.
* We fixed an issue where annotations were not sorted correctly.
* We fixed an issue where self-associations were not correctly generated with complex compound structures where entities were reused.
* We fixed an update issue in the React frontend.
* We fixed an issue where a scrollbar would appear when quickly scrolling up and down in the extension.

### Known Issues

* The Teamcenter Extension is not compatible with Studio Pro 10.13.0, 10.13.1, 10.14.0, and 10.15.0.
* Entities from add-on modules, or entities where at least one of their generalizations is from an add-on module, cannot be used in the object mapping.
* Teamcenter properties can have spaces in their name, but Mendix attributes cannot. Such properties cannot be used.

## 3.2.1

**Release Date:** January 7, 2025

{{% button color="accent" href="https://marketplace.mendix.com/link/component/225544" text="Go to Marketplace" title="Download Teamcenter Extension from the Marketplace" %}}

**Requirements:** Studio Pro 10.12.6 or higher

### Fixes

* We fixed the duplication of integrations when multiple developers are working with the extension simultaneously.

### Known Issues

* The Teamcenter Extension is not compatible with Studio Pro 10.13.0, 10.13.1, 10.14.0, and 10.15.0.
* Entities from add-on modules, or entities where at least one of their generalizations is from an add-on module, cannot be used in the object mapping.
* Teamcenter properties can have spaces in their name, but Mendix attributes cannot. Such properties cannot be used.

## 3.2.0

**Release Date:** December 12, 2024

{{% button color="accent" href="https://marketplace.mendix.com/link/component/225544" text="Go to Marketplace" title="Download Teamcenter Extension from the Marketplace" %}}

**Requirements:** Studio Pro 10.12.6 or higher

### New Features

#### Dark Mode

The Teamcenter Extension now supports dark mode. It displays the same mode as Studio Pro. To see the new mode, change your Studio Pro settings (**Edit** > **Preferences** > **Work Environment**) to **Dark**.

#### Table Sorting

Tables in the Teamcenter Extension now support sorting. For example, when configuring an import mapping, the columns in the sidebar displaying the details of Teamcenter properties are now sortable. Click the column headers to sort the columns ascending and descending alphabetically, respectively.

### Improvements

* We changed the label **Name** to **Internal Name** in the property sidebar for added clarity.

### Fixes

* We fixed an issue where, after canceling the deletion of an integration, the integration was no longer visible until reloading the Teamcenter Extension.
* We fixed an issue with the Attach Dataset integration. The default property `TC_manifestation` was misspelled.

### Known Issues

* The Teamcenter Extension is not compatible with Studio Pro 10.13.0, 10.13.1, 10.14.0, and 10.15.0.
* Entities from add-on modules, or entities where at least one of their generalizations is from an add-on module, cannot be used in the object mapping.
* Teamcenter properties can have spaces in their name, but Mendix attributes cannot. Such properties cannot be used.
* When multiple developers are working with the extension simultaneously and commit their changes, duplication of integrations may occur.

## 3.1.0

**Release Date:** December 4, 2024

{{% button color="accent" href="https://marketplace.mendix.com/link/component/225544" text="Go to Marketplace" title="Download Teamcenter Extension from the Marketplace" %}}

**Requirements:** Studio Pro 10.12.6 or higher

### New Features

#### Attach Datasets to ItemRevision

We added the feature to generate a microflow to create and attach a dataset or specializations thereof with file document to an ItemRevision in Teamcenter and the corresponding domain model. The resulting microflow implements the Upload file, Create Relation and Get Properties actions from the TcConnector.

In addition, the extension generates (depending on configuration) microflows to:

* Get available Dataset types
* Get file types for a Dataset type

### Improvements

* We improved the validation of integrations where validations pass when deleting and then restoring microflows or entities.
* We added a dropdown with autocomplete functionality.
* We renamed the empty parameter entity for clarity.
* Dataset types are always fetched anew from Teamcenter, also when editing or duplicating an integration.
* We introduced support for table properties from Teamcenter.

### Fixes

* We fixed an issue with the positioning of the entities in the import mapping preview in the history tab.
* We fixed an issue when using the back button on the mouse.
* We fixed an issue where sometimes when editing or duplicating an integration to get Datasets for ItemRevisions, the dataset type was preselected when it should not have been.

### Known Issues

* The Teamcenter Extension is not compatible with Studio Pro 10.13.0, 10.13.1, 10.14.0, and 10.15.0.
* Entities from add-on modules, or entities where at least one of their generalizations is from an add-on module, cannot be used in the object mapping.
* Teamcenter properties can have spaces in their name, but Mendix attributes cannot. Such properties cannot be used.

## 3.0.0

**Release Date:** October 24, 2024

{{% button color="accent" href="https://marketplace.mendix.com/link/component/225544" text="Go to Marketplace" title="Download Teamcenter Extension from the Marketplace" %}}

**Requirements:** Studio Pro 10.12.6 or higher

### New Features

#### Search Datasets

We added the feature to generate a microflow to search for Datasets or specializations thereof in Teamcenter and the corresponding domain model. The resulting microflow implements the Saved Query Search action (Dataset...) from the TcConnector.

In addition, the extension generates microflows to:

* Get ImanFiles for a Dataset
* Retrieve files or images for a Dataset
* Get available Dataset types
* Get file types for a Dataset type

#### Get Datasets for ItemRevision

We added the feature to generate a microflow to get Datasets for an ItemRevision and the corresponding domain model. The resulting microflow implements the Expand GRM Relations for Primary action from the TcConnector.

In addition, the extension generates a microflow to retrieve files or images for a Dataset.

#### Navigation to Artifacts

We added the feature where you can navigate from the history tab to the (generated) entities and to the generated microflows.

### Breaking Changes

Teamcenter Extension 3.0.0 has been upgraded to work with:

* Studio Pro 10.12.6 (minimum version)
* TcConnector 2406.3.0 (minimum version)

For steps on how to upgrade from 2.0.0 to 3.0.0, see [Upgrading Teamcenter Extension](/appstore/industry/teamcenter-extension/upgrading-teamcenter-extension/).

In addition, there is a change to the way Teamcenter Extension integrations are stored on disk (the configurations of the integrations, not the generated microflows). We added upgrade logic, so existing integrations should still work.

### Improvements

* We improved the way the extension checks if editing or duplication of integrations is allowed.
* We added validations to the history tab to check for conflicts in association names and multiplicities.
* You can now leave the Teamcenter configuration name (`ConfigName` input parameter) empty. In that case, for the integrations, the active Teamcenter configuration is retrieved from the database. If multiple active Teamcenter configurations exist, an exception is thrown.
* We reorganized the menu of the extension and created more intuitive icons for the supported integrations.
* We improved the checks for the compatibility of the extension with the Studio Pro version and the TcConnector version. Also, the extension now works with minimum versions of its dependencies instead of exact versions.
* We improved the consistency of how exceptions are logged and communicated to the user.
* We added support for macOS. As macOS support for Studio Pro is still in beta, the same is true for the Teamcenter Extension.
* We added the path to the root Teamcenter object type in the object mapping dialog.
* We improved the text in the get structures configuration sidebar.

### Fixes

* We mitigated maximum path length issues for Mendix projects with long path lengths.
* We fixed an issue with the scrollbar for the list of integrations on the History tab.
* We fixed an issue where relations and references were not preselected when editing or duplicating an integration.
* We increased the consistency of the way error handling was modeled in the Toolkit microflows.
* We fixed an issue where an entity that was reused in the import mapping turned up multiple times in the generated BO mapping.
* We fixed a redundant warning when changing the object mapping without associated child mappings.
* We fixed an issue where the user could still interact with the extension tab after editing or duplicating an integration.
* We fixed an issue where it was not possible to change the object mapping in some of the Teamcenter integrations.

### Known Issues

* The Teamcenter Extension is not compatible with Studio Pro 10.13.0, 10.13.1, 10.14.0, and 10.15.0.
* In the object mapping dialog, entities from add-on modules, or entities where at least one of their generalizations is from an add-on module, are not visible and cannot be used in the object mapping.
* Teamcenter properties can have spaces in their name, but Mendix attributes cannot. This results in errors in the generated or updated domain model.
