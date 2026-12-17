---
title: "Access Management"
url: /developerportal/access-management/
weight: 12
description: "Describes the Access Management page of your project."
aliases:
    - /developerportal/general/team/
---

## Introduction

The **Access Management** page displays all the people who have access to the project. It also allows you to add or remove people from the project, or to edit their roles.    
To open the page, open your app in [Projects](https://projects.home.mendix.com) and click **Access Management** in the navigation pane.

At the top of the page, a card shows the team that the project is assigned to: its name, the number of projects and members, its description, and the pictures of its projects and members. If you are a member of that team, you can click the team name to open the team in **Teams**. If the project is not assigned to a team, the card shows **No Teams Yet!**.

Below the card, a short text explains that team members are managed in Control Center by a Mendix Admin.

If the project has pending invites, the page shows two tabs: **People With Access** and **Pending Invites**. If there are no pending invites, the page shows only the list of people with access.

## People with Access

The **People with Access** tab displays all the people who have access to that project. The following details are available for each of them:

* **User** – The name of the user and their company.
* **Status** – Whether the user is a **Team Member** or a **Collaborator**. This column is only shown if the project is assigned to a team.     
    Team members come from the team that the project is assigned to. A Mendix Admin manages them in Control Center, so you cannot remove them or change their role on this page.     
    Collaborators are people who were added only to this project, and not to its team.
* **Email** – The user's email address.
* **Role** – The user's role within the project.
* **Remove** and **Edit Role** – Options to remove a collaborator or change their role, if your role allows it. These options are not available for team members.

From this tab, you can click **Invite Collaborator** to add individual people to the project.

### Inviting Collaborators{#inviting}

Anyone with invitation permissions in their role can invite new collaborators. When you invite a new collaborator, you can select a role with the same or less permissions as your own. The notable exception is when [Mendix Admins](/control-center/mendix-admins-page/) invite new collaborators. They can appoint any role to any collaborator.

To invite new collaborators, follow these steps:

1. Click **Invite Collaborator** in the top right of the **People with Access** table. The **Invite Members** dialog box is displayed.
2. In the **Email addresses** field, enter the email addresses of the Mendix users you want to invite to the project.
3. Select a **Project role** for the new collaborators.
4. Click **Send Invites**.

## Pending Invites

The **Pending Invites** tab displays all of the invites that you have sent to external collaborators and that have not yet been accepted.     
External collaborators are users with email addresses outside of your [company domains](/control-center/company-settings/#company-email-domains). You can invite such external users if your company admin has allowed this setting. For more information, refer to [Allowing External User Invites to Projects](/control-center/security-settings/#allow-external-users).

{{% alert color="info" %}}
If you invite a collaborator from your company, they do not need to accept the invite. As such, there will be no corresponding entry on the **Pending Invites** tab.
{{% /alert %}}

The following details are available for each pending invite:

* **Invitee** – The email address of the external collaborator you invited. The invited collaborator receives an email to accept the invitation.
* **Invited by** – The user who sent the invite.
* **Date** – The date when the invite was sent.
* **Expires in** – The number of days for which the invite is still available. Invites expire within 14 days.
* **Retract** – Cancel the invitation you sent to that email address. 
