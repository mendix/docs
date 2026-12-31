---
title: "OIDC SSO for Mendix 9"
url: /appstore/modules/oidc-mx9/
description: "Describes the configuration and usage of the OIDC SSO module for Mendix 9 and below."
#If moving or renaming this doc file, implement a temporary redirect and let the respective team know they should update the URL in the product. See Mapping to Products for more details.
# Linked from https://marketplace.mendix.com/link/component/120371
---

## Introduction

The [OpenID Connect (OIDC) SSO](https://marketplace.mendix.com/link/component/120371) module lets end users of your Mendix 9 app sign in with single sign-on (SSO) through the OIDC protocol. Besides delegating authentication, your app can delegate authorization (OAuth) to your identity provider (IdP).

This page describes the OIDC SSO module for apps built with Mendix 9 and below. If you use Mendix 10 or above, see [OIDC SSO](/appstore/modules/oidc/).

{{% alert color="info" %}}
The OIDC SSO module works with Mendix 9.0 and above. If you use Mendix 9.20 to 9.24, use module version 2.0.0 or above. For Mendix versions below 9.0, use the community-supported module [OpenIDConnect Single Sign-on (OIDC, OAuth2, SSO)](https://marketplace.mendix.com/link/component/117529).
{{% /alert %}}

{{% alert color="warning" %}}
If you are migrating to the OIDC module version 3.0.0 and above, include the [UserCommons](https://marketplace.mendix.com/link/component/223053) module as a dependency and configure the `OIDC.Startup` microflow as part of after-startup Microflow. In the module version 3.1.0 and above, `OIDC.Startup` has been renamed to `OIDC.ASU_OIDC_Startup`. For more details, see the [Upgrading the OIDC SSO Module](#upgrade) section below.
{{% /alert %}}

The OIDC SSO module for Mendix 9 supports the same usage scenarios, features, and OIDC protocol behavior as the module for Mendix 10 and above. For details, see these sections of the [OIDC SSO](/appstore/modules/oidc/) documentation:

* [Typical Usage Scenarios](/appstore/modules/oidc/#typical-usage-scenarios)
* [Features and Limitations](/appstore/modules/oidc/#features-and-limitations)
* [OIDC Protocol Adherence](/appstore/modules/oidc/#oidc-protocol-adherence)

{{% alert color="info" %}}
Some features in those sections need a newer module version, which requires Mendix 10 or above. Check the module version and release notes for the feature you want to use.
{{% /alert %}}

## Dependencies {#dependencies}

The OIDC SSO module requires Mendix 9.0 or above.

It requires the following Marketplace modules to be included in your app:

* [Community Commons](https://marketplace.mendix.com/link/component/170) – see [Community Commons](/appstore/modules/community-commons-function-library/) documentation.
* [Encryption](https://marketplace.mendix.com/link/component/1011) – see [Encryption](/appstore/modules/encryption/) documentation.
* [Nanoflow Commons](https://marketplace.mendix.com/link/component/109515) – see [Nanoflow Commons](/appstore/modules/nanoflow-commons/) documentation.
* [User Commons](https://marketplace.mendix.com/link/component/223053) (for version 3.0.0 and above)
* [Events](https://marketplace.mendix.com/link/component/224259) (for version 3.3.0 and above) – see [Events](/appstore/widgets/events/) documentation.
* [Mx Model Reflection](https://marketplace.mendix.com/link/component/69) – see [Mx Model Reflection](/appstore/modules/model-reflection/) documentation.

Versions below 2.3.0 also require [Native Mobile Resources](https://marketplace.mendix.com/link/component/109513) – see [Native Mobile Resources](/appstore/modules/native-mobile-resources/) documentation.

## Installation

If you are migrating from the community edition of the module ([OpenIDConnect Single Sign-on (OIDC, OAuth2, SSO)](https://marketplace.mendix.com/link/component/117529)), please refer to the [migration documentation](#migration) below.

To install the OIDC SSO module in a Mendix 9 app, follow the steps in the [Installation](/appstore/modules/oidc/#installation) section of the [OIDC SSO](/appstore/modules/oidc/) documentation.

### Installing Mx Model Reflection{#mxmodelreflection}

{{% alert color="info" %}}
The dependency on the Mx Model Reflection module has been deprecated from the OIDC SSO module version 4.0.0 and above. It will be maintained for backward compatibility but will be removed in future versions.
{{% /alert %}}

Once the Mx Model Reflection module has been imported into your app, you need to configure it.

1. In the **App Explorer**, add the page **MxObjects_Overview** from the **MxModelReflection** folder to the Navigation menu.

    {{< figure src="/attachments/appstore/platform-supported-content/modules/oidc/add-model-reflection.png" alt="New Menu Item dialog with Model Reflection page configuration" class="no-border" >}}

2. Run the app and click the newly-added navigation link to use Mx Model Reflection.

    {{< figure src="/attachments/appstore/platform-supported-content/modules/oidc/model-reflection-button.png" alt="" class="no-border" >}}

3. Select the modules **MxModelReflection** and **OIDC**  and click **Click to refresh** for both the modules and the entities. Starting from version 3.0.0 of the OIDC SSO module, additionally select and refresh the **Administration** and **System** modules in the **MxModelReflection.MxObjects_Overview** page to configure User Provisioning.

    {{< figure src="/attachments/appstore/platform-supported-content/modules/oidc/select-modules.png" alt="MxObjects_Overview page with MxModelReflection and OIDC modules selected" class="no-border" >}}

### Migrating from Community Edition to Platform Edition{#migration}

If you already have the [OpenIDConnect Single Sign-on (OIDC, OAuth2, SSO)](https://marketplace.mendix.com/link/component/117529) (community edition) in your module, you can migrate to this platform-supported version by following the instructions below.

#### Upgrading from Mendix 8 to Mendix 9

To migrate from Mendix 8.18.x to Mendix 9.8.1 or above, follow the steps below:

1. Open your app in the latest patch version of Mendix 8.18 and allow it to be upgraded.
2. Save the upgraded version of the app.
3. Review the guidance in [Moving from Mendix Studio Pro 8 to 9](/refguide9/moving-from-8-to-9/).
4. Open your app in Mendix 9.8.1 or above and allow it to be upgraded.
5. Import the [OIDC SSO](https://marketplace.mendix.com/link/component/120371) Platform Edition module from the Marketplace.
6. Import the [Mx Model Reflection](https://marketplace.mendix.com/link/component/69) module from the Marketplace.
7. In the dialog **Security** > **User roles**, select *Administrator* and click **Edit**.
8. Enable `MxModelReflection.ModelAdministrator` and close the dialog boxes with the **OK** button.
9. You can see some errors in the **Errors** tab. To resolve these errors, import the [Atlas Core](https://marketplace.mendix.com/link/component/117187) module from the Marketplace.
10. If you still have errors, review the information in [Migrate From Atlas 2 To Atlas 3](/refguide9/moving-from-atlas-2-to-3/) and use it to resolve the issues.
11. Delete the Atlas_UI_Resources module from your app. Your app is now using themes from the Atlas Core Module.
12. Update the [Administration module](https://marketplace.mendix.com/link/component/23513) and [MendixSSO](https://marketplace.mendix.com/link/component/111349) modules to the latest version by importing them from the Marketplace.

#### Replacing Community Edition with Platform Edition on Mendix 9

If your app is already developed using Mendix 9 or above, but uses the community edition of the OIDC SSO module, you can just do the following:

1. Import the OIDC platform edition module from the Marketplace.
2. Import the [Mx Model Reflection](https://marketplace.mendix.com/link/component/69) module from the Marketplace.

### Upgrading the OIDC SSO Module{#upgrade}

This section lists the changes between versions of the OIDC SSO module that you can use with Mendix 9. Use it to see which migration steps to complete when you upgrade to a higher module version.

If you are upgrading an app to Mendix 10 or above, see [Upgrading the OIDC SSO Module](/appstore/modules/oidc/#upgrade) for the changes in module version 4.0.0 and above.

{{< expandable-table >}}

| Mendix Version | OIDC SSO Module Version | Important Migration Changes | Additional Information |
| --- | --- | --- | --- |
| 9.24.18 and above | 3.2.0 | Select and refresh the Administration and System modules manually in the `MxModelReflection.MxObjects_Overview` page. | Added a new heading for selected scopes: *Your app will request the following scopes at IdP*. |
| 9.24.2 and above | 3.1.0 | Set the `OIDC.ASU_OIDC_Startup` microflow as part of the after-startup microflow. | The `OIDC.Startup` microflow was renamed to `OIDC.ASU_OIDC_Startup`. |
| 9.24.2 and above | 3.0.1 | Use the `Snip_Login_Button` snippet instead of `Snip_Login_Automatic`. | The `Snip_Login_Automatic` snippet was removed from the module. |
| 9.24.2 and above | 3.0.0 (migrating to 3.0.0 and above) | Include the [UserCommons](https://marketplace.mendix.com/link/component/223053) module as a dependency. | New UserCommons module. |
| | | Set the `OIDC.Startup` microflow as part of the after-startup microflow. | Assign UserProvisioning for existing IdP configurations. |

{{< /expandable-table >}}

{{% alert color="info" %}}
Multi-domain support is not available in the OIDC SSO module for Mendix 9. To use it, upgrade to Mendix 10 or above and OIDC SSO module version 4.3.0 or above. For details, see [Configuring Multi-Domain](/appstore/modules/oidc/#multi-domain).
{{% /alert %}}

## Design-time App Configuration{#app-configuration}

This section shows you how to configure your app to use OIDC for SSO.

{{% alert color="warning" %}}
If you are using OIDC module version 3.1.0 and above, you need to configure your app to run the startup microflow (`OIDC.ASU_OIDC_Startup`) in the OIDC module as part of the after-startup microflow.
{{% /alert %}}

### Configuring Roles

Ensure that you have allocated the following user roles to the OIDC module and UserCommons (in version 3.0.0 and above) roles:

{{< expandable-table >}}

| User Role | OIDC Module Role |
| --- | --- |
| Administrator | OIDC.Administrator, UserCommons.Administrator |
| Anonymous | OIDC.Anonymous (for multiple IdPs only) |
| User | OIDC.User |

{{< /expandable-table >}}

{{< figure src="/attachments/appstore/platform-supported-content/modules/oidc/oidc-mx9/user-roles-anonymous.png" alt="User roles tab showing Administrator, Anonymous, and User roles with their assigned module roles" >}}

### End User Login When Using Single or Multiple IdPs

If a single Identity Provider (IdP) is configured in the OIDC SSO module, end users can be authenticated via the URL `https://<your-app-url>/oauth/v2/login`. When accessing the URL, users are automatically redirected to the configured IdP for authentication.

The OIDC module supports multiple OIDC/OAuth-compatible IdPs. Optionally, if you allow your end-users to choose from multiple IdPs, or to have the option to log back into the app after they have logged out, you will need to give them access to the app before they have signed in to the app. Therefore, you need to give anonymous users access to your app.

In the **Anonymous** tab of the app security settings, do the following:

1. Set **Allow anonymous users** to **Yes**
2. Select *Anonymous* as the **Anonymous user role**

{{% alert color="info" %}}
For multiple IdPs, you may have to add the *Anonymous* user role if it does not exist already.
{{% /alert %}}

{{% alert color="warning" %}}
Enabling anonymous users introduces a broader attack surface. If you choose this option, follow Mendix guidelines for [setting up anonymous user security](/howto/security/set-up-anonymous-user-security/) to mitigate potential risks.
{{% /alert %}}

### Configuring Navigation{#configure-nav}

To configure the navigation of your Mendix 9 app, follow the steps in the [Configuring Navigation](/appstore/modules/oidc/#configure-nav) section of the [OIDC SSO](/appstore/modules/oidc/) documentation.

{{% alert color="info" %}}
In module versions below 4.5.0, the `Anonymous` module role is available. If you enabled it, set **Role-based home page** and **Sign-in page** in the **Authentication** section of your app navigation to *none*.
{{% /alert %}}

### Setting Encryption Key

To set the encryption key for the OIDC SSO module, follow the instructions in the [Setting Encryption Key](/appstore/modules/oidc/#setting-encryption-key) section of the [OIDC SSO](/appstore/modules/oidc/) documentation.

{{% alert color="info" %}}
The Mendix 9 versions of the module use the `Encryption.EncryptionKey` constant. Ignore the instructions for the `OIDC.Encryptionkey` constant, which apply to module version 4.4.0 and above.
{{% /alert %}}

## Configuring IdP{#idpconfiguration}

To connect your Mendix 9 app to your IdP, you need to configure both your IdP and your app. The steps are the same as for Mendix 10 and above, with the exceptions described in the notes below. For the full instructions, see these sections of the [OIDC SSO](/appstore/modules/oidc/) documentation:

* [Configure Your App at Your IdP](/appstore/modules/oidc/#configure_app_idp)
* [Runtime Configuration of Your IdP at Your App](/appstore/modules/oidc/#runtime-idp-app)
* [Deploy-Time Configuration of Your IdP at Your App](/appstore/modules/oidc/#deploytime-idp-configuration)

{{% alert color="info" %}}
Some settings and fields in those sections apply only to newer module versions. Deploy-time configuration needs module version 2.3.0 or above. Fields and constants described for module version 4.0.0 and above aren't available in Mendix 9.
{{% /alert %}}

## User Provisioning (End-User Onboarding){#user-provisioning}

Your Mendix 9 app has no end users until you onboard them. The OIDC SSO module supports the same onboarding mechanisms as in Mendix 10 and above: manual user creation, SCIM, just-in-time (JIT) user provisioning, and proprietary user provisioning. For an overview of these mechanisms, see [User Provisioning (End-User Onboarding)](/appstore/modules/oidc/#user-provisioning) in the OIDC SSO documentation.

How you configure JIT user provisioning depends on your module version:

* For module version 3.0.0 and above, see [Configuring User Provisioning for Version 3.0.0 and Above](/appstore/modules/oidc/#user-provisioning-300).
* For module version 2.4.0 and below, see [Configuring User Provisioning for Version 2.4.0 and Below](/appstore/modules/oidc/#user-provisioning-240).

For information about handling multiple matching users and user identifiers, see [Evaluating Multiple User Matches](/appstore/modules/oidc/#multiple-user-matches) and [User Identifiers in the OIDC and SCIM Protocols](/appstore/modules/oidc/#user-identifiers).

## API Authentication{#api-authentication}

You can secure the endpoints of your own REST APIs in a Mendix 9 app with an OAuth access token issued by your IdP. The steps are the same as for Mendix 10 and above. For the instructions, see these sections of the [OIDC SSO](/appstore/modules/oidc/) documentation:

* [API Authentication](/appstore/modules/oidc/#api-authentication)
* [Using `APIAuthentication` with the Client Credentials Grant](/appstore/modules/oidc/#client-credentials-api)
* [Using `APIAuthentication` with the Authorization Code Grant](/appstore/modules/oidc/#authorization-code-grant)

{{% alert color="info" %}}
Some settings in those sections need a newer module version. For example, audience validation (the `EnableAudienceValidation` constant) is available only from module version 4.7.0, which requires Mendix 10.24.0 or above.
{{% /alert %}}

## Optional Features{#optional}

The OIDC SSO module includes optional features that extend the basic SSO setup. These features are described in [OIDC SSO Optional Features](/appstore/modules/oidc/optional-features/).

{{% alert color="info" %}}
Some optional features need a newer module version, which requires Mendix 10 or above. Check the module version and release notes for the feature you want to use.
{{% /alert %}}

## URLs{#urls}

The OIDC SSO module for Mendix 9 exposes and consumes the same endpoints as the module for Mendix 10 and above. For a diagram and descriptions of all endpoints, such as the SSO endpoint, `redirect_uri`, and the IdP endpoints, see [URLs](/appstore/modules/oidc/#urls) in the OIDC SSO documentation.
