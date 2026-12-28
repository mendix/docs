---
title: "Change Data Capture"
url: /refguide/change-data-capture/
weight: 85
description: "Describes Change Data Capture (CDC) services in Studio Pro, which publish domain model entity changes as Kafka streams for data warehouse and analytics pipelines."
---

## Introduction

{{% alert color="warning" %}} This feature is in beta. For more information, see [Release Status](/releasenotes/release-status/). {{% /alert %}}

Change Data Capture (CDC) lets you stream domain model data out of a Mendix app in near real time. When objects in a tracked entity are created, updated, or deleted, the Mendix Runtime captures those changes and publishes them as events to a [Kafka topic](/refguide/kafka-concepts/#topic). Downstream systems, such as data warehouses or analytics pipelines, can then consume the stream without polling the app database.

CDC is intended for developers who need to move Mendix domain model data to external data stores, such as a data warehouse, data lake, or blob storage.

## How It Works {#how-it-works}

A CDC service document in Studio Pro defines which entities the Mendix Runtime should track. On deployment, each tracked entity gets its own Kafka topic. When an object creation, update, or deletion is committed, the Runtime publishes a CDC event to that entity's topic.

At startup, CDC checks whether a tracked entity has a [new topic](/refguide/published-cdc-services/#topic). If it does, the entity needs a snapshot. A topic is new, for example, after a breaking change or when you set a [topic prefix](#topic-prefix). A snapshot populates the topic with the entity's current data as read events. For more information, see the [Snapshot Settings](#snapshot-settings) below and the [Revisions](/refguide/published-cdc-services/#revisions) section of *Published CDC Services*.

To publish a CDC event, the Runtime creates a [Kafka record](/refguide/kafka-concepts/#record-event-and-message) and submits it to the producer, the Kafka client responsible for sending records to Kafka. The record specifies the [topic for the tracked entity](/refguide/published-cdc-services/#topic) and carries the object ID as the key and the event as the JSON value.

The Runtime processes CDC events in [groups](/refguide/kafka-concepts/#cdc-event-groups), and the producer sends the resulting records to the topic's partitions in [Kafka record batches](/refguide/kafka-concepts/#kafka-record-batch). If the Runtime closes the producer after an error, it creates a replacement when needed.

The Kafka cluster receives these records. This is either the [Mendix Event Broker](/appstore/services/event-broker/) or your own Kafka cluster (BYOK). For connection settings, see the [Kafka Connection Settings](#kafka-connection-settings) section below. For more information about clusters, topics, and partitions, see [Kafka Concepts](/refguide/kafka-concepts/).

After deployment, configure an [Event Broker Bridge](/appstore/services/event-broker-bridges/) in the Event Broker Manager to route the stream to a destination such as Azure Blob Storage or AWS S3.

## Prerequisites

{{% alert color="warning" %}}
Change Data Capture is not available for Free Apps. A licensed Mendix Cloud environment is required.
{{% /alert %}}

* A licensed Mendix Cloud environment
* A [Mendix Event Broker](/appstore/services/event-broker/) license, or your own Kafka cluster (BYOK) configured as described in [Mendix Event Broker](/appstore/services/event-broker/)
* An [Event Broker Bridge](/appstore/services/event-broker-bridges/) configured in the Event Broker Manager if you want to route CDC events to external storage

## Setting Up Change Data Capture

Set up a CDC service in Studio Pro by following the steps below:

1. In Studio Pro, right-click a module in the App Explorer and choose **Add other** > **Change data capture service**.
2. Select the entities to track and set an exposed name for each. For more information on configuring entities, see the [Entities to Track](/refguide/published-cdc-services/#entities) section of *Published CDC Services*.
3. Configure the [Kafka cluster connection](#runtime-configuration).
4. Deploy the app. The Runtime creates Kafka topics for each tracked entity automatically.
5. In the [Event Broker Manager](https://broker.mendix.com/), configure an [Event Broker Bridge](/appstore/services/event-broker-bridges/) to route CDC events to your destination.

## Runtime Configuration {#runtime-configuration}

CDC requires runtime settings to connect to a Kafka cluster.

If your app does not have a [CDC service document](/refguide/published-cdc-services/), you do not need to configure this connection. These settings do not enable CDC by themselves.

### Kafka Connection Settings {#kafka-connection-settings}

The following runtime settings control connections to the Kafka cluster:

{{% expandable-table title="Runtime settings" %}}

| Name | Description | Default Value | Introduced in |
| --- | --- | --- | --- |
| `Kafka.BootstrapServers` | One or more Kafka broker addresses. Supply a comma-separated list of `host:port` pairs, such as `broker1:9092,broker2:9092`. | Not set | |
| `Kafka.Username` | The username for SCRAM-SHA-512 authentication over TLS. This setting is ignored when `Kafka.Security.Protocol` is set. | Not set | |
| `Kafka.Password` | The password for SCRAM-SHA-512 authentication over TLS. This setting is ignored when `Kafka.Security.Protocol` is set. | Not set | |
| `Kafka.Security.Protocol` | The [Kafka security protocol](https://kafka.apache.org/44/configuration/producer-configs/#producerconfigs_security.protocol) configured on your broker listener. The possible values are: <br><ul><li> `PLAINTEXT` (no authentication or encryption)</li><li> `SSL` (TLS) </li><li> `SASL_PLAINTEXT` (SASL authentication without encryption) </li><li> `SASL_SSL` (SASL authentication over TLS) </li> | Not set | Studio Pro 11.16.0 |
| `Kafka.Sasl.Mechanism` | The [SASL authentication mechanism](https://kafka.apache.org/44/configuration/producer-configs/#producerconfigs_sasl.mechanism) enabled on your broker listener. [Kafka's built-in mechanisms](https://kafka.apache.org/44/security/authentication-using-sasl/#sasl-mechanisms) requires `Kafka.Security.Protocol`. The built-in mechanisms are: <br><ul><li> `GSSAPI` (Kerberos) </li><li> `PLAIN` </li><li> `SCRAM-SHA-256` </li><li> `SCRAM-SHA-512` </li><li> `OAUTHBEARER` </li>   | Not set | Studio Pro 11.16.0 |
| `Kafka.Sasl.Jaas.Config` | The [Kafka JAAS configuration](https://kafka.apache.org/44/configuration/producer-configs/#producerconfigs_sasl.jaas.config). It contains the client login module and options for your SASL mechanism. Requires `Kafka.Security.Protocol`. | Not set | Studio Pro 11.16.0 |
| `Kafka.Metadata.Cluster.Check.Enable` | Controls whether the Kafka client sends the cluster ID and node ID to the broker when it connects. Use this setting only with your own Kafka cluster (BYOK), and do not set it for Mendix Event Broker. Set it to `false` if your BYOK broker closes the connections that the app opens, for example, when you use Azure Event Hubs. | `true` | Studio Pro 11.18.0 |
| `EventBroker.Space` | The Event Broker space in which the app is placed. This defines which other applications can exchange events with this app. | `local` | |

{{< /expandable-table >}}

In Mendix Cloud environments with Mendix Event Broker enabled, the platform manages the Kafka connection credentials. With your own Kafka cluster (BYOK), configure the settings above through [custom runtime settings](/refguide/custom-settings/) in your environment.

### Running Locally {#local-configuration}

Studio Pro provides a **Kafka** tab for simplified local configuration. This tab can be found in the App Explorer under **Settings** > [Configurations](/refguide/configurations-tab/) > **Kafka**. 

{{% alert type="info" %}}
The **Kafka** tab is available as of Studio Pro 11.16.0. 
{{% /alert %}}

Use the following fields to connect to your Kafka cluster:

* **Kafka Bootstrap Servers** – the broker addresses (maps to `Kafka.BootstrapServers`)
* **User name** – the Kafka cluster username (maps to `Kafka.Username`)
* **Password** – the Kafka cluster password (maps to `Kafka.Password`)

Studio Pro supplies these three runtime settings from the **Kafka** tab. Do not add them again under **Custom**.

By default, supplying both `Kafka.Username` and `Kafka.Password` selects `SASL_SSL` with `SCRAM-SHA-512`. For Mendix Event Broker authentication, these credentials are sufficient.

For Studio Pro 11.15.0 and below, add `Kafka.BootstrapServers` and any authentication settings under **Custom** in the app [configuration](/refguide/configurations-tab/).

As of Studio Pro 11.17.0, Studio Pro migrates `Kafka.BootstrapServers`, `Kafka.Username`, and `Kafka.Password` from **Custom** into empty **Kafka** fields.

### Kafka Custom Authentication {#byok-configuration}

If your Kafka cluster requires authentication other than SCRAM-SHA-512 over TLS, configure the protocol, SASL mechanism, and JAAS configuration below.

For local runs, add the three authentication settings under **Custom**. Set the broker addresses as described in [Running Locally](#local-configuration).

For example, for a Kafka cluster configured for SASL/PLAIN over TLS, use the following authentication settings by replacing the example credentials with your Kafka cluster credentials:

{{< expandable-table >}}

| Name | Example Value |
| --- | --- |
| `Kafka.Security.Protocol` | `SASL_SSL` |
| `Kafka.Sasl.Mechanism` | `PLAIN` |
| `Kafka.Sasl.Jaas.Config` | `org.apache.kafka.common.security.plain.PlainLoginModule required username="your-username" password="your-password";` |

{{< /expandable-table >}}

JAAS configuration can contain credentials. Do not share real credentials in screenshots or commit them to version control.

For more examples by SASL mechanism, see [JAAS configuration for Kafka clients](https://kafka.apache.org/44/security/authentication-using-sasl/#jaas-configuration-for-kafka-clients).

For an unauthenticated plaintext connection, leave the credentials empty and remove any custom authentication settings for that connection.

### Topic Prefix {#topic-prefix}

By default, the Kafka topic names of a CDC service start with `cdc.<app-name>`. For example, the topic of the `Order` entity can be `cdc.MyApp.Order.1.production`.

You can replace this prefix with the following runtime setting. Use it only with your own Kafka cluster (BYOK), and do not set it for Mendix Event Broker. Add it through [custom runtime settings](/refguide/custom-settings/) in your environment.

| Name | Description | Default Value |
| --- | --- | --- |
| `EventBroker.CdcTopicPrefixOverride` | The prefix that replaces `cdc.<app-name>` in the topic names of all tracked entities (introduced in Mendix 11.18.0). For example, with the value `mycompany.myservice`, the topic `cdc.MyApp.Order.1.production` becomes `mycompany.myservice.Order.1.production`. | Not set |

The prefix and the complete topic name can contain only letters, digits, dots, underscores, and hyphens. The complete topic name, including the exposed name, the revision, and the Event Broker space, can have at most 249 characters. When a topic name is not valid, the Runtime does not start.

### Active-Producer Election {#active-producer-election}

{{% alert type="info" %}}
This section only applies to apps that run in a multi-instance setup, which means more than one instance of the same app. If your app runs a single instance, do not change these settings.
{{% /alert %}}

In a horizontally scaled deployment, multiple app instances can publish the same CDC events to the same Kafka topics at the same time, which produces duplicates. CDC active-producer election prevents this by selecting a single Mendix app instance to publish events at a time. Duplicates can still occur after a failure. For more information, see the [Delivery Guarantees](#delivery-guarantees) section below. Active-producer election does not select the Kafka broker that leads a partition.

Active-producer election requires all three of the following runtime settings:

| Name | Description | Default Value |
| --- | --- | --- |
| `EventBroker.CdcActiveProducerElectionTopic` | The Kafka topic all instances subscribe to for the election. | Not set |
| `EventBroker.CdcActiveProducerElectionGroupId` | The Kafka consumer group ID all instances join for the election. | Not set |
| `EventBroker.CdcProducerTransactionId` | The Kafka transactional ID the active producer uses to publish events. | Not set |

With the Mendix Event Broker, the platform sets these runtime settings for you. With your own Kafka cluster (BYOK), set all three as [custom runtime settings](/refguide/custom-settings/) on every instance. For example values, see the [Example for BYOK](#active-producer-election-example) section below.

With these settings, each instance joins the same Kafka [consumer group](/refguide/kafka-concepts/#consumer-group) and subscribes to the election topic. Kafka assigns partition 0 of that topic to exactly one group member, and that instance becomes the active producer. All other instances stand by without publishing.

If the active instance stops sending heartbeats (for example, because it crashed or was scaled down), Kafka triggers a rebalance and assigns the partition to another instance, which then starts producing. Before relinquishing the partition, the departing instance drains any in-flight events to prevent gaps.

When all three settings are set, the active producer publishes events in [Kafka transactions](/refguide/kafka-concepts/#kafka-transaction). With your own Kafka cluster (BYOK), the cluster must support transactions. For more information, see the [Delivery Guarantees](#delivery-guarantees) section below.

If any of these settings are missing, the election does not run and each instance publishes events, so more than one instance can publish the same event. If some but not all settings are configured, the Runtime logs the missing settings at debug level.

#### Example for BYOK {#active-producer-election-example}

The following values suit an app in a multi-instance setup. Use the same values on every instance of the app:

| Name | Example Value |
| --- | --- |
| `EventBroker.CdcActiveProducerElectionTopic` | `mycompany.crm.cdc-election` |
| `EventBroker.CdcActiveProducerElectionGroupId` | `mycompany-crm-cdc-election` |
| `EventBroker.CdcProducerTransactionId` | `mycompany-crm-cdc-producer` |

Follow these rules when you choose the values:

* Use the same values on all instances of one app. If the values differ, each instance elects itself and publishes.
* Use different values for each app and each environment. Apps that share a group ID or transactional ID compete in the same election.

### Snapshot Settings {#snapshot-settings}

A snapshot publishes the current data of a tracked entity to its Kafka topic as read events. At startup, one instance of the app decides which entities need a snapshot. An entity needs a snapshot when it is new, or when its topic name changed since its last snapshot.

The following runtime settings control this decision:

| Name | Description | Default Value |
| --- | --- | --- |
| `Datastorage.StartSnapshotMinInterval` | The minimum time between two startup snapshots of new or changed entities. If the last snapshot is more recent, the Runtime skips the snapshot and tries again at the next startup. This setting does not apply to entities in `EventBroker.CdcForceSnapshotEntities`. Enter a number of milliseconds, such as `300000`, or a value with a unit, such as `5 minutes`. | 5 minutes |
| `EventBroker.CdcForceSnapshotEntities` | A comma-separated list of tracked entities, such as `MyModule.Customer,MyModule.Order`. At every startup, the Runtime creates a snapshot of each listed entity, even when its topic name did not change. The Runtime ignores entries that are not tracked entities and logs a warning for them. This setting was introduced in Studio Pro 11.12.1. | Not set |

Because the forced snapshot runs at every startup, remove an entity from `EventBroker.CdcForceSnapshotEntities` when you no longer need repeated snapshots. Consumers receive the snapshot events as read (`r`) events. For more information, see [Message Format](#message-format).

### Message Format {#message-format}

CDC events follow the [Debezium](https://debezium.io/) envelope format. Each event includes the following fields:

{{< expandable-table >}}

| Field | Description |
|---|---|
| `op` | The operation type: `c` for create, `u` for update, `d` for delete, and `r` for read/snapshot. |
| `before` | The entity's attribute values before the change. This field is `null` for create operations. |
| `after` | The entity's attribute values after the change. This field is `null` for delete operations. |
| `ts_ms`, `ts_us`, `ts_ns` | The time the event was produced, in milliseconds, microseconds, and nanoseconds since the Unix epoch. |
| `source` | A block containing metadata about the origin of the change, such as the timestamp and Mendix version. See the `source` table below for more information. |

{{< /expandable-table >}}

The `source` block contains the following fields:
 
{{< expandable-table >}}

| Field | Description |
|---|---|
| `version` | The Mendix version that produced the event. |
| `connector` | The connector that produced the event. |
| `name` | The name of the source app. |
| `ts_ms`, `ts_us`, `ts_ns` | The time the change occurred, in milliseconds, microseconds, and nanoseconds since the Unix epoch. |
| `snapshot` | Indicates whether the event originates from a snapshot (`true`) or a live change (`false`). |
| `sequence` | The sequence number of the change, which can be used to order events. |
| `txId` | *(Optional)* The ID of the transaction that made the change. |
| `execution_id` | *(Optional)* The ID of the execution that made the change. |
| `app_url` | The URL of the app that produced the event. |
| `userName` | *(Optional)* The user who made the change. This feature was introduced in Studio Pro 11.17.0. |
| `userRoles` | *(Optional)* The roles of the user who made the change. This feature was introduced in Studio Pro 11.17.0. |

{{< /expandable-table >}}

Because the format is Debezium-compatible, consumers that already support Debezium (such as Kafka Connect sink connectors for databases or data warehouses) can consume CDC events from your own Kafka cluster (BYOK) without any message transformation.

To parse CDC events, use the schema for the tracked entity in its AsyncAPI document, which describes each topic as an [AsyncAPI channel](/refguide/kafka-concepts/#asyncapi-channel). You can download the AsyncAPI document from the CDC service details page in the [Event Broker Manager](https://broker.mendix.com/).

For details on setting up your own Kafka cluster (BYOK) with the Mendix Event Broker, see [Mendix Event Broker](/appstore/services/event-broker/).

## Delivery Guarantees {#delivery-guarantees}

CDC provides at-least-once delivery: consumers can receive the same event more than once, so design them to handle duplicates. For more information on at-least-once and the other delivery guarantees, see [Message Delivery Semantics](https://kafka.apache.org/44/design/design/#message-delivery-semantics) in the Kafka documentation. A repeated event has the same record key (the object ID) and the same `sequence` value in its `source` block. For example, skip an event when you have already processed that combination. For more information, see the [Message Format](#message-format) section above.

The Runtime stores CDC events in the app database until it marks them as processed. It marks them only after Kafka accepts them. If an instance stops before it marks the events, the Runtime publishes them again after a restart, or after another instance becomes the active producer.

How the Runtime publishes events depends on whether [active-producer election](#active-producer-election) is configured:

* With all three election settings – the active producer publishes each [group of CDC events](/refguide/kafka-concepts/#cdc-event-groups) in one Kafka transaction. If publishing succeeds, the Runtime commits the transaction. If publishing fails, the Runtime aborts the transaction, or closes the producer when it cannot abort. The next time the Runtime checks for new events, it publishes the group again. When another instance becomes the active producer, Kafka blocks the previous active producer, so it can no longer commit transactions.
* Without all three election settings – the Runtime publishes events without transactions. If publishing a group fails, some of its events can already be in Kafka. The next time the Runtime checks for new events, it publishes the whole group again, so consumers receive those events twice. In a multi-instance setup, more than one instance can also publish the same event.

With transactions, your consumers can still read the events of an aborted transaction, depending on the default [isolation level](/refguide/kafka-concepts/#isolation-level) of the consumer client. To skip these events, set the isolation level to `read_committed`. This setting does not remove all duplicates, so your consumers must still handle them.

Kafka transactions require support from your Kafka cluster. If you use Azure Event Hubs as your own Kafka cluster (BYOK), only the Premium and Dedicated tiers support Kafka transactions, and this support is in public preview. For more information, see [Transactions for Apache Kafka in Event Hubs](https://learn.microsoft.com/en-us/azure/event-hubs/apache-kafka-transactions).

Active-producer election is not available on the Azure Event Hubs Standard tier. If you set the election settings on the Standard tier, the active producer cannot start a transaction and does not publish events. The Runtime logs an error that contains `Could not find a coordinator with type TRANSACTION`. The Runtime keeps the unpublished events in the app database. It publishes them after you remove the election settings and restart the app. On the Standard tier, run a single instance of the app and do not set the election settings.

## Tracing {#tracing}

As of Studio Pro 11.16.0, CDC supports OpenTelemetry tracing. The Runtime generates the following spans during CDC publishing and snapshot updates:

{{< expandable-table >}}

| Span | Description | Count Attribute |
| --- | --- | --- |
| `CDC publish change events` | Processes fetched event IDs in groups. The count is the number of event IDs the Runtime fetched when it checked for new events. | `mx.cdc.producer.change_events.count` |
| `CDC process change events` | Processes one group of loaded change events. The count is the number of events in the group. | `mx.cdc.producer.change_events.count` |
| `CDC create producer records` | Creates Kafka records for a group of CDC events. The record count is set after successful creation. | `mx.cdc.producer.records.count` |
| `CDC publish Kafka records` | Submits the records from a group of CDC events to the Kafka producer if there are records to send. The count is the number of records to publish, measured before submission. | `mx.cdc.producer.records.count` |
| `CDC update snapshot state` | Plans snapshots and updates snapshot state. The count is the number of entities planned for a snapshot. | `mx.cdc.producer.snapshot.entities.count` |

{{< /expandable-table >}}
  
Record creation and Kafka publishing are nested within the span for processing a group of CDC events. These spans are not generated for individual change events. Snapshot updating is a separate operation. Its entity count does not indicate how many snapshots completed.

These spans are excluded when [Minimal Tracing Mode](/refguide/opentelemetry-in-runtime/#minimal-tracing-mode) is enabled.

## Read More

* [Published CDC Services](/refguide/published-cdc-services/)
* [Mendix Event Broker](/appstore/services/event-broker/)
* [Event Broker Bridges](/appstore/services/event-broker-bridges/)
* [OpenTelemetry](/refguide/opentelemetry-in-runtime/)
* [Change Data Capture Producer Metrics](/refguide/metrics/#cdc-producer-metrics)
