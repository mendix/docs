---
title: "HttpRequest and HttpResponse System Entities"
url: /refguide10/http-request-and-response-entities/
weight: 45
---

## Introduction

`HttpRequest` is a system entity that represents a request to a server. `HttpResponse` represents the response from the server. Use these entities when [publishing](/refguide10/published-rest-services/) or [consuming](/refguide10/consumed-rest-services/) REST services.

{{< figure src="/attachments/refguide10/modeling/integration/rest-services/http-request-and-response-entities/http-request-and-response-domain-model.png" class="no-border" >}}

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

You can retrieve or create response headers via the `HttpHeaders` association.

An important `HttpResponse` header is `Content-Type`, which indicates how the content should be interpreted. For more information on this header, see the [W3C specification of Content-Type](https://www.w3.org/Protocols/rfc1341/4_Content-Type.html).

## HttpHeader {#http-header}

The `HttpHeader` entity has the following attributes:

{{< expandable-table >}}

|  Attribute  |  Type  |  Default Value | Description  |
|  ---  |  ---  |  ---  |  ---  |
|  `Key`  |  String  | empty | Header key. |
|  `Value`  |  String  | empty | Header value.  |

{{< /expandable-table >}}

### Why Does Setting `ReasonPhrase` Have No Effect? {#reason-phrase}

The HTTP/1.x protocol allowed servers to include a reason phrase in the response, including non-standard ones. In HTTP/2, reason phrases have been removed. Many web servers (including the one Mendix Runtime uses), do not allow setting anything other than the default reason phrase for the status code (even in HTTP/1.x, which technically allows it).

As a result, the `ReasonPhrase` attribute is only useful for reading.
