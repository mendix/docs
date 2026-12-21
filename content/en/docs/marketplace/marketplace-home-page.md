---
title: "Marketplace Home Page"
url: /appstore/home-page/
weight: 1
no_list: true
description: "Presents overview information on the Mendix Marketplace."
aliases:
    - /appstore/general/
    - /appstore/general/app-store-overview/
    - /community/app-store/
    - /community/app-store/app-store-overview/
    - /developerportal/app-store/app-store-overview/
#If moving or renaming this doc file, implement a temporary redirect and let the respective team know they should update the URL in the product. See Mapping to Products for more details.
---

{{% alert color="info" %}}
For more information about content support, refer to [Marketplace Content Support](/appstore/marketplace-content-support/).
{{% /alert %}}

## Introduction

The [Mendix Marketplace](https://marketplace.mendix.com/) provides access to ready-to-use sample apps, as well as to various components such as connectors, modules, and widgets, that you can use to build your own apps more quickly. The Marketplace also allows you to share the content you have created.

This document describes the different sections of the Marketplace home page, which is your entry point to the various parts of the Mendix Marketplace.

## Explore {#explore}

The search box at the top of the page allows you to explore the Mendix Marketplace. 
You can refine search results using the following filters:

* **Support** – Select between the available support categories. For details, see the [Marketplace Content Support](/appstore/marketplace-content-support/).
* **Visibility** – Choose whether you want to display public, private, or company components.
* **Content Types** – Choose the type of content to display. For details, refer to the [Types of Marketplace Components](/appstore/#components-type) section in *Marketplace*.
* **Category** – Select specific domains in which components or services share characteristics, functions, or purposes.
* **Industry** – Select specific sectors or business domains in which components or services are used.
* **Compatibility** – Choose between Studio Pro major versions.
* **Rating** – Display components based on their ratings in user [reviews](#my-reviews).

For details on finding and installing Marketplace content in Studio Pro, refer to the [Finding and Downloading Content in Studio Pro](/appstore/use-content/#downloading) section of *Using Marketplace Content*.

## Manage Components

The **Manage Components** category contains the items described in the following sections.

### Published {#published}

Clicking **Published** opens the **Manage Components** page. This page lists all the components for which you have maintenance access due to being the component owner, a contributor selected during the component development flow, a member of the component group, or a company admin.    
For an overview of who can manage components based on their role, refer to the [Company Groups](#content-groups) section on this page.    

The following details are displayed for each component:

* **Name** – The component's name. Clicking the name of a component in the list opens its [details page](/appstore/component-details/).
* **Visibility** – Indicates whether the component is public or private.     
    If a component is marked as private, that means the component is your company's private Marketplace content. For details on how this is configured, refer to the [Adding New Marketplace Content](/appstore/submit-content/#adding) section of *Uploading to the Marketplace*. This content can be shared with [guests](#guests).
* **Support Type** – The category of support Mendix offers for the component.
* **Component Type** – The type of component. For details, refer to the [Types of Marketplace Components](/appstore/#components-type) section in *Marketplace*.
* **Status** – This columns shows badges for the following scenarios:

    * If the component has vulnerabilities, it shows a **Vulnerable** badge.
    * If the component is not compatible with React, it shows an **Incompatible** badge.
    
    For components which have vulnerabilities, and which are also not compatible with React, the **Vulnerable** badge is displayed.

    Click **View Findings** in the **Actions** menu to open a page with details.

* **Company Group** – The [company groups](#content-groups) that the component belongs to, if any.
* **Last Updated On** – The date when the component was last updated.
* **Latest Version** – The latest version of the component.
* **Studio Pro Version** – The Studio Pro version required for the component to work.
* **Actions** – Select one of these contextual actions:

    * **Add New Release** – Add a new version of the component.
    * **Manage Versions** – Edit or unpublish any version of the component. Keep in mind the following:

        * If the component is [protected](#group-content) within a [content group](#content-groups), a [group member](#members) can unpublish any version.
        * If the component is not protected within a content group, you can only unpublish a version that you have published yourself.
        * Select **Unpublish** to remove all your versions of the component.
        * The option to unpublish is only available for deprecated components.

        For details on editing, refer to the [Adding New Marketplace Content](/appstore/submit-content/#adding) section of *Uploading to the Marketplace*.

    * **Manage Guests** – Add guests who can download private components. A guest is a Mendix Platform user from outside your organization who can download the selected private [content](#group-content) of this group.     
        When you click **Manage Guests**, the **Guests** window is displayed for that component. Click **Add Guests**, and add the email addresses of the guests you want to invite in the **Guest Email Address** field. The guests you added receive the download link via email.    
        The guests can then see all the private Marketplace content shared with them on their [Shared with Me](#shared-with-me) page.

    * **View Findings** – This option is only displayed if the component has vulnerabilities, as indicated in the **Status** field. It opens the findings window for that component, which displays details about vulnerabilities and compatibility findings. From this window, you can publish a new release of the component to fix any identified issues.
   
    * **Deprecate Component** – Deprecate the component, and select alternatives.    
        For details on deprecating components, refer to [Deprecating Marketplace Content](/appstore/deprecate-content/).

From this page, you can also upload a new component by clicking **Upload Component**. For details, refer to [Uploading Content to the Marketplace](/appstore/submit-content/).

### Drafts {#my-drafts}

Clicking **Drafts** opens the **My Drafts** page, where you can see and manage the drafts for all the Marketplace content you have started.    
Only drafts that have been active over the last 30 days are displayed. Drafts are automatically removed if they have been inactive for more than 30 days.

You can also find details on how many total drafts you have, which drafts are ready to publish or are awaiting approval, and which drafts have been declined.

These are the possible **Status** entries for each item:

* **Incomplete draft** – The draft is incomplete and requires additional information before you can submit it.
* **Ready to publish** – The draft is ready to be published to the Mendix Marketplace.
* **Waiting for approval** – The component is [under review by Mendix](/appstore/submit-content/governance-process/). 
* **Declined** – The draft was declined after review by Mendix. You can find specific feedback in the email notification and on the draft edit page.

Click **More Options** ({{% icon name="three-dots-menu-horizontal" %}}) on a component to access the following options:

* **Edit Draft** – Access the component's draft page, where you can continue editing the component details.
* **Submit Draft** – If your component is ready to be submitted and has no errors, submit it for review.
* **Withdraw Draft** – Withdraw content from the review process after you have submitted it for approval. This returns the content to draft state.
* **Delete** – Delete the draft.

Keep in mind the following: 

* If there is a draft version in progress, you can edit or delete it.
* If there is a draft version in progress, and it is assigned to another user, you can reassign it to to yourself. 

For more information on creating a draft version, refer to the [Updating Existing Marketplace Content](/appstore/submit-content/#updating) section of *Uploading to the Marketplace*.  

## Personal

The **Personal** category contains the items described in the following sections.

### Saved {#saved-components}

Clicking **Saved** opens the **Saved Content** page, which presents the Marketplace content you have [saved](/appstore/component-details/). 

Click the name of the component to access its [details page](/appstore/component-details/).

Click the contextual menu to access options for managing this component:

* **Receive/Stop Email Notifications** – Start receiving email notifications, or stop the notifications if they are enabled.
* **Unsave** – Remove the component from your saved content.

### Shared with Me {#shared-with-me}

This page contains private content shared with you by other companies who have marked you as a [guest](#guests).

### Reviews {#my-reviews}

Clicking **Reviews** opens the **My Reviews** page, which contains the following tabs:

* **My Content** – Reviews of your components provided by other users.
* **My Reviews** – Reviews that you have written for other content.

## Company Groups {#content-groups}

Clicking **Groups** opens the **Content Groups** page. This is visible to all users, but only [Mendix Admins](/control-center/company-settings/) can create and delete content groups. Both [Group Admins](#members) and Mendix Admins can manage content group members. 

You can configure content groups for various levels of access to your company content. The available configuration tabs for each content group page are described in the following sections.

This table breaks down the roles and permissions for content groups:

{{< expandable-table >}}

| Roles                                       | Manage groups (create & delete) | Manage group members | Assign content to group | Manage content (Add new release, manage releases) | View & download group content | View group list | Manage drafts |
| ------------------------------------------- | ------------------------------- | -------------------- | ----------------------- | -------------------------------------------------- | ----------------------------- | --------------- | ------------------ |
| Mendix Admin                                | ✔                               | ✔                    | ✔                       | ✔                                                  | ✔                             | ✔               | ✘          |
| Group Admin                                 | ✘                               | ✔                    | ✔                       | ✔                                                  | ✔                             | ✔               |    ✔      |
| Group Member                                | ✘                               | ✘                    | ✘                       | ✔                                                  | ✔                             | ✔               |      ✔     |
| Organization member (not part of any group) | ✘                               | ✘                    | ✘                       | ✘                                                  | ✔                             | ✔               |      ✘     |
| Developer (not part of any group)           |       ✘                  |   ✘              |      ✘          |   ✔       |    ✔  | ✔ | ✔ |

{{< /expandable-table >}}

### Content Tab {#group-content}

On this tab, you can assign content that can only be managed by members of this group. To assign a component to a content group, click **Assign Content**, and select a Marketplace component from the dialog box.

{{% alert color="info" %}}
A component can only be assigned to one content group at a time. If a component is already assigned to another content group, it will not be displayed in this dialog box.
{{% /alert %}}

Click the contextual menu to access options for managing this content.

The options in this menu are the same as those for the [Published](#published) section. The **Unassign from Group** button is only available for [Group Admins](#members), and can be used to remove content from the content group.

### Members Tab {#members}

On this tab, you can enter the email address of a Mendix Platform user from your company and click **Add Member** to add them as a content group member. Content group members can manage the [content](#group-content) assigned to the group.

Once a member is added, you can select their permission level: **Group Member** or **Group Admin**.

To remove a member, click **Remove** next to their name.

### Guests Tab {#guests}

A guest is a Mendix Platform user from outside your organization who can download the selected private [content](#group-content) of this group. 

You can add guests by using the **Manage Guests** option available in the following places:

* In the **Actions** menu of the component on the **Manage Components** window
* In the component's details page in Mendix Marketplace

The guest can then see all the private Marketplace content shared with them on their [Shared with Me](#shared-with-me) page.

{{% alert color="info" %}}
The guest must be a registered Mendix Platform user. Otherwise, they will not be able to access the shared content.
{{% /alert %}}

To remove a guest, click **Remove**.

### Settings Tab {#settings}

{{% alert color="info" %}}
This tab is only accessible to [Group Admins](#members) and [Mendix Admins](/control-center/company-settings/).
{{% /alert %}}

On this tab, you can enter a **Group Name** and a **Group Description**.

To delete a content group, a Group Admin or Mendix Admin can click **Delete Group**.

## Download Studio Pro

Download the latest version of [Studio Pro](/releasenotes/studio-pro/).    

## Publish Component

Share new Marketplace content that you have developed.

For details, refer to [Uploading Content to the Marketplace](/appstore/submit-content/).
