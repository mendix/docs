---
title: "OIDC SSO"
url: /appstore/modules/oidc/
description: "Describes the configuration and usage of the OIDC SSO module, which is available in the Mendix Marketplace."
#If moving or renaming this doc file, implement a temporary redirect and let the respective team know they should update the URL in the product. See Mapping to Products for more details.
# Linked from https://marketplace.mendix.com/link/component/120371
---

## Introduction

The [OpenID Connect (OIDC) SSO](https://marketplace.mendix.com/link/component/120371) module allows end-users of your Mendix app to login via Single Sign-on (SSO) using the OIDC protocol.  Besides delegating end-user authentication (OIDC), your app can also delegate authorization (OAuth).

OIDC is an extension of OAuth2 that propagates the end-user's identity to your application.

{{% alert color="warning" %}}
This OIDC SSO module works with Mendix 9.0 and above. If you are using a previous version of Mendix, you can use the community-supported module [OpenIDConnect Single Sign-on (OIDC, OAuth2, SSO)](https://marketplace.mendix.com/link/component/117529).

If you are using Mendix versions from 9.20 to 9.24, ensure you are using version 2.0.0 or above of the OIDC SSO module. For all versions of Mendix 10.0, you need to use version 2.2.0 or above of the OIDC SSO module.
{{% /alert %}}

{{% alert color="warning" %}}
If you are migrating to the OIDC module version 3.0.0 and above, include the [UserCommons](https://marketplace.mendix.com/link/component/223053) module as a dependency and configure the `OIDC.Startup` microflow as part of after-startup Microflow. In the module version 3.1.0 and above, `OIDC.Startup` has been renamed to `OIDC.ASU_OIDC_Startup`. For more details, see the [Upgrading the OIDC SSO Module](#upgrade) section below.
{{% /alert %}}

{{% alert color="warning" %}}
The module version 4.1.1 is a special release intended only for Mendix version 10.21.0. If you are using Mendix 10.21.1 or above, use the OIDC SSO module 4.1.0.
{{% /alert %}}

{{% alert color="info" %}}
The OIDC SSO module works with both web/responsive applications and progressive web apps (PWA).
{{% /alert %}}

Alternatively, you can use [SAML](https://marketplace.mendix.com/link/component/1174) for managing single sign-on if your IdP supports the SAML protocol but not the OIDC protocol.

You can also use the [Mendix SSO](https://marketplace.mendix.com/link/component/111349) if your app is targeted at end-users that have signed up to the Mendix platform. However, this module is deprecated as of May 1, 2026. You may alternatively use [SAML](/appstore/modules/saml/), or [LDAP](/appstore/modules/ldap/).

### Typical Usage Scenarios

* **B2C apps:** Your app is aimed at consumers who have an identity at a 'social IdP' which uses OIDC, such as Google. In this case your app will only delegate the authentication to the IdP, no further user information is available to the app.
* **B2E app:** Your app is aimed at your company's employees and you want these employees to sign in to your app using corporate credentials hosted by your identity provider (IdP) that supports the OIDC protocol. In this case your app may have its own logic to assign user roles or you may use authorization information from your IdP as provided to your app using an access token.
* **API consumption:** If your app makes calls to APIs of other services on behalf of your end-user, you can use the access token obtained via the OIDC SSO module. This scenario is not supported when using SAML SSO. This makes the OIDC SSO module suitable for Mendix customers using Mendix Catalog.
* **Authorizing access to a Mendix back-end app:**  If you want to secure APIs in Mendix back-end apps using an access token, your API can use an access token passed by the calling app in the authorization header. If the access token is a JWT, your app can use the user and/or the user’s authorizations to assign user roles based on the claims in the access token JWT.
* **Xcelerator apps:** Your Siemens Xcelerator app is designed to be integrated with Siemens' SAM IdP.  The Siemens SAM IdP supports the OIDC protocol and allows your app to delegate both authentication (login) and authorization (roles).
* **Works with Responsive web app and PWA:** OIDC SSO module supports both responsive web apps and progressive web apps (PWA), ensuring seamless functionality in both offline and online modes for PWAs. If you are building a native mobile app, you need to use [Mobile SSO](https://marketplace.mendix.com/link/component/223516) module for your app. For more information, see [Building a Responsive Web App](/quickstarts/part1/), [Progressive Web App](/refguide/mobile/introduction-to-mobile-technologies/progressive-web-app/), and [Native Mobile](/refguide/mobile/introduction-to-mobile-technologies/native-mobile/).
* **API security:** If your app exposes APIs, such as an OData API, it is best security practice to use OAuth Access Tokens (also known as bearer tokens or JWT tokens) instead of Basic Authentication or API keys. You can use the OIDC SSO module to validate these Access Tokens and check if they have right authorization (i.e., the right OAuth scopes) for accessing your API endpoint. For example, you may want to allow a specific user or client to perform a GET (read) request but not a POST or PATCH (write) request. The OIDC module supports processing Access Tokens obtained via both SSO and the OAuth client credential grant.
* **App-initiated logout at the IdP:** As a counterpart to logging in via SSO, it is possible to include a logout button in your app that also logs the end user out from the IdP.

### Features and Limitations

#### Features

The OIDC SSO module supports the following features:

1. IdP Integration Capabilities:

    * Supports SSO and API-security.
    * Can be used with OIDC/OAuth-compatible IdPs, such as AWS Cognito, Google, Salesforce, Apple, Okta, Ping, Microsoft Entra ID (formerly known as Azure AD), and SAP Cloud Identity Services. Moreover, the module also works with the [OIDC Provider](https://marketplace.mendix.com/link/component/244687) module.
    * Comes with helper microflows (DELETE, GET, PATCH, POST, and PUT) which call an API with a valid token (and automate the token refresh process).
    * PKCE is enabled by default for all the IdPs. You can disable it if required. 
    * Configuration can be controlled through constants set during your deployment (version 2.3.0 and above).
    * Supports multiple OIDC IdPs by allowing configuration of user provisioning and access token parsing microflows per IdP.
    * Supports Authentication Context Class Reference (ACR) to allow your app to suggest the desired method or level of authentication for user login to the Identity Provider (IdP) (version 2.3.0 and above).
    * Supports responsive web applications, also known as browser based applications.
    * Works with the Mendix DeepLink module.
    * Supports user provisioning to custom user entities; you can map claims onto attributes of an entity which is a specialization of the `System.User` entity.
    * Supports page and microflow URLs with query parameters to allow seamless continuation after login and smooth navigation for users.
    * Prevents login for inactive users ensuring that only authorized, active accounts can access the application.
    * Supports subpath routing by enabling compatibility with applications configured using subpath routing and providing flexibility for multi-app or shared domain environments. For details, see the [ApplicationRootUrl](/refguide/custom-settings/general-settings/#applicationrooturl-section) section of *Runtime Customization*.

2. Configuration Experience Features:

    * Easy configuration, by leveraging the so-called well-known discovery endpoint at your IdP. The IdP's well-known endpoint also indicates which user claims the IdP may provide during single sign-on. The module reads this information, so the developer does not need to configure it. The available claims can be used in custom provisioning microflow, as described in the section [Custom User Provisioning Using a Microflow.](#custom-provisioning-mf)
    * Configuration can be controlled through constants set during your deployment (version 2.3.0 and above).
    * Comes with default user provisioning microflow that works with Entra ID; however, you may need to build a custom user provisioning flow.
    * User provisioning microflows can be used from any other modules in your app. They do not need to be exclusively a part of the OIDC module.

3. Developer Experience Features:

    * Built primarily in standard Mendix components (minimal Java) to allow for easy customization and ongoing development.

#### OIDC Protocol Adherence

For readers with more knowledge of the OAuth and OIDC protocol:

* Helps you build an OAuth client that initiates the Authorization Code grant flow to sign the end-user in via the browser.
* Uses the `nonce` parameter to defend against replay attacks.
* Validates ID-token signatures.
* Uses the Proof Key for Code Exchange (PKCE – pronounced “pixie") security enhancement as per RFC 7636. PKCE can be seen as a security add-on to the original OAuth protocol. It is generally recommended to use this feature for better protection against hackers who try to get access to your app. PKCE is enabled by default.
* When authenticating APIs, it validates access tokens in one of two ways:

    * If the IdP supports token introspection, exposing the `/introspect` endpoint of the IdP, the OIDC module will introspect the access token to see if it is valid.
    * If the IdP does not support token introspection, the OIDC module will assume the access token is a JWT and will validate its signature using the IdP's public key that is published on the `/jwks` endpoint of the IdP.

    For signing into the app, the OIDC SSO module will not use token introspection and will always validate against the published `jwks` endpoint.

* Stores an access token for each end-user that can be used to make API calls on their behalf.
* The OIDC SSO module supports ‘bearer’ Access Token type and does not support the Message Authentication Code (MAC) when making calls to resource servers or APIs as defined in [RFC6749 section 7.1](https://datatracker.ietf.org/doc/html/rfc6749#section-7.1).
* Can be configured to use either `client_secret_post`, `client_secret_basic`, or `private_key_jwt` as the client authentication method.
* It supports nine signing algorithms: ECC SHA-256 (ES256), ECC SHA-384 (ES384), ECC SHA-512 (ES512), RSASSA-PSS SHA-256 (PS256), RSASSA-PSS SHA-384 (PS384), RSASSA-PSS SHA-512 (PS512), RSA SHA-256 (RS256), RSA SHA-384 (RS384), and RSA SHA-512 (RS512), and automatically regenerates a new key pair upon expiry.
* Supports ACR in authorization requests. The ACR in the OIDC protocol is used to indicate the desired level of assurance or strength of authentication during the authentication process. It allows the relying party (your application) to request a specific level of authentication assurance from the identity provider (IdP) (version 2.3.0 and above).
* Supports `response_mode=query` and `response_mode=form_post`.
* Helps you implement an OAuth Resource Server that receives an Access Token which is obtained by a client via either Authorization Code grant or Client Credential grant.
* When the OIDC SSO module secures an API with the Client Credential grant, the `sub` claim (which contains either user-id or client-id) should always be available in the access token as per [RFC 9068](https://datatracker.ietf.org/doc/html/rfc9068#name-data-structure). If it is not included, the module will look for `client_id`. To be compliant with Microsoft Entra ID and Okta, it will use `app_id` or `cid` as alternatives to `client_id`. Any of these client identifiers are used to create a user in the Mendix application, allowing the Mendix security model to apply not only to users (human identities) but also to clients (machine identities).
* Supports [OpenID Connect RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html). When sending a logout request to the IdP's `end_session_endpoint`, the parameters `id_token_hint` and `post_logout_redirect_uri` are supported for the logout request.

#### Limitations

The OIDC SSO module does not yet support the following:

* Requesting claims via the 'claims' query parameter, as per OIDC specs.
* Delegating authorization using OAuth-scopes; this currently requires a custom microflow for parsing of Access Tokens.
* Mobile apps.
* Controlling the configuration using constants requires an app restart.

The OIDC SSO module also has the following limitations:

* If an end-user accesses your app via a deeplink, the end-user is not already signed in, and you have configured multiple IdPs, only one IdP can be used to sign the end-user in.
* If you use both the [SAML](/appstore/modules/saml/) module and the OIDC SSO module in the same app, each end-user can only authenticate using one IdP.
* If OIDC SSO is used for API security, it does not validate the value of the `aud` claim, as suggested by [RFC 9068](https://datatracker.ietf.org/doc/html/rfc9068#section-4). Customers should prevent cross-JWT confusion by using unique scope values.
* The Admin screens have separate tabs for configuring clients that use the Client Credential grant for API security and for situations where your app is used for both SSO and API security. If the first version of your app uses only OIDC SSO for API security and you want to introduce SSO in a later version, the IdP configuration needs to be re-entered on the other tab.
* If your app uses the OIDC SSO module for both interactive sign-in and API security (access tokens), API calls and SSO sessions for the same end-user can overwrite each other's roles. This can result in missing or excessive privileges. To avoid this, host your APIs in a separate app from the one used for interactive sign-in. This limitation does not apply if API clients use the client credentials grant.

## Dependencies

The OIDC module requires your app to be using Mendix 9.0 or above.

It requires the following Marketplace modules to be included in your app:

* [Encryption](https://marketplace.mendix.com/link/component/1011) (for version 4.3.0 and below) – see [Encryption](/appstore/modules/encryption/) documentation.
* [Community Commons](https://marketplace.mendix.com/link/component/170) – see [Community Commons](/appstore/modules/community-commons-function-library/) documentation.
* [Nanoflow Commons](https://marketplace.mendix.com/link/component/109515) (for version 4.3.0 and below) – see [Nanoflow Commons](/appstore/modules/nanoflow-commons/) documentation. 
* [User Commons](https://marketplace.mendix.com/link/component/223053) (for version 3.0.0 and above)

    {{% alert color="warning" %}}
If you are using Mendix version 10.21.1, use User Commons module version 2.1.0 or upgrade to version 2.1.2. Version 2.1.1 of the module is a special release intended solely for Mendix version 10.21.0.
    {{% /alert %}}

* [Events](https://marketplace.mendix.com/link/component/224259) – see [Events](/appstore/widgets/events/) documentation (applicable to version 4.0.0 and above for Mx10 and version 3.3.0 and above for Mx9).
* [Mx Model reflection](https://marketplace.mendix.com/link/component/69) (for version 4.2.1 and below) – see [Mx Model Reflection](/appstore/modules/model-reflection/) documentation.

Versions below 2.3.0 also require [Native Mobile Resources](https://marketplace.mendix.com/link/component/109513) – see [Native Mobile Resources](/appstore/modules/native-mobile-resources/) documentation.

## Installation

If you are migrating from the community edition of the module ([OpenIDConnect Single Sign-on (OIDC, OAuth2, SSO)](https://marketplace.mendix.com/link/component/117529)), please refer to the [migration documentation](#migration) below.

1. [Add the OIDC SSO module into your app](/appstore/use-content/).
2. Add the necessary dependencies (as listed in the previous section) from the Marketplace, if they are not already included in your app.
3. Add the snippet **Snip_Configuration** in the **USE_ME** > **1. Configuration** folder of the OIDC SSO module to a page that is accessible to admin end-users of your app.
4. Replace all the layouts that end in `_REPLACEME` used in pages in this module with layouts from your own project. The layouts are in the **Implementation** > **Layouts** folder of the module. Use the [Find Usages](/refguide/find-and-find-advanced/#find-usages) command to find where they are used.
5. Follow the instructions in [Design-time App configuration](#app-configuration) to set up your app.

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

This section provides an overview of updates for the OIDC SSO module across different versions. It includes new dependencies, snippet replacements, and microflow renaming to ensure a smooth transition while migrating to higher module versions.

{{< expandable-table >}}

| Mendix Version | OIDC SSO Module Version | Important Migration Changes | Additional Information |
| --- | --- | --- | --- |
| 10.24.0 and above | 5.0.0 | - | Use `Token` as the parameter name in custom microflows or if you create a custom microflow based on `ACT_Token_CustomATPRetrieveRoles`. It was previously `AccessToken`. |
| | | | The microflow `ACT_ShowCusomExceptionMessage` has been renamed to `SUB_ShowCustomExceptionMessage`. |
| | | | New constant (`GlobalUserProvisioningMicroflow`) has been introduced. It specifies the qualified name of the global user-provisioning microflow that runs after login. |
| 10.24.0 and above | 4.7.0 | - | A new constant (`EnableAudienceValidation`) has been introduced for API security. Because it is enabled by default, you need to configure the **Resource path** and **Expected audience** value. You can disable audience validation, but Mendix does not recommend this. |
| 10.24.0 and above | 4.6.0 | - | New constant (`OIDC.NonceCookieSameSite`) has been introduced. |
| 10.24.0 and above | 4.5.0 | - | New Admin UI and new constants have been introduced. |
| | | | `Anonymous` module role has been removed. |
| | | | Supporting multi-domain using constant. See [Configuring Multi-Domain](#multi-domain) for more information. |
| 10.24.0 and above | 4.4.0 | Move the `Encryption.Encryptionkey` value to the `OIDC.Encryptionkey` constant. | Dependencies on the Encryption and Nanoflow Commons modules have been removed. <br> **Issued Tokens** tab has been removed from the OIDC Client Configuration page. |
| 10.24.0 and above | 4.3.0 | - | Supporting multi-domain and sub-path. |
| 10.24.0 and above | 4.2.1 | In version 4.2.1, automatic migration of the UserCommons has been removed. | Since migration steps were removed in 4.2.1, you must upgrade to OIDC SSO version 4.2.0 first to prevent data loss. This applies to the UserCommons, if you are migrating from any version below 3.0.0, always upgrade to 4.2.0 first, then move to the latest v4.2.1. |
| 10.21.01 and above | 4.2.0 | In version 4.2.0, the module no longer automatically executes the UserCommons migration in the startup microflow. The migration step has been moved to a dedicated microflow, which you can trigger via a widget. | The `ASU_STARTUP` microflow has been moved under the **USE_ME** folder. |
| 10.12.10 and above | 4.0.0 | Set `OIDC.ASU_OIDC_Startup` microflow as part of the after-startup microflow | From UserCommons 2.0.0, new users without IdP-specified time zone or language will use default App settings; existing users retain their previously set values. |
| | | For module version 4.0.0 and above, use User Commons module version 2.0.0 and above, and vice versa. | Deprecated Mx Model Reflection module; maintained for compatibility but will be removed in future versions. |
| | | | Default user roles in UserProvisioning will be assigned along with roles from the access token. |
| | | | The `OIDC.ACT_Account_RetrieveAccount` microflow, located in the **USE_ME** folder, has been removed as it is no longer required. |
| 9.24.18 and above | 3.2.0 | Select and refresh the Administration and System modules manually in the `MxModelReflection.MxObjects_Overview` page | Added a new heading for selected scopes: *Your app will request the following scopes at IdP*. |
| 9.24.2 and above | 3.1.0 | Set `OIDC.ASU_OIDC_Startup` microflow as part of the after-startup microflow | `OIDC.Startup` microflow renamed to `OIDC.ASU_OIDC_Startup` |
| 9.24.2 and above | 3.0.1 | Use `Snip_Login_Button` snippet instead of `Snip_Login_Automatic` | `Snip_Login_Automatic` snippet removed from the module |
| 9.24.2 and above | 3.0.0 (migrating to 3.0.0 and above) | Include [UserCommons](https://marketplace.mendix.com/link/component/223053) module as a dependency. | New UserCommons module |
| | | Set `OIDC.Startup` microflow as part of the after-startup microflow. | Assign UserProvisioning for existing IdP configurations. |

{{< /expandable-table >}}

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
| User | OIDC.User |

{{< /expandable-table >}}

{{< figure src="/attachments/appstore/platform-supported-content/modules/oidc/user-roles.png" alt="User roles tab showing Administrator and User roles with their assigned module roles" >}}

### End User Login When Using Single or Multiple IdPs

If a single Identity Provider (IdP) is configured in the OIDC SSO module, end users can be authenticated via the URL `https://<your-app-url>/oauth/v2/login`. When accessing the URL, users are automatically redirected to the configured IdP for authentication.

If multiple IdPs are configured in the OIDC module, the following two mechanisms are supported for selecting the IdP:

1. Depending on deeplink, your application logic may redirect to a IdP-specific endpoint.
2. In this mechanism, your end users make the selection. Your app logic can use the same URL (`<your-app-url>/oauth/v2/login`) to initiate authentication. End users will first be redirected to an IdP selection page, where they can choose the IdP they want to use for authentication.

{{% alert color="warning" %}}
From version 4.5.0, the `Anonymous` module role has been removed from the module and is no longer available. If you are using the module below V4.5.0 and `Anonymous` module role is enabled, configure **Role-based home page** and **Sign-in page** of the **Authentication** section to *none*.
{{% /alert %}}

### Configuring Navigation{#configure-nav}

The OIDC SSO module works without a specified sign-in page. Therefore, in the navigation section of your app, set **Sign-in page** (in the **Authentication** section) to *none*.

In addition, administrators will need to have access to configure OIDC and also manage end-users. You can do this by including the pages `Administration.Account_Overview` and `OIDC.OIDC_Client_Overview` into the app navigation, or a separate administration page.

If you are testing phone web and phone web offline locally, use the URLs `http://localhost:8080/?profile=Phone` and 
`http://localhost:8080/?profile=PhoneOffline`, respectively. For more information, see the [Example of profile selection](/refguide/mobile/introduction-to-mobile-technologies/progressive-web-app/#example-of-profile-selection) section of *Progressive Web App*.

Admins can view their own token using a snippet in their custom page. They can find this snippet under **OIDC > USE_ME > Snippet_Token_View**. The snippet displays the admin's decrypted and decoded Access token and ID token.

### Setting Encryption Key

Follow the instructions to [set an encryption key in the Encryption module](/appstore/modules/encryption/#configuration). For OIDC SSO V4.3.0 and below, set a constant called `Encryption.EncryptionKey` and assign it a random value 32-character value. Starting from version 4.4.0, set the encryption key in the `OIDC.Encryptionkey` constant using a random 32-character value. This key will be used to encrypt and decrypt values.

{{% alert color="info" %}}
While upgrading from V4.3.0 to V4.4.0 or above, ensure that any value currently stored in the `Encryption.Encryptionkey` is moved to the `OIDC.Encryptionkey` constant, otherwise, existing IdP client authentication will fail.  
{{% /alert %}}

## Configuring IdP{#idpconfiguration}

To connect your App with your IdP, you need to configure both your IdP (as described in the [Configure your App at your IdP](#configure_app_idp) section below) and your Mendix application. For the Mendix application setup, you can choose between two methods:

* [Runtime configuration of your IdP at your App](#runtime-idp-app)
* [Deploytime configuration of your IdP at your App](#deploytime-idp-configuration)

### Configure Your App at Your IdP {#configure_app_idp}

#### General OIDC Providers {#general-providers}

1. In your IdP, provision a new OpenID client application. You will receive a ClientID and Client Secret.
2. You will also need the OIDC configuration endpoint (for example: [https://accounts.google.com/.well-known/openid-configuration](https://accounts.google.com/.well-known/openid-configuration))
3. Register the following callback URL: `https://<your-app-url>/oauth/v2/callback`

#### Microsoft Entra ID Provider Configuration for APIs{#azure-portal}

This section gives some guidance for doing the necessary configurations at your entra ID provider to obtain access tokens containing the right authorization claims to secure your APIs.

If you do not set the access token up correctly, you will get access tokens containing default `aud` (audience) claims. The default audience is the Microsoft Graph API and so these access tokens cannot be validated by your API.

To get the Microsoft Identity Platform to issue access tokens you can pass to your API, you need to set up a custom scope in the App Registration’s **Expose an API** tab, and request that scope when you acquire the tokens. To do this, follow the steps below:

1. Open the **Expose an API** tab in the **App Registration** page of the Azure Portal.
1. In the **Expose an API** tab, set up a custom scope.
    The scope will be prefixed with your `Application ID URI`.
1. In the **API permissions** tab, assign the created scope to the application.
1. In the **App roles** tab, add the user roles you want to authorize using either the user role name, or the user role UUID. This adds the configured user roles to the roles claim in the access token.

By adding a custom claim to the App Registration’s Expose an API tab and requesting that scope when we acquire tokens, the Microsoft Identity Platform will now generate access tokens that can be validated using the `/jwks` URI.

#### Amazon Cognito Provider Configuration

For information about configuring Amazon Cognito for the OIDC SSO module, see [Amazon Cognito: Configuring Amazon Cognito](/appstore/modules/aws/amazon-cognito/#cognito-provider).

### Runtime Configuration of Your IdP at Your App {#runtime-idp-app}

This section describes how you can configure your IdP in your Mendix app using the Admin UIs provided by the OIDC SSO module. The **IdP Integration (OIDC)** screen offers two tabs:

* **IdPs for SSO and API security**: Use this more extensive configuration screen if you are implementing SSO and optionally API security.
* **IdPs for API security only**: Use this simpler configuration screen if you are configuring an IdP that is only used for API security (i.e., Client Credential grant). For more information, see the [API Security Configuration for Client Credential Grant](#client-credential-grant) section below.

You can configure your OIDC client using the app pages – see [General OIDC Clients](#general-oidc), [Microsoft Entra ID Client Configuration for APIs](#azure), and [Amazon Cognito](/appstore/modules/aws/amazon-cognito/). In version 2.3.0 and above, you can also use constants to configure your app at deployment time – see [Automated Deploy-time SSO Configuration](#deploy-time), below.

#### General OIDC Clients {#general-oidc}

In this case, the OIDC client is the app you are making.

1. Start your app, log in as an administrator, for example *demo_administrator*, and access the **IdPs for SSO and API security** setup page.
2. Add a **New** client configuration and give it an **Alias** so you can identify it if you have more than one client configuration. You can also **Edit**, **View**, **Delete**, **Toggle Active**, or **Make Default** the existing alias. 
3. On the **Endpoints** tab, add the well-known endpoint at **Automatic configuration URL**, and click **Import IdP-metadata** to auto fill the rest endpoints. Click **Next**.

    {{% alert color="info" %}} If the endpoint URL does not already end with `/.well-known/openid-configuration`, include it at the end. According to the specifications, the URL you need to enter typically ends with `/.well-known/openid-configuration`. {{% /alert %}}

    If you do not have an automatic configuration URL, you can fill in the other endpoints manually and click **Next**.

   {{< figure src="/attachments/appstore/platform-supported-content/modules/oidc/endpoints.png" alt="Endpoints tab with automatic configuration URL and endpoint fields" >}}

4. On the **General Configuration** tab, add **Client ID**. Client assertion is automatically set to **Client ID** and **Client secret**.

5. **Enable PKCE** for the best security practice. It is enabled by default. To disable it, select **No**.

6. Choose the **Client authentication method** – make sure that you select a method that is supported by your IdP. You can normally check this via the `token_endpoint_auth_methods_supported` setting on the IdP’s well-known endpoint. Also, ensure that the correct client authentication method is configured at the IdP when you register the client.

    The options are:
    * `client_secret_basic`: Your app will use the HTTP Basic Authentication scheme to authenticate itself at your IdP. This is the default. The `client_secret_basic` makes use of the `client-id` and `client-secret`.
    * `client_secret_post`: Your app will authenticate itself by including its `client_id` and `client_secret` in the payload of token requests. (Older versions of the OIDC SSO module used this method.)
    * `private_key_jwt`: This method introduced in version 4.1.0 and uses asymmetric key cryptography (algorithm) for authentication (also known as key pair based authentication). This is the best option for security. It has the following options to share your application's public key with your IdP. Choose the right option depending on your IdP's capabilities:
        * JWKS URI: This option assumes that your IdP can fetch the public key from the JWKS endpoint of your application. Most IdPs aupport this capability, and it is the preferred approach as it eliminates the need to manually exchange keys during the setup. When you select the *JWKS URI* from the **Exchange of public key**, configure the following fields:
            * **Key pair expiration days**: (default 90)
            * **JWT signing algorithm**: (default RS256)

        Once you **Save** the configuration, a key pair is automatically generated. Before you set up the private key authentication in your Mendix app, complete the JWKS configuration at your IdP. Check the documentation of your IdP for details. If you are using Okta, you can refer to the [Configuring JWKS at Your IdP (Okta)](#jwks-okta) section. 

        * X. 509 Certificate: This will use a certificate to transfer the public key of your application to the IdP. Choose this method if you are using Entra ID as your IdP. Once the configuration is ready, download the certificate in the `pre`, `cer`, or `cer` format. You can also download it by editing the configuration and clicking **Download**. It is supported from version 4.3.0 of the OIDC module.

            {{% alert color="info" %}}X. 509 Certificate supports only the RS256 Signing Algorithm. {{% /alert %}}

            {{% alert color="info" %}}If you regenerate the key pair for your existing configuration, make sure to download the updated certificate from the configuration edit page and upload it to the Azure portal to ensure successful authentication. {{% /alert %}}

    {{% alert color="info" %}}After a key renewal, some SSO requests may fail if your IdP does not immediately refresh its key cache. {{% /alert %}}

7. Add the **Client secret** if you choose `client_secret_basic` or `client_secret_post` as **Client authentication method**.

8. Select the **Scopes** expected by your OIDC IdP. The standard scopes are `openid`, `profile`, and `email`, but some IdPs may use different ones.

    * If you need refresh tokens for your end-users, you also need the `offline_access` scope.
    * Add other scopes as needed.

9. On the **Creating User** tab, select your **User creation microflow**. By default, this module will use standard OpenID claims to provision end-users in your app. Also included is a flow that uses the standard UserInfo endpoint in OIDC, which is useful in the case that your IdP uses opaque tokens. You can set up user provisioning by setting the following standard flows:

    {{< expandable-table >}}

    | Default Microflow | Use |
    | --- | --- |
    | OIDC_CustomUserParsing_Standard <br>(renamed from UserProvisioning_Standard) | It implements some standard OpenID claims to find/provision a user. |
    | OIDC_CustomUserParsing_UserInfo <br>(renamed from UserProvisioning_UserInfo) | It is similar as standard OIDC user parsing flow, except it works with identity providers that use `opaque` tokens. |
    | OIDC_CustomUserParsing_Salesforce <br>(renamed from UserProvisioning_Salesforce) | It offers an `id` endpoint that retrieves information about user. You can use OpenID token (`id_token`) to map user attributes. |

    {{< /expandable-table >}}

    In version below 3.0.0 of the OIDC SSO module, you can configure the timezone and language using the `OIDC_CustomUserParsing_Standard` and `OIDC_CustomUserParsing_UserInfo` microflow. However, in version 3.0.0 and above of the OIDC SSO module, you can set the timezone and language using any standard microflow.

    You can also use your own custom user entity to manage users of the app. See the section on [User Provisioning Using Your Custom User Entity](#custom_user_entity) for more information on what you can do to implement provisioning logic which fits your business needs. The module includes a Salesforce-specific example.

    {{% alert color="info" %}}Starting from UserCommons version 2.0.0, If the IdP does not specify the timezone and language for newly created users, these settings will be set according to default **App Settings** of your app. If no default is available, they remain unset. Existing users retain their previously set values.{{% /alert %}}

10. Click **Next** to open **Assigning Role** tab.

11. In the **Token Parsing**, you can choose the token you want to use for assigning user roles. The default is *ACCESS_TOKEN*.

12. Optionally, you can select the **Custom AccessToken processing microflow** if you want to use additional information from the OIDC IdP. This can be used, for example, to assign end-user roles based on information from the IdP – see [Dynamic Assignment of Userroles (Access Token Parsing)](#access-token-parsing) for more information.

    {{% alert color="info" %}}Starting from version 4.0.0 of the OIDC SSO, the default user roles in the UserProvisioning will be assigned alongside the roles parsed from the access token.{{% /alert %}}

Once you have completed these steps, the SSO-configuration is ready for testing. For more information, see the [Testing and troubleshooting](#testing) section.

{{< figure src="/attachments/appstore/platform-supported-content/modules/oidc/idp-config.png" alt="IdP Integration page showing configured Azure, AzureCertificate, and Auth0 providers" >}}

See the section [Optional Features](#optional) information on additional optional features you may want to implement.

#### API Security Configuration for Client Credential Grant {#client-credential-grant}

1. Start your app, log in as an administrator, for example, *demo_administrator*, and access the Client Credential setup page.
2. If you are using version 4.7.0 of the module, configure the **Resource path** and **Expected audience** value. Otherwise, the API security flow fails because audience validation is enabled by default.

    {{% alert color="info" %}}
The correct audience value for your API depends on the IdP you are using. For Entra ID, the **Expected audience** value also depends on how you registered your API in Entra ID. When using version 2 tokens, your application's client ID is the expected audience value. 

For example, in the **Manifest** of your Entra ID app:

* If `requestedAccessTokenVersion` is `2`, the audience value is the client ID of the application.
* If `requestedAccessTokenVersion` is `null`, the audience value is `api://<client-id>` of the application.
    {{% /alert %}}

1. If you have the **Automatic Configuration URL** (also known as the well-known endpoint), enter it and click **Import Configuration** to automatically fill the other endpoints.

    {{% alert color="info" %}}If the endpoint URL does not already end with `/.well-known/openid-configuration`, include it at the end. According to the specifications, the URL you need to enter typically ends with `/.well-known/openid-configuration`.{{% /alert %}}

    If you do not have an automatic configuration URL, you can fill in the other endpoints manually.
1. Optionally, you can select the **Custom AccessToken Parsing** microflow if you want to use additional information from the OIDC IdP. This can be used, for example, to assign end-user roles based on information from the IdP – see [Dynamic Assignment of Userroles (Access Token Parsing)](#access-token-parsing) for more information.
1. Click **Save**. Once you have completed these steps, the Client Credential Configuration is ready for testing.

#### Microsoft Entra ID Client Configuration for APIs {#azure}

For Entra ID access to APIs through an access token, in addition to the configuration described above, you can request the scope [configured in Azure portal](#azure-portal), described above, from the OIDC SSO UI configuration.

1. Start your app, log in as an administrator, for example *demo_administrator*, and access the **IdPs for API security only** setup page.
1. Add the custom scope which you [configured in Azure](#azure-portal) in **Available scopes**.
1. Save the configuration.
1. Edit the Entra ID configuration and add the custom scope to **Selected scopes**.

Now, you can acquire tokens which can be validated using JWKS URI.

#### Configuring Optional Claims for User Attributes in Microsoft Entra ID{#entra-optional-claims}

By default, Microsoft Entra ID does not include user attribute claims such as `given_name` and `family_name` in the ID token, even when the `profile` scope is requested. To make these claims available, add them as optional claims in the Entra App Registration:

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com/).
2. Go to **Entra ID** > **App registrations** and select your application.
3. In the left menu, select **Token configuration** and click **Add optional claim**.
4. Select **ID** as the **Token type**.
5. Select the claims you need, for example, `given_name` and `family_name`.
6. Click **Add**.

After completing these steps, the claims will be included in the ID token and will be available for attribute mapping in the Mendix OIDC SSO configuration.

{{% alert color="info" %}}
If `given_name` or `family_name` are present in your ID token after adding them as optional claims but do not appear in the **Add Claim** dropdown in the Mendix OIDC configuration, see [Creating IdP Attribute Manually](/appstore/modules/oidc/#creating-idp-attribute-manually) for steps to add these claims manually.
{{% /alert %}}

#### Amazon Cognito Client Configuration

For more information about configuring your app for OIDC with Amazon Cognito, see [Amazon Cognito: Configuring the Required Settings in Your Mendix App](/appstore/modules/aws/amazon-cognito/#cognito).

### Deploy-Time Configuration of Your IdP at Your App{#deploytime-idp-configuration}

#### Automated Deploy-Time SSO Configuration{#deploy-time}

In version 2.3.0 and above, you can configure the OIDC SSO module using app [constants](/refguide/constants/) rather than [using the app administration pages](#general-oidc). As the developer of an app using OIDC SSO, you can set default values. These values can be overridden using the app constants.

To enable the use of app constants to configure the OIDC SSO module, configure your app to run the Startup microflow in the OIDC module (`OIDC.ASU_OIDC_Startup`) as (part of) the [after startup](/refguide/runtime-tab/#after-startup) microflow.

Use the following security best-practices when setting up your constants:

* Set the [Export level](/refguide/configure-add-on-and-solution-modules/#export-level) for these constants to `Hidden` for security reasons.
* Mask your client_secret so the value is not visible in the Mendix Portal. For more information, see [constants](/developerportal/deploy/environments-details/#constants) of *Environment Details*.

The configuration you set through constants mirror the configuration described in [General OIDC Clients](#general-oidc), above.

{{% alert color="info" %}}
SSO configurations created using constants will be shown as read only on the **IdPs for SSO and API security** and **IdPs for API security only** setup page in the app.

The following error messages will be displayed when you try to edit or delete.

* error at edit: You cannot modify as it is created from deployment.
* error at delete: You cannot delete as it is created from deployment.
{{% /alert %}}

##### Customizing Default Deploy-time Configuration

By default, the `Custom_CreateIDPConfiguration` microflow in the **MOVE_ME** folder of the OIDC module uses the `Default_CreateIDPConfiguration` microflow. Review the microflow `Custom_CreateIDPConfiguration` in the **MOVE_ME** folder. This is where you can change the default IdP configuration at Deploytime Configuration.

In this configuration, you have several options to customize the Identity Provider (IdP) settings. Firstly, you can configure the IdP using constants. Additionally, the OIDC module supports further customization of the IdP configuration through the implementation of a custom microflow called `Custom_CreateIdPConfiguration`. This microflow returns a list of configured IdPs, which the OIDC module then uses to generate the necessary SSO configurations for multiple IdPs.

In this non-default configuration method, users have the flexibility to introduce your own constants by creating custom IdP configurations.

##### Deploy-Time IdP Configuration for SSO and API Security {#deploy-time-idps-for-sso-and-api-security-configuration}

{{% alert color="info" %}}
**IdPs for SSO and API security** configuration supports both Authorization code and Client Credential grant type.
{{% /alert %}}

The following constants are mandatory when creating an OIDC SSO IdP configuration:

* **ClientID** – the client id
* **ClientAlias** – the client alias
* **ClientSecret** – the client secret (see security best-practice, above)
* **AutomaticConfigurationURL** – the URL of the well-known endpoint (ending with `/.well-known/openid-configuration`)

For more information on creating user provisioning with constants, see the [Deploy-time User Provisioning Configuration](#custom-provisioning-dep) section below.

The following constants are optional:

* **ClientAuthenticationMethod** (*default: client_secret_basic*) – The client authentication method—the caption of OIDC.ENU_ClientAuthenticationMethod

    Examples: `client_secret_post`, `client_secret_basic`, or `private_key_jwt`

{{% alert color="info" %}}
when you set **ClientAuthenticationMethod** as `private_key_jwt`, you do not need to set **ClientSecret** constant.
{{% /alert %}}

* **JWTSignAlgorithm** (*default: RS256*) – JWT signing algorithm

    Example: `ES256`, `ES384`, `ES512`, `PS256`, `PS384`, `PS512`, `RS256`,`RS384`, and `RS512`

* **KeyPair_ExpirationDays** (*default: 90*) – Expiration time of key pair

    Example: `30`

* **CallbackResponseMode** (*default: Query*) – : the callback response mode — the caption of OIDC.ENU_ResponseMode

    Example: `Query`

* **CustomATP**: a custom access token processing microflow — the value of `CompleteName` in the mxmodelreflection$microflows table

    Example: `OIDC.Default_SAM_TokenProcessing_CustomATP`

* **CustomATPTokenType**: an optional deploy-time constant—when **CustomATP** is enabled, optionally, **CustomATPTokenType** can be set to `ID-TOKEN`. Default is `ACCESS-TOKEN`.

    Example: `ID-TOKEN`
    
* **CustomCallbackURL** – the custom callback URL

* **SelectedClaim** – selected claim values—multiple values can be separated by a space

    Example: `auth_time created_at`

* **SelectedScope** – selected scopes—multiple values can be separated by a space

    Example: `openid profile email`

* **UserParsing** (*default: OIDC_CustomUserParsing_Standard*) – the custom user provisioning

    Example: `OIDC_CustomUserParsing_Standard`

* **SessionEndPoint** – the end session endpoint

* **ACRValues** – selected ACRvalues—the selected Acr with multiple values separated by a space  

    Example: `acr1 acr2`

* **JWKConnectTimeout** (*default: 1000*) –  sets the maximum amount of time (in milliseconds) an application waits to connect to a remote JWKS endpoint before timing out

    Example: `1000`

* **JWKReadTimeout** (*default: 2000*) – maximum time (in milliseconds) the HTTP client waits for a response from the token server before aborting the connection

    Example: `1000`

* **UseAuthenticationToken** (*default: false*) – set to `true` defines whether to generate an authentication token

    Example: `true`
    
* **EnablePKCE** (*default: True*) – enables Proof Key for Code Exchange (PKCE)

* **OIDC.NonceCookieSameSite** (*default: Lax*) – specifies the `SameSite` attribute for the OIDC nonce cookie, controlling when the browser includes the cookie during authentication requests.

    Example: `None`

##### Deploy-Time IdP Configuration for API Security Only

{{% alert color="info" %}}
**IdPs for API security only** configuration supports Client Credential grant type only.
{{% /alert %}}

The following constants are mandatory when creating an OIDC SSO Client Credentials configuration:

* **ClientAlias** – the client alias
* **AutomaticConfigurationURL** – the URL of the well-known endpoint (ending with `/.well-known/openid-configuration`)
* **CustomATP** – a custom access token processing microflow—the value of `CompleteName` in the `mxmodelreflection$microflows` table
Example: `OIDC.Default_SAM_TokenProcessing_CustomATP`
* **IsClientGrantOnly** (*default: false*) – allow to create Client Credential Configuration in the application

    {{% alert color="warning" %}}When the `IsClientGrantOnly` constant is set to *true*, the OIDC SSO module considers the configuration as Client Credential grant configuration.
    {{% /alert %}}
* **EnableAudienceValidation** (Boolean) – If you are setting this as a true then make sure to set **Resource path** and **Expected audience** in the **Client Credential grant for API security** tab. When you create a [Published REST service](/refguide/published-rest-operation/) in your mendix app, you can find the resource path at the **Operations for resource 'data'** section. For more information, see the [API Security Configuration for Client Credential Grant](#client-credential-grant) section above.

## Configuring Multi-Domain {#multi-domain}

The OIDC SSO module supports multi-domain, enabling flexible deployment in multi-app or shared domain environments. When you enable multi-domain support, the module resolves the application URL from request headers rather than relying solely on the ApplicationRootUrl, allowing users to access the application through their custom domains.

To enable multi-domain support, set the `EnableMultiDomainSupport` constant to *True* in the [Acceptance Environment Details](/developerportal/deploy/environments-details/#constants) for Mendix Cloud. By default, this constant is set to *False*.

After enabling multi-domain support, configure the `AllowedHosts` constant to specify which custom domains are permitted. If you enable multi-domain support but leave `AllowedHosts` empty, the module redirects all users to the ApplicationRootUrl.

The `AllowedHosts` constant accepts a comma-separated or space-separated list of hostnames in the following formats:

* Exact match – `example.com` allows only that specific domain
* Subdomain wildcard – `.example.com` allows any subdomain of `example.com`
* Full wildcard – `*` allows any domain

## User Provisioning (End-User Onboarding)

Initially, your app will not have any end-users. You can onboard end-users into your app using one of the following mechanisms: 

1. Manual user creation: An admin user can manually create users in your app. The [Administration](/appstore/modules/administration/) module helps you implement this mechanism.
2. SCIM Protocol: Use the SCIM protocol to let your IdP create and/or deactivate end-users. The SCIM module helps you implement the mechanism. For more information, see [SCIM](/appstore/modules/scim/).
3. Just-in-Time (JIT) User Provisioning: In the JIT user provisioning, users will be created when they successfully log in via SSO. Both SAML and OIDC SSO support this mechanism. If you do not want JIT user provisioning, it is possible to disable it as described in the section [Runtime Configuration of End-user Onboarding](#custom-provisioning-rt) below.
4. Proprietary user provisioning: The Mendix Low-Code platform offers the flexibility to develop a customized user provisioning mechanism.

The OIDC SSO module supports two methods for configuration of JIT user provisioning:

1. Deploy-time configuration: this approach allows fully automated configurations in your CI/CD pipeline. Mendix recommends this approach for customers with an ever-growing portfolio of Mendix applications.
2. Runtime configuration: this approach may be preferable if you are not yet familiar with configuring various settings correctly. Additionally, this method is essential when connecting multiple IdPs to a single application.

### Configuring User Provisioning for Version 3.0.0 and Above

From version 3.0.0 of the OIDC SSO module, you can configure user provisioning at both deploy-time and runtime. Deploy-time configuration allows you to define constants for user provisioning during deployment. Runtime configuration enables just-in-time (JIT) user provisioning via the application UI.

By default, end-users are provisioned using the `Administration.Account` entity. To use a custom user entity, you can configure it through JIT onboarding via runtime settings or by defining constants in deploy-time configuration, as described below:

#### Deploy-Time Configuration of End-User Onboarding{#custom-provisioning-dep}

You can set up custom user provisioning by setting constants when you deploy your app. You do not need a local MxAdmin user to do the necessary configurations. This is an automatable configuration in the CI/CD pipeline. However, the configuration has the following limitations compared to setting up provisioning using a microflow or changing the settings at runtime:

* You need to restart your app to apply changes to the constants.
* You cannot set custom mapping of IdP claims to attributes of your custom user entity.

You can set up custom user provisioning by setting the following constants. You can set default values when you build your app, but you can override these in the app's environment.

{{< expandable-table >}}

| Constant | Use | Notes | Example |
| --- | --- | --- | --- |
| `CustomUserEntity` | a custom user entity | in the form `modulename.entityname` – a specialization of `System.User` | `Administration.Account` |
| `PrincipalEntityAttribute` | the attribute holding the unique identifier of an authenticated user | | `Name` |
| `PrincipalIdPAttribute` | the IdP claim which is the unique identifier of an authenticated user | | `sub` |
| `NamedUserIdentifier` | a user identifier added to the IdP configuration and used by the metering sidecar | | `email` |
| `AllowcreateUsers` | allows to create users in the application | *optional* | `True` |
| `Userrole` | the role that will be assigned to newly created users | *optional* - Default Userrole is assigned only at user creation <br> - User updates do not change the default role <br> - No bulk update for existing users when the default userrole changes | `User` |
| `UserType` | assigns user type to the created user | *optional* | `Internal` |
| `CustomUserProvisioning` | a custom microflow to use for user provisioning | *optional* – in the form `modulename.microflowname` – the microflow name must begin with the string `UC_CustomProvisioning` | `Mymodule.UC_CustomProvisioning` |
| `DisableMxAdmin` | deactivates Mx admin | *optional* | `True` |

{{< /expandable-table >}}

{{% alert color="info" %}}
You may have a requirement that users log in to your application only via SSO. However, when you deploy your app on the Mendix Cloud, the platform may still create an MxAdmin user with a local password. From version 2.1.0 of the UserCommons module, if the flag for the `DisableMxAdmin` constant is set to `True`, the MxAdmin user will be deactivated via the startup microflow `ASU_UserCommons_StartUp`.
{{% /alert %}}

#### Runtime Configuration of End-User Onboarding{#custom-provisioning-rt}

By default, users are provisioned by the [Default User Provisioning Configuration](#default). Optionally, you can customize user provisioning by [Modifying Default Attribute Mapping](#modify-default), [User Provisioning Using Your Custom User Entity](#custom_user_entity), or [User Provisioning Using a Microflow at Runtime](#microflow-at-runtime).

You can set up just-in-time user provisioning as follows:

1. Sign in to the running app with an administrator account.
2. Navigate to the `OIDC.OIDC_Client_Overview` page, which is set up in the app navigation.
3. In the **IdPs for SSO and API security** tab, click **New**,  or **Edit** the existing alias, and access the **Creating User** tab.

The following fields are available for the user provisioning configuration.

* **Allow the module to create users?** – this enables the module to create users based on configurations of JIT user provisioning and attribute mapping. When disabled, it will still update existing users. However, for new users, it will display an exception message in the log.
    * By default, the value is set to *Yes*.

* **User Provisioning Extension** – Optionally, you can select the microflow in the **User Provisioning Extension** field to use custom logic for user provisioning. For more information, see the [User Provisioning Using a Microflow at Runtime](#microflow-at-runtime) section below.

* **User Type** – this allows you to configure end-users of your application as internal or external. It is created upon the creation of the user and updated each time the user logs in. It is a setting configured per IdP. If two IdPs are connected, one IdP may have the user type set to *Internal* while the other may have the user type set to *External*.
    * By default, the value is set to *Internal*.

* **Custom user entity (extension of System.User)** – the Mendix entity where you will store and look up the user account. If you are using the [Administration module](https://marketplace.mendix.com/link/component/23513), this would be `Administration.Account`.

* **User metering named identifier** – To facilitate upcoming enhancements to the platform, you need to perform some configuration so that Mendix can correctly identify end-users. Correct identification is crucial for ensuring consistent and accurate end-user metering and deduplication of end-users across multiple applications in your landscape. For this reason, the UserCommons module features the **User Metering Named Identifier** entity in version 2.2.0 and above. If you have a multi-app internal user license or an external user license, you must persist the same value for the same end user across different apps, regardless of which modules you use. In most cases, the end user's email address is a good choice. Currently, Mendix uses the `system.user.name` to identify users, it will use the **User Metering Named Identifier** instead, unless it is not populated. For accurate user metering, you do not need to change what value is persisted in the `system.user.name`. You can continue to persist whatever value you are using there today. The `system.user.name` is often used for technical user identifiers, for example, the `oid` value when using the OIDC SSO module. For more information, see [Guidance on User Identifier](#guidance-user-identifier). Both `system.user.name` and `userCommons.NamedUserIdentifier.value` has a uniqueness constraint for the named user identifier. This means an app cannot have two users who share the same identifier value. Also, both fields are case sensitive. For more information on case sensitivity, refer to [Best Practices for Choosing and Implementing a Cross-App User Identifier](/developerportal/deploy/implementing-user-metering/#guidelines-for-unique-user-identification-deduplication).

* **Attribute Mapping** – Under **Attribute Mapping**, for each piece of information you want to add to your custom user entity, select an **IdP Attribute** (claim) and specify the **Configured Entity Attribute** where you want to store the information.

    Note the following:

    * You cannot use the IdP claim, which is the primary attribute identifying the user, and you cannot use the attribute you set in **The attribute where the user principal is stored**.
    * You can map only one IdP claim to a Custom user Entity attribute.
    * The **IdP Attribute** is one of the fixed claims supported by the OIDC SSO module.
    * IdP Attributes(Claims) cannot be of type enum, autonumber, or an association.

* **The attribute where the user principal is stored** – a unique identifier associated with an authenticated user.
* **Default user role** (optional) – the role that will be assigned to newly created users. This is optional and will be applied to all IdPs. You can select any user role as a default or keep the field empty. User provisioning does not allow you to assign user roles dynamically. It can only set a default role. If you need additional user roles, use the Custom AccessToken processing microflow to assign multiple roles. For more information, see the [Dynamic Assignment of Userroles (Access Token Parsing)](#access-token-parsing) section below.
    * By default, the value is set to *User*.

Click **Next** to save the configuration. 

{{< figure src="/attachments/appstore/platform-supported-content/modules/oidc/user-provisioning.png" alt="Creating User tab with user creation microflow, attribute mapping, and default user role settings" >}}

{{% alert color="info" %}}
If you are using module version 3.2.0 and below, you will need to refresh the module containing your microflow as described in the [Installing Mx Model Reflection](/appstore/modules/oidc/#mxmodelreflection) and select the microflow in the **Custom UserProvisioning** field.
{{% /alert %}}

##### Default User Provisioning Configuration{#default}

If the standard configuration meets your needs and your application does not have special user management requirements, you can use the default user provisioning.

In the default configuration, the custom user entity is set as `Administration.Account`, the principal attribute is set as `Name`, and the default attribute mapping is provided.

{{< expandable-table title="Attribute Mapping" >}}

|  IdP Attribute       | Configured Entity Attribute |
| -------------------- | --------------------------- |
| email                | Email                       |
| name                 | FullName                    |
| sub                  | Name                        |

{{< /expandable-table >}}

##### Modifying Default Attribute Mapping{#modify-default}

You may need a different or custom attribute mapping, for example, if you are configuring OIDC SSO and SCIM together and need a common identifier. For more information, see the [User Identifiers in the OIDC and SCIM Protocols](#user-identifiers-in-the-oidc-and-scim-protocols) section below.

In this case, you can modify the default attribute mapping.
To do so, change the default **IdP Attribute** or the **Configured Entity Attribute** by editing the mapping.

##### Creating IdP Attribute Manually

IdP attributes will be automatically created from the list of `claims_supported` at the well-known endpoint. The module also allows manual creation of IdP attributes through the following steps:

1. In the **Creating Users** tab, click **Add Claim** to add a new mapping.
2. In the **Add Claim Map** dialog, click **Search**.
3. Under the **Claims for claim entity attribute**, click **New** to create a new claim.
4. Provide **Claim Name** and **Friendly Name**, and click **Previous**.
5. In the **IdP Attribute**, select the newly created claim from the dropdown, and click **Save**.

Select the required attribute to use it in your mapping.

{{% alert color="info" %}}
If you are using Microsoft Entra ID and the expected claims (such as `given_name` or `family_name`) do not appear in the **Add Claim** dropdown, this is because Entra does not advertise these claims in its discovery endpoint. To make them available, add them as optional claims in the Entra App Registration's **Token configuration** tab. For more information, see the [Configuring Optional Claims for User Attributes](#entra-optional-claims) section.

After adding the optional claims to the Entra App Registration, use one of the following options to get the claims in the **Add Claim** dropdown:

* Search for the claims: Follow the steps above and provide **Claim Name** and **Friendly Name** (optional claims configured in the Entra App Registration). Click **Previous**, find the newly added, optional claims and add them. 
* Add claims to the default setup: Add the claims to the `SUB_DefaultUserProvisioning` microflow, then map them:
    1. In the `SUB_DefaultUserProvisioning` microflow, add a `CreateClaim` activity for `family_name`, `given_name`, or any custom attribute configured in the Entra App Registration to populate in the token. To reuse an existing activity, copy a `CreateClaim` activity from the same microflow and update the claim name value.
    2. Click **Add Claim** and select `family_name` or `given_name` from the **IdP Attribute** dropdown.
    3. Map to the **Custom Entity Attribute** and click **Save**.
{{% /alert %}}

##### User Provisioning Using Your Custom User Entity{#custom_user_entity}

If you want to use your custom user entity, which is a specialization of the `System.User` entity to store user information, select it in the **Custom user Entity (extension of System.User)** field by replacing the `Administration.Account` entity.

To configure custom JIT user provisioning, set up the fields listed in the [Runtime Configuration of End-user Onboarding](#custom-provisioning-rt) section above and save the configuration.

{{% alert color="info" %}}
If you connect multiple IdPs to your Mendix app, you can use separate custom user entities for each IdP, each with its own attribute mapping. In addition, each IdP configuration can have its own default user role and its own JIT user provisioning configuration, rather than being applied across all IdPs.
{{% /alert %}}

##### User Provisioning Using a Microflow at Runtime{#microflow-at-runtime}

If you want to use a custom user entity that is not a specialization of the `System.User` entity, you can:

* Configure a subclass of `System.User` as the Just In Time Provisioning entity.
* Build a custom microflow (e.g., `UC_CustomProvisioning`) to create or handle your user provisioning logic based on your specific requirements.

Select it in the **Creating Users** tab. The custom microflow name must begin with the string `UC_CustomProvisioning` and requires the following parameters:

* **UserInfoParameter(UserCommons.UserInfoParam)**: A Mendix object containing user claims information through its associated objects. You can use this parameter to retrieve user provisioning configuration information.
* **User(System.User)**: A Mendix object representing the user to be provisioned. Ensure that the selected microflow matches this parameter signature.
* The microflow must return a `System.User` object to ensure proper user provisioning and updates. It will be executed after user creation or the update of the user. However, starting from version 2.0.0 of the UserCommons module, this is no longer mandatory.
* If you have added a new microflow, you need to refresh the module containing your microflow as described in the [Mx Model Reflection](/appstore/modules/model-reflection/).

### Configuring User Provisioning for Version 2.4.0 and Below

The section below shows the methods to configure user provisioning when using OIDC module version 2.4.0 or below.

#### Default User Provisioning

By default, the `CUSTOM_UserProvisioning` microflow in the **USE_ME** > **1. Configuration** folder of the OIDC module uses the `OIDC_CustomUserParsing_Standard` microflow. This applies to the following mapping:

{{< expandable-table >}}

| ID-token Provided by your IdP | Attribute of `Administration.Account` Object |
| ----------------------------- | -----------------------------                | 
| sub                           | Name                                         |
| name                          | Fullname                                     |
| email                         | Email                                        |

{{< /expandable-table >}}

{{% alert color="warning" %}}
Do not change the `UserProvisioning_StandardOIDC` microflow. This may cause problems if you upgrade to a newer version of the OIDC SSO module. Apply customizations to the `CUSTOM_UserProvisioning` microflow only.
{{% /alert %}}

From version 5.0.0 of the module, the `GlobalUserProvisioningMicroflow` constant specifies the qualified name (`Module.Microflow`) of the global user-provisioning microflow that runs after login. The default value is `OIDC.CUSTOM_UserProvisioning`. The module calls this microflow dynamically, so you can substitute your own flow without modifying the OIDC module. The target microflow must accept an OAuthToken parameter of type `OIDC.Token` and return a `System.User` object.

#### User Provisioning Using a Microflow{#custom-provisioning-mf}

{{% alert color="warning" %}}
Since this feature is deprecated from version 3.0.0 of the module, you can do the custom user provisioning at runtime or deploy-time. For more information, see the [Runtime configuration of end-user on-boarding](#custom-provisioning-rt) and [Deploy-time configuration of end-user on-boarding](#custom-provisioning-dep) sections above.
{{% /alert %}}

Review the microflow `CUSTOM_UserProvisioning` in the **USE_ME** > **1. Configuration** folder of the OIDC module. This is where you can change the way that end-users are provisioned in your app. The OpenID token is passed to the microflow as a parameter. Use this object to find an existing, or create a new `System.User` object for the end-user. This is set as the return value of the microflow. You can find examples included in the **USE_ME** > **1. Configuration** > **User Provisioning Examples** folder.

Make a single call from `CUSTOM_UserProvisioning` to your own module where you implement the provisioning flow you need. This way, it will be easy to install new versions of the OIDC SSO module over time without overwriting your custom provisioning.

The OIDC SSO module supports multiple IdPs. Since each provider can provide user data in a different format, you may want to use multiple provisioning flows. See the microflow `UserProvisioning_Sample` for an example and details on how to do this.

### Evaluating Multiple User Matches

Review the custom microflow `evaluateMultipleUserMatches` in the **USE_ME** folder. The module tries to find the user corresponding to the given username. This microflow is triggered when multiple matching `System.User` records are found.

You can customize this microflow to determine the correct user. The resulting user instance will be signed in to the application and passed on to any other microflow. However, Mendix recommends using the provided unique entity attribute only. For example, `System.User.Name`.

### User Identifiers in the OIDC and SCIM Protocols

This section provides an overview and general guidance on User Identifiers, essential for understanding how they function in the OIDC and SCIM protocols. It is particularly relevant for Entra ID customers to ensure proper implementation and alignment of User Identifiers.

#### Overview of User Identifier

When using OIDC SSO with Entra ID, user identifiers need to be configured correctly to ensure forward compatibility, especially if you plan to introduce the SCIM module in your application. If you are using OIDC SSO with Entra ID, you can refer to the [Microsoft documentation on attribute mapping](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/customize-application-attributes).

Entra ID uses two immutable identifiers for a user:

* The user’s object ID: The user's object ID uniquely identifies a user, making it ideal for crosslinking users across different applications. For example, B2E applications used across the company can use the object ID as a unique identifier.
* The user’s pairwise unique identifier: It is also known as a locally unique identifier and is derived from the combination of the user's object ID and the application's identifier. This means it cannot be used to crosslink a user across different applications. For example, applications that need additional privacy can use locally unique identifiers to avoid cross-linking of users.

Role of user identifiers in OIDC and SCIM protocols:

* OIDC protocol can use both types of identifiers based on the use case:

    * The ID token contains a `sub` claim, which includes the pairwise unique identifier (locally unique identifier).
    * The ID token also contains an `oid` claim, which includes the user’s object ID.

* SCIM:

    * In the SCIM protocol, you typically want to use the object ID to identify a user. It is used as the value for the `externalID` claim in SCIM payloads by default.

#### Guidance on User Identifier{#guidance-user-identifier}

The default behavior for the OIDC SSO module is to persist the value of the `sub` claim in the system.user.name attribute. This is not forward-compatible with the introduction of SCIM. Therefore, for B2E applications connected with Entra ID for SSO, Mendix recommends the following:

* For any new application, use the `oid` claim as a user identifier by modifying the user provisioning flow. This will allow you to introduce SCIM.
* For existing applications that do not persist user-specific application data (other than system.user or administration.account), modify the user provisioning flow to use the `oid` claim instead of the `sub` claim. Delete all `system.user`, and `administration.account` records to remove old user data. This will re-provision the users, allowing you to introduce SCIM.
* For existing applications that do not need to use SCIM, you can continue to use the default `sub` claim value or any other claim, such as `preferred_username`.
* For existing applications where you want to introduce SCIM, you need to define a migration strategy for the identifiers.

#### Configuring `oid` Claim in the OIDC SSO

By default, the well-known endpoint (**Automatic configuration URL**) does not include the `oid` claim in its metadata. You need to manually configure the `oid` claim in the **Creating Users** tab of the OIDC SSO configuration using the steps below:

1. Go to **Attribute Mapping** and click **Add Claim**.
2. Select **Search**  and click **New**.
3. Create an `oid` claim and map it to the Entity Attribute.

## API Authentication {#api-authentication}

You can create your own APIs within your Mendix app and secure the end point over OIDC using a custom authentication microflow. To do this:

1. Create a REST API endpoint which needs to be secured.
2. Use **Custom** as the authentication method to secure the endpoint with an access token.
3. Select the `OIDC.APIAuthentication` microflow from the **OIDC.APIAuthentication** folder of the module which has `HTTPRequest` as the input and returns `System.User` as the output.

The `APIAuthentication` microflow only requires a valid OAuth access token issued by your IdP. It works regardless of the grant or flow the client used to obtain the token, for example, the client credentials grant or the authorization code grant (SSO).

### Using `APIAuthentication` with the Client Credentials Grant

The client credentials grant type is used when applications request an access token to access their own resources, rather than on behalf of a user. In this case, the API call is made on behalf of a client. To use it:

1. Request an Access Token using `/token` endpoint.
2. Access the Secured API Endpoint
3. `APIAuthentication` will validate the token and extract the claims.
4. The OIDC SSO module checks 
    * if the `sub` claim (which contains the `client-id`) is present in the access token. If it is not, the module will verify the `client_id`, `appid`, or `cid` parameters. If none of these are found, it will throw an exception message.
    * if the `audiencevalidationenabled` is true then verify the resource path and expected audince based on the configured values.
5. Create a new user using the client ID from the token if one does not already exist.

{{% alert color="info" %}}

By default, the OIDC SSO module uses the **IdPs for API security only** configuration. If it is not available, it will use the **IdPs for SSO and API security** configuration.

{{% /alert %}}

### Using `APIAuthentication` with the Authorization Code Grant {#authorization-code-grant}

When a client obtains an access token through the authorization code grant (SSO), the API is called on behalf of a user. `APIAuthentication` validates the access token in the same way as for the client credentials grant.

{{% alert color="info" %}}
Because the API is called on behalf of a user, that user must already be known in your app. You can onboard users using the [SCIM](/appstore/modules/scim/) module or through just-in-time provisioning during SSO. For more information, see [User Provisioning (End-User Onboarding)](#user-provisioning-end-user-onboarding).
{{% /alert %}}.

## Optional Features{#optional}

### Performing API Calls on Behalf of an Authenticated User

You might want to make API calls to other apps/services on behalf of the end-user. As you have used the OIDC module to authenticate the end-user to your app, your app also has an access token for this end-user.

If the API supports OAuth and/or OIDC, you can use this access token to propagate the end-user's identity to the API so the API does not need to have a user identifier in the payload. To do this, the API needs to:

* accept OAuth bearer tokens in the HTTP `Authorization` request header field, as per [section 7 of RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749#section-7)
* accept Access Tokens from the same IdP where your user was authenticated
* parse the Access Token as JWT (as suggested by [RFC 9068](https://datatracker.ietf.org/doc/html/rfc9068) – although your Access Tokens do not necessarily have to be fully compliant with that RFC) or be able to invoke the UserInfo endpoint (as suggested by the [OIDC specs](https://openid.net/specs/openid-connect-core-1_0.html#UserInfo))

Access tokens have a short lifespan for security reasons, so you need to ensure that it has not expired. If the access token has expired, you can retrieve a new one using the refresh token that was acquired together with the access token.

The OIDC SSO module contains microflows that do this for you. These microflows all make use of the `OIDC.Token` object that contains both the Access Token (from OAuth protocol) and the ID-token (from the OIDC specs).

You can find the following microflows in the **USE_ME** > **Make Authorized API Calls** folder of the OIDC module.

#### DELETE

Takes as input:

* **Location** – a string containing the URL you want to do the DELETE on
* **Request** – a string containing the content of the DELETE request (most likely a formatted JSON)
* **Token** – the `OIDC.Token` object that should be used for authentication, typically retrieved via the `Token_Account` association (to find the token of the current user/session)

The microflow returns an object of type `System.HttpResponse`. This could indicate an error.

#### GET

Takes as input:

* **Request** – a string containing the URL you want to GET data from
* **Token** – the `OIDC.Token` object that should be used for authentication, typically retrieved via the `Token_Account` association (to find the token of the current user/session)

The microflow returns an object of type `System.HttpResponse`. This could indicate an error.

#### PATCH

Takes as input:

* **Location** – a string containing the URL you want to do the PATCH on
* **Request** – a string containing the content of the PATCH request (most likely a formatted JSON)
* **Token** – the `OIDC.Token` object that should be used for authentication, typically retrieved via the `Token_Account` association (to find the token of the current user/session)

The microflow returns an object of type `System.HttpResponse`. This could indicate an error.

#### POST

Takes as input:

* **Location** – a string containing the URL you want to do the POST on
* **Request** – a string containing the content of the POST request (most likely a formatted JSON)
* **Token** – the `OIDC.Token` object that should be used for authentication, typically retrieved via the `Token_Account` association (to find the token of the current user/session)

The microflow returns an object of type `System.HttpResponse`. This could indicate an error.

#### PUT

Takes as input:

* **Location** – a string containing the URL you want to do the PUT on
* **Request** – a string containing the content of the PUT request (most likely a formatted JSON)
* **Token** – the `OIDC.Token` object that should be used for authentication, typically retrieved via the `Token_Account` association (to find the token of the current user/session)

The microflow returns an object of type `System.HttpResponse`. This could indicate an error.

### Dynamic Assignment of Userroles (Access Token Parsing){#access-token-parsing}

With the OAuth/OIDC protocol, access tokens can be opaque or can be a JSON Web Token (JWT).
If you are just delegating authentication for your app to the IdP you will not need to know the contents of the access token.

If you want to use the information in an access token which is a JWT, you need to parse the access token in a microflow. For example, you may want to assign user roles in your app based on the contents of the access token JWT.

* The OIDC module provides you with default microflows for parsing access tokens from the following IdPs:

    * Siemens SAM – in this case the `sws.samauth.role.name` claim is interpreted—for example:

        ```json
        "sws.samauth.role.name": [
        "c1c31b36-2779-4ddd-a6e7-eaff22ad382c"
        ]
        ```

    * Microsoft Entra ID – in this case the `roles` claim is interpreted, using the roles claim in the access token—for example:

        ```json
        "roles": [
        "c1c31b36-2779-4ddd-a6e7-eaff22ad382c"
        ]
        ```

If you are using another IdP or want to use a different claim, you can create a custom microflow to parse the access token.

To parse access tokens, you need to do the following:

1. Create a secure REST API endpoint following the instructions in [API Authentication](#api-authentication), above.
1. Run your app and sign in as an administrator, for example `Demo_administrator`.
1. Configure the client information in the OIDC Client configuration screen.
1. Select the appropriate microflow to parse the access token in the **Custom AccessToken processing microflow** when performing [Runtime Configuration of Your IdP at Your App](#runtime-idp-app). If you have added a new microflow, you will need to refresh the module containing your microflow as described in [Installing Mx Model Reflection](#mxmodelreflection).

{{% alert color="info" %}}Starting from version 4.0.0, the default user roles in user provisioning will be assigned alongside the roles parsed from the access token.{{% /alert %}}

#### Parsing SAM Access Tokens

{{% alert color="info" %}}
This section is only relevant if you are a Mendix partner and you want to integrate your app with the Siemens SAM IdP.
{{% /alert %}}

To parse of SAM access tokens you need to do the following when performing [Runtime Configuration of Your IdP at Your App](#runtime-idp-app):

1. Select *OIDC.Default_SAM_TokenProcessing_CustomATP* as the **Custom AccessToken processing microflow**.

    {{< figure src="/attachments/appstore/platform-supported-content/modules/oidc/sam.png" alt="Access Token Parsing configuration with SAM token processing microflow selected" >}}

2. Add the scopes `sam_account`, `samauth.role`, `samauth.tier`, and `samauth.ten` to the **Selected Scopes** in the OIDC Client Configuration.
3. Configure the user roles in your app to match the roles returned by SAM. End-users will be given the matching role when they sign into the app. If the role in the SAM token is not found in the Mendix app the end-user will be given the role `User`.
4. Save the configuration.

#### Parsing Tokens from Microsoft Entra ID

The OIDC SSO module provides a default access token parsing microflow for Entra ID. To use it, select the appropriate access token parsing microflow:

* For Entra ID, the default access token parsing microflow is `OIDC.Default_Azure_TokenProcessing_CustomATP`.

To confirm that the authorization is working, get an access token from your Entra ID IdP and pass it to the API Endpoint using the authorization header.

{{% alert color="info" %}}
From version 4.3.0 of the OIDC SSO module, optionally, you can select `ID-TOKEN` as a **Custom ATP Token Type** for all custom access token parsing. Default is `ACCESS-TOKEN`.
{{% /alert %}}

#### Parsing Access Tokens From Mendix OIDC Provider

The OIDC SSO module version 2.3.0 and above provides a default access token parsing microflow to use when you are authenticating using the [OIDC Provider](/appstore/services/oidc-provider/) module as your IdP.

To parse the OIDC Provider access tokens you need to do the following when performing OIDC Client Configuration:

1. Select `OIDC.Default_MendixOIDCProvider_TokenProcessing_CustomATP` as the **custom AccessToken processing microflow**.

2. Add the scopes `openid` and the ModelGUID or Name to the **Scopes** in the OIDC Client Configuration. The ModelGUID will look something like `53f5d6fa-6da9-4a71-b011-454ec052cce8`.

    If any one of the selected scopes of OIDC SSO matches with OIDC Provider Scopes then the user role is created. If you specify extra scopes those scopes are ignored.

3. Make sure that the app acting as OIDC Provider returns the right user roles for the end-users of your app. End-users will be given the matching role when they sign into the app. If the role in the OIDC Provider token is not found in the Mendix app the end-user will be given the user role `User`, but will not be given access to application.

4. Save the configuration.

To confirm that the authorization is working, get an access token from your OIDC Provider IdP and pass it to the API Endpoint using the authorization header.

#### Parsing Access Tokens Using a Custom Microflow{#custom-parsing}

If you choose to implement your own microflow to parse an access token, the microflow name must contain `CustomATP`, for example `CustomATP_MyTokenParser`. This is how you can parse access tokens issued by IdPs such as Microsoft Entra ID.

{{% alert color="info" %}}
If you are using Microsoft Entra ID, ensure you have followed the instructions for getting valid tokens in [IdP Configuration](#idpconfiguration), above.
{{% /alert %}}

You can find a sample microflow for parsing access tokens, `OIDC.ACT_Token_CustomATPRetrieveRoles` in the OIDC module.

Your custom microflow should use the access token or ID-token to create a list of user roles. Your token will contain one of the following:

* the UUIDs of the user roles in your app which map to the `System.UserRole/ModelGUID` attribute
* the name of the user role in the app, which can be used to find the `System.UserRole` within the app itself using the `Name` attribute

For version 2.0.0 and above of the OIDC SSO module, your custom microflow takes the access token as the parameter. Use this access token to determine the roles the user has within your app when signed in using the OIDC module. These should be returned as a list of objects of type `OIDC.Role`.

For versions of the OIDC SSO module below 2.0.0, the process is a bit more complicated. The custom microflow has an `Administration.Account` object as the parameter and must do the following:

1. Retrieve the access token of the account.
1. Use the access token to determine the roles the user has within your app when signed in using the OIDC module.
1. Convert these roles to a list of objects containing the user role.
1. Return a list of objects of type `System.UserRole`.
1. Invoke the `SUB_Update_OIDCUserRole` in the **SAM** folder of the OIDC module to associate the current user with the correct user roles in your app.

For all versions of the OIDC SSO module, once you have created the microflow (for example `CustomATP_xxx`), you must do the following:

1. Refresh the module containing your microflow as described in [Installing Mx Model Reflection](#mxmodelreflection).
1. Select your microflow (for example, *CustomATP_xxx*) as the **custom AccessToken processing microflow**.

{{% alert color="info" %}}
If your microflow is not correctly implemented you will be told that **Authentication failed!** and will see errors in the log under the OIDC log node.
{{% /alert %}}

### Configuring Login Redirection

This section describes how to configure the application's `login.html` page to initiate authentication using the OIDC SSO module. By default, the Mendix `login.html` page does not automatically start the OIDC authentication flow. To enable users to sign in with an OIDC identity provider, you can configure the login page to either automatically redirect users to the identity provider or allow users to choose between local authentication and OIDC SSO.

#### Automatic Redirection

To enable authentication using the OIDC SSO module, replace the default `login.html` with the content of <a href="/attachments/appstore/platform-supported-content/modules/oidc/login-automatic.txt" target="_blank">login-automatic.txt</a> file and save it as `login.html`. Use this option when all users should be directly redirected to the OIDC Identity Provider.

#### Manual Redirection

For manual redirection, replace the default `login.html` with the content of <a href="/attachments/appstore/platform-supported-content/modules/oidc/login-manual.txt" target="_blank">login-manual.txt</a> file and save it as `login.html`. Use this option when users should choose between login in using local credentials and login via OIDC SSO.

#### Using Page and Microflow URLs with OIDC SSO{#page-microflow-url}

Page URLs and Microflow URLs are supported with OIDC SSO for Mendix version 10.6 and above. To do this, follow the steps below:

1. Redirect users to the OIDC authentication flow using either automatic or manual redirection, allowing them to authenticate through the OIDC login page.
2. After successful login, the user is directed to the desired page using page URLs and microflow URLs within the application.

If you are building a new app using the OIDC SSO module (Mendix version 10.6 and above) and you are using Page URLs and Microflow URLs, follow the same steps as above.

The Page and Microflow URLs fully support multiple IdPs, allowing users to trigger the login and choose the IdP on the OIDC login page.
For more information, see the [Migrating to Page and Microflow URLs](/appstore/modules/deep-link/#migrate-page-micro) section of the *Deep Link*.

Starting from Studio Pro 10.9.0, you can use the primitive parameters as **Query string** parameters in microflows. Check the checkbox in the parameter table to configure a microflow parameter to use as a **Query string** parameter.
For more information, see the [URL](/refguide/microflow/#url) section of the *Microflow Properties*.

#### Using Deep Link Module{#using-deep-link}

{{% alert color="warning" %}}
The Deep Link module has been deprecated from Studio Pro 10.6 and replaced by [page URLs](/refguide/page-properties/#url) and [microflow URLs](/refguide/microflow/#url).
For instructions on migrating to page and microflow URLs, see the [Using Page and Microflow URLs with OIDC SSO](#page-microflow-url) section above.
{{% /alert %}}

To use OIDC SSO module in conjunction with the Deep Link module (for Mendix 9), you can choose between the following methods of selecting an IdP:

* You need to set the `LoginLocation` constant of the Deep Link module to the `/oauth/v2/login?cont=`.
* You can also specify which IdP should be used by adding the alias (`MyIdPAlias`) to the `LoginLocation`: `/oauth/v2/login?idp={MyIdpAlias}&cont=`. For example, `/oauth/v2/login?idp=Google&cont=`. This setting will apply to all deeplinks in your app.

The Deep Link module does not have full support for multiple IdPs, so it can only trigger logins at one IdP. If you do not specify which IdP you want the Deep Link module to use, it will use the default IdP.

### Logging Out

A standard log out action will end an end-user's Mendix session, but will not end their SSO session. If you want to allow your app's end-users to log out, you can add a menu item or button that call the nanoflow `ACT_Logout`. This nanoflow will end the local session in your app and, if applicable, request the connected IdP to terminate the user's session there as well.

During this process, the user's browser will be redirected to the IdP, logging them out of both your Mendix app and the IdP. Optionally, you can configure the IdP to redirect the user to the `post_logout_redirect_uri` after log out, allowing the user to return to your app. 

### Using ACR to Request Authentication Method

By default, the OIDC SSO module does not care how users are signed in at your IdP, that is left to the discretion of the IdP. In some cases your IdP may support different methods for end-users to be authenticated and your app may want to indicate a preference.

The following sections describe the steps needed to make use of the ACR mechanism.

ACR is available in version 2.3.0 and above of the OIDC SSO module.

#### Configuring Authentication Methods That Can Be Requested at Your IdP

To configure the ACR value (or values) in the OIDC SSO module, follow these steps:

1. Navigate to the screen where the OIDC configuration is managed.
2. Select your client configuration and click **Edit**.
3. **Enable ACR** and click **Add Value** to add the ACR values that are supported by your IdP to the OIDC Client Configuration.

    For example, supported ACR Values for Okta IdP are: `urn:okta:loa:1fa:any` and `urn:okta:loa:2fa:any`.

4. Click **Next** to save the configuration changes.

#### Selecting the ACR Value During Sign In

When you have configured multiple ACR values for your IdP, the OIDC module shows the ACR values as additional ways to sign in on the default login page.

{{< figure src="/attachments/appstore/platform-supported-content/modules/oidc/login-acr-options.png" alt="Login page showing three Okta sign-in options with different ACR values" class="no-border" >}}

#### Customizing the Login Page

If you want to customize this login page for your end-users, perform the following steps:

1. Create a new [page](/refguide/page/).
1. Open the App Navigation and set the newly created login page as the [Default home page](/refguide/setting-up-the-navigation-structure/#home).
1. Create [Role-based home pages](/refguide/setting-up-the-navigation-structure/#role-based-home-page) for the user roles. Set the newly created login page as the target home page.
1. In the **Authentication** section, set the new login page as the **Sign-in page**.

Depending on how your login-page works and/or which login-option is selected by the end-user, the OIDC SSO module will select the corresponding ACR value in the `acr_values` request parameter.

#### ID-token Processing

Your IdP may have different ways of handling requests to use a specific authentication method. The OpenID Connect protocol allows for different kinds of logic at your IdP. A few options are:

* Your IdP may always ensure users are authenticated as requested
* Your IdP may honor what is requested on a ‘best effort’ basis and indicate the actual authentication method used in the ID-token that is sent to your app.
* Your IdP may send an error response to your app if the requested authentication method was not possible for the user that was asked to login, for whatever reason.

When a user successfully signs in at your IdP, your IdP may or may not return an ACR claim in the ID-token. If your IdP returns the actual authentication method that was used in the ACR claim in the ID-token (and/or Access Token), you can create a [custom User Provisioning microflow](#microflow-at-runtime) (or [custom access token parsing microflow](#custom-parsing)) to grant or restrict access to specific resources or functionalities based on the level of authentication assurance.

### Configuring JWKS at Your IdP (Okta) {#jwks-okta}

Follow the steps below to configure the JWKS in Okta before you set up the private key
authentication in your Mendix App.

1. Go to the OIDC application in Okta.
2. Navigate to the **General** tab and click **Edit** in the Client Credentials section.
3. For **Client authentication**, select **Public Key / Private Key**.
4. In the **PUBLIC KEYS** section, go to the **Configuration** and choose **Use a URL to fetch keys dynamically**.
5. In the **Url** field, enter the location where your public key is stored. The following is the new endpoint in the OIDC SSO to fetch public keys based on the configured alias For example, `https:/`*`BASE_URL`*`/oauth/v2/jwks/`*`ALIAS`*. Here, *`ALIAS`* is the client alias configured in the OIDC application. For example, Okta.
6. **Save** the configuration.

### Creating Custom Error Pages

From version 5.0.0 of the OIDC module, you can create a custom error page for your app. For more information, see [Create Custom Error Pages](/howto/front-end/custom-error-page/).

Do not modify the module's default error pages, as changes may be overwritten during upgrades. Add custom HTML files with the same names under `theme/web/error_page/` in your app.

## URLs

The following diagram gives an overview of all endpoints that the OIDC SSO module exposes and consumes:

{{< figure src="/attachments/appstore/platform-supported-content/modules/oidc/oidc-endpoints.png" alt="Architecture diagram showing OIDC SSO module endpoints and communication flow between Mendix app and IdP" class="no-border" >}}

End-users can access your app through the following endpoints when using the OIDC SSO module:

* SSO Endpoint: Initiates the authentication process by redirecting the user to the Identity Provider (IdP) login page. This is typically the starting point of the SSO login flow.
    For example, `https://<YOUR_APP_URL>/oauth/v2/login`.
* `post_logout_redirect`: The URL to which users are redirected after they successfully log out from the application. This helps ensure a seamless user experience by taking them to a predefined page after logout.
* `redirect_uri`: The callback URL that receives the authorization response from the IdP after the user successfully authenticates. This endpoint processes the returned authorization code or token to complete the login process.
    For example, `https://<YOUR_APP_URL>/oauth/v2/callback`.
* `/.well-known/openid_configuration`: In the OpenID Connect (OIDC) protocol, the `.well-known` endpoint provides a standardized URL where clients can retrieve the OpenID Provider's configuration metadata, enabling dynamic discovery of important endpoints and capabilities.
* `authorization_endpoint`: The URL on the IdP where the authorization request is sent to start the OIDC login process. It redirects the user to the IdP for authentication.
* `token_endpoint`: The endpoint used by the Mendix app to exchange the received authorization code for tokens, such as access tokens, ID tokens.
* `jwks_uri`: URL exposing the JSON Web Key Set (JWKS), which contains the public keys used to validate token signatures.
* `introspection_endpoint` (optional): An endpoint provided by the IdP to validate or introspect tokens (optional, depending on the IdP).
* `end_session_endpoint`: Used to initiate logout at the IdP. This endpoint ensures that the user is logged out from both the Mendix app and the IdP, effectively terminating the entire SSO session.

## Testing and Troubleshooting{#testing}

Once you have your app deployed, you can test the SSO set-up by trying to login. If you have multiple IdPs set up, you will be able to choose which IdP to use for authentication. If you have only one IdP provider configured, then you will be taken directly to that IdP's sign in page.

The OIDC SSO module uses two endpoints at your IdP to achieve the SSO. You may get errors from either of these endpoints.

When testing, you can use Postman (or any client application) to check the responses from the various endpoints.

### /authorize

The `/authorize` endpoint logs the end-user in through the browser.

The `/authorize` endpoint may reply with an error-response, for example when the end-user enters a wrong password but also other situations may occur.  The `Error` level response can be retrieved from the OIDC log node.

```log
handleAuthorization: Authorization code missing
StatusCode = 200
error = access_denied
error_description = user is not assigned to the client application.
```

Section 4.1.2.1 of [RFC6749](https://datatracker.ietf.org/doc/html/rfc6749) and section 3.1.2.6 of [OIDC specifications](https://openid.net/specs/openid-connect-core-1_0.html#AuthError), indicate all error codes that may be returned.

### /token

The `/token` endpoint is a back-end call to get an access token.

The error “Unable to get access token” indicates that the OAuth **/token** endpoint at your IdP has returned an error response. Often this error occurs when your client_id and client_secret are not correct. The `Error` level response can be retrieved from the OIDC log node.

```log
401: Unauthorized
    at OIDC.handleAuthorizationCode (CallRest : 'Call REST (POST)')
    at OIDC.webCallback (SubMicroflow : 'handleAuthorizationCode')
Advanced stacktrace:
    at com.mendix.integration.actions.microflow.RestCaIIAction.execute(RestCaIIAction.scala : 79)

latestHttpResponse:
StatusCode - 401
ReasonPhrase - Unauthorized
Content - {"error":"invalid_client","error_description":"client authentication failed"}
```

[Section 5.2 of RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749#section-5.2) indicates and clarifies all the possible error codes that may be returned.

If you want to review tokens during troubleshooting, you can include the `Snippet_Token_View` snippet in a custom admin page; this allows you to see the json content.

### Custom Microflow Implementation Should Be Required to Process Access_Token Roles

If you get the error message “Custom microflow implementation should be required to process Access_token roles” in the Mendix Studio Pro console logs, this indicates you have not completely implemented your custom microflow for parsing access tokens (`CustomATP_…`). See the section on [Dynamic Assignment of Userroles (Access Token Parsing)](#access-token-parsing).

### End-Users of App Deployed On Premises Do Not Return to the App After Sign In

If you have deployed your app on premises but did not configure a return URL for your app properly, the end-users of your app are redirected to your IdP for login, but will not be redirected back to your app.

To resolve this, open the Mendix Service Console and ensure that the **Port number** for the **Public application root URL**, **Runtime server port**, and **Admin server port** match.

{{< figure src="/attachments/appstore/platform-supported-content/modules/oidc/service-console-ports.png" alt="Service Console Configuration dialog highlighting matching port numbers for runtime and admin server" class="no-border" >}}

### `CommunityCommons.RandomStrongPassword` Microflow Does Not Match the Expected Parameters

When you are using OIDC SSO module with Community Commons (version 10.0.3 and above), you may get the following error message in the Mendix Studio Pro console logs:
“The arguments that are passed to Java action CommunityCommons.RandomStrongPassword do not match the expected parameters and need to be refreshed”.
This error indicates that new parameters must be synced with the microflow.

To resolve this issue, either open the microflow used for the OIDC SSO module or refresh it before deploying your Mendix app again.

{{< figure src="/attachments/appstore/platform-supported-content/modules/oidc/Community Commons error.png" alt="Studio Pro console showing parameter mismatch errors for CommunityCommons.RandomStrongPassword" class="no-border" >}}

### Endless Redirect Loop and Runtime Error (Mendix 10.9 to 10.12.2)

When using the OIDC SSO module with Mendix version 10.9 to 10.12.2, you may encounter an endless redirect loop to the login page or you can see a "Runtime operation failed" error message in the UI. This issue is related to the session cookie handling in these versions. To resolve these redirect loop and runtime error, Mendix recommends upgrading to Mendix version 10.12.3 or above.

{{< figure src="/attachments/appstore/platform-supported-content/modules/oidc/runtime-failed.png" alt="Error dialog displaying runtime operation failed for security reasons message" class="no-border" >}}

If a user logs in on one tab and then attempts to log in on another tab, a `401` error may initially appear. However, after the browser reloads, the error will be resolved as the session is validated and synchronized.

### Endpoints Cannot Be Reached

This issue can be caused by wrong configuration of your firewall. If you have a firewall between your application and your IdP, make sure it is properly configured for the consumption of the endpoints.

### Could Not Render Widget `UserCommons.Configuration_Overview.referenceSelector4`

After importing the module into your application, users may encounter the following error on the **UserProvisioning** tab of the Configuration page after running the app: 

`Could not render widget 'UserCommons.Configuration_Overview.referenceSelector4`

To resolve this error, upgrade the Combo Box widget to the latest version.
