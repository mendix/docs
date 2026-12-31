---
title: "OIDC SSO Optional Features"
linktitle: "Optional Features"
url: /appstore/modules/oidc/optional-features/
description: "Describes the optional features of the OIDC SSO module, such as API calls on behalf of a user, dynamic role assignment, login redirection, logout, and custom error pages."
---

## Introduction

The OIDC SSO module includes optional features that extend the basic single sign-on (SSO) setup. This page describes how to use these features, such as calling APIs on behalf of an authenticated user, assigning user roles dynamically from access tokens, controlling login redirection, and logging out at the IdP.

Before you use these features, configure the module as described in [OIDC SSO](/appstore/modules/oidc/). If you use Mendix 9, see [OIDC SSO for Mendix 9](/appstore/modules/oidc-mx9/).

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
