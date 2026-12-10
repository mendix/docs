---
title: "Authentication"
url: /refguide/authentication/
weight: 6
description: "Describes how to use an authentication configuration to define authentication once and reuse it in your app."
#If moving or renaming this doc file, implement a temporary redirect and let the respective team know they should update the URL in the product. See Mapping to Products for more details.
beta: true
---

{{% alert color="info" %}}
This feature is currently in beta. For more information, see [Release Status](/releasenotes/release-status/).
{{% /alert %}}

## Introduction

An authentication configuration defines how your app authenticates with an external service. Configure the authentication method and its credentials once in the authentication configuration and reuse it wherever your app needs to authenticate. Activities that use the authentication configuration only reference it, and the authentication configuration manages obtaining the credentials.

An authentication configuration supports the following authentication methods:

* **Basic** – authenticates with a username and a password
* **OAuth 2.0 / Entra ID** – authenticates with the OAuth 2.0 Client Credentials grant, for example, with Microsoft Entra ID

Each authentication configuration uses exactly one authentication method.

## Adding an Authentication Configuration

An authentication configuration is a type of document you can add to modules in your app.

To add an authentication configuration, do the following:

1. Right-click your module or a folder within a module.
2. Select **Add other** > **Authentication (Beta)**.
3. Give your authentication configuration a name and click **OK**.

The name you enter is the name of the authentication configuration.

Default: *Authentication*

## Defining an Authentication Configuration {#authentication-configuration}

To define an authentication configuration, open it. The authentication is defined in the **Authentication** tab.

### General {#general}

#### Authentication Method

The **Authentication method** determines how your app authenticates with the external service. The following methods are available:

{{< expandable-table title="Authentication Methods" >}}

