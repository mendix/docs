---
title: "Teamcenter Extension Version 4 Release Notes"
linktitle: "4"
url: /releasenotes/marketplace/teamcenter-extension/4/
weight: 10
description: "Provides the release notes for version 4 of Teamcenter Extension."
---

## 4.2.1

**Release Date:** September 30, 2026

{{% button color="accent" href="https://marketplace.mendix.com/link/component/225544" text="Go to Marketplace" title="Download Teamcenter Extension from the Marketplace" %}}

**Requirements:** Studio Pro 10.24.8 or higher

### Fixes

* We fixed an issue where critical errors were logged when shutting down the application due to stale copied file documents.

### Known Issues

* Entities from add-on modules, or entities where at least one of their generalizations is from an add-on module, cannot be used in the object mapping.
* Teamcenter properties can have spaces in their name, but Mendix attributes cannot. Such properties cannot be used.

## 4.2.0

**Release Date:** February 16, 2026 (originally published October 2, 2025, and republished to include OSS license information)

{{% button color="accent" href="https://marketplace.mendix.com/link/component/225544" text="Go to Marketplace" title="Download Teamcenter Extension from the Marketplace" %}}

**Requirements:** Studio Pro 10.24.8 or higher

### New Features

#### Get Properties

* We added the feature to generate a microflow to get the properties for a Workspace object or specializations thereof and the corresponding domain model. The resulting microflow implements the Get Properties action from the TcConnector.

### Improvements

* We added the item revision ID as a query parameter for the Search Item Revisions journey.

### Changes

* We upgraded the Teamcenter Extension to Mendix 10.24.8.

### Fixes

* We fixed a bug where it was not possible to attach a dataset to an Item Revision.
* We updated the version checker to allow using the extension with Mendix 11.
* We added support for special characters in Teamcenter passwords.
* We corrected the link to the Teamcenter Extension Mendix documentation.

### Known Issues

* Entities from add-on modules, or entities where at least one of their generalizations is from an add-on module, cannot be used in the object mapping.
* Teamcenter properties can have spaces in their name, but Mendix attributes cannot. Such properties cannot be used.

## 4.1.1

**Release Date:** July 9, 2025

{{% button color="accent" href="https://marketplace.mendix.com/link/component/225544" text="Go to Marketplace" title="Download Teamcenter Extension from the Marketplace" %}}

**Requirements:** Studio Pro 10.24.0 or higher

### Changes

* We upgraded the Teamcenter Extension to Mendix 10.24.0.

### Known Issues

* The Teamcenter Extension is not compatible with Studio Pro 10.13.0, 10.13.1, 10.14.0, and 10.15.0.
* Entities from add-on modules, or entities where at least one of their generalizations is from an add-on module, cannot be used in the object mapping.
* Teamcenter properties can have spaces in their name, but Mendix attributes cannot. Such properties cannot be used.

## 4.1.0

**Release Date:** July 9, 2025

{{% button color="accent" href="https://marketplace.mendix.com/link/component/225544" text="Go to Marketplace" title="Download Teamcenter Extension from the Marketplace" %}}

**Requirements:** Studio Pro 10.12.6 or higher

### New Features

#### Teamcenter X SSO Support

We added Teamcenter X SSO support to the Teamcenter Extension. With this new feature, you can use the Teamcenter Extension with Teamcenter X instances.

### Improvements

* We updated the icon set used in the extension.
* We improved error handling in the Java actions of the Teamcenter Extension toolkit.

### Fixes

* We fixed a bug where no entities were created when performing an import mapping, clicking **Generate**, canceling the generation, and then clicking **Generate** and confirming.
* We fixed a bug where the domain model preview on the history tab would still show changes when you clicked **Edit** to edit an integration, made changes, and pressed back to cancel the changes.
* We fixed a bug where the user was redirected to the main tab instead of the history tab after deleting an integration.
* We fixed a bug where tooltips for the checkboxes in the import mapping sidebar were no longer visible.
* We fixed a bug where the indeterminate state of a select-all checkbox was no longer displayed correctly.
* We fixed a React key-related issue in the frontend (history details).
* We fixed a bug where pressing <kbd>Enter</kbd> while logging out resulted in an incorrect connection status (connected instead of disconnected).
* We fixed an issue where many Studio Pro log messages were created when checking the connection status when not connected.
* We fixed a bug where the structure settings sidebar was not opened by default when starting a Get Structures integration.
* We fixed an issue where canceling a background job would sometimes show a message to the user.

