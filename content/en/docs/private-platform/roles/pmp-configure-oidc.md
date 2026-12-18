---
title: "Configure OIDC for Private Mendix Platform"
url: /private-mendix-platform/configure-oidc/
description: "Describes how to configure OpenID Connect (OIDC) authentication in Private Mendix Platform, including user provisioning, group mapping, and role assignment from OIDC token claims."
weight: 40
---

## Introduction

Private Mendix Platform supports OpenID Connect (OIDC) authentication through your identity provider (IdP). You can automatically provision users and assign them to groups and roles based on claims in the OIDC token.

For more information about the Identity & Access settings, see [System Administrator Settings - Integrations](/private-mendix-platform/admin-system/integrations/#identity).

## Configuring OIDC for Private Mendix Platform

This document explains how to add an OIDC provider and how to configure the following settings:

* User provisioning
* Default group and role
* Claim attribute mapping
* Claim group mapping
* Claim platform role mapping

### Adding an OIDC Provider {#add-provider}

To add an OIDC provider, perform the following steps:

1. In the **Settings** section of the admin menu, navigate to **Identity & Access > IdP Integration (OIDC) > OpenID Providers**.

    {{< figure src="/attachments/private-platform/pmp-oidc-1.png" alt="The Identity & Access settings page with the IdP Integration (OIDC) tab selected" >}}

2. Click **New** to open the **OIDC Client Config** dialog.

    {{< figure src="/attachments/private-platform/pmp-oidc-2.png" alt="The OIDC Client Config dialog with the basic configuration fields" >}}

3. Configure the following basic settings:

    * **Alias** – The display name of the provider
    * **Client ID** – The OAuth2 client identifier from your IdP
    * **Client authentication method** – For example, `client_secret_basic` or `client_secret_post`
    * **Secret** – The client secret
    * **Active** – Whether the provider is active
    * **Enable Access Token Parsing** – Whether JSON Web Token (JWT) parsing is enabled

4. In the **Endpoints / URLs** section, enter the well-known configuration URL of your provider in **Automatic Configuration URL**, and then click **Import Configuration**. For example, for Microsoft Entra ID, the URL is `https://login.microsoftonline.com/[tenant-id]/v2.0/.well-known/openid-configuration`.

    This fills in the authorization endpoint, token endpoint, user info endpoint, JSON Web Key Set (JWKS) URI, and issuer.

5. Scroll down to configure the settings described in the following sections.

### Configuring User Provisioning {#user-provisioning}

The user provisioning flow determines how Private Mendix Platform identifies and provisions users from your IdP.

{{< figure src="/attachments/private-platform/pmp-oidc-3.png" alt="The User Provisioning section of the OIDC Client Config dialog" >}}

In the **User Provisioning** section, select one of the following flows:

* **Standard OIDC** – Keycloak subject ID, for example `365f494e-…`. This is the default for most OIDC providers.
* **Using UserInfo Endpoint** – Claims from the `UserInfo` endpoint. Use this for providers that expose additional claims through `UserInfo`.
* **Salesforce Example** – Salesforce-specific claims for Salesforce IdP integration.
* **Keycloak OIDC** – Keycloak-specific claims for Keycloak IdP integration.
* **Custom Claim Mapping** – Email address for custom claim-based identification.

{{% alert color="warning" %}}
Do not change the user provisioning flow after users have been provisioned. Private Mendix Platform identifies users by the identifier of the selected flow (for example, the subject ID for **Standard OIDC** or the email address for **Custom Claim Mapping**). After you switch flows, it no longer recognizes existing users. As a result:

* Existing users are locked out.
* Duplicate Private Mendix Platform and GitLab accounts are created for the same users.
* Apps can become orphaned during cleanup, because app ownership is lost.

Users who try to sign in see the following error message: `<email> is in use. Can't create a new user with same email address. Login failed.` For information about fixing this issue, see [Troubleshooting](#troubleshooting).
{{% /alert %}}

### Configuring a Default Group and Role {#default-group-role}

In the **Enable Default Group & Role** section, you can select the default group membership and roles assigned to all new OIDC users. These defaults apply only to users whose token does not match any claim mapping. If a user's token matches a mapping, the claim-based assignment takes precedence. Specifying a default group and role ensures that users who do not match any claim mappings still receive a minimum group membership.

{{< figure src="/attachments/private-platform/pmp-oidc-4.png" alt="The Enable Default Group & Role section of the OIDC Client Config dialog" >}}

Configure the following settings:

* **Set the default group and role for newly provisioned users** – When set to **on**, this toggle enables the default assignments.
* **Group** – This is the group to which new users are added, for example, `Default-test-group`.
* **Platform Role** – This is the platform-wide role that new users receive, in addition to the default **User** role, for example, **CompanyAdmin**, **User Manager**, or **Administrator**.
* **Resource Role** – This is the role that defines the resource permissions the users receive in the selected group, for example, **Administrator**, **Developer**, **Contributor**, or **Maintainer**.

### Configuring Claim Attribute Mapping {#attribute-mapping}

In the **Claim Attribute Mapping** section, you can populate the user profile in Private Mendix Platform from OIDC token claims and keep it synchronized with your IdP. This mapping has no impact on authentication or authorization.

{{< figure src="/attachments/private-platform/pmp-oidc-5.png" alt="The Claim Attribute Mapping section of the OIDC Client Config dialog" >}}

The following attributes are mapped by default:

{{< expandable-table >}}

| Friendly Name | Attribute Name | Description |
| --- | --- | --- |
| Email Name | `Email` | The user's email address from the token |
| Email Name | `Name` | The user's display name from the token |
| User Name | `FullName` | The user's full name from the token |

{{< /expandable-table >}}

### Configuring Claim Group Mapping {#group-mapping}

In the **Claim Group Mapping** section, you can add users to groups and assign them a resource role based on the values of a claim in the OIDC token.

{{< figure src="/attachments/private-platform/pmp-oidc-6.png" alt="The Claim Group Mapping section of the OIDC Client Config dialog"  >}}

Configure the following columns for each mapping:

* **Display Name** – The name of the claim in the OIDC token, for example, `groups`
* **Display Claim Value** – The claim value to match, for example, `test`, or `engineering`
* **Auto gen group** – Whether the group must be created if it does not exist
* **Group Name** – The group name in Private Mendix Platform, for example `apitestgroup`
* **Resource Role** – The role within the group, for example, **Contributor**, **Developer**, **Maintainer**, or **Owner**

The **Auto gen group** setting determines what happens when a claim value matches:

{{< expandable-table >}}

| Auto gen group | Group Exists | Result |
| --- | --- | --- |
| No | Yes | The user is added to the group. |
| No | No | The assignment fails because the group is not found. |
| Yes | Yes | The user is added to the existing group. |
| Yes | No | The group is created, and then the user is added. |

{{< /expandable-table >}}

#### Example Scenario: Claim Group Mapping

For example, a user signs in with the following token:

```text
{
  "groups": ["test", "engineering", "qa"]
}
```

and with the following mappings:

{{< expandable-table >}}

| Claim | Value | Group | Auto gen group | Resource Role |
| --- | --- | --- | --- | --- |
| groups | `test` | `apitestgroup` | No | **Contributor** |
| groups | `engineering` | `Engineering` | Yes | **Developer** |
| groups | `qa` | `QA-Team` | No | **Maintainer** |

{{< /expandable-table >}}

The user is then added to `apitestgroup` as a Contributor, to `Engineering` (created automatically) as a Developer, and to `QA-Team` as a Maintainer.

### Configuring Claim Platform Role Mapping {#platform-role-mapping}

In the **Claim Platform Role Mapping** section, you can assign platform-wide roles based on the values of a claim in the OIDC token.

{{< figure src="/attachments/private-platform/pmp-oidc-7.png" alt="The Claim Platform Role Mapping section of the OIDC Client Config dialog"  >}}

Configure the following columns for each mapping:

* **Display Name** – The name of the claim in the OIDC token, for example, `groups` or `roles`
* **Display Claim Value** – The claim value to match, for example, `test` or `admin`
* **Platform Role** – The platform-wide role to assign, for example, **User**, **Administrator**, **User Manager**, or **CompanyAdmin**

The following platform roles are available:

* **User** – The default role with basic platform access
* **User Manager** – Can manage users and assign roles
* **Administrator** – Has full platform administration permissions
* **CompanyAdmin** – Has company-level administration permissions
* **Read-only Administrator** – Has view-only administrator access permissions

A user can have multiple platform roles if the token matches multiple mappings. For example, a token with the claim `"groups": ["test", "admin-team"]` and the following mappings gives the user both the **User** and **Administrator** roles:

{{< expandable-table >}}

| Claim | Value | Platform Role |
| --- | --- | --- |
| groups | test | **User** |
| groups | admin-team | **Administrator** |

{{< /expandable-table >}}

For more information about roles, see [Access Model and Role Reference for Private Mendix Platform](/private-mendix-platform/access-model/).

### Example: Combining Group and Platform Role Mapping {#example}

A user signs in with the following token:

```text
{
  "email": "john.doe@example.com",
  "name": "John Doe",
  "groups": ["test", "engineering"]
}
```

The following claim group mappings are configured:

{{< expandable-table >}}

| Claim | Value | Group | Resource Role |
| --- | --- | --- | --- |
| groups | `test` | `apitestgroup` | **Contributor** |
| groups | `engineering` | `Engineering` | **Developer** |

{{< /expandable-table >}}

The following claim platform role mappings are configured:

{{< expandable-table >}}

| Claim | Value | Platform Role |
| --- | --- | --- |
| groups | `test` | **User** |
| groups | `engineering` | **User Manager** |

{{< /expandable-table >}}

After sign-in, the user has the following profile, group memberships, and roles:

* **Profile** – Email `john.doe@example.com` and name `John Doe`
* **Groups** – `apitestgroup` (**Contributor**) and `Engineering` (**Developer**)
* **Platform roles** – **User** and **User Manager**

## Role Synchronization {#role-sync}

When claim mappings are configured, Private Mendix Platform applies them every time a user signs in.

### Manual Role Assignments {#manual-roles}

{{% alert color="warning" %}}
When claim mappings are configured, roles and group memberships that an administrator assigns manually are temporary. They are reset the next time the user signs in.
{{% /alert %}}

This applies to manually assigned platform roles, group memberships, and resource roles. If no claim mappings are configured, manual assignments persist.

You can use this behavior to grant temporary access, for example, for emergency access during incidents or short-term project assignments. The access lasts until the user signs out and signs in again.

### Claim Changes {#claim-changes}

The following table describes how changes are applied on the next sign-in:

{{< expandable-table >}}

| Change | Behavior |
| --- | --- |
| A claim is added to the token | The user is added to the new group or role. |
| A claim is removed from the token | The user is removed from the group or role. |
| A claim value changes | The old assignment is removed and the new assignment is added. |
| A mapping is changed in Private Mendix Platform | The new mapping is applied. |
| A mapping is deleted in Private Mendix Platform | Existing assignments remain. |

{{< /expandable-table >}}

## Best Practices {#best-practices}

When configuring OIDC for Private Mendix Platform, keep these best practices in mind:

### Initial Setup

* Choose the correct user provisioning flow before you provision any users.
* Test with a single user before you roll out to all users.
* Document your flow choice and claim mappings.
* Use group names that match your IdP groups.

### Claim Design

* Use array claims, for example `"groups": ["test", "engineering"]`, to support multiple groups.
* Keep claim names consistent with your IdP, for example `groups` or `roles`.
* Avoid special characters in claim values.
* Use lowercase claim values to avoid case-sensitivity issues.

### Group Management

* Create groups in Private Mendix Platform before you use a mapping with **Auto gen group** set to **No**.
* Set **Auto gen group** to **Yes** to create groups dynamically. If you do, establish a naming convention for the generated groups and regularly remove unused ones.

### Role Assignment

* Use **Enable Default Group & Role** for baseline access for all users.
* Use **Claim Group Mapping** for team-based resource access.
* Use **Claim Platform Role Mapping** for administrative privileges.
* Document which claims map to which roles.

### Security

* Limit the **Administrator** and **CompanyAdmin** roles to specific claim values.
* Follow the principle of least privilege by defaulting to the **Contributor** and **User** roles.
* Regularly review and audit platform role assignments and group memberships.

### Maintenance

* Coordinate claim changes with your IdP administrators.
* Test mapping changes in a non-production environment first.
* Communicate role and group changes to affected users.
* Keep your claim mapping documentation up to date.

## Troubleshooting {#troubleshooting}

### Users Are Locked Out After Signing In

Users see the error `<email> is in use. Can't create a new user with same email address. Login failed.`

#### Cause

The user provisioning flow was changed after users were provisioned.

#### Solution

To solve this issue, perform the following steps:

1. Revert the user provisioning flow to its original setting.
2. If you cannot revert, delete the duplicate user accounts.
3. Transfer app ownership if needed.
4. Ask the users to sign in again.

### A User Is Not in the Expected Group

#### Cause

The claim value does not match the mapping configuration.

#### Solution

To solve this issue, perform the following steps:

1. Check the user's OIDC token. You may need to ask your IdP administrator.
2. Verify that the claim name matches the mapping exactly. Claim names are case-sensitive.
3. Verify that the claim value matches the mapping.
4. If **Auto gen group** is set to **No**, verify that the group exists.

If the values do not match, update the mapping to match the token values, or ask your IdP administrator to add the missing claims to the token.

### A User Has the Wrong Resource Role

#### Cause

Multiple mappings exist for the same claim value with different roles.

#### Solution

Review the **Claim Group Mapping** table for duplicate entries, and remove or consolidate them. If duplicates exist, the last matching mapping wins.

### A Platform Role Is Not Assigned

#### Cause

No matching entry exists in **Claim Platform Role Mapping**.

#### Solution

To solve this issue, perform the following steps:

1. Add a mapping in the **Claim Platform Role Mapping** section.
2. Verify that the claim value matches the token.
3. Ask the user to sign out and sign in again.
