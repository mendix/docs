---
title: "Upgrading from Teamcenter Connector 2512.1.x to 2606.1.x"
url: /appstore/industry/teamcenter-connector/upgrading-to-unified-teamcenter-connector/
weight: 20
description: "Describes how to upgrade an app from Teamcenter Connector 2512.1.x and Teamcenter Extension 4.x to Teamcenter Connector 2606.1.x, including the upgrade scenarios, breaking changes, deprecated elements, and behavior changes."
aliases:
    - /appstore/industry/teamcenter-connector/migrating-to-unified-teamcenter-connector/
---

## Introduction

This document describes how to upgrade an app from Teamcenter Connector 2512.1.x to Teamcenter Connector 2606.1.x. Version 2606 introduces major changes and improvements, some of them breaking.

One of the main changes is that Teamcenter Connector 2606 combines the Teamcenter Connector and the Teamcenter Extension, which was previously available through a separate Mendix Marketplace module.

The changes fall into three categories:

* Changes to the `TcConnector` module. These include improved security, error handling, and deprecations.
* Merging of the `TeamcenterToolkit` domain model, microflows, and Java actions, which were previously part of the Teamcenter Extension, into the `TcConnector` module.
* Introduction of the Teamcenter service document, a new Studio Pro document that you use to create, manage, and organize your Teamcenter integrations.

The upgrade to 2606 involves some breaking changes, but they are outweighed by the benefits:

* Unified module
* Modern extension framework
* Improved security
* Better error handling

Teamcenter Connector 2606.1.x requires Studio Pro 11, so you upgrade your app in two stages: first to Studio Pro 11, then to the new connector.

All changes in this document come from the 2606 release line. Use the latest 2606.1.x patch. Where a change depends on the patch, this document says so.

For the changes per version, refer to the [Teamcenter Connector Release Notes](/releasenotes/marketplace/teamcenter-connector/).

## Upgrade Scenarios {#upgrade-scenarios}

There are three upgrade scenarios:

