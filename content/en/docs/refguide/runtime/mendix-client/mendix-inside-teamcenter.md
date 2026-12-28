---
title: "Mendix Inside Teamcenter"
url: /refguide/mendix-client/mendix-inside-teamcenter/
description: "Describes how to embed a Mendix web app as a native component inside Siemens Teamcenter Active Workspace using the embedded client."
weight: 40
---

## Introduction

{{% alert color="info" %}}
Mendix inside Teamcenter is generally available (GA) in Mendix version 11.18.0 and above with Teamcenter 2612 and above.

See the [prerequisites](#prerequisites) for other version requirements.
{{% /alert %}}

Mendix inside Teamcenter lets you embed a Mendix web app as a native component inside Siemens Teamcenter Active Workspace. The Mendix app runs directly in the Active Workspace page as a micro-frontend using the [Embedded Client](/refguide/mendix-client/embedding-the-client/) feature.

This integration requires the [Teamcenter Connector](/appstore/industry/teamcenter-connector/) to connect the Mendix app to Teamcenter data and to handle authentication.

## Prerequisites {#prerequisites}

The following versions are required:

{{< expandable-table >}}

| Mendix Inside Teamcenter Release | Mendix | Teamcenter | Teamcenter Connector |
| --- | --- | --- | --- |
| [v0.1.0](https://github.com/mendixlabs/mendix-inside-teamcenter/releases/tag/v0.1.0) | 11.12.1 or above | 2512 | 2606.0.0 or above |
| [v0.2.0](https://github.com/mendixlabs/mendix-inside-teamcenter/releases/tag/v0.2.0) | 11.18.0 or above | 2606 or above | 2612.0.0 or above¹ |

{{< /expandable-table >}}

¹ This version is not yet published.

GA is supported on Teamcenter 2612 and above. With Teamcenter 2612 and above, you can use [token authentication](#authentication) (without a pop-up window) and [partitioned cookies](#partitioned-cookies). With Teamcenter 2606, authentication uses the Teamcenter Connector SSO pop-up flow and unpartitioned cross-site cookies.

Currently, only on-premises Teamcenter deployments are supported.

The following requirements must also be met:

* You have administrator access to Teamcenter, including the Teamcenter Deployment Center and Active Workspace.
* You have administrator access to your Mendix app.
* The Teamcenter Active Workspace instance is customizable and can be rebuilt and redeployed.
* The Teamcenter Content Security Policy (CSP) is configurable.
* The Mendix app is registered with the identity provider used by Teamcenter Security Services (TcSS).
* The browser allows cross-site cookies for the Mendix domain, unless you use [partitioned cookies](#partitioned-cookies). This can be configured per-domain via organization policy (for example, using Intune).
* There is bidirectional network connectivity between the user's browser and both the Mendix runtime and the Teamcenter server.

For Teamcenter Connector prerequisites, see [Teamcenter Connector](/appstore/industry/teamcenter-connector/#prerequisites).

## Setting Up the Mendix App

### Adding an Embedded Navigation Profile

The Mendix app must have an Embedded navigation profile. When this profile exists, the Mendix runtime exposes the `/dist/embedded-index.js` bundle that Active Workspace loads.

To add an Embedded navigation profile:

1. In Studio Pro, go to **App** > **Navigation**.
2. Click **Add navigation profile**.
3. Select **Embedded** and click **OK**.
4. Configure the **Default home page** for the embedded app.

For more information about navigation profiles, see [Setting Up Navigation](/refguide/setting-up-the-navigation-structure/).

### Configuring Cross-Origin Resource Sharing (CORS)

The Mendix app must allow cross-origin resource sharing (CORS) from Active Workspace. This allows the browser to load the Mendix client bundle from the Mendix runtime origin from a page that is served from the Teamcenter origin. You will need to set up the following:

#### Runtime Settings {#partitioned-cookies}

Configure one of the following [custom runtime settings](/refguide/custom-settings/), depending on how you handle cross-site cookies:

{{< expandable-table >}}

| Name | Value | When to Use |
| --- | --- | --- |
| [ServerResponse.PartitionedCookies](/refguide/custom-settings/#ServerResponsePartitionedCookies) | `true` | Use in Mendix 11.18.0 and above with Teamcenter 2612 and above ([token authentication](#authentication)) to maintain a session when the browser blocks unpartitioned third-party cookies. When enabled, `com.mendix.core.SameSiteCookies` is not needed. Not supported with the [SSO pop-up flow](#authentication), because the session created in the pop-up window is not available to the embedded app. |
| [com.mendix.core.SameSiteCookies](/refguide/custom-settings/#commendixcoreSameSiteCookies) | `None` | Use when not using partitioned cookies (for example, with Teamcenter versions below 2612). |

{{< /expandable-table >}}

For more information about partitioned cookies, see the [Partitioned Cookies](/refguide/mendix-client/embedding-the-client/#partitioned-cookies) section in *Embedding the Client*.

#### Custom HTTP Response Headers

Configure the following HTTP Response Headers in your [local runtime configuration](/refguide/configurations-tab/#headers) or your cloud environment. Replace `https://your-teamcenter.example.com` with the actual origin of your Active Workspace deployment, including scheme and port if applicable.

{{< expandable-table >}}

| Header | Value |
| --- | --- |
| `Access-Control-Allow-Credentials` | `true` |
| `Access-Control-Allow-Headers` | `Content-Type, x-csrf-token` |
| `Access-Control-Allow-Methods` | `POST, GET, OPTIONS` |
| `Access-Control-Allow-Origin` | `https://your-teamcenter.example.com` |

{{< /expandable-table >}}

{{% alert color="info" %}}
For the Mendix public cloud do not use the HTTP Header configuration in the cloud portal. Instead set the custom runtime configuration setting `Headers` to the following:

```json
{
  "Access-Control-Allow-Credentials": "true",
  "Access-Control-Allow-Headers": "Content-Type, x-csrf-token",
  "Access-Control-Allow-Methods": "POST, GET, OPTIONS",
  "Access-Control-Allow-Origin": "https://your-teamcenter.example.com"
}
```

See [custom settings](/refguide/custom-settings/#Headers) for details.
{{% /alert %}}

{{% alert color="info" %}}
Both the Mendix runtime and the Active Workspace server must be served over HTTPS. Browsers only accept cookies with `SameSite=None` if the cookies also have the `Secure` attribute, and the Mendix runtime sets this attribute when the app is served over HTTPS.
{{% /alert %}}

When you run the Mendix app locally, it is not served over HTTPS. In that case, put a reverse proxy in front of the app that sets the `X-Forwarded-Proto` header to `https`, so that the Mendix runtime sets its cookies as `Secure`. For more information, see the [Setting Secure Cookies](/developerportal/deploy/reverse-proxy/#local-secure-cookies) section in *Configuring a Reverse Proxy*. Use the URL of the reverse proxy as the URL of your Mendix runtime everywhere you consume the Mendix app.

#### CORS for the Published REST Service

The Teamcenter Connector includes a published REST service that Active Workspace calls to sign users in to the Mendix app. The service to configure depends on your Teamcenter Connector version:

* **Teamcenter Connector 2612 and above** – `MxInAw` (in `Internal/Resources/ServiceHandlers/MxInAWC`)
* **Teamcenter Connector 2606** – `TCSSO` (in `Internal/Resources/ServiceHandlers/TCSSO`)

Configure the [CORS settings](/refguide/cors-settings/) for this service and add your Teamcenter host `https://your-teamcenter.example.com` to the **Allowed Origins**.

Restart the Mendix app after changing these settings. For background on how CORS works in the Mendix runtime, see [Configuring CORS in the Mendix Runtime](https://docs.mendix.com/refguide/configure-cors/).

## Installing the Mendix Component in Active Workspace

The Mendix-inside-Teamcenter Active Workspace component (`MendixEmbedded`) is a custom Active Workspace web component that loads the Mendix embedded client bundle and mounts the Mendix app inside the Active Workspace page.

### Adding the Component to Active Workspace{#adding-component}

1. Obtain the `mx-in-tc` kit (containing the `MendixEmbedded` component) from the [mendix-inside-teamcenter](https://github.com/mendixlabs/mendix-inside-teamcenter) repo on GitHub. Use the release that matches your Mendix version, as listed in the [Prerequisites](#prerequisites) section.
2. Install the kit in your Active Workspace stage repository under `src/repo`.
3. Configure the `MendixEmbedded` component with the URL of your Mendix runtime.
4. Optionally, configure context passing. For more information, see [Passing Context from Teamcenter](#passing-context).
5. Rebuild Active Workspace using `awbuild.cmd`.

{{% alert color="info" %}}
Installing a kit in the stage repository and rebuilding Active Workspace follow the standard Teamcenter process. The [Siemens Teamcenter documentation](https://support.sw.siemens.com/en-US/product/282219420/) (requires sign-in) on Active Workspace customization provides detailed instructions and examples for completing these steps.
{{% /alert %}}

### Registering the Component on a Page

To display the Mendix app on an Active Workspace page, add its card definition to the relevant `layoutsViewModel.json` file in your Active Workspace stage repository. Set `declarativeKeyContext` to the URL of your Mendix runtime.

{{% alert color="info" %}}
Adding an Active Workspace component to a PL Home page follows the standard Teamcenter process. The [Siemens Teamcenter documentation](https://support.sw.siemens.com/en-US/product/282219420/) (requires sign-in) on PL Home provides detailed instructions and examples for completing this configuration.
{{% /alert %}}

```json
"Mendix": {
    "title": "Mendix",
    "view": "MendixEmbedded",
    "anchor": "",
    "props": {
        "subPanelContext": {
            "declarativeKeyContext": "https://your-mendix-runtime.example.com"
        }
    }
}
```

* Mendix recommends that you use `Mendix` as the object key name, although you can change this if required
* `title` will be used as the card label

    {{< figure src="/attachments/refguide/runtime/mendix-client/mendix-inside-teamcenter/card-titles.png" alt="Mendix card displayed in Active Workspace with the title shown as the card label" >}}

* `view` is the name of the Mendix-inside-Teamcenter Active Workspace component obtained in the [previous section](#adding-component), that is "MendixEmbedded"

To display the card, add its title to the `grid` array of the relevant layout handler. The following example adds the **Mendix** card to the second row of the `homeDesktopHandler` grid:

```json
 "homeDesktopHandler": {
      "layoutId": "home",
      "size": [
        "desktop"
      ],
      "grid": [
        [
          "Tasks",
          "Recents",
          "ActionList"
        ],
        [
          "Changes",
          "Reports",
          "Mendix"
        ]
      ],
      "activeWhen": true,
      "rowFit": 2
    },
```

After you add the card to the layout, rebuild Active Workspace.
If the Mendix card does not appear after rebuilding, clear the browser cache to ensure the new chunk is loaded.

### Registering the Component on an XML Rendering Template (XRT)

To display the Mendix app on an XRT, add the following to the document using the XRT editor:

{{% alert color="info" %}}
Editing an XRT document follows the standard Teamcenter process. The XRT sections of the [Siemens Teamcenter documentation](https://support.sw.siemens.com/en-US/product/282219420/) (requires sign-in) provide detailed instructions and examples for editing XRT documents.
{{% /alert %}}

```xml
  <htmlPanel
    declarativeKey="MendixEmbedded"
    context="https://your-mendix-runtime.example.com">
  </htmlPanel>
```

* The `htmlPanel` component loads custom components in Active Workspace.
* Set `declarativeKey` to `MendixEmbedded`, the name of the component obtained in the [Adding the Component to Active Workspace](#adding-component) section.

## Configuring the Content Security Policy (CSP) in Teamcenter

Active Workspace enforces a Content Security Policy that must be updated to allow Mendix content to load.

In your Teamcenter gateway configuration (`gateway/config.json`), add the Mendix runtime URL to the following directives:

* `script-src`
* `script-src-elem`
* `font-src`
* `connect-src`
* `img-src`
* `style-src`

Use the browser console CSP errors to identify any additional directives that still need the Mendix origin for your specific setup.

After updating the CSP, restart the Teamcenter Process Manager for the changes to take effect.

{{% alert color="info" %}}
Editing the gateway configuration and restarting the Process Manager follow the standard Teamcenter process. The [Siemens Teamcenter documentation](https://support.sw.siemens.com/en-US/product/282219420/) (requires sign-in) on Security Services provides detailed instructions for completing these steps.
{{% /alert %}}

{{% alert color="warning" %}}
If Teamcenter returns `HTTP 401 Unauthorized` with a JWT signature error after restarting the Process Manager, restart the entire Teamcenter server.
{{% /alert %}}

## Configuring Authentication {#authentication}

The authentication flow depends on your Teamcenter version:

* **Teamcenter 2612 and above** – With `mx-in-tc` kit v0.2.0 and above, authentication uses a Teamcenter user access token. The user is signed in to the Mendix app without a pop-up window.
* **Teamcenter versions below 2612** – Authentication uses the Teamcenter Connector's Teamcenter Single Sign On (SSO) flow. Upon accessing the Mendix application, a pop-up window is opened automatically for authentication. After successful login (which will usually happen automatically), the pop-up window is closed and the Mendix application and Teamcenter Connector are authenticated.

In Teamcenter Connector 2612 and above, the `MxInAw` published REST service handles both flows. It has its own login and callback handlers, separate from the `TCSSO` service that handles SSO from the login page of your app:

| Endpoint | Description |
| --- | --- |
| `/rest/mx-in-aw/v1/token-login` | Signs the user in with a Teamcenter user access token |
| `/rest/mx-in-aw/v1/pop-up-login` | Starts the Teamcenter SSO flow in the pop-up window |
| `/rest/mx-in-aw/v1/pop-up-callback` | Completes the Teamcenter SSO flow and redirects to a page that closes the pop-up window |
| `/rest/mx-in-aw/v1/validate-session` | Checks whether the user has a valid session |
| `/rest/mx-in-aw/v1/logout` | Signs the user out of the Mendix app when they sign out of Active Workspace |

Make sure that the `/rest/mx-in-aw/v1/` path of your app is reachable from the browsers of your users.

Follow these steps to configure authentication.

1. **Register the Mendix App with Teamcenter Security Services**:

    Register the Mendix app in the Teamcenter Deployment Center so TcSS can authenticate it. For instructions, see [Registering Your App for Teamcenter SSO](/appstore/industry/teamcenter-connector/configuring-connection-2512/#register-your-app-for-teamcenter-sso).

2. **Configure the Teamcenter Connector Connection**:

    In your Mendix app, configure a Teamcenter Connector connection using **Teamcenter SSO** as the authentication method. For instructions, see [Configuring the Connection to Teamcenter](/appstore/industry/teamcenter-connector/configuring-connection-2512/).

3. **Configure User Provisioning**:

    Set up user provisioning based on the `EXAMPLE_UserProvisioningAnonymous` microflow so that Mendix accounts are matched to Teamcenter users on login. In Teamcenter Connector 2612 and above, configure this in the `CUSTOM_MxInAwUserProvisioning` microflow, which calls `EXAMPLE_UserProvisioningAnonymous` by default. In Teamcenter Connector 2606, use the `CUSTOM_UserProvisioning` microflow. Do not allow anonymous users in the Mendix application. For instructions, see [User Provisioning for SSO](/appstore/industry/teamcenter-connector/configuring-connection-2512/#user-provisioning-for-sso).

4. **For Teamcenter Connector 2606 only, add the following required customizations**:

    Teamcenter Connector 2612 and above closes the pop-up window automatically, so you can skip this step.

    1. Create a JavaScript action called JS_CloseWindow containing the following code:

        ```javascript
        export async function JS_CloseWindow() {  
            // BEGIN USER CODE  
            window.close();  
            // END USER CODE  
        }
        ```

    2. Add a nanoflow that calls this JavaScript action.
    3. Add an empty page called `AuthSuccess` to the application which contains a `Component load` event that calls this nanoflow.
    4. Change the `DL_HandleSSOLoginMicroflow` to show the `AuthSuccess` page instead of the home page as the last action in the microflow.

        For instructions, see the [Adding an SSO Login Button to Your Login Page](/appstore/industry/teamcenter-connector/configuring-connection-2512/#add-sso-login-button) section of *Configuring the Connection to Teamcenter with Teamcenter Connector 2512.0.0 and Above*.

## Role Sharing with Teamcenter {#role-sharing}

Teamcenter users can be assigned multiple roles, and the active role affects which objects and data the user can access. Active Workspace lets users switch roles within their session without logging in again.

The active Teamcenter role is shared between Active Workspace and the embedded Mendix app. This means that a role switch in Active Workspace also applies to the Mendix app without requiring the user to reauthenticate. Switching roles reloads the Active Workspace interface, which also reloads the embedded Mendix app.

## Passing Context from Teamcenter {#passing-context}

The `MendixEmbedded` Active Workspace component passes Teamcenter object context to the Mendix app as startup parameters. Configure these parameters in the `context` and `declarativeKeyContext` fields of the XRT `htmlPanel` and Product Lifecycle (PL) Home card.

Pass context values as explicit URL query parameters. Use `target={context.path}` to map a value from the Teamcenter context, or `target=value` to pass a hardcoded primitive value. For example, the following URL passes the selected item's UID and a hardcoded mode:

```text
https://your-mendix-runtime.example.com/?itemUID={selected.uid}&mode=edit
```

Use dot notation to access nested context values. In an XRT, write query parameter separators as `&amp;`. In a PL Home card, use `&` directly.

An unavailable context path causes the parameter to receive `undefined`.

{{% alert color="info" %}}
Objects and arrays are not supported as Mendix parameters.
{{% /alert %}}

For more information about configuring context, see the [`mx-in-tc` README](https://github.com/mendixlabs/mendix-inside-teamcenter/blob/main/mx-in-tc/README.md) on GitHub.

For the full `render()` API, see [Embedding the Client](/refguide/mendix-client/embedding-the-client/).

### Best Practices for Context Parameters

* **Use persistable object IDs only.** Pass `Item` UIDs or `ItemRevision` UIDs. These are stable and unique across sessions.
* **Avoid non-persistable IDs.** Bill of Materials (BOM) line IDs are runtime calculation results that lose synchronization when Teamcenter configuration rules change. Do not use them as parameters.
* **Prefer `Item` IDs over `ItemRevision` IDs** where possible. `Item` IDs are context-independent and do not depend on the revision rule in effect.
* **Discover available parameters** by referring to the Active Workspace documentation for a list of available context parameters.

## Known Limitations

* **Authentication pop-up:** With Teamcenter versions below 2612, the Teamcenter Connector SSO flow opens a pop-up window. This can be automated to require zero additional clicks after the user is already authenticated with TcSS.

## Read More

* [Embedding the Client](/refguide/mendix-client/embedding-the-client/)
* [Teamcenter Connector](/appstore/industry/teamcenter-connector/)
* [Setting Up the Navigation Structure](/refguide/setting-up-the-navigation-structure/)
* [Configure CORS](/refguide/configure-cors/)
