---
title: "Enabling Connectivity between Mendix on Azure and Other Private Networks"
url: /developerportal/deploy/mendix-on-azure/configuration/interconnecting-networks
description: "Describes interconnecting Mendix on Azure with private networks."
weight: 10
---
## Introduction

Mendix on Azure supports various use cases where connectivity to other private Azure networks is required. This section explains those use cases, outlines supported connectivity methods, and provides detailed guidance on establishing such network connectivity.

## Use Cases

Typical use cases depending on private connectivity between Mendix on Azure and other private networks include:

* Ensuring Mendix apps are exposed only to internal private networks for security and compliance, allowing access only to authorized personnel.
* Integrating Mendix applications with services available solely within your organization's private network for security and compliance reasons.
* Establishing direct read-only database access to the databases supporting your Mendix applications, for example in case your company policy mandates secure ingestion of all corporate data into a central Data Lake.

## Supported Private Connectivity Methods

During cluster initialization, Mendix on Azure automatically deploys into a new Azure Virtual Network. Resources on this network can connect with other resources via two native Azure methods:

* [Azure Virtual Network Peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview)
* [Azure Private Link](https://learn.microsoft.com/en-us/azure/private-link/private-link-overview) with [Azure Private Endpoints](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview)

{{% alert color="info" %}} Mendix on Azure always deploys a dedicated Azure virtual network during cluster initialization. Deploying onto an existing Azure virtual network is currently not supported. {{% /alert %}}

### Pros and Cons of vNet Peering and Private Link with Private Endpoints

The table below compares the possibilities and constraints of both supported methods. More details are available in the Microsoft documentation linked above.

{{< expandable-table >}}

| Aspect | Azure VNet Peering | Azure Private Link with Azure Private Endpoints |
| --- | --- | --- |
| Primary Use | Connect entire virtual networks | Secure access to specific services |
| Security Level | High (exposes entire vNet) | Highest (exposes only a single endpoint) |
| Overlapping IP space | Not supported | Supported (exposes one endpoint using NAT)  |
| Supported use-cases | All use-cases | All except direct database access |

{{< /expandable-table >}}

## Implementing Supported Private Connectivity Methods

The diagram below shows a scenario where a secondary Azure virtual network co-exists alongside the virtual network hosting a customer's Mendix on Azure environment. The next two sections provide step-by-step instructions for interconnecting these networks using Azure Virtual Network Peering and Azure Private Link with Private Endpoints.

{{< figure src="/attachments/deployment/mx-azure/separate-access-groups.png" class="no-border" >}}

### Solution 1: Azure Virtual Network Peering {#network-peering}

The following diagram illustrates bi-directional [virtual network peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview) connecting the Mendix on Azure virtual network with another virtual network.

{{< figure src="/attachments/deployment/mx-azure/virtual-network-peerings.png" class="no-border" >}}

To enable virtual network peering between your Mendix on Azure virtual network and another virtual network:

1. In the Microsoft Azure portal, [set up a new bi-directional virtual peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-peering?tabs=peering-portal#create-a-virtual-network-peering)
2. Locate the Mendix on Azure virtual network inside the [Managed Resource Group of your Mendix on Azure environment](/developerportal/deploy/mendix-on-azure/configuration/#mrg).

    {{< figure src="/attachments/deployment/mx-azure/virtual-network-peerings-add.png" class="no-border" >}}

3. Adjust routing tables and/or network security groups as needed to allow traffic between the Mendix on Azure cluster virtual network and your other networks.

#### DNS Name Resolution towards Mendix App cluster

Virtual network peering enables IP traffic flow but DNS resolution must also be configured so users in other networks can reach Mendix apps by name. For apps using the default URL format (`xxx.azure.mendixapps.io`), perform the following actions:

1. Create an [Azure Private DNS zone](https://learn.microsoft.com/en-us/azure/dns/private-dns-privatednszone).
2. In the **Instance details**, enter the domain suffix of your Mendix app, e.g., *azure.mendixapps.io*.

    {{< figure src="/attachments/deployment/mx-azure/virtual-network-peerings-name.png" class="no-border" >}}

3. Create a [DNS record](https://learn.microsoft.com/en-us/azure/dns/dns-operations-recordsets-portal) for your Mendix app:

    * **Name** - The app name (e.g., *myapp*), or use a wildcard (*) for automatic resolution of new apps.
    * **IP** - The IP address of the internal load balancer, found on the Load Balancer resource in the [Managed Resource Group](/developerportal/deploy/mendix-on-azure/configuration/#mrg).
    
4. Create a [virtual network link](https://learn.microsoft.com/en-us/azure/dns/private-dns-virtual-network-links) to link this DNS zone to the virtual networks hosting the users who need access.

Users in linked networks can now access Mendix apps using the usual URLs.

#### DNS Name Resolution toward Resources in Other Networks {#name-resolution-dns-override}

To allow Mendix apps to resolve internal services in your network, configure DNS resolution using one of the following options.

##### Option 1: Link a Private DNS Zone{#dns-zone-outside-mrg}

The Mendix on Azure virtual network is located in the [Managed Resource Group](/developerportal/deploy/mendix-on-azure/configuration/#mrg), which is protected by [Azure deny assignments](https://learn.microsoft.com/en-us/azure/role-based-access-control/deny-assignments). This prevents you from creating or modifying most resources, including Private DNS zones and their record sets, directly inside that resource group.

To manage your own DNS records for internal services without running into these restrictions, you can link a self-managed private DNS zone to the Mendix virtual network by performing the following steps:

1. Create a new [Azure Private DNS zone](https://learn.microsoft.com/en-us/azure/dns/private-dns-privatednszone) for the FQDNs which you need Mendix apps to resolve (for example, *internal.yourcompany.com*), in a resource group you fully control, outside the Managed Resource Group.
2. Add [DNS records](https://learn.microsoft.com/en-us/azure/dns/dns-operations-recordsets-portal) in this zone pointing to the IP addresses of your internal services.
3. Create a [virtual network link](https://learn.microsoft.com/en-us/azure/dns/private-dns-virtual-network-links) from this Private DNS zone to the Mendix on Azure virtual network in the [Managed Resource Group](/developerportal/deploy/mendix-on-azure/configuration/#mrg).

Because the zone lives in a resource group you own, you can add, change, or remove records yourself at any time, without needing to modify anything inside the Managed Resource Group.

{{% alert color="info" %}}
This is standard Azure Private DNS configuration, not something specific to Mendix on Azure. Refer to the Microsoft documentation linked above for full details on managing Private DNS zones and virtual network links.
{{% /alert %}}

##### Option 2: Configure Conditional DNS Forwarding

If your Mendix applications need to resolve internal domains in your organization's network (for example, on-premises services or resources in peered Azure VNets), Mendix Support can configure conditional DNS forwarding via CoreDNS.

Mendix on Azure uses CoreDNS within the Kubernetes cluster to handle DNS resolution for your application pods. Support can configure specific domain suffixes (for example, `internal.yourcompany.com`) to be forwarded to your organization's DNS servers, while all other DNS queries continue to use Azure's default DNS.

###### Prerequisites

Before requesting conditional DNS forwarding, ensure that you fulfill the following prerequisites:

* Network connectivity - Your DNS servers must be reachable from the Mendix on Azure virtual network (through VNet peering, VPN Gateway, or ExpressRoute).
* Firewall rules - You must allow UDP and TCP traffic on port 53 from the Mendix on Azure virtual network to your DNS servers.
* DNS server configuration - Your DNS servers must be configured to resolve the domains which you want to forward.

###### Requesting Conditional DNS Forwarding

To request conditional DNS forwarding, raise a support ticket with Mendix Support and provide the following information:

* Environment names - Specify which Mendix on Azure environments need this configuration.
* Domain suffixes - List the internal domains which your apps need to resolve (for example, `internal.yourcompany.com`, `onprem.company.local`).
* DNS server IP addresses - List the IP addresses of your organization's DNS servers that should receive forwarded queries.

{{% alert color="info" %}}
CoreDNS matches domains by longest suffix. Because of that, configuring `yourcompany.com` automatically covers all subdomains like `api.internal.yourcompany.com`.
{{% /alert %}}

### Solution 2: PrivateLink with Private Endpoints

Alternatively, connectivity can be established with [Azure Private Endpoints](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview). The diagram below shows private endpoints added to each virtual network, enabling direct connections to Mendix apps or services in other networks.

{{< figure src="/attachments/deployment/mx-azure/private-endpoints.png" class="no-border" >}}

#### Creating a Private Endpoint to Mendix Apps {#pls}

To create a Private Endpoint for accessing Mendix on Azure apps from another virtual network:

1. In the Azure portal, configure a new [Azure Private Link service](https://learn.microsoft.com/en-us/azure/private-link/private-link-overview) targeting the Mendix AKS cluster load balancer in the [Managed Resource Group](/developerportal/deploy/mendix-on-azure/configuration/#mrg). Follow the [Microsoft instructions](https://learn.microsoft.com/en-us/azure/private-link/create-private-link-service-portal?tabs=dynamic-ip#create-a-private-link-service).

    {{< figure src="/attachments/deployment/mx-azure/private-link.png" class="no-border" >}}

2. Create an Azure Private Endpoint in a virtual network accessible to your users.
3. Under the **Resource** tab, specify the following:

    * **Resource type** - **privateLinkServices**
    * **Resource** - The private link service created in step 1
 
4. Under the **Virtual Network** tab, specify the following:
 
    * **Virtual network**: The network reachable by your users

5. Configure additional settings as needed.
6. Create an [Azure Private DNS zone](https://learn.microsoft.com/en-us/azure/dns/private-dns-privatednszone) and enter the Mendix app domain suffix, for example, *azure.mendixapps.io*, under **Instance details**.

    {{< figure src="/attachments/deployment/mx-azure/virtual-network-peerings-name.png" class="no-border" >}}

7. Create a [DNS record](https://learn.microsoft.com/en-us/azure/dns/dns-operations-recordsets-portal) for your Mendix app:
 
    * **Name** - The app name (for example, *myapp*), or use a wildcard (`*`) for automatic resolution of new apps.
    * **IP** - The private endpoint IP address.
 
8. Link the DNS zone with the virtual networks of users via a [virtual network link](https://learn.microsoft.com/en-us/azure/dns/private-dns-virtual-network-links).

Users in these networks can now access Mendix apps through the standard URLs.

#### Creating a private endpoint to internal services {#pe-internal}

To enable Mendix apps to connect to internal services in another virtual network:

1. Ensure the internal service is exposed through an Azure Private Link service, as described in Microsoft documentation.
2. Create an Azure Private Endpoint in the [Managed Resource Group](/developerportal/deploy/mendix-on-azure/configuration/#mrg).
3. On the **Resource** tab, specify:
 
    * **Resource type** - **privateLinkServices**
    * **Resource** - The private link service exposing the internal service.
 
4. On the **Virtual Network** tab, specify the following:

    * **Virtual network** - The Mendix-managed virtual network.
 
5. Configure DNS resolution by creating a Private DNS zone pointing the service's FQDN to this Private Endpoint. Link this DNS zone to the Mendix virtual network using a virtual network link as detailed in the [Managed Resource Group](/developerportal/deploy/mendix-on-azure/configuration/#mrg).
