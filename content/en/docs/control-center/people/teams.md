---
title: "Teams"
url: /control-center/teams/
description: "Describes how to use Teams in the Mendix Control Center to record which group of people owns each app and to manage their access."
weight: 40
no_list: true
---

## Introduction

Teams sit between the company level and the individual app level on the Mendix Platform. A team is a group of platform members that is responsible for a set of apps. Teams show your organization who owns each app. They also let you manage access to those apps for the whole team at once, instead of inviting members to each app.

{{% alert color="info" %}}
A member in Control Center means a user of the Mendix platform who participates in the development process. It does not mean an end-user of an app built in the Mendix Platform.
{{% /alert %}}

{{% todo %}}
Confirm the release in which Teams is available, and add a version or availability note if needed.
{{% /todo %}}

## How Teams Work

A team has the following properties:

* A name.
* An optional description.
* A contact person.
* Members, who are Mendix Platform members in your company.
* Assigned apps.

Each app can belong to only one team. This gives every app a single point of accountability. You can assign only Mendix apps to a team.

{{% todo %}}
Describe what access team members get on the assigned apps, how app roles map to team membership, and what happens to a member's access when you remove them from the team or remove an app from the team. Source: product or development team.
{{% /todo %}}

## Prerequisites {#prerequisites}

{{% todo %}}
Confirm who can create and manage teams. The product brief describes the company admin creating teams. Confirm whether this requires the Mendix Admin role.
{{% /todo %}}

## Creating a Team {#creating-a-team}

{{% todo %}}
Add the navigation path to the Teams page in Control Center, and the exact labels of the fields and buttons. Add a screenshot of the Teams page.
{{% /todo %}}

To create a team, follow these steps:

1. Open the Teams page in Control Center.
2. Create a new team.
3. Enter a name for the team.
4. Optionally, enter a description.
5. Select a contact person for the team.
6. Add the platform members who belong to the team.
7. Assign the apps that the team owns.
8. Save the team.

{{% todo %}}
Replace the generic steps with the actual UI steps and labels. Confirm whether a team can have one contact person or several, and how the contact person relates to the existing Scrum Master and Technical Contact roles of an app.
{{% /todo %}}

## Managing a Team {#managing-a-team}

{{% todo %}}
Describe how to edit a team, add or remove members, assign or unassign apps, and delete a team. Include what happens to access when you make these changes.
{{% /todo %}}

### Membership Changes Are Processed Asynchronously {#async}

When you change the members of a team, Mendix processes the changes in the team's assigned apps asynchronously. As a result, a member's access to every assigned app might not update immediately.

{{% todo %}}
Confirm the current user-facing behavior and feedback for membership changes that are processed in the background, and how long it can take.
{{% /todo %}}

## Seeing Which Team Owns an App {#viewing-ownership}

{{% todo %}}
Describe where users can see the team that owns an app, such as in the app overview in Control Center. Confirm whether users who are not company admins can see this. Confirm whether the Teams overview page for regular members is available.
{{% /todo %}}

## Team Managers {#team-managers}

{{% todo %}}
Confirm whether the Team Manager role, which can manage a team in addition to the Mendix Admin, is available. If it is, describe its permissions and how to assign it. If it is not, delete this section.
{{% /todo %}}

## Using Teams with the Projects API {#api}

{{% todo %}}
Confirm whether the Projects API returns the team of an app, the source of a membership (direct or through a team), and supports filtering by team. If it does, describe this here and in the [Projects API](/apidocs-mxsdk/apidocs/projects-api/) page. If it does not, delete this section.
{{% /todo %}}

## Read More

* [Members](/control-center/members/) – Manage the members of your company.
* [Apps Overview](/control-center/apps-overview/) – See the apps in your company.
* [Groups](/control-center/groups/) – Set up App Access Groups, which are a different concept from teams.
