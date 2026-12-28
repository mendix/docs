---
title: "Upgrading from Teamcenter Connector 2506.0.x to 2512.1.x"
url: /appstore/industry/teamcenter-connector/upgrade-teamcenter-connector-2506-to-2512/
weight: 5
description: "Describes how to upgrade an app from Teamcenter Connector 2506.0.x to Teamcenter Connector 2512.1.x, including breaking changes, data migration, and behavior changes."
aliases:
    - /appstore/modules/siemens-plm/upgrade-teamcenter-connector-2506-to-2512/
---

## Introduction

This document describes how to upgrade an app from Teamcenter Connector 2506.0.x to Teamcenter Connector 2512.1.x.

Both versions run on Studio Pro 10, so you upgrade the connector and its dependencies in one stage. Teamcenter Connector 2512.1.x requires Studio Pro 10.24.8 or above. Most changes come from version 2512, which reimplemented the login and Single Sign-On (SSO) options:

* Teamcenter SSO and Teamcenter X SSO use one new callback path in your app.
* Teamcenter X SSO no longer uses the OIDC module. Its settings moved to the Teamcenter configuration of the connector.
* The connector now handles the user provisioning for SSO logins. It finds or creates the Mendix user and links the Teamcenter session to that user. You can change the user provisioning in the `CUSTOM_UserProvisioning` microflow.

All changes in this document come from the 2512 release line. Use the latest 2512.1.x patch.

For the changes per version, refer to the [Teamcenter Connector Release Notes](/releasenotes/marketplace/teamcenter-connector/).

## Pre-Upgrade Checklist {#pre-upgrade-checklist}

Check these items before you start:

