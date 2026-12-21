---
title: "Data Types"
url: /refguide9/data-types/
weight: 60
description: "Presents an overview of the data types that Studio Pro supports."
#If moving or renaming this doc file, implement a temporary redirect and let the respective team know they should update the URL in the product. See Mapping to Products for more details.
---

## Introduction

Throughout Studio Pro the same set of data types are used. The exception is the type of [attributes](/refguide9/attributes/), which is more specific with regard to storage in the database. In general, an attribute type maps to the data type with the same name. The exceptions are mentioned in the table below.

## Data Types Supported {#supported-data-types}

Mendix supports the following data types:

{{< expandable-table >}}

| Name | Description | Examples |
| --- | --- | --- |
| Boolean | A truth value. | `true` and `false` |
| Binary | Binary data such as files and images. |   |
| Date and time | A point in time consisting of a date and a time component accurate up to milliseconds. | Thursday, 12 February 2015, 14:50:36 |
| Decimal | A high-precision fractional number. The Decimal type can be used for high-precision calculations. Use this type to represent amounts of money for example. A Decimal can have up to 20 digits before the decimal point, and up to 8 after. | 3.14, 738000000000.00000001 |
| Enumeration | One of the values of the given [enumeration](/refguide9/enumerations/). | Red, Green, Blue; Todo, Running, Done |
| <a id="integer-long"></a>Integer/Long | A whole number between -(2^63) and 2^63 - 1. The attribute types AutoNumber, Integer and Long map to this data type. | -42, 0, 123 |
| List | A list of objects of a specific [entity](/refguide9/entities/). |   |
| Nothing | No value. Can only be used as the return type of a [microflow](/refguide9/microflows/). |   |
| Object | A single object of a specific [entity](/refguide9/entities/). |   |
| String | A piece of text that can contain letters, numbers, spaces and other characters. The attribute types **String** and **Hashed string** both map to this data type. | 'Hello World!'; 'Desiderius Erasmus' |

{{< /expandable-table >}}

If you want to change data from one type to another (for example, to display a number as part of a message in a text box) you will usually need to use an expression to do this. See [Expressions](/refguide9/expressions/) for more information on what is available.

An exception is converting an Integer/Long to a Decimal, where conversion is done implicitly if you provide an Integer/Long where a Decimal is expected.

### Empty Boolean Values {#empty-boolean}

A Boolean is normally `true` or `false`. However, when you read a Boolean attribute of an empty object, the result is empty. For example, `$Customer/Membership` is empty when `$Customer` is empty.

Comparisons with an empty Boolean still work: `$Customer/Membership = true` and `$Customer/Membership = false` both result in `false`. If you use the empty value as a Boolean, for example as the expression of a [decision](/refguide9/decision/#boolean-result) in a [flow](/refguide9/microflows-and-nanoflows/) or, in a microflow, as an operand of `and` or `or`, an error occurs. To avoid this, check that the object is not empty before you use the attribute.
