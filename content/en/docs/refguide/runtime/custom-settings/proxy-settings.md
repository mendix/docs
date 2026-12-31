---
title: "Proxy Settings"
url: /refguide/custom-settings/proxy-settings/
description: "Describes the custom settings for configuring Mendix Runtime to use a proxy server for HTTP(S) connections and the license server."
weight: 100
---

## Introduction

These are the proxy settings that you can set.

## Proxy Settings {#proxy-settings}

### Http(s) Connections

The settings below configure the app to use a proxy for all connections, whether they are using the HTTP or HTTPS protocol. They are used in the following circumstances:

  1. In the integration microflow activities [call web service](/refguide/call-web-service-action/), [call REST service](/refguide/call-rest-action/), [send REST request](/refguide/send-rest-request/), and  [call external action](/refguide/call-external-action/).
  2. In the external object microflow activities [send external object](/refguide/send-external-object/) and [delete external object](/refguide/delete-external-object/).
  3. When retrieving an external entity data using a [consumed OData service](/refguide/consumed-odata-service/).
  4. When calling the Mendix runtime API [Core.Http().executeHttpRequest](https://apidocs.rnd.mendix.com/11/runtime/com/mendix/http/Http.html) and [HttpConfiguration.getInstance().getProxyConfiguration()](https://apidocs.rnd.mendix.com/11/runtime/com/mendix/http/IHttpConfiguration.html).

These settings can be set either as JVM properties or as custom Runtime settings. When both the JVM property and custom runtime setting are set, the app uses the custom runtime setting.

{{< expandable-table >}}

| Name | Description | Default Value |
| --- | --- | --- |
| <a id="httpproxyHost" href="#httpproxyHost">http.proxyHost</a> | Defines the hostname of the HTTP proxy server. | |
| <a id="httpproxyPort" href="#httpproxyPort">http.proxyPort</a> | Defines the port number of the HTTP proxy server. | |
| <a id="httpproxyUser" href="#httpproxyUser">http.proxyUser</a> | Defines the user of the HTTP proxy server. | |
| <a id="httpproxyPassword" href="#httpproxyPassword">http.proxyPassword</a> | Defines the password of the HTTP proxy server. | |
| <a id="httpnonProxyHosts" href="#httpnonProxyHosts">http.nonProxyHosts</a> | <a href="#httpnonProxyHosts">See below</a> | |

{{< /expandable-table >}}

{{% alert color="info" %}}
The `http.` part of the names of these settings does not imply anything about whether the `HTTP` or `HTTPS` protocol is used - it is just the name of the setting.
{{% /alert %}}

### License Server

The settings below configure the app to use a proxy to reach the Mendix license server.

{{% alert color="info" %}}
These settings have to be set as JVM properties, not as custom runtime settings.
{{% /alert %}}

{{< expandable-table >}}

| Name | Description | Default Value |
| --- | --- | --- |
| <a id="httpsproxyHost" href="#httpsproxyHost">https.proxyHost</a> | Defines the hostname of the HTTPS proxy server. | |
| <a id="httpsproxyPort" href="#httpsproxyPort">https.proxyPort</a> | Defines the port number of the HTTPS proxy server. | |
| <a id="httpsproxyUser" href="#httpsproxyUser">https.proxyUser</a> | Defines the user of the HTTPS proxy server. | |
| <a id="httpsproxyPassword" href="#httpsproxyPassword">https.proxyPassword</a> | Defines the password of the HTTPS proxy server. | |
| <a id="httpnonProxyHosts" href="#httpnonProxyHosts">http.nonProxyHosts</a> | <a href="#httpnonProxyHosts">See below</a> | |

{{< /expandable-table >}}

{{% alert color="info" %}}
The `https.` part of the names of these settings does not imply anything about whether the `HTTP` or `HTTPS` protocol is used - it is just the name of the setting.
{{% /alert %}}

### Non-Proxy Hosts {#non-proxy-hosts}

{{% alert color="info" %}}
Using `http.nonProxyHosts` for http(s) connections was introduced in Mendix 11.10.0.
{{% /alert %}}

The `http.nonProxyHosts` setting defines a list of hosts that should be reached directly, bypassing the proxy. This is a list of patterns separated by '&#x007C;'.

This setting applies to both http(s) connections and the license server:

* Http(s) connections – the patterns may start or end with a '*' for wildcards
* License server – the runtime ignores wildcards
