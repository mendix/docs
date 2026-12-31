---
title: "Microsoft Azure SQL"
url: /refguide/custom-settings/azure-sql-settings/
description: "Describes the custom settings for using a Microsoft Azure SQL database for your Mendix app."
weight: 50
---

## Introduction

These are the Microsoft Azure SQL settings that you can set.

## Microsoft Azure SQL {#azure-sql}

These settings can be changed to use a Microsoft Azure SQL database for your Mendix application.

{{% alert color="warning" %}}
For deployments to Mendix Cloud, SAP BTP, and Mendix on Kubernetes, these settings are managed for you and cannot be overwritten.
{{% /alert %}}

First, you need to create an Azure SQL database (for information on how to do this, see this [SQL Database Tutorial](https://azure.microsoft.com/en-us/documentation/articles/sql-database-get-started/)). Make sure your Azure firewall settings allow your Mendix application to reach the Azure SQL database (by default, the Azure firewall does not allow external connections).

{{< expandable-table >}}

| Name | Description | Default Value |
| --- | --- | --- |
| <a id="AzureDatabaseType" href="#AzureDatabaseType">DatabaseType</a> | `SQLSERVER` | |
| <a id="AzureDatabaseHost" href="#AzureDatabaseHost">DatabaseHost</a> | `"your-database-host.database.windows.net:1433"` | |
| <a id="AzureDatabaseName" href="#AzureDatabaseName">DatabaseName</a> | `your-databasename` | |
| <a id="AzureDatabaseUserName" href="#AzureDatabaseUserName">DatabaseUserName</a> | `your-username` | |
| <a id="AzureDatabasePassword" href="#AzureDatabasePassword">DatabasePassword</a> | `your-password` | |

{{< /expandable-table >}}

{{% alert color="info" %}}
An alternative to using `DatabaseUserName` and `DatabasePassword` is appending `Authentication=ActiveDirectoryDefault` to the [`DatabaseJdbcUrl`](/refguide/custom-settings/database-settings/#DatabaseJdbcUrl) setting.
This will use the credential information present in the running environment to connect to the database. See [Connect using ActiveDirectoryDefault authentication mode](https://learn.microsoft.com/en-us/sql/connect/jdbc/connecting-using-azure-active-directory-authentication?view=sql-server-ver16#connect-using-activedirectorydefault-authentication-mode) and [DefaultAzureCredential Class](https://learn.microsoft.com/en-us/java/api/com.azure.identity.defaultazurecredential?view=azure-java-stable) in the Microsoft documentation for more information.
{{% /alert %}}
