---
title: "Kafka Concepts"
url: /refguide/kafka-concepts/
weight: 20
description: "Describes Kafka terms used in Mendix Change Data Capture, including topics, partitions, producers, record batches, transactions, and consumers."
---

## Introduction

Use this document to look up Kafka terms you encounter when setting up or monitoring Mendix Change Data Capture (CDC). For details about what the Mendix Runtime sends to Kafka, see the [How It Works](/refguide/change-data-capture/#how-it-works) section of *Change Data Capture*.

## Where Kafka Stores Records

### Cluster and Broker {#cluster-and-broker}

A Kafka cluster consists of one or more servers called brokers. Brokers store records and handle requests to write or read them.

### Topic {#topic}

A topic is a named stream of records in a Kafka cluster. Each topic has one or more [partitions](#partition). In CDC, each tracked entity has its own [topic](/refguide/published-cdc-services/#topic).

### Partition {#partition}

A partition is an ordered log within a topic. Kafka preserves the order in which records are written within a partition, not across the topic as a whole.

## What a Producer Sends

### Kafka Producer {#kafka-producer}

A Kafka producer is a client that writes records to Kafka. Each record goes to one partition, but a producer can write to multiple partitions.

### Record, Event, and Message {#record-event-and-message}

A Kafka record is the item written to a topic. Kafka documentation may also call it an event or a message. In the Mendix CDC guide, an event describes a tracked object change or a snapshot read. The Kafka record carries that event as its value.

### Kafka Record Batch {#kafka-record-batch}

The producer can send records for the same partition together in a record batch. As of Studio Pro 11.16.0 and 11.12.6, the Mendix producer waits up to 10 milliseconds to fill a batch of up to 64 KiB. You cannot change these values. One produce request can carry batches for multiple partitions. The [CDC producer metrics](/refguide/metrics/#cdc-producer-metrics) report on these batches.

### Kafka Transaction {#kafka-transaction}

A Kafka transaction lets a producer write a set of records as one unit. The producer commits the transaction to make the records final, or aborts it to cancel them. A transactional producer has a transactional ID. When a new producer starts with the same transactional ID, Kafka blocks (fences) the previous producer, so it can no longer commit transactions. Not every Kafka cluster supports transactions.

## What a Consumer Reads

### Kafka Consumer and Consumer Group {#consumer-group}

A Kafka consumer is a client that reads records from Kafka. Consumers that share a group ID form a consumer group. Kafka assigns each partition of a topic to one member of the group.

### Isolation Level {#isolation-level}

The [isolation level](https://kafka.apache.org/44/configuration/consumer-configs/#consumerconfigs_isolation.level) controls whether a consumer reads records from aborted [transactions](#kafka-transaction). With `read_uncommitted`, the consumer reads all records. With `read_committed`, the consumer skips records from aborted transactions. It also waits for each open transaction to finish before it reads the records of that transaction and any later records in the partition. The default depends on the Kafka client. For example, the Java client uses `read_uncommitted` by default.

## Terms in the CDC Guide

### Groups of CDC Events {#cdc-event-groups}

The Mendix Runtime processes CDC events in groups before submitting the resulting records to the Kafka producer individually. These groups are separate from [Kafka record batches](#kafka-record-batch), which the producer creates. The [CDC batch-size gauges](/refguide/metrics/#cdc-producer-metrics) measure record batches, not these groups.

### AsyncAPI Channel {#asyncapi-channel}

An AsyncAPI channel describes where applications send or receive messages. In an AsyncAPI document for Kafka, a channel can represent a Kafka topic. See [Message Format](/refguide/change-data-capture/#message-format) for where to find the CDC schema.

## Read More

* [Apache Kafka Main Concepts and Terminology](https://kafka.apache.org/44/getting-started/introduction/#main-concepts-and-terminology)
