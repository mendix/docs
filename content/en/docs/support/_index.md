---
title: "Mendix Support"
url: /support/
description: "Provides information on how to obtain support for your Mendix apps."
weight: 54
no_list: false 
description_list: true
cascade:
    - content_type: "Mendix Support"
    - mendix_version: 10
aliases:
    - /howtogeneral/support/index.html
    - /howtogeneral/support/
    - /developerportal/support/
    - /community-tools/support/
---

## What You Can Expect from Mendix Support

Mendix Support strives to answer your questions and solve your problems whenever possible. We may not have every answer, but we will do our best to guide you in the right direction, while trying to make your journey as frictionless as possible.

### Service Level Agreements {#sla}

We are available for all users of the Mendix Platform, and we are bound by service-level agreements (SLAs) with our licensed customers. Licensed customers can select their SLA level: **Standard** or **Premium**. The SLA level determines the specific agreement in the following areas:

* Support availability
* Platform availability
* Maintenance
* Incident response time
* Incident resolution time
* Recovery time objective (RTO)
* Recovery point objective (RPO)

You can check the Mendix SLA [here](https://mendix.com/sla).

### Extended Support {#extended-support}

Extended Support may be offered in cases where the support of a major Mendix version is discontinued in line with its [end of Support date](/releasenotes/studio-pro/lts-mts/#end). Extended Support incurs an additional cost and covers support within one year following the GA release of the latest Mendix major version. 

There are 6-month and 12-month packages available for Extended Support.

For example, support for Mendix 9 will end upon the release of Mendix 12 GA. However, if you have purchased Extended Support, version 9 will be supported for either six months or one year from the release date of Mendix 12 GA.

Please contact your Technical Account Manager, Specialized Account Executive, or Partner Contact or [Mendix Support](https://support.mendix.com/hc/en-us) if you want to know more.

{{% alert color="info" %}}
Extended Support does not apply to applications that contain a native mobile profile. Native mobile applications follow separate support timelines and policies. For more information, see [Support Guidelines for Native Mobile](/releasenotes/mobile/native-support/).
{{% /alert %}}

## Finding Your Answers

We expect that many questions and issues can be solved by reading the [Mendix Documentation](/) and by exploring the [Mendix Community](https://community.mendix.com/). If you cannot find the answer to your question in one of these locations, you can submit a question, incident, or change request to Mendix Support. We will act as the focal point for issues on Mendix Studio Pro, your applications, and the Mendix Portal. We will forward the issue to the second- and third-line if necessary.

### Mendix Academy

[Mendix Academy](https://academy.mendix.com/) issues can also be raised with Mendix Support. This covers all aspects of Mendix Academy, for example technical issues or queries related to certifications. 

{{% alert color="info" %}}
If you have passed a Mendix certification, Mendix Academy will need 3-5 business days to prepare your certificate. You do not need to raise a support ticket as it will only be forwarded to the Academy team.
{{% /alert %}}

## Feature Requests

We would like to invite you to an important channel where you can provide feature requests to Mendix: the [Mendix Community](https://community.mendix.com/link/ideas). Any customer can post a feature request that can be reviewed, expanded on, and voted on by other members of the Mendix community. Based on this feedback, every quarter we will determine which features have the most value according to our customers, and we will implement them.

For more details, see [Mendix Community](/community-tools/mendix-community/).

## Accessing Mendix Support

You can access the Mendix Support team through the [Mendix Support Portal](https://support.mendix.com/), via email (`support@mendix.com`), or by phone (phone numbers are listed in the Support Portal). Please note that critical tickets always need to be accompanied by a phone call to speed up the triage of the issue. In the Support Portal, you can check the status of your personal tickets, check all the submitted tickets for your applications, and provide updates on them.

## What We Expect from You

Mendix supports the Mendix Platform, and we expect you to support the applications that you build on the platform. The standard SLA does not include the following:

* Developing code on your behalf
* Debugging or troubleshooting your applications
* Analyzing and troubleshooting the health and performance of your applications or your infrastructure, except when we suspect an underlying issue exists in the Mendix Platform
* Troubleshooting Mendix community-developed components from the Mendix Marketplace

For more information, see [Support for Different Deployment Strategies](/support/deployment-strategy-support/).

During the start phase, and through part of the scale phase, of your digital transformation journey, it might be best to let your development team (DevOps) handle the support of the applications. As the number of applications grows, it is best to let an expert service desk handle the support of your applications. You can involve your existing service desk team or outsource support to one of our support partners which you can find listed on the [Meet Our Partners](https://www.mendix.com/partners/find-a-partner/) page.

### Mendix Admins

To manage your company account and the users, projects, and licensed cloud nodes of your company, you can appoint [Mendix Admins](/control-center/company-settings/).

Please read more about this in [Control Center](/control-center/).

### Technical Contacts

You need to appoint a [Technical Contact](/developerportal/access-management/app-roles/#technical-contact) for each of your applications running in Mendix Cloud or Mendix Cloud Dedicated. The Technical Contact checks the performance of the applications in the Mendix Portal and receives alerts from the Mendix Portal based on errors and warnings in the application. It is possible to have other team members receive these alerts as well.
Reading these alerts carefully and acting upon them is important, as they can affect the performance of your app. For more information on alerts, see [Alerts](/developerportal/operate/monitoring-application-health/).

### Training

We expect your support team to be trained and certified on Studio Pro and the Mendix Portal so that they can interpret and analyze alerts, graphs, and logs in the Mendix Portal. For more information, please check our available [classroom courses](https://academy.mendix.com/link/classroom) and [expert webinars](https://academy.mendix.com/link/webinar).

## Platform Status

If there is an issue with the Mendix Platform that affects multiple customers, or if there is planned maintenance, we will communicate this through our [status page](https://status.mendix.com/), and send updates on the progress through email if you have subscribed to this service. It is recommended that your service desk team subscribes to updates from this page.

Status updates are sent from this email address: `no-reply@statuspage-notifications.mendix.com`.

## Reach Out to Mendix Support

### Reporting Issues

If, after your analysis, you suspect there is an issue with the Mendix Platform (or if you have questions about your analysis), you can reach out to Mendix Support. We will provide guidance on how to resolve the issues yourself or direct you to Expert Services for further assistance. If we suspect a platform issue, we will involve second- and third-line support for confirmation and, if it is a platform issue, we will fix it. If the issue is commercial (for example, because your app requires a larger app container or additional file storage), we may refer you directly to your Technical Account Manager, Specialized Account Executive, or Partner Contact.

### Large-Scale Testing

You may want to perform testing on your app, which could impact cloud operations. This might include the following:

* Load test
* Performance test
* Penetration (PEN) test 

Your SLA contains the following clause:

> Without first obtaining the prior written consent of Mendix, Customer may not intentionally perform any actions, such as load tests, performance tests, or similar tests that might interfere with or disrupt the integrity or performance of the App Platform or Cloud Services.

If you are planning this sort of testing, you must raise a ticket with Mendix Support and include as much information as possible, including:

* type of test
* IP addresses
* environment IDs
* exact timings
* contact details of parties directly involved – including any third parties who are assisting

Please provide this information as early as possible, at least two weeks in advance of the test date. Mendix may refuse permission to conduct certain types of tests if they violate local laws or pose an excessive risk to the Mendix infrastructure or other customers.

If you want to perform penetration tests, your Technical Account Manager, Specialized Account Executive, or Partner Contact can provide you with an indemnification agreement. This should be signed by all parties, confirming the information above, and agreeing that your tests are legal and do not impact other customers. If you don't know who your Technical Account Manager, Specialized Account Executive, or Partner Contact is, Mendix Support can provide you with their contact details. 

If Mendix is not aware of your tests, you may find that they are interrupted if they cause unexpected alerts to be generated for our Cloud Operations or Security teams. You may also be breaking your agreement with Mendix.

{{% alert color="info" %}}
Mendix cannot change any standard settings for your environments to support your testing. For example, you cannot ask to have the Web Application Firewall (WAF) turned off during your testing.
{{% /alert %}}

## Product Support Period

Mendix supports the current major release and the two prior major releases (and we support each major release for a minimum of 24 months). Because of this, Mendix recommends upgrading your apps to the latest version of Studio Pro at least once a year. We will reach out to you in time if you are running on a version that will become unsupported, so that you have ample time to perform an upgrade.

## Documents in This Category
