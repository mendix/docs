---
title: "Get Authentication Data"
url: /refguide/get-authentication-data/
weight: 30
description: "Describes the configuration items of the Get authentication data microflow activity in Studio Pro."
#If moving or renaming this doc file, implement a temporary redirect and let the respective team know they should update the URL in the product. See Mapping to Products for more details.
beta: true
---

{{% alert color="info" %}}
Use this activity only in microflows.
{{% /alert %}}

{{% alert color="info" %}}
This activity is currently in beta. For more information, see [Release Status](/releasenotes/release-status/).
{{% /alert %}}

## Introduction

The **Get authentication data** activity allows you to run the authentication that is configured in an [authentication configuration](/refguide/authentication/) from a microflow, and to get the result in a variable.

## Properties

The **Get authentication data** activity properties pane consists of the following sections:

* [Action](#action)
* [Common](#common)

## Action Section {#action}

The **Action** section of the properties pane shows the action associated with this activity.

Open a dialog box to configure this action by clicking the ellipsis (**…**) next to the action.

The dialog box consists of the following sections:

* [Authentication Configuration](#authentication-configuration)
* [Output](#output)

### Authentication Configuration {#authentication-configuration}

The **Authentication configurations** section contains the **Document** property. Click **Select** to choose the [authentication configuration](/refguide/authentication/) that the activity uses. You can clear the selection by choosing **None**, but an authentication configuration must be selected for the activity to work.

### Output {#output}

The **Output** section configures the result of the activity.

#### Type

This indicates the type of the result. This is `System.AuthenticationData` when an authentication configuration is selected, and `Nothing` when no authentication configuration is selected. This property is read-only.

##### AuthenticationData Entity {#authentication-data}

The activity returns a non-persistable `System.AuthenticationData` object. The following image shows the `System.AuthenticationData` entity and its associated entities:

{{< figure src="/attachments/refguide/modeling/application-logic/microflows-and-nanoflows/activities/integration-activities/authentication-action/authentication-data-domain-model.png" alt="AuthenticationData entity with its associated AuthenticationQueryParameter, AuthenticationHeader, and AuthenticationProperty entities" class="no-border" >}}

The `System.AuthenticationData` object has the following attributes:

{{< expandable-table title="Attributes of the `System.AuthenticationData` object" >}}

| Attribute | Type | Description |
| --- | --- | --- |
| `AuthenticationType` | String | The authentication method of the authentication configuration: `Basic` or `OAuth20`. |
| `AuthenticationDocumentName` | String | The fully qualified name of the authentication configuration that the activity used, for example, `MyModule.MyAuthentication`. |
| `Expiry` | Date and time | The moment the credentials expire. For OAuth 2.0, this is the expiration time of the access token. For Basic authentication, this is empty, because the credentials do not expire. |

{{< /expandable-table >}}

The `System.AuthenticationData` object has the following associated entities. Each of them has a many-to-one association with `System.AuthenticationData`, so one `AuthenticationData` object can have multiple associated objects of each entity:

{{< expandable-table title="Associated entities of the `System.AuthenticationData` object" >}}

| Entity | Association | Description |
| --- | --- | --- |
| `System.AuthenticationQueryParameter` | `System.AuthenticationQueryParameter_AuthenticationData` | The query parameters to add to a request to authenticate with the external service. |
| `System.AuthenticationHeader` | `System.AuthenticationHeader_AuthenticationData` | The HTTP headers to add to a request to authenticate with the external service. |
| `System.AuthenticationProperty` | `System.AuthenticationProperty_AuthenticationData` | The individual credential values that the authentication produced, for example, to use in a custom integration. |

{{< /expandable-table >}}

Each of these entities has the following attributes:

{{< expandable-table >}}

| Attribute | Type | Description |
| --- | --- | --- |
| `Key` | String | The name of the header, query parameter, or property. |
| `Value` | String | The value of the header, query parameter, or property. |

{{< /expandable-table >}}

The associated objects depend on the authentication method. The supported authentication methods do not return query parameters.

{{< expandable-table >}}

| Authentication method | AuthenticationHeader | AuthenticationProperty |
| --- | --- | --- |
| Basic | `Authorization`, with the value `Basic` followed by the Base64-encoded username and password | `username` and `password` |
| OAuth 2.0 / Entra ID | `Authorization`, with the value `Bearer` followed by the access token | `access_token` |

{{< /expandable-table >}}

{{% alert color="warning" %}}
The values of the associated objects contain credentials, such as passwords and access tokens. Do not log or display these values, and do not store them in persistable objects.
{{% /alert %}}

#### Variable Name

The name of the variable that stores the result. The name must be a valid name.

By default, the variable name is `AuthenticationData` when you select an authentication configuration, and `None` when no authentication configuration is selected. The name updates automatically until you edit it manually. After that, it keeps the name you entered.

When you change the variable name and click **OK**, Studio Pro renames the variable everywhere it is used in the microflow.

## Common Section {#common}

{{% snippet file="/static/_includes/refguide/microflow-common-section-link.md" %}}

## Read More

* [Authentication](/refguide/authentication/)
* [Integration Activities](/refguide/integration-activities/)
