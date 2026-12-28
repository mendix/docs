---
title: "Special Checks"
url: /refguide10/special-checks/
weight: 40
description: "Describes special checks in expressions in Mendix."
---

## Introduction

This documents describes special checks in expressions, such as checking whether an object is empty, new, is synced. 

## Checking for an Empty Object {#empty-object}

Checks if an object is empty. 

### Input Parameters

The input parameters are described in the table below:

{{< expandable-table >}}

| Value     | Type               |
| --------- | ------------------ |
| An object | Any type of object |

{{< /expandable-table >}}

### Output

The output is described in the table below:

{{< expandable-table >}}

| Value    | Type    |
| ---------- | ------- |
| Returns whether the object is empty | Boolean |

{{< /expandable-table >}}

### Example

If you use the following input:

```java
$object1 = empty
```

The output will be `False` assuming $object1 is a domain entity and that currently exists.

The output will be `True` if the object does not currently exist (which is possible if you try to retrieve a non-existent object).

The same holds for when $object1 is a variable (such as Integer, String, etc).

## Checking for an Empty Object Member {#empty-object-member}

### Input Parameters

The input parameters are described in the table below:

{{< expandable-table >}}

| Value                                            | Type               |
| ------------------------------------------------ | ------------------ |
| A member (attribute or association) of an object | Any type of member |

{{< /expandable-table >}}

### Output

The output is described in the table below:

{{< expandable-table >}}

| Value                                   | Type    |
| --------------------------------------- | ------- |
| Returns whether the attribute is empty | Boolean |

{{< /expandable-table >}}

### Examples

For example, you have the following input:

```java
$object1/member1 = empty
```

Assuming $object1 is a domain entity that has a member called 'member1', the table below shows the output:

{{< expandable-table >}}

|   | member1 has a value | member1 does not have a value |
| --- | --- | --- |
| $object1 has a value | false | true |
| $object1 has no value | N/A | true |

{{< /expandable-table >}}

## Checking Whether an Object Is New {#new}

Checks whether an object is new. 

### Input Parameters

The input parameters are described in the table below:

{{< expandable-table >}}

| Value     | Type               |
| --------- | ------------------ |
| An object | Any type of object |

{{< /expandable-table >}}

### Output

The output is described in the table below:

{{< expandable-table >}}

| Value                                                        | Type    |
| ------------------------------------------------------------ | ------- |
| The output depends on whether the object is new (created but not yet committed). Note this only holds when this function is called on a created object. When the object is retrieved from the database `isNew` will always be `false`. | Boolean |

{{< /expandable-table >}}

### Example

An example of an input can be the following:

```java
isNew($object1)
```

## Checking Whether an Object Is Synced {#synced}

This function is available only in expressions for [conditional visibility or editability](/refguide10/common-widget-properties/) and [nanoflows](/refguide10/nanoflows/), as they are only evaluated on client side.

### Input Parameters

The input parameters are described in the table below:

{{< expandable-table >}}

| Value     | Type               |
| --------- | ------------------ |
| An object | Any type of object |

{{< /expandable-table >}}

### Output

The output is described in the table below:

{{< expandable-table >}}

| Value                                                        | Type    |
| ------------------------------------------------------------ | ------- |
| Returns whether the changes done to the object [offline](/refguide10/offline-first/) have been synchronized to the runtime database. In web profiles without offline support, this always returns `true`. | Boolean |

{{< /expandable-table >}}

### Example

An example of an input can be the following:

```java
isSynced($currentObject)
```

## Checking If a Synchronization Is Running {#is-syncing}

This function is available only in client-side expressions (expressions in [nanoflows](/refguide10/nanoflows/) and [pages](/refguide10/pages/)).

### Input Parameters

No input parameter is required for this check.

### Output

The output is described in the table below:

{{< expandable-table >}}

| Value                                                        | Type    |
| ------------------------------------------------------------ | ------- |
| Returns `true` when there is a [synchronization](/refguide10/synchronize/) process running, otherwise it returns `false`.| Boolean |

{{< /expandable-table >}}

### Example

An example of an input can be the following:

```java
isSyncing()
```