| Authentication method | Description |
| --- | --- |
| (none) *(default)* | No authentication method is selected. |
| Basic | Authenticates with a username and a password. For more information, see [Basic](#basic). |
| OAuth 2.0 / Entra ID | Authenticates with the OAuth 2.0 Client Credentials grant. For more information, see [OAuth 2.0 / Entra ID](#oauth). |

{{< /expandable-table >}}

When you change the authentication method, the values of the previous method are discarded and the properties of the new method are empty.

### Credentials Stored in Constants {#constants}

Sensitive values are not entered directly in an authentication configuration. Instead, each sensitive property refers to a [constant](/refguide/constants/) that holds the value. This way, you can set a different value for each environment, and you do not need to store secrets in your app model.

For each sensitive property, do the following:

1. Create a constant of type **String**. Mendix recommends not exposing the constant to the client.
2. In the authentication configuration, click **Select** next to the property and select the constant.
3. Set the value of the constant. For example, set its [Default Value](/refguide/constants/#default-value) for local development, and set a different value for each environment in the Mendix Portal.

For more information on setting constant values per environment, see the [Constants](/developerportal/deploy/environments-details/#constants) section of *Environment Details*.

A property that does not refer to a constant shows **(none)**.

### Basic {#basic}

When you select the **Basic** authentication method, the **Credentials** section is shown. It has the following properties:

{{< expandable-table title="Basic Authentication Properties" >}}

| Property | Description |
| --- | --- |
| Username | The constant that holds the username. |
| Password | The constant that holds the password. |

{{< /expandable-table >}}

### OAuth 2.0 / Entra ID {#oauth}

When you select the **OAuth 2.0 / Entra ID** authentication method, the **OAuth Configuration** section is shown. It has the following properties:

{{< expandable-table title="OAuth 2.0 / Entra ID Authentication Properties" >}}

| Property | Description | Stored in a constant | Required |
| --- | --- | --- | --- |
| **Grant Type** | The OAuth 2.0 grant type that is used to obtain the access token. Currently, only **Client Credentials** is supported. | - | - |
| **Access Token URL** | The URL of the token endpoint of the identity provider. | Yes | Yes |
| **Client ID** | The ID of the client application that is registered with the identity provider. | Yes | Yes |
| **Client Secret** | The secret of the client application that is registered with the identity provider. | Yes | Yes |
| **Tenant ID** | The ID of the tenant of the identity provider, for example, your Microsoft Entra ID tenant. | Yes | Yes |
| **Scope** | The scopes that are requested for the access token. Use comma-separated values, for example, *email, profile*. | No | No |
| **Audience** | The intended recipient of the access token, for example, `api://my-api`. | No | No |

{{< /expandable-table >}}

If a required property does not refer to a constant, Studio Pro shows a [consistency error](/refguide/consistency-errors/).

#### Check Connection {#check-connection}

Click **Check Connection** to verify that your app can obtain an access token with the configured settings. To check the connection, do the following:

1. Set the values of the constants that the authentication configuration refers to.
2. Run your app locally.
3. Click **Check Connection**.

{{% alert color="info" %}}
**Check Connection** is only available for the **OAuth 2.0 / Entra ID** authentication method. For the **Basic** method, the credentials are only validated by the external service when a request is made.
{{% /alert %}}

## Using an Authentication Configuration {#using}

You can use an authentication configuration in the following places:

* The [Get authentication data](/refguide/get-authentication-data/) microflow activity – runs the authentication configuration and returns the result as a `System.AuthenticationData` object that you can use in the rest of the microflow
* A [Java action](/refguide/java-actions/) parameter – passes the authentication configuration into a Java action, so that you can authenticate in custom Java code
* The [Send Email](/refguide/send-email-action/) microflow activity – uses the authentication configuration to authenticate with the email server when you select **Use Authentication Configuration**

### Using an Authentication Configuration in a Java Action {#java-action}

You can pass an authentication configuration into a Java action by using the [Authentication](/refguide/java-actions/#authentication-type) parameter type. In the generated Java action template code, this type is represented as a String that contains the fully qualified name of the authentication configuration, for example, `MyModule.MyAuthentication`.

To use an authentication configuration in a Java action, do the following:

1. In the Java action, add a parameter and set its type to **Authentication**. The examples in this section use `Authentication` as the parameter name.
2. In the [Call Java Action](/refguide/call-java-action/) activity in your microflow, select the authentication configuration for the parameter.
3. In the Java code, pass the parameter value to `Core.authentication().getAuthenticationData()` to get the authentication data. For example:

    ```java
    AuthenticationData data = Core.authentication().getAuthenticationData(this.Authentication);
    String authorizationHeader = data.getHeader("Authorization").orElse(null);
    ```

The returned `AuthenticationData` object contains the same information as the `System.AuthenticationData` object that the **Get authentication data** activity returns. For more information, see the [AuthenticationData Entity](/refguide/get-authentication-data/#authentication-data) section of *Get Authentication Data*.

The `AuthenticationData` object has the following methods:

* `getType()` – the authentication method
* `getDocumentName()` – the fully qualified name of the authentication configuration
* `getExpiresAt()` – the moment the authentication data expires, if it expires
* `getHeaders()` – the HTTP headers to add to a request, for example, the `Authorization` header
* `getRawProperties()` – the individual credential values, for example, `username` and `password` for Basic authentication, or `access_token` for OAuth 2.0

For OAuth 2.0, a new access token is fetched when needed. Do not keep the returned object longer than needed. Check `getExpiresAt()`, or request the data again when it has expired.

{{% alert color="warning" %}}
The header and property values contain credentials, such as passwords and access tokens. Do not log or display these values.
{{% /alert %}}

#### Executing an Authenticated HTTP Request {#http-request}

Instead of adding the authentication headers yourself, you can pass the fully qualified name of the authentication configuration to the `Core.http().executeHttpRequest()` method of the [Mendix Runtime API](/apidocs-mxsdk/apidocs/runtime-api-11/). This method gets the authentication data and adds its headers, for example, the `Authorization` header, to the request. If a header that you pass has the same name as one of the authentication headers (case-insensitive), the authentication header replaces it.

The method has the following parameters:

{{< expandable-table >}}

| Parameter | Description |
| --- | --- |
| `uri` | The URI of the request. |
| `method` | The HTTP method, for example, `HttpMethod.GET`. |
| `authenticationDocumentName` | The fully qualified name of the authentication configuration, for example, the value of an **Authentication** parameter of a Java action. |
| `headers` | The other headers of the request, as an array of `HttpHeader` objects. |
| `content` | The content of the request, or `null` when there is no content. For `GET` and `DELETE` requests, this value is ignored. |

{{< /expandable-table >}}

If the authentication configuration does not exist or the authentication data cannot be obtained, the method throws a `CoreException`. Close the returned `HttpResponse` after you have read its content.

The following example shows the user code of a Java action with an `Authentication` parameter of type **Authentication** and a `Url` parameter of type **String**. The Java action sends an authenticated `GET` request and returns the response body:

```java
HttpHeader[] headers = { new HttpHeader("Accept", "application/json") };

try (HttpResponse response = Core.http().executeHttpRequest(
		URI.create(this.Url), HttpMethod.GET, this.Authentication, headers, null)) {
	LOG.info("Response status: " + response.getStatusCode() + " " + response.getReasonPhrase());
	return new String(response.getContent().readAllBytes(), StandardCharsets.UTF_8);
}
```

## Read More

* [Get Authentication Data](/refguide/get-authentication-data/)
* [Integration Activities](/refguide/integration-activities/)
* [Constants](/refguide/constants/)
* [Java Actions](/refguide/java-actions/)
