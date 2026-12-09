---
title: "Teams"
url: /control-center/teams/
description: "Describes the Teams page in the Mendix Control Center, where you create teams, add members, and assign apps."
weight: 15
no_list: true
---

## Introduction

A team is a group of platform members that is responsible for a set of apps in your company. Teams sit between the company level and the individual app level. They give you a central place to see who owns which app and who to contact when an app needs attention.

On the **Teams** page, you can do the following:

* Create teams and add members to them.
* Assign a role to each team member.
* Assign apps to teams.
* Edit and delete teams.

## Teams Overview {#overview}

The **Teams** page lists all your teams and all the teams in your company. If no teams exist yet, the page shows a **No Teams Yet** message and an **Add Team** button.

The page is split up into the following tabs:

* The **My Teams** tab displays all the teams that you are part of.
* The **Company Teams** tab shows all the teams in your company, whether you are part of them or not.

Each team card shows the following:

* The team image
* The team name
* The number of projects and members in the team
* The Technical Contact of each project, if the corresponding app is deployed

To find a team, enter a name in the search field.

When you select a team in the list, a side panel opens. The panel shows the following details:

* The team's name, which can be edited.
* The team's description, which can be edited.
* The team's **Members**, along with their email addresses and roles. You can edit the role of a team member, or remove them from the team.
* The **Projects** assigned to the team. You can remove any project, or add new ones. If the corresponding app is deployed, you can see its Technical Contact.
* The **Delete this Team** button, which allows you delete the team.

## Ownership Model

Teams follow these rules:

* An app can belong to only one team. When you assign an app that already belongs to another team, it is removed from that team.
* All members of a team get access to the apps assigned to the team, with their role in that team.
* Assigning an app to a team does not change the technical contact of the app.

## Creating a Team {#create-team}

To create a team, follow these steps:

1. In Control Center, go to **People** > **Teams**.
2. Click **Add Team**.
3. Under **Team Info**, add the following:

    * A **Team Name**. This field is required.
    * A **Description** of up to 500 characters. This field is required.
    * An image for the team. This is optional.     
      To do that, click **Upload Image**.  If you do not upload an image, the team gets a default team icon.

4. Under **Members**, add members to the team. For more information, refer to [Adding Members to a Team](#add-members).
5. Under **Projects**, assign projects to the team. For more information, refer to [Assigning Projects to a Team](#assign-projects).
6. Click **Save**.

<!-- CHECK IF THIS IS TRUE: If the team has members and projects, a Warning: Creating this team will update member roles dialog box opens. The roles assigned to team members overwrite any existing project-specific roles in all apps linked to the team. Click Create Team to confirm, or click Cancel to go back.

If you leave the page with unsaved changes, an Unsaved Changes dialog box asks whether to save them. Click Save Changes, Discard Changes, or Cancel. -->

### Adding Members to a Team {#add-members}

To add members to a team, follow these steps:

1. In the **Members** section, click **Add Members**. The **Add Team  Members** window is displayed.
2. In the **Email Address** field, start typing to find company members. To add several members at once, enter multiple email addresses separated by a comma or a space.
3. From the **Role** drop-down list, select a role for the members.
4. Click **Add Members**.

Only members from your organization can be added. External users cannot be added.

{{% alert color="warning" %}}
The role you assign overwrites any existing project-specific roles for apps linked to the team. A member's role is updated in all linked apps.
{{% /alert %}}

After you add members, the Members section lists each member with their name, email address, and role. You can do the following:

* Change the role of a member in the role list.
* Select **Team Admin** to make a member an admin of the team.
* Click {{< icon name="remove" >}} to remove a member from the team.

If a member is deactivated, the list shows a **Deactivated** label. Deactivated members do not have access, and you can remove them from the list.

### Assigning Projects to a Team {#assign-projects}

To assign projects to a team, follow these steps:

1. In the **Projects** section, click **Assign Projects** (or **Add Projects** if the team already has projects).
2. On the **Select Projects** tab, search for project by name or ID, and select the ones you want to assign. This field is required.
3. Click **Next**.
4. On the **Review Projects** tab, review the list of projects. Click {{< icon name="remove" >}} next to an app to remove it from the list.
5. Click **Save**.

After you assign a project, all members of the team get access to it with their role in the team.

If some of the selected projects already belong to another team, the **Review Projects** step shows a warning, informing you that these projects are removed from their current team and assigned to this one.

Changes are permanent once you save the team.

## Editing a Team

To edit a team, follow these steps:

1. Open the team from the **Teams** page. 
2. In the **Team Info** section, change the team name, the description, and the image as necessary.
3. In the **Members** section, add or remove members.
4. In the **Projects** section, add or remove projects.
5. Click **Save** to apply your changes, or click **Cancel** to discard them. 

## Deleting a Team {#delete-team}

To delete a team, follow these steps:

1. Open the team from the **Teams** page.
2. In the **Danger Zone** section, click **Delete** next to **Delete this Team**.
3. In the **Delete Team?** dialog box, click **Delete** to confirm.

When you delete a team, the following changes happen:

* All team members lose access to all projects assigned to the team.
* Technical contacts keep their roles in all their projects.
* Member profiles and projects are kept.

You cannot delete a team if this leaves a project without an admin. In that case, the **This team cannot be deleted** dialog box lists the affected apps. Assign a new Scrum Master to each of these apps, and then delete the team.
