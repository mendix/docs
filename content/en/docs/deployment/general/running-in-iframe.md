---
title: "Iframes and Running Apps"
url: /developerportal/deploy/running-in-iframe/
weight: 50
description: "Issues to take into consideration when running apps in an iframe"
#To update these screenshots, you can log in with credentials detailed in How to Update Screenshots Using Team Apps.
---

## Introduction

By default, a Mendix application is blocked from running inside an iframe. This is to protect the end-user from attacks using *clickjacking*. There is more information on this in the [Adding HTTP Headers](/howto/security/best-practices-security/#adding-http-header) section of *How To Implement Best Practices for App Security*.

You can enable your application to run inside an iframe by setting a [Content Security Policy](#running-mendix-app) directive.

There is more information about iframes on Mendix Cloud in the [Running Your App in an Iframe](/developerportal/deploy/environments-details/#iframe) section of *Environment Details*.

You can also set the obsolete `X-Frame-Options` HTTP header if you need backward compatibility. 

## Content Security Policy {#csp}

When Content Security Policy (CSP) is enforced additional directives are needed for running a Mendix application in an iframe for both the host application and the Mendix application.

### Host Application

If the host application enforces CSP, it must be configured to explicitly allow loading frames and scripts from the Mendix application’s URL.

### Mendix Application {#running-mendix-app}

To allow a Mendix application to run in an iframe, the `frame-ancestors` directive of the `Content-Security-Policy` HTTP header for your node’s environment needs to be set. For Mendix Cloud, this can be done within the Mendix Portal, as described in the [HTTP Headers](/developerportal/deploy/environments-details/#http-headers) section of *Environment Details*.

## Resolving Browser Issues

If the iframe and the main page are on different sites, the session cookie needs `SameSite=None` and `Secure` so the browser can send it in the iframe. For more information, see [SameSite cookies explained](https://web.dev/samesite-cookies-explained/).

When running your application in Mendix Cloud, you can set the SameSite cookie through a custom runtime setting as explained in the [Running Your App in an Iframe](/developerportal/deploy/environments-details/#iframe) section of *Environment Details*.

If your application is deployed outside Mendix Cloud (on premises, for example), then you will need to configure your webserver to set the SameSite cookie to the correct value.

If you run your application locally, it is not served over HTTPS, so the Mendix runtime does not set the `Secure` attribute that browsers require on cookies with `SameSite=None`. To make the runtime set this attribute, see the [Setting Secure Cookies](/developerportal/deploy/reverse-proxy/#local-secure-cookies) section in *Configuring a Reverse Proxy*.

Some browsers block unpartitioned third-party cookies even with `SameSite=None`. In Mendix 11.18.0 and above, you can set the [ServerResponse.PartitionedCookies](/refguide/custom-settings/general-settings/#ServerResponsePartitionedCookies) custom runtime setting to `true` to partition the app's HttpOnly cookies when the app is served over HTTPS. The runtime sets `SameSite=None` on these cookies. In browsers that support Cookies Having Independent Partitioned State (CHIPS), the app can maintain a separate session for each top-level site.

## Limitations

### Runtime Dependency

Even when embedded, the web client must still communicate with the Mendix runtime to initiate sessions, execute microflows, and interact with data. Mendix cannot function as a standalone client-only solution directly integrating with third-party services.

### Cross-Application Communication

Mendix does not support native messaging between the embedded application and the host application or other iframed applications. Any such communication must be implemented manually using custom JavaScript.

### Authentication Isolation

Mendix applications embedded in iframes do not inherit the session or user credentials from the host application. To enable shared authentication, a secure custom mechanism, such as JWT-based authentication, must be implemented.

### Responsiveness

Iframes are not natively responsive. This means that by default an `<iframe>` does not automatically resize itself to fit different screen sizes or maintain an aspect ratio as the viewport changes. Custom CSS or JavaScript libraries are needed to accomplish this.

### Focus Management and Accessibility

Focus management for iframes presents unique accessibility challenges because iframes create a separate document context, and the parent page loses direct control over focus once it enters the iframe.

Iframes need careful handling and thorough testing to ensure accessibility, especially for keyboard and screen reader users.

### Unpartitioned Third-Party Cookies

{{% alert color="info" %}}
This limitation applies to versions below Mendix 11.18.0.
{{% /alert %}}

In Mendix versions below 11.18.0, you may find that some browsers block third-party cookies even with `SameSite=None` if the cookies are not partitioned.

This is resolved by using Cookies Having Independent Partitioned State (CHIPS) which is supported in Mendix 11.18.0 and above. 
