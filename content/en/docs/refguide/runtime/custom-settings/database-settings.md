---
title: "Database Settings"
url: /refguide/custom-settings/database-settings/
description: "Describes the custom settings for the Mendix database connection, connection pooling, and database migration."
weight: 30
---

## Introduction

These are the database settings that you can set, including the common, connection pooling, and migration settings.

## Database Settings {#database-settings}

### Common Settings

{{< expandable-table >}}

| Name | Description | Default Value |
| --- | --- | --- |
| <a id="ClientQueryTimeout" href="#ClientQueryTimeout">ClientQueryTimeout</a> | Defines the timeout in seconds for most of the database queries which are executed to load data into client widgets, like data grids. After the duration as specified here, a query will be canceled and an exception will be thrown. | |
| <a id="DatabaseType" href="#DatabaseType">DatabaseType</a> | Defines the database engine which is used as the Mendix database. Valid values are `HSQLDB`, `MYSQL`, `ORACLE`, `POSTGRESQL`, `SAPHANA`, and `SQLSERVER`. | |
| <a id="DatabaseUserName" href="#DatabaseUserName">DatabaseUserName</a> | Name required for authentication to the database. | |
| <a id="DatabasePassword" href="#DatabasePassword">DatabasePassword</a> | Password for the `DatabaseUserName` supplied above. | |
| <a id="DatabaseHost" href="#DatabaseHost">DatabaseHost</a> | The host name and optionally the TCP port number of the database. Use a colon (`:`) as separator between the host name and port number. Possible values are: `db.url.org`, `db.url.org:1521`, `10.0.0.5`, and`10.0.0.5:1433`\. It is possible to use a plain IPv6 address by enclosing it in brackets (for example, `[::1]:5432`).<br/>This will be overridden if you supply [DatabaseJdbcUrl](#DatabaseJdbcUrl). | |
| <a id="DatabaseName" href="#DatabaseName">DatabaseName</a> | The name of the database or schema used by the Mendix app <br/>Some database types require this even if a `DatabaseJdbcUrl` is defined. | |
| <a id="DatabaseJdbcUrl" href="#DatabaseJdbcUrl">DatabaseJdbcUrl</a> | Defines the JDBC URL to use for the database connection (which overrides the other database connection settings). | |
| <a id="DatabaseUseSsl" href="#DatabaseUseSsl">DatabaseUseSsl</a> | When `true`, the connection will be made using SSL without certificate validation. If you need certificate validation, use [DatabaseJdbcUrl](#DatabaseJdbcUrl) instead.<br />When `false`, the connection will be made without SSL (this is only relevant for SQL Server, which uses SSL by default). | |
| <a id="DatabaseUseIntegratedSecurity" href="#DatabaseUseIntegratedSecurity">DatabaseUseIntegratedSecurity</a> | This setting defines whether integrated security will be used to authenticate to SQL Server. If true, user name and password will not be used.<br />Ensure that the proper domain user for accessing the SQL Server is authenticated on the runtime server using the `kinit` command. | false |
| <a id="LogMinDurationQuery" href="#LogMinDurationQuery">LogMinDurationQuery</a> | Defines whether database queries are logged via the `ConnectionBus_Queries` log node if they finished after the number of milliseconds specified here. By default, only the relevant SQL query will be logged. Set the log level of the `ConnectionBus_Queries` log node to `TRACE` to show more information about the page or the microflow which leads to this query. | |
| <a id="OracleServiceName" href="#OracleServiceName">OracleServiceName</a> | Defines the `SERVICE_NAME` when you have a connection with an Oracle DBMS. | |
| <a id="DataStorageEnableDiagnostics" href="#DataStorageEnableDiagnostics">DataStorage.EnableDiagnostics</a> | This setting can be used to generate a uniqueness constraint violation report. | false |
| <a id="UseNetworkTimeout" href="#UseNetworkTimeout">UseNetworkTimeout</a> | This setting is applied to PostgreSQL. It affects the timeout mechanism used when reserving new ids for Mendix objects. If set to true, the socket level request timeout is used. In that case, the request timeout is handled within the operating system. If set to false, the timeout is handled by Mendix runtime. For other databases, timeouts are always handled by Mendix runtime. | true |
| <a id="JdbcLoginTimeout" href="#JdbcLoginTimeout">JdbcLoginTimeout</a> | This setting defines the database connection establishment time in milliseconds. | 5000 (5 seconds) |
| <a id="DataStorageOptimizeSecurityColumns" href="#DataStorageOptimizeSecurityColumns">DataStorage.OptimizeSecurityColumns</a> | When true, query columns generated to evaluate XPath constraints in access rules are optimized to `true` if the runtime can determine that the value will always be true for the objects that the query returns. This is almost always an improvement, but we have seen cases where the PostgreSQL query planner has worse performance for the simpler query. | true |

{{< /expandable-table >}}

### Connection Pooling {#connection-pooling}

The settings below are used to define the database connection pooling behavior. Mendix Runtime uses a pool of reusable database connections. You can, for example, define how many connections can be used. Connection pooling is implemented using the [Apache Commons Object-pooling API](https://commons.apache.org/proper/pool/). 

These settings are configured *per runtime instance*. If you have [scaled your application](/developerportal/deploy/scale-environment/), the number of connections on the database side will be multiplied by the number of runtime instances. For example, if you set `ConnectionPoolingMaxIdle` to `50` and scale your app to 2 runtime instances, each runtime instance will create at most 50 connections, but on the database side this will lead to a maximum of 100 connections.

{{< expandable-table >}}

| Name | Value | Default Value |
| --- | --- | --- |
| <a id="ConnectionPoolingMaxWait" href="#ConnectionPoolingMaxWait">ConnectionPoolingMaxWait</a> | When the maximum number of "active" objects has been reached, the pool is said to be "exhausted." The "when exhausted" action used by the connection bus is `WHEN_EXHAUSTED_BLOCK`. Sets the maximum amount of time (in milliseconds) the `borrowObject()` method should block before throwing an exception when the pool is exhausted. When less than or equal to `0`, the `borrowObject()` method may block indefinitely. (!) | 10000 (10 seconds) |
| <a id="ConnectionPoolingMaxActive" href="#ConnectionPoolingMaxActive">ConnectionPoolingMaxActive</a> | Sets the cap on the total number of active instances from the pool. | 50 |
| <a id="ConnectionPoolingMaxIdle" href="#ConnectionPoolingMaxIdle">ConnectionPoolingMaxIdle</a> | Sets the cap on the number of "idle" instances in the pool. | 50 |
| <a id="ConnectionPoolingMinIdle" href="#ConnectionPoolingMinIdle">ConnectionPoolingMinIdle</a> | Sets the minimum number of objects allowed in the pool before the evictor thread (if active) spawns new objects. Note that no objects are created when `numActive` + `numIdle` >= `maxActive`.  This setting has no effect if the idle object evictor is disabled (as in, if `timeBetweenEvictionRunsMillis` <= 0). | 0 |
| <a id="ConnectionPoolingTimeBetweenEvictionRunsMillis" href="#ConnectionPoolingTimeBetweenEvictionRunsMillis">ConnectionPoolingTimeBetweenEvictionRunsMillis</a> | Sets the number of milliseconds to sleep between runs of the idle object evictor thread. When non-positive, no idle object evictor thread will be run. | 300 000 (5 minutes) |
| <a id="ConnectionPoolingSoftMinEvictableIdleTimeMillis" href="#ConnectionPoolingSoftMinEvictableIdleTimeMillis">ConnectionPoolingSoftMinEvictableIdleTimeMillis</a> | Sets the minimum amount of time an object may sit idle in the pool before it is eligible for eviction by the idle object evictor (if any), with the extra condition that at least `minIdle` objects remain in the pool. When non-positive, no objects will be evicted from the pool due to idle time alone. | 300 000 (5 minutes) |
| <a id="ConnectionPoolingNumTestsPerEvictionRun" href="#ConnectionPoolingNumTestsPerEvictionRun">ConnectionPoolingNumTestsPerEvictionRun</a> | Sets the maximum number of objects to examine during each run of the idle object evictor thread (if any). When a negative value is supplied, `ceil(getNumIdle())/ abs(getNumTestsPerEvictionRun())` tests will be run. This means that when the value is -n, roughly one nth of the idle objects will be tested per run. | -3 |
| <a id="ConnectionPoolingTestOnBorrow" href="#ConnectionPoolingTestOnBorrow">ConnectionPoolingTestOnBorrow</a> | If `true`, a database connection will be validated by the connection pool before returning it to the application. This can be useful in situations where database connections can be closed by processes outside of the Mendix runtime, like firewalls. | false |
| <a id="ConnectionPoolingTestOnCreate" href="#ConnectionPoolingTestOnCreate">ConnectionPoolingTestOnCreate</a> | If `true`, a database connection will be validated by the connection pool after being created. | false |
| <a id="ConnectionPoolingTestOnReturn" href="#ConnectionPoolingTestOnReturn">ConnectionPoolingTestOnReturn</a> | If `true`, a database connection will be validated by the connection pool when it is returned to the pool by the application. | false |
| <a id="ConnectionPoolingTestWhileIdle" href="#ConnectionPoolingTestWhileIdle">ConnectionPoolingTestWhileIdle</a> | If `true`, all idle database connections will be validated when the idle object evictor runs. | false |

{{< /expandable-table >}}

### Migration Settings

The settings below are used to define the source database from which all data should be copied to the main database. You have to specify the settings below only once. The main database should exist and should be empty. During the app start-up, the data will be copied if the settings below are specified. Remove the settings afterward, because they are not needed anymore.

Before the data copying process starts, the main database structure will be generated based on the source database structure. This is necessary to make sure all the data is copied without any problems, especially in cases where the source database has a larger element value than the current domain model specifies.

{{< expandable-table >}}

| Name | Value | Default Value |
| --- | --- | --- |
| <a id="SourceBuiltInDatabasePath" href="#SourceBuiltInDatabasePath">SourceBuiltInDatabasePath</a> | Defines the file location of the built-in source database. This setting is only necessary if a non-default location of the built-in database has to be used to copy the data from. | [deployment folder]/data/database |
| <a id="SourceDatabaseHost" href="#SourceDatabaseHost">SourceDatabaseHost</a> | The host name and optionally the TCP port number of the source database. Use a colon as separator between host name and port number. Possible values are: `db.url.org`, `db.url.org:1521`, `10.0.0.5`, or `10.0.0.5:1433`. It's possible to use a plain IPv6 address by enclosing it in brackets (for example, `[::1]:5432`). | |
| <a id="SourceDatabaseJdbcUrl" href="#SourceDatabaseJdbcUrl">SourceDatabaseJdbcUrl</a> | Defines the JDBC URL to use for the source database connection (which overrides the other source database connection settings). | |
| <a id="SourceDatabaseName" href="#SourceDatabaseName">SourceDatabaseName</a> | The name of the source database. | |
| <a id="SourceDatabasePassword" href="#SourceDatabasePassword">SourceDatabasePassword</a> | The password for the connection to the source database. | |
| <a id="SourceDatabaseType" href="#SourceDatabaseType">SourceDatabaseType</a> | The type of the source database. Possible values: `HSQLDB`, `MYSQL`, `ORACLE`, `POSTGRESQL`, `SAPHANA`, or `SQLSERVER`. | |
| <a id="SourceDatabaseUseIntegratedSecurity" href="#SourceDatabaseUseIntegratedSecurity">SourceDatabaseUseIntegratedSecurity</a> | This setting defines whether integrated security will be used to authenticate to SQL Server. If true, user name and password will not be used. See [DatabaseUseIntegratedSecurity](#DatabaseUseIntegratedSecurity) for more information. | false |
| <a id="SourceDatabaseUseSsl" href="#SourceDatabaseUseSsl">SourceDatabaseUseSsl</a> | When `true`, the connection to the source database will be made using SSL without certificate validation. If you need certificate validation, use [SourceDatabaseJdbcUrl](#SourceDatabaseJdbcUrl) instead.<br />When `false`, the connection to the source database will be made without SSL (this is only relevant for SQL Server, which uses SSL by default). | |
| <a id="SourceDatabaseUserName" href="#SourceDatabaseUserName">SourceDatabaseUserName</a> | The user name for the connection to the source database. | |
| <a id="SourceOracleServiceName" href="#SourceOracleServiceName">SourceOracleServiceName</a> | Defines the `SERVICE_NAME` when you have a connection with an Oracle DBMS as source. | |

{{< /expandable-table >}}
