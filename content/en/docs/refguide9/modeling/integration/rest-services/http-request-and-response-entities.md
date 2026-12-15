---
title: "HttpRequest and HttpResponse System Entities"
url: /refguide9/http-request-and-response-entities/
weight: 45
---

## Introduction

`HttpRequest` is a system entity that represents a request to a server. `HttpResponse` represents the response from the server. Use these entities when [publishing](/refguide9/published-rest-services/) or [consuming](/refguide9/consumed-rest-services/) REST services.

{{< figure src="/attachments/refguide9/modeling/integration/http-request-and-response-entities/http-request-and-response-domain-model.png" class="no-border" >}}

## HttpRequest {#http-request}

The `HttpRequest` entity has the following attributes:

{{< expandable-table >}}

|  Attribute  |  Type  |  Default Value | Description  |
|  ---  |  ---  |  ---  |  ---  |
|  `HttpVersion` (Inherited from `HttpMessage`) |  String  | HTTP/1.1 | The protocol version. You can almost always ignore this value. |
|  `Uri`  | String  | empty | The full URI for the incoming request, including query parameters. |
|  `Content` (inherited from `HttpMessage`) |  String  | empty | The body of the request. |

{{< /expandable-table >}}

You can retrieve the request headers via the `HttpHeaders` association.

## HttpResponse {#http-response}

The `HttpResponse` entity has the following attributes:

{{< expandable-table >}}

|  Attribute  |  Type  |  Default Value | Description  |
|  ---  |  ---  |  ---  |  ---  |
|  `HttpVersion` (inherited from `HttpMessage`)  |  String  | HTTP/1.1 | The protocol version. You can almost always ignore this value. |
|  `StatusCode`  |  Integer  | 200 | The HTTP status code returned by the server.  |
|  `ReasonPhrase`  |  String  |  OK | A textual representation of the `StatusCode`.  |
|  `Content`  |  String  | empty | The body of the response. |

{{< /expandable-table >}}

For more information on HTTP status codes, see the [W3C Specification of Status Code Definitions](https://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html).

{{% alert color="warning" %}}
If you deploy to Mendix Cloud you cannot set a custom `ReasonPhrase` as it will be replaced by a standard reason phrase by the web server. For example, for StatusCode `200`, any custom ReasonPhrase you set will be replaced by `OK`.
{{% /alert %}}

You can retrieve or create response headers via the `HttpHeaders` association.

An important `HttpResponse` header is `Content-Type`, which indicates how the content should be interpreted. For more information on this header, see the [W3C specification of Content-Type](https://www.w3.org/Protocols/rfc1341/4_Content-Type.html).