* Check the Teamcenter version. Teamcenter Connector 2512.1.x supports the Teamcenter versions that version 2506.0.x supports. For details, refer to the [Compatibility Matrix](/appstore/industry/teamcenter-connector/compatibility-matrix/).
* Check the Studio Pro version. Teamcenter Connector 2512.1.x requires Studio Pro 10.24.8 or above. Version 2506.0.0 needed only Studio Pro 10.20.0. If your app uses a Studio Pro version below 10.24.8, upgrade Studio Pro first.
* Make a backup. Commit all changes to version control, or create a full backup of your app.
* Have one developer do the upgrade. Other developers pull the result from version control.
* Check whether you changed the `TcConnector` module itself. The import of the new version overwrites these changes. Write down each change so that you can redo it in your own module after the upgrade.
* Write down your Teamcenter configurations. For each configuration, note the name, the Teamcenter URL, the FMS URL, and whether **SSO Enabled** or **Is TcX Environment** is selected. The upgrade deletes these two settings, and all configurations start as **Credentials**. You set them again after the upgrade. For details, refer to [Data Migration](#data-migration).
* If you use Teamcenter X SSO, write down the Teamcenter X client ID, the token exchange client ID, and the token exchange client secret of each Teamcenter configuration. Also write down the client ID, client secret, and automatic configuration URL of the Teamcenter X client in the OIDC module. You enter these values in the Teamcenter configuration after the upgrade.
* If you use Teamcenter SSO, plan the change with the Teamcenter Security Services administrator. The callback URL of your Mendix app changes, and Teamcenter SSO login does not work until Teamcenter Security Services has the new URL.
* If you use Teamcenter X SSO, ask your Siemens CApS representative to register the new callback URL of your Mendix app for Teamcenter X SSO. Teamcenter X SSO login does not work until the new URL is registered.

For details about the new callback URL, refer to step 9 of [Upgrading Teamcenter Connector and Its Dependencies](#upgrade-connector).

## Upgrading Teamcenter Connector and Its Dependencies {#upgrade-connector}

Follow these steps:

1. Remove the old JAR files.    
    In the **userlib** folder of your app, delete *teamcenter_sso_applib.jar*, *teamcenter_sso_common.jar*, and their matching *.TcConnector.RequiredLib* files. Teamcenter Connector 2512.1.x no longer uses them, and the import does not delete them.

    {{% alert color="warning" %}}If another module in your app also requires one of these files, keep that file. A file is needed by another module when a *.{ModuleName}.RequiredLib* file with the same name exists.{{% /alert %}}

2. Update the required Mendix Marketplace modules.    
    Teamcenter Connector 2512.1.x uses more functions of [Community Commons](https://marketplace.mendix.com/link/component/170) and [Encryption](https://marketplace.mendix.com/link/component/1011). Download the latest version of each module that supports your Studio Pro version. Keep the `Encryption.EncryptionKey` constant set in each environment. The connector uses it to store SSO secrets and tokens.

3. Import the Teamcenter Connector.    
    Download the latest 2512.1.x version of the [Teamcenter Connector](https://marketplace.mendix.com/link/component/111627). When the **Import Module** dialog box opens, follow these steps:

    1. Select **Replace existing module**.
    2. In **Module to replace**, select the `TcConnector` module.
    3. Click **Import**.

    For details, refer to [Using Marketplace Content](/appstore/use-content/#install).

4. Resolve the errors.    
    Studio Pro now shows errors where your app uses elements that were removed or changed. Use the solutions in the [Breaking Changes](#breaking-changes) table to resolve them.

5. Replace the navigation and login microflows:

    * Replace `UserLogin` and `ShowLoginPage` with `NAV_UserLogin` if one configuration is active. If more configurations are active, use `NAV_UserLoginMultipleActive`. `NAV_UserLogin` works with one active configuration only. It shows an error when more configurations are active.
    * Replace `LoginToMultipleTeamcenters` with `NAV_UserLoginMultipleActive`.
    * Replace the `AdminHomePage` page with `NAV_AdminHomePage`.
    * If you use Teamcenter SSO, remove `SSO_RegisterRequestHandlers` from your after-startup microflow. It is no longer needed.
    * If you use Teamcenter X SSO, remove the calls to `PerformTokenExchangeAndLoginToTC`, and the OIDC login flow that calls it. Users now start the Teamcenter X SSO login from `NAV_UserLogin`. Set up the user provisioning as described in step 10.
    * (Optional) If you use Teamcenter widgets in Active Workspace, such as the TcBOM widget, call the `TcConnector.Startup` microflow from your after-startup microflow.

6. Update the security settings:

    1. Open the domain model of your module and click **Update security**. This resolves the `Entity access is out of date` error.
    2. If an entity shows the error `Non-persistable entity (entityName) contains access rules restricting members to have no access rights, which is not allowed`, open the entity and give read access to the attributes that have no rights.
    3. Assign the TcConnector **Administrator** module role to the user roles that configure the Teamcenter connection.
    4. Assign the TcConnector **User** module role to the user roles that sign in to Teamcenter. The **Administrator** module role can no longer sign in to Teamcenter.

7. Check the Teamcenter configurations.    
    Run the app, sign in as an administrator, and open `NAV_AdminHomePage`. Do the following for each configuration:

    1. Set the **Authentication Method**. All configurations start as **Credentials** after the upgrade. Select **Teamcenter SSO** for each configuration that had **SSO Enabled** selected, and **Teamcenter X SSO** for each configuration that had **Is TcX Environment** selected.
    2. Check that the Teamcenter URL begins with `http://` or `https://` and ends with `/tc`, for example `https://tcserver.example.com/tc`. The configuration page no longer accepts URLs that do not begin with `http://` or `https://`.
    3. Check that the FMS URL contains only one URL. Lists of FMS URLs separated by commas are no longer supported.
    4. If you use Teamcenter X SSO, enter the values that you wrote down. Enter the Teamcenter X client ID, the token exchange client ID, and the token exchange client secret again in **Teamcenter X Client ID**, **Token Exchange Client ID**, and **Token Exchange Client Secret**. Enter the client ID, client secret, and automatic configuration URL from the OIDC module in **Mendix Client ID**, **Mendix Client Secret**, and **Well-known Configuration URL**.
    5. Save the configuration.

    For details, refer to [Configuring the Connection to Teamcenter with Teamcenter Connector 2512.0.0 and Above](/appstore/industry/teamcenter-connector/configuring-connection-2512/).

8. Check the environment constants.    
    Set `TcConnector.Version` to the installed connector version in each environment. The connector sends this value to Teamcenter as its client version.    
    If your app uses a [URL prefix](/refguide10/app-settings/#url-prefix) other than `p`, set `TcConnector.CONST_Deeplink_Url_Prefix` to the same value. The last step of the SSO login opens the URL `/<prefix>/tcsso/ssologin` of your app. If the constant does not match the URL prefix, the SSO login does not finish.

    {{% alert color="warning" %}}Environments where the app is already deployed keep their current constant values. A new default value in the module does not overwrite them. For Mendix Cloud, refer to the [Constants](/developerportal/deploy/environments-details/#constants) section in *Environment Details*.{{% /alert %}}

9. Update the SSO callback URL (only if you use Teamcenter SSO or Teamcenter X SSO).     
    The callback URL of the app changed. It was the app URL followed by `/TCSSO`. It is now the app URL followed by `/rest/tcsso/v1/callback`, for example `https://myapp.mendixcloud.com/rest/tcsso/v1/callback`. Teamcenter SSO and Teamcenter X SSO both use this URL. Follow these steps for each environment:

    1. Set the `TcConnector.SSO_ContextURLPath` constant to `rest/tcsso/v1/callback`. An environment that ran version 2506.0.x keeps `TCSSO` until you change it.
    2. If you use Teamcenter SSO, replace the registered callback URL of your Mendix app in Teamcenter Security Services with the new callback URL. Teamcenter Security Services still has the old `/TCSSO` URL registered.
    3. If you use Teamcenter X SSO, make sure that your Siemens CApS representative registered the new callback URL for your Mendix app. In version 2506.0.x, the OIDC module handled the callback.
    4. Make sure that the `/rest/tcsso/v1/` path of your app is reachable from the browsers of your users. The `TcConnector.TCSSO` published REST service handles the SSO login and callback on this path. Check path-based access restrictions, proxies, and firewalls.

10. Set up user provisioning (only if you use Teamcenter SSO or Teamcenter X SSO).    
    After the SSO login, the connector calls the `CUSTOM_UserProvisioning` microflow to decide which Mendix user gets the Teamcenter session. Since version 2512.1.4, `CUSTOM_UserProvisioning` calls `EXAMPLE_UserProvisioningAnonymous` by default. This example is for a login from the login page. It creates or reuses a Mendix user. A user who is already signed in to the app gets an error.    
    Users start the SSO login from `NAV_UserLogin`. Only users with the TcConnector **User** module role can open `NAV_UserLogin`, so the user is always signed in when the SSO login starts. As a result, the default example always gives an error. Change `CUSTOM_UserProvisioning` to call `EXAMPLE_UserProvisioningNamed` or your own logic. `EXAMPLE_UserProvisioningNamed` links the Teamcenter session to the Mendix user who started the login. The result depends on the SSO method:

    * Teamcenter SSO – This is the same behavior as in version 2506.0.x.
    * Teamcenter X SSO – The user provisioning of the OIDC module is no longer used for the Teamcenter session.

    Keep your logic in a microflow in your own module, and only call it from `CUSTOM_UserProvisioning`. Each import of the connector overwrites `CUSTOM_UserProvisioning`, so add the call again after each upgrade. For details, refer to [User Provisioning for SSO](/appstore/industry/teamcenter-connector/configuring-connection-2512/#user-provisioning-for-sso).

11. (Optional) Enable the React client.    
    Teamcenter Connector 2512.1.x is compatible with the React client. The Dojo client is deprecated and will be removed in Studio Pro 12, so the React client prepares your app for later Studio Pro upgrades.    
    Widgets that are based on Dojo do not work in the React client. Before you enable the React client, replace these widgets with newer versions or with React-based alternatives. To find them without errors, first use the migration mode, which shows warnings for incompatible widgets. For details, refer to [React Client](/refguide10/mendix-client/react/).

12. (Optional) Remove the Marketplace modules that the connector no longer uses.    
    Teamcenter Connector 2512.1.x does not use the [OIDC SSO](/appstore/modules/oidc/) module and Nanoflow Commons. The OIDC SSO module requires User Commons. Depending on its version, it also requires Mx Model Reflection (OIDC SSO version 4.2.1 and below) and the Events widget (OIDC SSO version 4.0.0 and above). If no other part of your app uses these modules and this widget, you can remove them, together with the Teamcenter X client configuration in the OIDC module.

13. (Optional) Update the Teamcenter Extension.    
    If you use the [Teamcenter Extension](https://marketplace.mendix.com/link/component/225544), you can update it to the latest version. It works with Teamcenter Connector 2512.1.x.

14. Test the app.    
    Test the login for each authentication method that you use, and each Teamcenter operation that your app calls. Pay attention to the [Behavior Changes](#behavior-changes), as several Java actions throw an error where version 2506.0.x returned a result.

## Breaking Changes {#breaking-changes}

The following table lists the changes that can break an app built on version 2506.0.x. If a change applies only from a specific patch, the **Change** column says so.

| Area | Change | Action required |
| --- | --- | --- |
| Dependencies | *teamcenter_sso_applib.jar* and *teamcenter_sso_common.jar* are no longer used. | Delete them from the **userlib** folder. |
| Microflows | `UserLogin` and `ShowLoginPage` were removed. They opened a different login page when more than one configuration was active. | Use `NAV_UserLogin`, or `NAV_UserLoginMultipleActive` if more than one configuration is active. |
| Microflows | `LoginToMultipleTeamcenters` was removed. | Use `NAV_UserLoginMultipleActive`. |
| Microflows | `AdminLogin` and `ExecuteAdminLogin` were removed. | Remove the calls. Assign the **User** module role to user roles that sign in to Teamcenter. |
| Microflows | `SSO_RegisterRequestHandlers` was removed. | Remove `SSO_RegisterRequestHandlers` from the after-startup microflow. |
| Microflows | `PerformTokenExchangeAndLoginToTC` was removed. The connector now handles the Teamcenter X SSO login itself. | Remove the calls and the OIDC login flow. Use `NAV_UserLogin`. |
| Microflows | The internal microflows `ChangeActiveTeamcenterConfiguration`, `CreateBlankHomePage`, `GetStatusofConfiguration`, `SaveTeamcenterConfiguration`, and `SSO_CreateRedirectURL` were removed. | Remove the references. |
| Nanoflows | `DSNF_RedirectToSSOLogin` moved to the internal folder. It no longer has the `TcSession` parameter, and it returns a `TeamcenterConfiguration` object. | Remove the references from your login pages. Use `NAV_UserLogin`. |
| Pages | `AdminHomePage`, `HomePage`, and `LoginPage_SSO` were removed. | Use `NAV_AdminHomePage` and `NAV_UserLogin` in the navigation. |
| Pages | `LoginPage`, `LoginPage_Multiple_Active_TeamcenterConfiguration`, `TeamcenterConfiguration_NewEdit`, and `TeamcenterConfiguration_Overview` moved to the internal folder. `TeamcenterConfiguration_NewEdit` has a second page parameter. | Do not open these pages from your app. Use the `NAV_` microflows. |
| Layouts | The `TeamcenterLogin` layout was removed. | Change the pages that use the `TeamcenterLogin` layout to another layout. |
| Snippets | The `_TCSSO_Connector_Documentation` and `_TCX_Connector_Documentation` snippets were removed. | Remove the snippets from your pages. |
| Domain model | The `HomePage` entity was removed. | Remove the references. |
| Domain model | `TcSession` lost the `SSOEnabled` and `SSORedirectURL` attributes. | Remove the references. |
| Domain model | `TeamcenterConfiguration` lost the `SSOEnabled` and `IsTcX` attributes. `AuthenticationType` replaces them. | Set **Authentication Method** for each configuration. Refer to [Data Migration](#data-migration). |
| Domain model | `TeamcenterConfiguration` attributes for Teamcenter X were renamed: `TcxClientId` to `TcXClientId`, `TokenExchangeClientId` to `TcXTokenExchangeClientId`, and `TokenExchangeClientSecret` to `TcXEncryptedTokenExchangeClientSecret`. `TokenExchTokenEndPt` was removed. | Enter the values again. Refer to [Data Migration](#data-migration). Update your logic that uses these attributes. |
| Domain model | `OAuthToken` was replaced by a new entity with the same name. Its `AccessToken` attribute is now `EncryptedAccessToken`, and the `TcTokens` association now goes from `TcSession` to `OAuthToken`. | Update your logic that uses them. |
| Constants | The default value of `SSO_ContextURLPath` changed from `TCSSO` to `rest/tcsso/v1/callback`. Deployed environments keep their old value. | Set the new value in each deployed environment, and register the new callback URL. Refer to step 9 of [Upgrading Teamcenter Connector and Its Dependencies](#upgrade-connector). |
| Java actions | `ExpandPSOneLevel2` creates `FileDocument` objects only when `DownloadFiles` is true. | Set `DownloadFiles` to true where you use the returned `FileDocument` objects. |
| Configuration | A comma-separated list of FMS URLs is no longer supported. | Use one FMS URL per configuration. |
| SSO user provisioning | Since version 2512.1.4, `CUSTOM_UserProvisioning` calls `EXAMPLE_UserProvisioningAnonymous` by default. A user who is already signed in to the app gets an error after the SSO login. | Change `CUSTOM_UserProvisioning` to call `EXAMPLE_UserProvisioningNamed`, as described in step 10 of [Upgrading Teamcenter Connector and Its Dependencies](#upgrade-connector). |

### Security Changes

The following table lists the changes to the security of the connector, and the action required for each one.

| Area | Change | Action required |
| --- | --- | --- |
| `TeamcenterConfiguration` | Access rules list the attributes. The **Administrator** module role no longer has create and delete rights. The **User** module role reads only `ConfigName`, `TCURL`, `FMSURL`, `AuthenticationType`, and `Active`. | Click **Update security**. Change custom pages that show other configuration attributes to users. |
| `ExecuteLogin`, `ExecuteLogout` | Only the **User** module role can run them. | Assign the **User** module role to user roles that sign in to Teamcenter. |
| `RetrieveConfigNameFromSingleActiveConfiguration`, `RetrieveTcSessionBasedOnConfigName`, `RetrieveHttpHeaderList` | No module role can run them from the client. | Call them only from other microflows. |
| `TcConnector.TCSSO` (published REST service) | The connector publishes a REST service on `/rest/tcsso/v1/` for the SSO login and callback. | Include this path in your security review and make sure that it is reachable for SSO users. |

## Data Migration {#data-migration}

The persistent `TeamcenterConfiguration` entity changed. When you import a new version of a Marketplace module, Studio Pro keeps the stored value of an attribute only if the attribute has the same name in both versions. Three Teamcenter X attributes have a new name in version 2512, so their values are empty after the upgrade. Enter them again with the values that you wrote down before the upgrade.

When you run the app after the upgrade, the database synchronization handles the attributes as follows:

| Attribute in 2506.0.x | Attribute in 2512.1.x | What happens | Action required |
| --- | --- | --- | --- |
| `SSOEnabled`, `IsTcX` | `AuthenticationType` | The columns are removed. All configurations get **Credentials** as their authentication method. | Set **Authentication Method** to **Teamcenter SSO** or **Teamcenter X SSO**. |
| `TcxClientId` | `TcXClientId` | The attribute has a new name, so the value is empty. | Enter **Teamcenter X Client ID** again. |
| `TokenExchangeClientId` | `TcXTokenExchangeClientId` | The attribute has a new name, so the value is empty. | Enter **Token Exchange Client ID** again. |
| `TokenExchangeClientSecret` | `TcXEncryptedTokenExchangeClientSecret` | The attribute has a new name, so the value is empty. | Enter **Token Exchange Client Secret** again and save the configuration. |
| `TokenExchTokenEndPt` | None | The column is removed. The connector reads the token endpoint from the well-known configuration URL. | Enter **Well-known Configuration URL**. |
| None | `TcXMendixClientId`, `TcXEncryptedMendixClientSecret`, `TcxWellKnownConfigUri` | New, empty columns. In version 2506.0.x, these values were in the configuration of the OIDC module. | Enter **Mendix Client ID**, **Mendix Client Secret**, and **Well-known Configuration URL**. |

The configuration page shows the `AuthenticationType` attribute as **Authentication Method**. Its values are **Credentials**, **Teamcenter SSO**, and **Teamcenter X SSO**. The other SSO attributes (`SSOLoginURL`, `SSOIdentityURL`, `SSOTCAppId`, and `SSOMendixAppId`) keep their values.

The persistent `OAuthToken` entity was replaced by a new entity, so the database synchronization removes the stored tokens. Users sign in again after the upgrade.

## Behavior Changes {#behavior-changes}

These changes do not cause errors in Studio Pro, but they change how the app behaves at runtime:

| Area | Change | Action required |
| --- | --- | --- |
| Error handling | `UploadTemporaryFiles` throws an error for every failure. `DownloadFiles` and `DownloadImages` throw an error for every failure, and return `false` only when the dataset has no files. `Logout` throws an error when the logout fails. | Add error handlers around these calls. |
| `UploadFiles` | A dataset with an empty name or an empty dataset type is rejected. | Set both values before the call. |
| `RetrieveTeamcenterConifgurationByName` | The microflow no longer validates the configuration and no longer shows a message. | Check whether the result is empty. |
| Logging | Failed Teamcenter calls are logged at the ERROR level, with the stack trace, also for expected failures such as wrong credentials. | Review your log monitoring. |
| `TeamcenterConfiguration` | The validation of configurations moved from the entity to the configuration page. Unique names and URLs are no longer enforced by the entity, and the event handlers of the entity were removed. | If your logic creates or changes configurations, validate them in your logic. |
| Property values | When a Teamcenter property contains at least one object UID, the connector treats the whole property as a reference. Values in that property that are not UIDs become empty. | Retest mappings of properties that mix UIDs and other values. |
| Teamcenter SSO locale | The Teamcenter session of a Teamcenter SSO login always uses the `en_US` locale. In version 2506.0.x, it used the language of the Mendix user. | Refer to [English Locale with SSO](#english-locale). |
| Teamcenter X file transfer | The FMS client was rewritten. File upload and download with Teamcenter X SSO use the encrypted access token. | Retest file transfers with Teamcenter X. |
| New data | The database synchronization adds the persistent entities `SSOCallbackHelper` and `TcXCallbackHelper`. The scheduled event `SCE_CleanupOldSSOCallbackHelpers` removes old `SSOCallbackHelper` objects every hour. | Make sure that scheduled events run in your environments. |

## Removed, Moved, and Deprecated Elements

The following table lists the elements that were removed, moved, or deprecated since version 2506.0.x, and the elements to use instead. Studio Pro shows errors for removed elements that your app still uses.

| Element | Status | Replacement |
| --- | --- | --- |
| `UserLogin`, `ShowLoginPage` (microflows) | Removed | `NAV_UserLogin`, or `NAV_UserLoginMultipleActive` if more than one configuration is active |
| `LoginToMultipleTeamcenters` (microflow) | Removed | `NAV_UserLoginMultipleActive` |
| `AdminLogin`, `ExecuteAdminLogin` (microflows) | Removed | **User** module role |
| `SSO_RegisterRequestHandlers` (microflow) | Removed | Not needed. Use `TcConnector.Startup` for Active Workspace widgets only. |
| `PerformTokenExchangeAndLoginToTC` (microflow) | Removed | `NAV_UserLogin` |
| `DSNF_RedirectToSSOLogin` (nanoflow) | Moved to the internal folder | `NAV_UserLogin` |
| `AdminHomePage` (page) | Removed | `NAV_AdminHomePage` |
| `HomePage`, `LoginPage_SSO` (pages) | Removed | `NAV_UserLogin` |
| `TeamcenterLogin` (layout) | Removed | Your own layout |
| `HomePage` (entity) | Removed | None |
| `CreateBOMWindows`, `CreateBOMWindows2` (Java actions) | Deprecated | `CreateOrReConfigureBOMWindows` |
| `GetItemFromId` (Java action) | Deprecated | `GetItemAndRelatedObjects` |

Deprecated Java actions still work in 2512.1.x. Plan to replace them before you move to version 2606.

The following microflows are new since version 2506.0.x:

* `NAV_UserLogin`
* `NAV_UserLoginMultipleActive`
* `NAV_AdminHomePage`
* `Startup`
* `TeamcenterConfiguration_ShowLoginPage`
* `CUSTOM_UserProvisioning`
* `EXAMPLE_UserProvisioningAnonymous`
* `EXAMPLE_UserProvisioningNamed`
* `SSOUserInformation_GetTcUsername`
* `User_GetOrCreateForUsername`

The following Java actions are new since version 2506.0.x:

* `CreateOrReConfigureBOMWindows`
* `GetItemAndRelatedObjects`
* `GetAttachedPropDescs2`
* `GetWorkflowTemplates2`
* `PerformAction3`
* `WhereUsed2`

## Known Issues {#known-issues}

### Related Objects Returned Without Properties {#empty-bvr-properties}

This issue also occurs in version 2506.0.x.

`GetProperties` can return related objects without properties, and without an error, when both of these conditions are true:

* Your app has its own association for a Teamcenter property for which the connector also has an association: `structure_revisions`, `bl_revision`, `top_line`, or `revision_rule`.
* The business object mapping maps the Teamcenter type to an entity of your app that is a specialization of `TcConnector.ModelObject`, and not of the matching connector entity (for example, `TcConnector.PSBOMViewRevision`).

The connector then requests the same property twice from Teamcenter, and the request without properties takes precedence. The Teamcenter response contains the related object with an empty `props` object. This is confirmed for `structure_revisions` with BOM view revisions. The other three properties use the same mechanism.

Use one of these workarounds:

* Change your entity so that it is a specialization of the matching connector entity, for example `TcConnector.PSBOMViewRevision`.
* Call `GetProperties` again, with only the related objects as input.

### English Locale with SSO {#english-locale}

With Teamcenter SSO and Teamcenter X SSO, the Teamcenter session always uses the `en_US` locale. For Teamcenter X SSO, this behavior also occurs in version 2506.0.x. For Teamcenter SSO, this behavior is new. In version 2506.0.x, the session used the language of the Mendix user.

## Next Steps

After you finish the upgrade to 2512.1.x, you can move to Teamcenter Connector 2606. For details, refer to [Upgrading from Teamcenter Connector 2512.1.x to 2606.1.x](/appstore/industry/teamcenter-connector/upgrading-to-unified-teamcenter-connector/).