* Upgrade the Teamcenter Connector from 2512.1.x to 2606.1.x – read the [Pre-Upgrade Checklist](#pre-upgrade-checklist) and follow the steps in [Upgrading Your App](#upgrade-stages).
* Upgrade the Teamcenter Connector from 2512.1.x to 2606.1.x and keep the original integrations (Teamcenter Extension) – read the [Pre-Upgrade Checklist](#pre-upgrade-checklist) and follow the steps in [Upgrading Your App](#upgrade-stages) and [Teamcenter Toolkit Migration Process](#teamcenter-toolkit-migration-process).
* Upgrade the Teamcenter Connector from 2512.1.x to 2606.1.x and migrate the original integrations to the new Teamcenter service document – read the [Pre-Upgrade Checklist](#pre-upgrade-checklist) and follow the steps in [Upgrading Your App](#upgrade-stages) and [Migrating to a Teamcenter Service Document](#migrate-to-teamcenter-service-document).

## Pre-Upgrade Checklist {#pre-upgrade-checklist}

Check these items before you start:

* Check the Teamcenter version. Teamcenter Connector 2606.1.x does not officially support every Teamcenter version that version 2512.1.x supports, such as Teamcenter 2406. Before you upgrade the connector, upgrade Teamcenter to a version that the [Compatibility Matrix](/appstore/industry/teamcenter-connector/compatibility-matrix/) lists for both connector versions.
* Start from Teamcenter Connector 2512.1.x. If your app uses an older 2512 patch, first update it to the latest 2512.1.x patch. Mendix recommends this approach, because this document describes the changes from the latest 2512.1.x patch. If your app still uses version 2506 or older, first follow the steps in [Upgrading Teamcenter Connector 2506.0.x to 2512.1.x](/appstore/industry/teamcenter-connector/upgrade-teamcenter-connector-2506-to-2512/).
* Make a backup. Commit all changes to version control, or create a full backup of your app. This gives you a safety net in case you need to roll back.
* Have one developer do the upgrade. If several developers upgrade at the same time, the app gets duplicate artifacts. Coordinate with your team, and have the other developers pull the result from version control.
* Check whether you changed the `TcConnector` module itself, including the `CUSTOM_UserProvisioning` microflow. The import of the new version overwrites these changes. Write down each change so that you can redo it in your own module after the upgrade.
* Check whether your app has its own operation mapping files in the *resources/OperationMapping* folder. You move them in step 2 of [Teamcenter Connector Upgrade Process](#teamcenter-connector-upgrade-process).
* If you use the Teamcenter Extension, choose one of the [upgrade scenarios](#upgrade-scenarios) for your integrations.

## Upgrading Your App {#upgrade-stages}

The upgrade of your app has two stages. Do them in this order:

1. Upgrade the app from Studio Pro 10 to Studio Pro 11, with Teamcenter Connector 2512.1.x.
2. Upgrade the Teamcenter Connector to 2606.1.x.

Teamcenter Connector 2512.1.x is also compatible with Studio Pro 11. During development and testing, you can do the two stages separately.

### Upgrading from Studio Pro 10 to 11 {#upgrade-mendix-11}

This is stage 1. Upgrade your app to Studio Pro 11.12.4 or above. Follow the steps in [Upgrading from Mendix Studio Pro 10 to 11](/refguide/upgrading-from-10-to-11/).

During this stage, update the Marketplace modules of your app to the versions that support Studio Pro 11. This includes [Community Commons](https://marketplace.mendix.com/link/component/170) and [Encryption](https://marketplace.mendix.com/link/component/1011), which Teamcenter Connector 2606.1.x uses. Keep the `Encryption.EncryptionKey` constant set in each environment. The connector uses it to store SSO secrets and tokens.

### Teamcenter Connector Upgrade Process {#teamcenter-connector-upgrade-process}

This is stage 2. Start from the app on Studio Pro 11. Then follow these steps:

1. Prepare your environment.

    1. Open your app in Studio Pro 11.12.4 or above.
    1. Make sure that all changes are committed, if you use version control, or backed up.

2. Move your own operation mapping files (only if your app has them).    
    Teamcenter Connector 2606.1.x looks for an operation mapping file in the *resources/TcConnector/OperationMapping* folder. If the file is not there, it looks in the *resources* folder. Version 2512.1.x looked in the *resources/OperationMapping* folder.    
    Move each of your own operation mapping files from *resources/OperationMapping* to *resources/TcConnector/OperationMapping*, with the same relative path. For example, move *resources/OperationMapping/Custom/myOperation.json* to *resources/TcConnector/OperationMapping/Custom/myOperation.json*. Do this before step 3, because step 3 deletes the *OperationMapping* folder.

3. Remove the resource files.    
    In your *resources* folder, remove the *OperationMapping*, *TeamcenterCommon*, and *TeamcenterConnector* folders. The contents of these folders are now in the *TcConnector* folder.

4. Import Teamcenter Connector 2606.1.x.    
    Download the latest 2606.1.x version of the [Teamcenter Connector](https://marketplace.mendix.com/link/component/111627). This now also contains the new version of the extension. When the **Import Module** dialog box opens, follow these steps:

    1. Select **Replace existing module**.
    2. In **Module to replace**, select the `TcConnector` module.
    3. Click **Import**.

    For details, refer to [Using Marketplace Content](/appstore/use-content/#install).

    {{% alert color="info" %}}The Teamcenter Extension is no longer in the **Extensions** menu. Instead, it is available as a new service document, similar to a microflow. To find it, right-click a module in your app, select **Add other**, and then select **Teamcenter service**.{{% /alert %}}

5. Resolve the breaking changes.    
    Studio Pro now shows errors where your app uses elements that were removed or changed. Resolve them as follows:

    * For the deprecated microflows, Java actions, and entities, refer to [Deprecated Microflows and Their Replacements](#deprecated-microflows-and-their-replacements), [Deprecated Java Actions and Their Replacements](#deprecated-java-actions-and-their-replacements), and [Deprecated Entities](#deprecated-entities).
    * Deprecated microflows and Java actions are available in the **Internal** > **Deprecated** folder of the `TcConnector` module. The connector no longer uses them, but you can include them and move them to your own module if required.
    * Several Java actions moved to the internal folder. Call the public microflows that replace them. For the list, refer to [Java Actions Moved to the Internal Folder](#internal-java-actions).
    * The `Login` Java action no longer returns a Boolean value. It now throws an exception whenever it is unsuccessful. Use the `Login` microflow, and add an error handler.
    * Microflows that use the `TcSession` entity are deprecated. Do not use the `TcSession` entity in your code. If you want to know whether someone is signed in, use `RULE_TeamcenterConfiguration_IsLoggedIn` instead. This rule now takes the configuration name as its parameter.
    * If you keep the `TeamcenterToolkit` module, change all `FileType` references to `NamedReference`. For details, refer to [Teamcenter Toolkit Migration Process](#teamcenter-toolkit-migration-process).
    * For the other changes, refer to [Breaking Changes](#breaking-changes).

6. Update the security settings.

    1. Click **Update security** in the domain model of the implementing module. This synchronizes the changes that come from the `TcConnector` module.
    1. Make sure that all attributes on persistable entities have read rights. The **Administrator** module role now only has access to the `TeamcenterConfiguration` entity, so assign the **User** module role to the user roles that need entity access.
    1. No module role has create or delete rights on the connector entities anymore. Replace buttons on your pages that create or delete connector objects with microflows.

7. Check the environment constants.    
    Set `TcConnector.Version` to the installed connector version in each environment. The connector sends this value to Teamcenter as its client version. The other constants of the connector, including `SSO_ContextURLPath` and `CONST_Deeplink_Url_Prefix`, did not change.

    {{% alert color="warning" %}}Environments where the app is already deployed keep their current constant values. A new default value in the module does not overwrite them. For Mendix Cloud, refer to the [Constants](/developerportal/deploy/environments-details/#constants) section in *Environment Details*.{{% /alert %}}

8. Check the user provisioning (only if you use Teamcenter SSO or Teamcenter X SSO).    
    After the SSO sign-in, the connector calls the `CUSTOM_UserProvisioning` microflow to decide which Mendix user gets the Teamcenter session. In version 2606.1.x, `CUSTOM_UserProvisioning` calls `EXAMPLE_UserProvisioningAnonymous` by default. This example is for a sign-in from the sign-in page. It creates or reuses a Mendix user. A user who is already signed in to the app gets an error. Which default your app had before depends on the version that you upgrade from:

    * Version 2512.1.4 also calls `EXAMPLE_UserProvisioningAnonymous` by default.
    * Version 2512.1.3 and older call `EXAMPLE_UserProvisioningNamed` by default. This example links the Teamcenter session to the Mendix user who started the sign-in.

    If your users sign in to the app first and then start the SSO sign-in, change `CUSTOM_UserProvisioning` to call `EXAMPLE_UserProvisioningNamed` or your own logic. Keep your logic in a microflow in your own module, and only call it from `CUSTOM_UserProvisioning`. Each import of the connector overwrites `CUSTOM_UserProvisioning`, so add the call again after each upgrade. For details, refer to [User Provisioning for SSO](/appstore/industry/teamcenter-connector/configuring-connection-2512/#user-provisioning-for-sso).

9. (Optional) Enable the React client.    
    Teamcenter Connector 2606.1.x is compatible with the React client. The Dojo client is deprecated and will be removed in Studio Pro 12, so the React client prepares your app for later Studio Pro upgrades.    
    Widgets that are based on Dojo do not work in the React client. Before you enable the React client, replace these widgets with newer versions or with React-based alternatives. To enable the React client, follow these steps:

    1. In your **App Settings**, go to the **Runtime** tab.
    2. Select **Yes** next to **Use React client**.

    For details, refer to [React Client](/refguide/mendix-client/react/).

10. Test the app.    
    Test the sign-in for each authentication method that you use, and each Teamcenter operation that your app calls. Review the [Behavior Changes](#behavior-changes), because some actions behave differently at runtime.

### Teamcenter Toolkit Migration Process {#teamcenter-toolkit-migration-process}

You can keep the original integrations by using both the `TeamcenterToolkit` module and the `TcConnector` module of version 2606. Because the `TeamcenterToolkit` module is merged into the `TcConnector` module, you must fix some minor errors in the model. These mainly involve the `BOMLine` entity. In the Teamcenter Extension, `TeamcenterToolkit.BOMLine` is a specialization of `TcConnector.BOMLine` that adds the `BOMLine_BOMLine_Children` and `BOMLine_BOMLine_Parent` self-associations. In version 2606, `TcConnector.BOMLine` has these associations itself. Follow these steps:

1. In the `TeamcenterToolkit` module, remove the `BOMLine` entity and start using the `BOMLine` entity in the `TcConnector` module.    
    An easy way to migrate a large number of references is to follow this process:

    1. Rename the `BOMLine` item in `TeamcenterToolkit` to `BOMLine2`.
    2. Move `BOMLine2` to the `TcConnector` module.
    3. Remove `BOMLine2`.
    4. Rename the `BOMLine` item in the `TcConnector` module to `BOMLine2`, then back to `BOMLine`.
    5. Repeat the process for associations.

2. Map the old `TeamcenterToolkit.BOMLine` BO mappings to `TcConnector.BOMLine`. Follow these steps:

    1. Press <kbd>Ctrl</kbd> + <kbd>F</kbd> (or <kbd>Command</kbd> + <kbd>F</kbd> on a Mac) to search for `TeamcenterToolkit.BOMLine`. This shows whether any BO mappings still reference the `TeamcenterToolkit` module.
    2. Replace any remaining references with `TcConnector.BOMLine`.

3. Change the `FileType` references to `NamedReference`.    
    In version 2606, the `AttachDataset_Validate`, `AttachDataset_ValidateInput`, `CreateUploadDataset`, and `CreateUploadDataset_ValidateInput` microflows have a `NamedReference` parameter instead of a `FileType` parameter. `GetFileTypesForDatasetType` is now called `GetNamedReferencesForDatasetType`. Update the calls in your microflows.

4. Verify that everything still works correctly.

The following Toolkit elements do not exist in the `TcConnector` module of version 2606. If your app uses them, keep the `TeamcenterToolkit` module, or regenerate the integration in a Teamcenter service document:

* The `BomWindowPropFlagMap_Create`, `ItemRevisionCompoundCreateInput_SetBoName`, and `ModelObject_AddToExistingOrNewList` microflows.
* The `JA_CopyModelObjectToNewCreateInput` and `JA_CreateDatasetSpecialization` Java actions.

The pre-configured `CreateBOMWindow_` microflows of the `TeamcenterToolkit` module (for example, `CreateBOMWindow_RevisionRule_VariantRule`) do not work with version 2606, even if you keep the `TeamcenterToolkit` module. They call the `CreateBOMWindows2` Java action, which is excluded in version 2606. They also use the `CreateBomWindowInput` entity, which is now called `_CreateBomWindowInput`. The microflows that the **Get Structure** integration of Teamcenter Extension 4.x generated call the pre-configured microflows, so they do not work either. Change these microflows to use `CreateBOMWindow` or `CreateBOMWindow_ByConfigurationContext`, or regenerate the integration in a Teamcenter service document.

### Migrating to a Teamcenter Service Document {#migrate-to-teamcenter-service-document}

1. Create a Teamcenter service document.

    1. In the module where your Teamcenter integrations are stored, right-click and select **Add other**, then select **Teamcenter service**.
    2. Give it a name.

2. Reconfigure your connection.

    1. Open the Teamcenter service document and go to the **Settings** tab.
    2. Enter your Teamcenter URL and authentication settings.
    3. Click **Sign In** and sign in to Teamcenter.

3. Recreate your integrations.    
    Your existing domain model entities and microflows are still in your app. However, you need to regenerate them by using the new Teamcenter service document to take advantage of the improvements and ensure compatibility with the new connector. To do that, follow these steps:

    1. In the Teamcenter service, click **+Add integration** and select a journey that matches each of your existing integrations.
    2. Configure the integration the same way as before. The journey types and options are the same.
    3. Click **Generate** to save and generate the integration.
    4. Replace the old microflows with the newly generated microflows.
    5. (Optional) Use the **Duplicate** feature on the **Integrations** tab to create variations of an integration without reconfiguring them from scratch.

4. Remove the `TeamcenterToolkit` module from your app.

    1. Before you remove the `TeamcenterToolkit` module, commit your work.
    2. Make sure that the `TeamcenterToolkit` module is not used anymore: right-click the `TeamcenterToolkit` module and select **Find usages of this module**.
    3. Remove the `TeamcenterToolkit` module.

        {{% alert color="info" %}}If there are still many resources pointing to the `TeamcenterToolkit` module, you can rename `TeamcenterToolkit` to `TcConnector2`, remove `TcConnector2`, and rename `TcConnector` to `TcConnector2` and back to `TcConnector`. This trick connects the old resources in the `TeamcenterToolkit` module to the new ones in the `TcConnector` module.{{% /alert %}}

    4. Because the `TeamcenterToolkit` module is merged with the `TcConnector` module, all references to the `TeamcenterToolkit` module now point to the `TcConnector` module. Use <kbd>Ctrl</kbd> + <kbd>F</kbd> to search for `TeamcenterToolkit.`, and identify any remaining BO mappings that reference the `TeamcenterToolkit` module. If there are any, replace them with `TcConnector`.
    5. When all the journeys are migrated, you can remove the *TeamcenterExtension* folder from the *resources* folder of your app on disk.
    6. Remove the `TeamcenterExtension` module under **Add-ons**. This is the older Teamcenter Extension, which you no longer need because you use the Teamcenter service document.

5. Test thoroughly.

    1. Run each generated microflow against your Teamcenter instance.
    2. Verify that search, create, update, and retrieval operations work as expected.
    3. Test error handling by triggering error conditions (for example, invalid search criteria).
    4. If you have automated tests, run them to ensure that the integration behavior is correct.

## Breaking Changes {#breaking-changes}

The following table lists the changes that can break an app built on version 2512.1.x, and the action required for each one. If a change applies only from a specific patch, the **Change** column says so.

{{< expandable-table title="Breaking Changes" >}}

| Area | Change | Action required |
| --- | --- | --- |
| Platform | Teamcenter Connector 2606.1.x requires Studio Pro 11.12.4 or above. | Upgrade the app to Studio Pro 11 first (stage 1). Refer to [Upgrading from Studio Pro 10 to 11](#upgrade-mendix-11). |
| `TeamcenterToolkit` module | The module was merged into `TcConnector`. The module no longer exists. | Update all references from `TeamcenterToolkit.*` to `TcConnector.*`. |
| Operation mappings | The connector looks for operation mapping files in *resources/TcConnector/OperationMapping* instead of *resources/OperationMapping*. | Move your own operation mapping files, as described in step 2 of [Teamcenter Connector Upgrade Process](#teamcenter-connector-upgrade-process). |
| Entity security | The `Create` and `Delete` rights were removed from all entities. | Remove any UI or microflow logic that relied on client-side `Create`/`Delete`. Use microflows instead. |
| Admin role | The **Administrator** module role no longer has entity access, except for the `TeamcenterConfiguration` entity. | Assign the **User** module role where needed. |
| Input parameter `ConfigName` renamed to `ConfigurationName` | In generated microflows, the input parameter is now called `ConfigurationName`, and it is optional. | Set the `ConfigurationName` or leave it empty. |
| `FileType` / **File Type** | This was renamed to `NamedReference` / **Named Reference** in the microflows that come from the `TeamcenterToolkit` module. | Update all references in microflows and mappings. |
| `CreateBOMWindow_Generic` | This was moved to `TcConnector`, and was updated to use `CreateOrReConfigureBOMWindows`. The pre-configured variants were removed. The variants in the `TeamcenterToolkit` module and the microflows that the **Get Structure** integration generated do not work with version 2606, even if you keep the `TeamcenterToolkit` module. Since version 2606.1.0, `CreateBOMWindow_Generic` is internal and no longer in the toolbox. | Regenerate BOM microflows with the Teamcenter service document, or update them manually to use `CreateBOMWindow` or `CreateBOMWindow_ByConfigurationContext`. For details, refer to [Teamcenter Toolkit Migration Process](#teamcenter-toolkit-migration-process). |
| `Login` and `LoginSSO` Java actions | They no longer return a Boolean value. They throw an exception on failure. They moved to the internal folder. `LoginSSO` no longer has the `TcSession` parameter. | Use the `Login` microflow. Remove the Boolean result handling, and add an error handler. |
| `Logout` Java action | It moved to the internal folder. In version 2512.1.x, it threw an exception when the logout failed, and the Mendix user stayed signed in to Teamcenter. In version 2606, it returns `false` when the logout call to Teamcenter fails, and it does not throw an exception. The Mendix user is signed out of Teamcenter in both cases. As a result, error handlers on `Logout` no longer run. | Use the `Logout` microflow. If your app handles a failed logout in an error handler, check the returned Boolean value instead. |
| Java actions | Several Java actions moved to the internal folder and are no longer in the toolbox. | Use the public microflows that replace them. Refer to [Java Actions Moved to the Internal Folder](#internal-java-actions). |
| Error messages | The connector no longer shows in-app messages. It throws exceptions instead. | Make sure that the calling microflows have error handlers. |
| `RULE_TeamcenterConfiguration_IsLoggedIn` | The rule now takes the configuration name (`ConfigurationName`, a String) instead of a `TeamcenterConfiguration` object. Since version 2606.0.1, the parameter is required. | Update every call of the rule. |
| `Credentials` entity | The `LastError` attribute was removed. The `descrimator` attribute is now called `discriminator`. | Remove `LastError` from your sign-in pages and microflows. Show the error from your error handler instead. |
| `GetAllTasks` | Since version 2606.1.0, the `GetAllTasks` Java action takes an `EPMJob` object as input. The `GetAllTasksInput` entity and the `process` association were removed. The Java action moved to the internal folder. | Use the `GetAllTasks` microflow or `EPMJob_GetAllTasks` with the `EPMJob` object. |
| `CreateWorkflow` | Since version 2606.1.0, the `workflowRootTask` association was removed, and the `CreateWorkflow` Java action moved to the internal folder. | Use the `workflowTask` association. Use the `CreateWorkflow` microflow or `ItemRevision_SubmitToWorkflow`. |

{{< /expandable-table >}}

### Security Changes

The following table lists the changes to the security of the connector, and the action required for each one.

{{< expandable-table title="Security Changes" >}}

| Area | Change | Action required |
| --- | --- | --- |
| Entity access | All access rules of the connector entities lost the create and delete rights. The **Administrator** module role only has access to the `TeamcenterConfiguration` entity. | Click **Update security**. Assign the **User** module role to the user roles that use Teamcenter data. |
| `GetBlankCredential`, `Login`, `Logout` (microflows) | Only the **User** module role can run them. | Assign the **User** module role to the user roles that sign in to Teamcenter. |
| `TcConnector.TCSSO` (published REST service) | The service has a new anonymous resource, `/rest/tcsso/v1/validate-session`. It returns whether the current session is signed in to Teamcenter. | Include this path in your security review. |

{{< /expandable-table >}}

## Data Migration {#data-migration}

No data migration is needed. The persistable entities of the connector keep their attributes, so the stored Teamcenter configurations, sessions, and tokens keep their values. The only change to the persisted data is the new `Discriminator` attribute of the `SSOCallbackHelper` entity, which the connector uses during the SSO sign-in. The entities of the `TeamcenterToolkit` module and the deprecated entities are non-persistable.

Some attributes of non-persistable entities have a new length, which matches the Teamcenter default. The following table lists the maximum string length of each affected attribute in version 2512.1.x and in version 2606.1.x:

{{< expandable-table title="Attribute Length Changes" >}}

| Entity | Attribute | Length in 2512.1.x | Length in 2606.1.x |
| --- | --- | --- | --- |
| `BOMLine` | `bl_plmxml_abs_xform` | 1000 | 300 |
| `BOMLine` | `bl_quantity` | 200 | 24 |
| `BOMLine` | `bl_rev_object_name` | 200 | 128 |
| `ReviseItemRevision` | `item_revision_id` | 200 | 32 |
| `User` | `userid` | 200 | 32 |
| `WorkspaceObject` | `checked_out` | 200 | 32 |
| `EPMTask` | `job_name` | 200 | 128 |
| `PerformActionInput` | `comments` | 200 | 4000 |

{{< /expandable-table >}}

## Behavior Changes {#behavior-changes}

These changes do not cause errors in Studio Pro, but they change how the app behaves at runtime:

{{< expandable-table title="Behavior Changes" >}}

| Area | Change | Action required |
| --- | --- | --- |
| Configuration name | When you leave the configuration name empty, the connector uses the single active Teamcenter configuration. If there is no active configuration or more than one, the connector throws an exception, as in version 2512.1.x. Only the error message changed. The connector also throws an exception when no configuration has the name that you pass. | If your logic checks the text of these error messages, update it. If more than one configuration is active, pass the configuration name. |
| `CreateWorkflow` | Since version 2606.1.0, the connector checks the input more strictly. The process template, process name, and workflow owner must be set, and the number of attachments must match the number of relation types. | Set these values before the call. |
| SSO user provisioning | The default of `CUSTOM_UserProvisioning` depends on the version. Version 2606.1.x calls `EXAMPLE_UserProvisioningAnonymous`. Version 2512.1.3 and older called `EXAMPLE_UserProvisioningNamed`. | Check the user provisioning, as described in step 8 of [Teamcenter Connector Upgrade Process](#teamcenter-connector-upgrade-process). |
| Property policies | Since version 2606.1.0, the connector has associations for the Teamcenter properties `Fnd0EPMSignoff`, `root_reference_attachments`, `signoff_profiles`, and `user_all_signoffs`. If your app has its own associations for these properties, the same mechanism as in [Related Objects Returned Without Properties](#empty-bvr-properties) can apply. | Retest the integrations that use these properties. |

{{< /expandable-table >}}

## Deprecated Microflows and Their Replacements {#deprecated-microflows-and-their-replacements}

These microflows still exist in the **Internal** > **Deprecated** folder, but do not use them. Replace them with the recommended alternatives:

{{< expandable-table title="Deprecated Microflows and Their Replacements" >}}

| Deprecated | Replacement |
| --- | --- |
| `AreMultipleTcConfigActive` | No replacement |
| `CloseBOMWindow`| `BOMWindow_Close` |
| `DownloadFile` | `DownloadFile` / `DownloadImage` Java action |
| `ExecuteLogin` | `Login` microflow |
| `ExecuteLogout` | `Logout` microflow |
| `HandleActiveConfigErrors` | No replacement |
| `HandleServiceErrors` | No replacement |
| `RetrieveConfigNameFromSingleActiveConfiguration` | Use `empty` for the `configurationName` parameter in Java actions. Java actions now handle the active configuration in the Java code. |
| `RetrieveHttpHeaderList` | No replacement |
| `RetrieveTcSessionBasedOnConfigName` | No replacement. Do not use `TcSession` manually. The `TcConnector` module handles it automatically. |
| `RetrieveTeamcenterConifgurationByName` | Use `empty` for the `configurationName` parameter in Java actions. Java actions now handle the active configuration in the Java code. |
| `RetrieveTeamcenterConifgurationFromTcSession` | No replacement. Do not use `TcSession` manually. The `TcConnector` module handles it automatically. |
| `ShowPartialErrors` | No replacement |
| `UpdateSession` | No replacement |

{{< /expandable-table >}}

## Deprecated Java Actions and Their Replacements {#deprecated-java-actions-and-their-replacements}

These Java actions still exist in the **Internal** > **Deprecated** folder, but do not use them. Replace them with the recommended alternatives:

{{< expandable-table title="Deprecated Java Actions and Their Replacements" >}}

| Java Action | Replacement |
| --- | --- |
| `PerformAction` | `PerformAction3` microflow |
| `GetWorkflowTemplates` | `GetWorkflowTemplates` microflow |
| `CreateBOMWindows` | `CreateOrReConfigureBOMWindows` |
| `CreateBOMWindows2` | `CreateOrReConfigureBOMWindows` |
| `WhereUsed` | `WhereUsed2` |
| `ExpandPSOneLevel` | `ExpandPSOneLevel2` |
| `GetTcSessionInfo` | `GetTcSessionInformation` microflow |
| `GetItemFromId` | `GetItemAndRelatedObjects` |
| `RetrieveCookie` | No replacement |
| `FindUsersTasks` (since version 2606.1.0) | `TaskInboxList_GetSubscribedForCurrentTeamcenterUser`, `TaskInbox_RetrieveTasksToPerform`, or `TaskInbox_RetrieveTasksToTrack` microflow |

{{< /expandable-table >}}

The `PerformAction3`, `GetWorkflowTemplates2`, and `GetTcSessionInformation` Java actions moved to the internal folder. Use the microflows in the table instead.

## Java Actions Moved to the Internal Folder {#internal-java-actions}

The following Java actions moved to the internal folder and are no longer in the toolbox. Each one has a public microflow in the **Published** > **Operations** folder. The toolbox lists these microflows in the **Teamcenter Connector - Operations** category. Call the microflow instead of the Java action:

{{< expandable-table title="Java Actions Moved to the Internal Folder" >}}

| Java action | Microflow to use |
| --- | --- |
| `CloseBOMWindows` | `BOMWindow_Close` |
| `CreateWorkflow` | `CreateWorkflow` |
| `GetAllTasks` | `GetAllTasks` |
| `GetAvailableDatasetTypes` | `GetAvailableDatasetTypes` |
| `GetFileTypesForDatasetType` | `GetNamedReferencesForDatasetType` |
| `GetImanFiles` | `GetImanFilesForDataset` |
| `GetProperties` | `GetPropertiesForModelObjectList` |
| `GetRevisionRules` | `GetRevisionRules` |
| `GetTcSessionInformation` | `GetTcSessionInformation` |
| `GetVariantRule` | `GetVariantRules` |
| `GetWorkflowTemplates2` | `GetWorkflowTemplates` |
| `Login` | `Login` |
| `Logout` | `Logout` |
| `PerformAction3` | `PerformAction3` |
| `PerformGeneralQuerySearchAW` | `PerformGeneralSearch` |
| `SetProperties` | `UpdateObject` |
| `UploadFiles` | `CreateUploadDataset` |

{{< /expandable-table >}}

The `LoginSSO` Java action also moved to the internal folder. The connector calls it during the SSO sign-in. It has no public microflow.

## Deprecated Entities {#deprecated-entities}

The following entities and association are deprecated. Their names start with an underscore:

* `_CreateBomWindowInput`
* `_CreateBomWindowInput_CreateBomWindowResponse`
* `_CreateBomWindowResponse`
* `_ExpandPSOneLevelResponse`
* `_GetItemFromIdInput`
* `_GetItemFromIdResponse`
* `_GetWorkflowTemplatesInput`
* `_ItemRevisionOutput`
* `_RevisionIDs`
* `_SessionUser`
* `_TcServerInfo`
* `_WhereUsedInput`
* `_WhereUsedResponseInfo`

The deprecated Java actions use these entities. The `FileDownloadType` enumeration is deprecated too.

Since version 2606.1.0, the `task` association is deprecated. When you use `PerformAction3`, use the `actionableObject` association of `PerformActionInput` to add your task object.

## Automatically Migrated Items

The following items are automatically migrated and do not need to be rebuilt:

* Domain model – Entities and associations generated by the previous Teamcenter Extension remain in your module. They are part of your app, so they do not disappear during the migration.
* Microflows – Generated microflows remain in your app. Only those affected by specific breaking changes, such as input entity naming or Toolkit module references, need to be regenerated or updated.

## New Elements

Version 2606 adds microflows for Teamcenter workflows, signoffs, and task inboxes in the toolbox category **Teamcenter Connector - Implementations**. For details, refer to [Teamcenter Workflow Integration](/appstore/industry/teamcenter-connector/unified-teamcenter-connector-workflow-integration/).

The `Login` and `LoginSSO` Java actions and the `/rest/tcsso/v1/login` resource have an optional session discriminator. With it, a Mendix app that is embedded in Teamcenter Active Workspace can reuse the Teamcenter session of Active Workspace. When you leave it empty, the sign-in works as before.

## Known Issues {#known-issues}

### Related Objects Returned Without Properties {#empty-bvr-properties}

This issue also occurs in version 2512.1.x.

`GetProperties` can return related objects without properties, and without an error, when both of these conditions are true:

* Your app has its own association for a Teamcenter property for which the connector also has an association: `structure_revisions`, `bl_revision`, `top_line`, or `revision_rule`.
* The business object mapping maps the Teamcenter type to an entity of your app that is a specialization of `TcConnector.ModelObject`, and not of the matching connector entity (for example, `TcConnector.PSBOMViewRevision`).

The connector then requests the same property twice from Teamcenter, and the request without properties takes precedence. The Teamcenter response contains the related object with an empty `props` object. This is confirmed for `structure_revisions` with BOM view revisions. The other three properties use the same mechanism.

Use one of these workarounds:

* Change your entity so that it is a specialization of the matching connector entity, for example `TcConnector.PSBOMViewRevision`.
* Call `GetProperties` again, with only the related objects as input.

### English Locale with SSO {#english-locale}

This issue also occurs in version 2512.1.x.

With Teamcenter SSO and Teamcenter X SSO, the Teamcenter session always uses the `en_US` locale. A sign-in with credentials uses the language of the Mendix user.

## Next Steps

To create new integrations with the Teamcenter service document, refer to [Getting Started with Teamcenter Connector 2606](/appstore/industry/teamcenter-connector/unified-teamcenter-connector-getting-started/).
