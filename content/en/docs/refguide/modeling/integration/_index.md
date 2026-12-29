---
title: "Integration"
url: /refguide/integration/
weight: 110
no_list: false
description_list: true
description: "Introduces the services that Mendix uses for application integration, for instance, OData, REST, and SOAP/Web Services. Mendix can also import and export data from XML and JSON."
---

## Introduction

Integration with other applications (other Mendix apps or applications built with different technology) can be done using REST, OData, GraphQL, SOAP/Web Services, Change Data Capture, and Business Events. Mendix can also import and export data from XML and JSON and supports integration with machine learning models.

Data integration capabilities in Studio Pro is part of [Mendix Connect](#integration-mx-connect).

## Integration and Mendix Connect {#integration-mx-connect}

[Mendix Connect](https://www.mendix.com/data-hub/) is a collection of functionalities available in the Mendix Platform that allows people in your organization to discover, understand, connect, and govern data securely. The following published and consumed integration services in Studio Pro allow you connect and share data between and among apps using APIs:

* [REST services](/refguide/integration/rest-services/)
* [OData services](/refguide/integration/odata-services/) (view and manage in your company's [Catalog](/catalog/))
* [Published GraphQL services](/refguide/published-odata-services/) (experimental)
* [Web services](/refguide/integration/web-services/)
* [Change Data Capture services](/refguide/change-data-capture/)
* [Business Event services](/refguide/business-event-services/)

In addition to integration capabilities in Studio Pro, Mendix Connect functionalities include:

* The [Catalog](/catalog/#catalog-mx-connect), used to register, manage, and govern data in your organization
* Platform-supported [connectors and modules](/appstore/#marketplace-mx-connect) available in the [Mendix Marketplace](/appstore/)

The following services require you to download an external module from the Mendix Marketplace prior to use:

* [Data Importer](https://marketplace.mendix.com/link/component/219833)
* [External Database Connector](https://marketplace.mendix.com/link/component/219862)
* [Business Event services](https://marketplace.mendix.com/link/component/202649)

## Integrating RapidMiner Graph Studio

In addition to the integration capabilities available in the Studio Pro, Mendix also supports integration with external systems through RapidMiner Graph Studio. The RapidMiner Graph Studio provides a scalable environment for connecting, managing, and analyzing graph-based data. For more information, see [Integrating Mendix with RapidMiner Graph Studio](/refguide/graph-studio/).

## Authenticating with External Services

{{% alert type="info" %}}
Authentication documents are currently in beta. For more information, see [Release Status](/releasenotes/release-status/).
{{% /alert %}}

To authenticate with external services, you can use an authentication document. An authentication document lets you define the authentication method and credentials once, and reuse them in your microflows, for example, with the [Get Authentication Data](/refguide/get-authentication-data/) and [Send Email](/refguide/send-email-action/) activities. Basic and OAuth 2.0/Entra ID (Client Credentials) authentication are supported. For more information, see [Authentication](/refguide/authentication/).

## Documents in This Category
