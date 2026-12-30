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
