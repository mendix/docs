---
title: "Maia Admin Portal API"
url: /apidocs-mxsdk/apidocs/maia-admin-portal-api/
type: swagger
description: "The Maia Admin Portal API allows you to view and update user policies for Maia, and list the Maia usage of users, as a company admin."
restapi: true
weight: 10
---

## Introduction

The Maia Admin Portal API allows company admins to view and update the Maia user limit of a user in their company, and to list the users in their company with Maia usage this month.

{{% alert color="info" %}} The Maia Admin Portal API is available for company admins.{{% /alert %}}

## Base URL

Below is the base URL for all Maia Admin Portal API endpoints:

```http
https://maia-resources.home.mendix.com/rest/maia-resources/v1/
```

## Authentication {#authentication}

Authentication for the Maia Admin Portal API uses a personal access token (PAT).

### Generating a PAT {#generate}

For details on how to generate a PAT, see the [Personal Access Tokens](/portal/user-settings/#pat) section in *User Settings*.

Select at least the following as **Maia Admin Portal** scopes:

* `mx:maia:adminportal:read` – to perform `GET` operations
* `mx:maia:adminportal:write` – to perform `GET` and `PUT` operations

Store the generated value `{GENERATED_PAT}` somewhere safe so you can use it to authorize your Maia Admin Portal API calls.

### Using the PAT

Each request must contain an `Authorization` header with the value `MxToken {GENERATED_PAT}`. Here is an example:

```http
GET /rest/maia-resources/v1/user-policies/{uuid} HTTP/1.1
Authorization: MxToken 7LJE…vk
```

## API Reference

{{< swaggerui src="/openapi-spec/maia-admin-portal-api-v1.yaml"  >}}
