---
title: "Access Management"
url: /developerportal/access-management/
weight: 12
description: "Describes the Access Management page of your project."
aliases:
    _ /developerportal/general/team/
---

## Introduction

The **Access Management** page displays all the people who have access to the project. It also allows you to add or remove people from the project, or to edit their roles.

At the top of the page, a banner displays the team that maintains the project. You can click it to access that team in Control Center.

The **Access Management** page is made up of the **People with Access** and **Pending Invites** tabs, which are described in the subsequent sections.

## People with Access

The **People with Access** tab displays all the people who have access to that project. The following details are available for each of them:

* **User** – The name of the user and their company.
* **Status** – Whether the user is a team member or a collaborator.     
    Team members are part of the team created in Control Center. Only company admins can remove them or edit their roles.     
    Collaborators are individual people added only to this specific project, but not to its managing team.
* **Email** – The user's email address.
* **Role** – The user's role within the project.
* The option to **Remove** a user. 
* The option to **Edit Role** for a user.

From this tab, you can click **Invite Collaborators** to add individual people to the project.

### Inviting Collaborators{#inviting}

Anyone with invitation permissions in their role can invite new collaborators. When you invite a new collaborator, you can select a role with the same or less permissions as your own. The notable exception is when [Mendix Admins](/control-center/mendix-admins-page/) invite new collaborators. They can appoint any role to any collaborator.

To invite new collaborators, follow these steps:

1. Click **Invite Collaborator** in the top right of the **People with Access** table.
2. In the **Email addresses** field, enter the email addresses of the Mendix users you want to invite to the project.
3. Select a **Project role** for the new collaborators.
4. Click **Send Invites**.

{{% alert color="info" %}}If you invite a Mendix user from your company to an app owned by your company, the invited user is added directly to the project's team.{{% /alert %}}

#### External Invitations

You can invite users with email addresses outside of your [company domains](/control-center/company-settings/#company-email-domains), provided your company administrator has allowed this setting. If permitted, the user will receive an email invitation to join the project.    
For more information, see [Allowing External User Invites to Projects](/control-center/security-settings/#allow-external-users).

## Pending Invites

The **Pending Invites** tab displays all of the collaborator invites you have sent that have not yet been accepted. The following details are available for each of them:

* **Invitee** – The email address of the collaborator you invited.
* **Invited by** – The user who sent the invite.
* **Date** – The date when the invite was sent.
* **Expires in** – The number of days for which the invite is still available. Invites expire within 14 days.
* **Retract** – Cancel the invitation you sent to that email address. This option is only displayed for you if you are the user who sent the invitation.