### Known Issues

* The Teamcenter Extension is not compatible with Studio Pro 10.13.0, 10.13.1, 10.14.0, and 10.15.0.
* Entities from add-on modules, or entities where at least one of their generalizations is from an add-on module, cannot be used in the object mapping.
* Teamcenter properties can have spaces in their name, but Mendix attributes cannot. Such properties cannot be used.

## 4.0.1

**Release Date:** April 9, 2025

{{% button color="accent" href="https://marketplace.mendix.com/link/component/225544" text="Go to Marketplace" title="Download Teamcenter Extension from the Marketplace" %}}

**Requirements:** Studio Pro 10.21.0 or higher

### Changes

* We upgraded the Teamcenter Extension to Mendix 10.21.0.

### Known Issues

* The Teamcenter Extension is not compatible with Studio Pro 10.13.0, 10.13.1, 10.14.0, and 10.15.0.
* Entities from add-on modules, or entities where at least one of their generalizations is from an add-on module, cannot be used in the object mapping.
* Teamcenter properties can have spaces in their name, but Mendix attributes cannot. Such properties cannot be used.

## 4.0.0

**Release Date:** April 9, 2025

{{% button color="accent" href="https://marketplace.mendix.com/link/component/225544" text="Go to Marketplace" title="Download Teamcenter Extension from the Marketplace" %}}

**Requirements:** Studio Pro 10.12.6 or higher

### New Features

#### SSO Support

We added SSO support to the Teamcenter Extension. With this new feature, you can use the Teamcenter Extension with Teamcenter instances that use SSO sign-in instead of credentials-based sign-in.

### Improvements

* We changed the sign-in flow for credentials-based sign-in. Instead of storing the credentials on the Teamcenter configuration, a sign-in dialog now prompts the user to sign in when necessary. This aligns credentials-based sign-in with SSO sign-in and prevents sharing credentials among developers through versioning.
* We improved the way the communication between the React frontend and the C# backend was handled.
* We improved how cookies are handled by the Teamcenter Extension.
* We improved the error message when trying to navigate to a microflow that does not exist from the history tab.

### Fixes

* We fixed a bug where it was not possible to create an integration to revise a specialization of ItemRevision.
* We fixed an update issue with the dropdown to select the target module on the settings page.
* We fixed an issue where the Teamcenter configuration was sometimes restored when manually deleting the configuration from disk.
* We fixed an issue where canceling the retrieval of file types for Dataset types allowed creation of integrations where an incorrect combination of file type and dataset type was used (attach dataset to item revision integration).
* We fixed a UI bug where the Teamcenter object tree in the object mapping dialog was cut off in case of long object names.
* We fixed an issue where the left-most part of the object row in the Teamcenter object tree in the object mapping dialog was not clickable.
* We fixed the sorting of the default relations in the configuration sidebar for the get dataset for item revision integration.
* We fixed the validation message for missing entities so that it shows entities only once when used multiple times in an import mapping.
* We fixed an issue with the error boundary in the UI.
* We aligned the naming of the integrations on the import mapping page with the tiles in the menu.
* We fixed an issue where canceling the generation of microflows and domain model and then still generating them resulted in duplication of the integration on the history page.

### Known Issues

* The Teamcenter Extension is not compatible with Studio Pro 10.13.0, 10.13.1, 10.14.0, and 10.15.0.
* Entities from add-on modules, or entities where at least one of their generalizations is from an add-on module, cannot be used in the object mapping.
* Teamcenter properties can have spaces in their name, but Mendix attributes cannot. Such properties cannot be used.
