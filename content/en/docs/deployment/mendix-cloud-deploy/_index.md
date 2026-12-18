---
title: "Mendix Cloud"
url: /developerportal/deploy/mendix-cloud-deploy/
weight: 8
description: "This document describes Mendix Cloud, the default AWS-powered deployment for Mendix applications. It also provides information about Free App features, limitations, manual and automatic deletion policies, and archiving. This document also provides information to learn about Licensed App capabilities, including resource packs, high availability, regional fallback, database configurations, URLs, and Mendix pricing plans to optimize your app deployment and management."
#To update these screenshots, you can log in with credentials detailed in How to Update Screenshots Using Team Apps.
#If moving or renaming this doc file, implement a temporary redirect and let the respective team know they should update the URL in the product. See Mapping to Products for more details.
#The anchor #plans, below, is mapped from Control Center within the Mendix Portal.
---

## Introduction

Mendix Cloud is the default deployment option for Mendix applications. It is a public cloud service for Mendix applications, with infrastructure built and maintained by Mendix and built on top of Amazon Web Services (AWS). Mendix Cloud is optimized to run Mendix applications, is available in multiple regions around the globe, and comes with high availability options.

There are several options for deployment with Mendix Cloud:

* [Mendix Free](https://www.mendix.com/pricing/start-for-free/) – If you are new to the Mendix community and want to create, deploy, and share your own app, you can do so for free using Mendix's limited Free App environment. Note that Free Apps do not support complex or large applications, only run for a couple of hours before shutting down, cannot be scaled, and provide limited operational information.
* [Mendix Cloud with licensed nodes](https://www.mendix.com/evaluation-guide/app-lifecycle/mendix-cloud-features/) – With a license, you can take advantage of Mendix Cloud's full features, including deep insights, alerting, high availability, and backups.
* [Mendix Cloud Dedicated](https://www.mendix.com/evaluation-guide/app-lifecycle/mendix-cloud-overview/#mendix-cloud-vpc) – Organizations can have their own Mendix Cloud through Mendix Cloud Dedicated, a single-tenant instance of the public Mendix Cloud that runs only that organization's applications.

### Free App {#free-app}

Free Apps make it possible to start creating and deploying apps with Mendix for free. Free Apps have several limitations compared to licensed apps. The main limitations are summarized in the table below:

{{< expandable-table >}}

| Feature | Free App | Licensed App |
| ------- | -------- | ------------ |
| Number of users | Unlimited users for regular Free Apps; six concurrent users for an unlicensed app running on another cloud platform (such as SAP BTP) | Depends on your [pricing plan](#plans) |
| Sleep mode | Goes into sleep mode after about an hour of inactivity and automatically resumes when a user accesses it; all your data is retained while the app is in sleep mode | Does not have a sleep mode |
| Disk storage | 0.5 GiB Database and 1 GiB Files | Depends on your pricing plan |
| App vCPUs | 0.5 | Depends on your pricing plan |
| Scheduled events | Are not run | Are run and can be configured from the Mendix Portal |
| Environments | Single environment in Mendix Cloud | A node in the cloud that has one or more environments, for example, production, acceptance, and test |
| Deployment | Can only be deployed to the cloud from Mendix Studio Pro | Can be deployed from Mendix Studio Pro, from the Mendix Portal, or through an API |
| Custom domains | Not available | Can be configured from the Mendix Portal |
| Access restriction profiles | Not available | Can be configured from the Mendix Portal |
| Client certificates | Not available | Can be configured from the Mendix Portal |
| Starting and stopping your app manually | Not available | Available in the Mendix Portal |
| Constants | Defined in Studio Pro | Configurable through environment variables in the Mendix Portal |
| Runtime settings | Not available | Configurable through runtime and settings in the Mendix Portal |
| Scalability | Only one instance and a fixed amount (1 GiB) of memory | Configurable in the Mendix Portal |
| Metrics, alerts, and log levels | Not available | Available |
| Historic app logs | Not available; only live logs are available | Available |
| Backups | Performed daily and cannot be triggered manually; stored for up to two weeks | Performed daily and can also be created manually; kept for up to one year, depending on your plan |
| Support | No support | Depends on your license option |

{{< /expandable-table >}}

#### Sleep Mode

Due to the limitations of a Free App, it enters sleep mode after about an hour of inactivity. If you access the app during this time, it displays the following message: 

{{< figure src="/attachments/deployment/mendix-cloud-deploy/appresumed.png" alt="A Resuming app message" width=60% class="no-border" >}}

If your app does not wake up after a few minutes, contact [Mendix Support](https://support.mendix.com).

To prevent your Free App going into sleep mode, upgrade to a licensed app running on a node in Mendix Cloud. For more information, see [Licensing Mendix Cloud Apps](/developerportal/deploy/licensing-apps/).

#### Deleting Free Apps

This section outlines the different ways Free Apps can be deleted from the Mendix Platform.

##### Manually Deleting Free Apps {#free-apps-manual-deletion}

As a [Technical Contact](/developerportal/access-management/app-roles/#technical-contact) you can manually delete a Free App after publishing it from Studio Pro by following these steps:

1. From [Projects](https://projects.home.mendix.com), go to the **Environments** page of your app.
2. Click **More Options** ({{< icon name="three-dots-menu-horizontal" >}}) on the **Sandbox** environment.
3. Click **Delete**.

Deleting a Free App deletes the running app, its database, files, and backups. However, the project on the Mendix Platform and its repository on the [Team Server](/developerportal/repository/team-server/) remain active and accessible.

##### Automatic Archiving of Free Apps {#free-apps-archival}

If a Free App has been in sleep mode for three months or longer, it may be archived. For Free Apps that are going to be archived, the [Technical Contact](/developerportal/access-management/app-roles/#technical-contact) is informed two weeks beforehand. 

Upon archiving, the project on the Mendix Platform and repository on the [Team Server](/developerportal/repository/team-server/) are retained and will remain active and accessible, but the running app, database, files, and backups for the Free App are deleted.

There are two ways to prevent your Free App from being archived:

* Visit the Free App
* Deploy a new version of your app to your Free App environment

##### Automatic Deletion of Unused Projects {#projects-deletion}

If a project has never seen any activity since it was created, it is kept on the Team Server for a maximum of one year. After this, the project on the Mendix Platform, its repository on the Team Server, and any Mendix Cloud resources associated with the project will be permanently deleted.

The system uses the following criteria when determining if an app is unused:

* Free App (i.e. unlicensed)
* Deployed to the Public Mendix Cloud
* Unpinned
* A project team with only 1 team member
* The app was created more than a year ago
* No commits since the app was created

Once a project is marked for deletion, the system applies a grace period of 14 calendar days before it is permanently deleted.

You can prevent this clean up by performing one of the following actions:

* Make changes and commit them to the Team Server
* [Pin your app](/developerportal/#project-tiles)
* [Invite someone](/developerportal/access-management/#inviting) to collaborate with you on your app

Pinning a project that has been marked for deletion unmarks it immediately. Changes to the other criteria do not affect the mark-for-deletion immediately, but are verified before the actual deletion.

### Licensed App

A licensed app runs on a node with at least two environments: production and acceptance. If required, you can also add a test environment or use [Flexible Environments](#flexible-environments). Your licensed app is linked to a node and can be deployed to any of these environments. It is possible to specify different [resource packs](#resource-pack) for each of these environments, but Mendix recommends that you make your production and acceptance environments the same size.

{{% alert color="info" %}}
Each environment can only run a single version of an app. Additionally, all the environments of a node should be used to run versions of the same app that is linked to the node.
{{% /alert %}}

#### Flexible Environments {#flexible-environments}

If the standard environments that you get with a licensed app do not meet your requirements, you can request a Mendix Cloud node with Flexible Environments. With Flexible Environments, you can specify how many environments you want in your node. You can also decide what to call them.

### Database

Apps deployed to Mendix Cloud are configured to use a PostgreSQL database. It is not possible to configure your app to use an alternative database if it is deployed to Mendix Cloud.

If you need to use a different database, consider deploying your app to a different platform. For more information, see [Deploying Apps](/deployment/).

### URLs and Ports

Apps that run on Mendix Cloud are automatically assigned their own URLs. The format of the URL depends on the license and environment type, and can be one of the following:

{{< expandable-table >}}

| License Type | Environment | URL Format | Example URL |
| ------------ | ----------- | ---------- | ----------- |
| Licensed app | Production  | Depends on the region:<br /> `{app-name}.mendixcloud.com`<br />or<br />`{app-name}.apps.{region}.mendixcloud.com` | `myappname.mendixcloud.com`, <br /> `myappname.apps.ap-3a.mendixcloud.com` |
| Licensed app | Test, acceptance, flexible environments | Depends on the region:<br /> `{app-name}-{environment-type}.mendixcloud.com`<br />or<br />`{app-name}-{environment-type}.apps.{region}.mendixcloud.com` | `myappname-accp.mendixcloud.com`, <br /> `myappname-accp.apps.ap-3a.mendixcloud.com` |
| Free App     | N/A         | `{app-name}-sandbox.mxapps.io`<br />or<br />`{app-name}.mxapps.io` | `myfreeappname.mxapps.io` |

{{< /expandable-table >}}

{{% alert color="info" %}}Licensed apps run in clusters deployed on AWS. You can select the region for your app, but not for the cluster. Note that there can be multiple clusters in a region, and the URL of an app on some clusters in a region contains `apps.{region}`.{{% /alert %}}

For licensed apps, you can customize a URL by adding [custom domains](/developerportal/deploy/custom-domains/).

Mendix apps cannot use custom ports. They communicate on the standard HTTP and HTTPS ports (`80` and `443`); connections to HTTP (`80`) are redirected to HTTPS (`443`).

### Number of End-Users for Licensed Apps

The number of end-users supported for your licensed app depends on your [pricing plan](#plans). End-users of your app are classified as either internal or external. You must report this classification for licensing purposes by [implementing User Metering](/developerportal/deploy/implementing-user-metering/) for each end user of your app. The [`USAGE_METRICS_EMAIL_FIELDS` custom variable](/developerportal/deploy/environments-details/#custom-environment-variables) is deprecated and should no longer be used for user classification.

### Supported Mendix Versions {#mendix-cloud-supported-versions}

Mendix Cloud supports deploying and running all [supported major versions](/releasenotes/studio-pro/lts-mts/#major-version) of Mendix. This includes major versions that are supported via the Extended Support product. It is not possible to deploy unsupported versions to Mendix Cloud.

## Mendix Pricing Plans {#plans}

Mendix licenses are sold as part of plans. Plans consist of the following items:

* A subscription to a plan
* A cloud resource pack, which specifies the resources available to your app environment
* Additional resources, such as fallback environments

### Plans

The following plans are available:

* Free
* Standard
* Premium
* Premium Plus

For more information, see [Pricing](https://www.mendix.com/pricing/).

### Cloud Resource Packs {#resource-pack}

Mendix environments are sized by reference to cloud resource packs. These resources are used for application runtime as well as anything else required to run your application, such as agents for any third-party integrations that you have added. The table below shows the current cloud resource packs for Standard, Premium, and Premium Plus plans.

If you have a Standard, Premium, or Premium Plus plan, you can redeem virtual credits known as cloud tokens to purchase cloud resource packs on the Mendix Platform. For more information about how this works, see [Entitlements](/control-center/entitlements/).

The technical details for the cloud resource packs are listed below.

{{< expandable-table >}}

| Pack                                                                   | App RAM | App vCPU | DB RAM  | DB vCPU | DB Storage | File Storage |
| ---------------------------------------------------------------------- | ------- | -------- | ------- | ------- | ---------- | ------------ |
| XS21 Standard                                                                   | 1 GiB   | 0.25     | 1 GiB   | 2       | 5 GiB      | 10 GiB       |
| S21 Standard,<br>S21 Premium                                                    | 2 GiB   | 0.5      | 2 GiB   | 2       | 10 GiB     | 20 GiB       |
| M21 Standard,<br>M21 Premium                                                    | 4 GiB   | 1        | 4 GiB   | 2       | 20 GiB     | 40 GiB       |
| L21 Standard,<br>L21 Premium                                                    | 8 GiB   | 2        | 8 GiB   | 2       | 40 GiB     | 80 GiB       |
| XL21 Standard,<br>XL21 Premium,<br>XL21 Premium Plus                            | 16 GiB  | 4        | 16 GiB  | 4       | 80 GiB     | 160 GiB      |
| XXL21 Standard,<br>XXL21 Premium,<br>XXL21 Premium Plus                         | 32 GiB  | 8        | 32 GiB  | 4       | 160 GiB    | 320 GiB      |
| XXXL21 Standard,<br>XXXL21 Premium,<br>XXXL21 Premium Plus                      | 64 GiB  | 16       | 64 GiB  | 8       | 320 GiB    | 640 GiB      |
| XXXXL21 Standard,<br>XXXXL21 Premium,<br>XXXXL21 Premium Plus                   | 128 GiB | 32       | 128 GiB | 16      | 640 GiB    | 1280 GiB     |
| XXXXL21-5XLDB Standard,<br>XXXXL21-5XLDB Premium,<br>XXXXL21-5XLDB Premium Plus | 128 GiB | 32       | 256 GiB | 32      | 1280 GiB   | 1280 GiB     |

{{< /expandable-table >}}

{{% alert color="info" %}}Premium plans provide multi-AZ fallback, and Premium Plus plans provide multi-region fallback. For more details, see [Additional Resources](#additional-resources), below.{{% /alert %}}

The legacy cloud resource packs listed below are still being used but are not available to new customers. 

{{< expandable-table >}}

| Legacy Pack | App RAM | App vCPU | DB RAM | DB vCPU | DB Storage | File Storage |
| ----------- | ------- | -------- | ------ | ------- | ---------- | ------------ |
| XS20        | 1 GiB   |          | 1 GiB  |         | 5 GiB      | 10 GiB       |
| S20         | 2 GiB   | 0.5      | 2 GiB  | 1       | 10 GiB     | 20 GiB       |
| M20         | 4 GiB   | 1        | 4 GiB  | 1       | 20 GiB     | 40 GiB       |
| L20         | 8 GiB   | 2        | 8 GiB  | 1       | 40 GiB     | 80 GiB       |
| XL20        | 16 GiB  | 4        | 16 GiB | 2       | 80 GiB     | 160 GiB      |
| XXL20       | 32 GiB  | 8        | 32 GiB | 2       | 160 GiB    | 320 GiB      |
| Strato      | 2 GiB   | 0.5      | 1 GiB  | 0.5     | 5 GiB      | 20 GiB       |
| Meso        | 2 GiB   | 0.5      | 8 GiB  | 2       | 20 GiB     | 20 GiB       |
| Iono        | 8 GiB   | 2        | 8 GiB  | 2       | 20 GiB     | 80 GiB       |
| Magneto     | 16 GiB  | 4        | 16 GiB | 4       | 80 GiB     | 320 GiB      |
| S           | 1 GiB   | 0.5      | 1 GiB  | 0.5     | 5 GiB      | 5 GiB        |
| M           | 2 GiB   | 0.5      | 2 GiB  | 1       | 10 GiB     | 10 GiB       |
| L           | 4 GiB   | 1        | 4 GiB  | 2       | 20 GiB     | 20 GiB       |
| XL          | 8 GiB   | 2        | 8 GiB  | 2       | 40 GiB     | 40 GiB       |
| XXL         | 16 GiB  | 4        | 16 GiB | 4       | 80 GiB     | 80 GiB       |

{{< /expandable-table >}}

{{% alert color="info" %}}
You can have a pack using a fraction of a vCPU. This is because several environments can run, completely isolated from each other, on a single virtual machine.
{{% /alert %}}

### Additional Resources{#additional-resources}

For Premium customers using a Premium resource pack, there are additional features available for apps deployed to Mendix Cloud. There are also additional ways to deploy Mendix apps.

#### High Availability and Fallback {#fallback}

Premium plans come with High Availability and Fallback out of the box. This ensures that copies of your app are spread across multiple availability zones (AZs). If there is a problem with a specific AZ, copies of your app running on other AZs remain available.

With a Premium plan, your app can be [horizontally scaled](/developerportal/deploy/scale-environment/). To fully benefit from high availability, your app needs at least two instances so that it is running in more than one AZ. This is important for critical production apps, which cannot afford to have downtime during an AZ outage in the AWS data center.

Fallback ensures that the data in your database is automatically copied to a database in a second AZ. This ensures that all your data is still available to your app if there is an issue with the primary availability zone and app instances have to be started in the second AZ. 

#### Database Latency

For Standard plan apps, the app and database are deployed in the same AZ. Latency is typically less than 1ms, but can vary depending on server placement within the data center.

For Premium and Premium Plus plan apps, the high availability configuration spreads app instances across multiple AZs, so an app instance may or may not be in the same AZ as the database. When they are in the same AZ, latency is similar to the Standard plan. When they are in different AZs, latency is typically in the range of 1–3ms.

These are typical observed values. Mendix Cloud does not guarantee latency between app and database. AWS does not publish latency SLAs for EC2 network traffic, and physical server placement within a data center can vary.

Applications with a hard dependency on low database latency need to be architected with connection pooling, local caching, and bulk-fetching rather than loop-based retrieval. For guidance on efficient queries, refer to [Object Query Language (OQL)](/refguide/oql/).

#### Application Data Replication

With a premium plan, you can replicate application data in Mendix Cloud to another region for security and disaster recovery purposes. For more information, see the [Application Data Replication](/control-center/security-settings/#application-data-replication) section in *Security Settings in Control Center*.

#### Regional Fallback{#regional-fallback}

You can also purchase a Premium Plus plan, which provides all the features of the Premium plan, with the addition of Regional Fallback.

With Regional Fallback, a copy of your database and FileDocuments is maintained in a completely separate region. For example, if your app normally runs in us-east-1, a copy of your data is made in us-west-2. If all the AZs in the primary region become unavailable, you can choose to run your app temporarily in the secondary region with the data that has been copied to that region. Once the primary region is back online, you can revert your app to run in the primary region.

Because this is designed for a catastrophic regional failure, there are some limitations to your normal operations. For example, you cannot deploy a new version of the app while it is running in the secondary region. 

#### On-Premises and Mendix on Kubernetes

If you want to deploy your Mendix apps to other environments, you can add these to your Mendix plan. For example, you can deploy to [SAP BTP](/developerportal/deploy/sap-cloud-platform/) or your own cloud using [Mendix on Kubernetes](/developerportal/deploy/private-cloud/).

## Read More

* [Deploying an App to Mendix Cloud](/developerportal/deploy/mendix-cloud-deploy/deploying-an-app/)
* [Custom Domains](/developerportal/deploy/custom-domains/)
* [Licensing Mendix Cloud Apps](/developerportal/deploy/licensing-apps/)
* [App Roles](/developerportal/access-management/app-roles/)
