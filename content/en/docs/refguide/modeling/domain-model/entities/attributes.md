---
title: "Attributes"
url: /refguide/attributes/
weight: 30
#If moving or renaming this doc file, implement a temporary redirect and let the respective team know they should update the URL in the product. See Mapping to Products for more details.
---

## Introduction

**Attributes** are characteristics that describe and/or identify an entity. Each of these attributes is given a name.

A **Customer**, for example, typically has attributes for the name of the customer (for example, **FullName**), an email address (for example, **EmailAddress**) and other personal information.

{{< figure src="/attachments/refguide/modeling/domain-model/entities/attributes/customer-entity.png" alt="Example customer entity" class="no-border" >}}

The domain model editor uses the following symbols to help visualize attribute properties:

{{< expandable-table >}}

| Symbol | Description |
| --- | --- |
| {{< figure src="/attachments/refguide/modeling/domain-model/entities/attributes/917593.png" class="no-border" >}} | This attribute has one or more validation rules. |
| {{< figure src="/attachments/refguide/modeling/domain-model/entities/attributes/917592.png" class="no-border" >}} | This attribute has a microflow that calculates the value of the attribute. |

{{< /expandable-table >}}

{{% alert color="info" %}}
Attributes for external entities are specified in the **External Entity Properties**. These attributes are defined in the originating app and the only local changes that can be applied to these entities is a local name and description. For further information see the [Attributes](/refguide/external-entities/#attributes) section of *External Entities*.
{{% /alert %}}

## Properties

You can add attributes to an entity from the [entity properties dialog box](/refguide/entities/#dialog-box). You can also edit them from this dialog box, or by double-clicking the attribute name in the domain model.

{{% alert color="info" %}}
You can **Add** new attributes to [external entities](/refguide/external-entities/#attributes), **Edit** some of the attribute properties, or **Delete** them. However, the changes will only apply locally, and the values in the originating app will not be affected. For more information on operations on attributes of external entities, see the [Attributes](/refguide/external-entities/#attributes) section of *External Entities*.
{{% /alert %}}

An example of the attribute properties is represented in the image below:

{{< figure src="/attachments/refguide/modeling/domain-model/entities/attributes/attribute-properties.png" class="no-border" >}}

Attribute properties consist of the following sections:

* [Common](#common)
* [Type](#type)
* [Value](#value)
* [Limitations](#limitations)

### Common Section {#common}

#### Name

The **Name** property specifies the name of the attribute. This name is used to refer to the attribute in forms, microflows, queries, constraints, and so forth.

{{% alert color="warning" %}}
If you delete an attribute in your entity and then create a new attribute with the same name, Mendix will consider it a new and different attribute. This means that upon deployment the old database column will be dropped, including its data. Then a new, empty, column with the same name will be created.
{{% /alert %}}

#### Import Visibility {#export-level}

**Import visibility** defines whether the attribute is meant to be used outside its module. For more information, see [Import Visibility](/refguide/import-visibility/).

| Value              | Description                                                  |
| ------------------ | ------------------------------------------------------------ |
| Public *(default)* | Other modules can use the attribute. In an add-on or solution module, consumers can see the attribute in the domain model and use it in their app. |
| Private            | The attribute is internal to its module. It is not suggested in other modules, and it is hidden from consumers of an add-on or solution module. |

This property is not shown if the entity is set to **Private**. In that case, all attributes of the entity are private.

{{% alert color="info" %}}
In Studio Pro 11.17 and below, this property is called **Export level** and is only available for add-on and solution modules. Its values are **Hidden** (the default) and **Usable**.
{{% /alert %}}

#### Documentation

This allows you to describe aspects of the entity which may be useful to you or other team members when using the entity within the app.

### Type Section {#type}

#### Type

The type property defines the type of data that can be stored in the attribute. These are related to the data types described in [Data Types](/refguide/data-types/), but there is not a one-to-one mapping.

{{% alert color="warning" %}}
Mendix allows you to change attribute and association types on existing domain models. While some attributes can easily be converted, there are limitations and consequences of converting between some types. For more information, see [Attributes Type Migration](/refguide/attributes-type-migration/).
{{% /alert %}}

An attribute has one of the following types:

{{< expandable-table >}}

| Type | Possible values | Maps to Mendix data type |
| --- | --- | --- |
| AutoNumber | A positive or negative whole number.<br/>AutoNumber attributes are automatically generated numbers. The default value of the attribute determines the first number that will be generated. Each created object will have an AutoNumber that is greater than the previous one. AutoNumbers can only be used for persistable entities as the AutoNumber value is computed in the database. | Integer/Long |
| Binary¹ | Binary data. Can only be used for persistable entities as the data is stored in the database. For example an entire file. In most cases you want to use an association to a FileDocument or Image to store file contents. | Binary |
| Boolean | True or false. | Boolean | 
| Date and time | A point in time consisting of a date and a time component accurate up to milliseconds. | Date and time |
| Decimal | A positive or negative number that can have digits after the decimal point. The Decimal type can be used for high-precision calculations. Use this type to represent amounts of money for example. When a Decimal type attribute is persisted in the database its value is validated against 2 conditions. In case the number of digits of the integral part (before the decimal separator) is more than 20, an exception is thrown. In case the number of digits of the fractional part (after the decimal separator) is more than 8, the fractional value is automatically rounded according to [the round half to even rule (also known as bankers' rounding)](https://en.wikipedia.org/wiki/Rounding#Round_half_to_even). Therefore, the maximum allowable value for the Decimal type is 99999999999999999999.99999999. | Decimal |
| Enumeration | A list of predefined attributes. For more information, see [Enumerations](/refguide/enumerations/). | Enumeration |
| Hashed string | A string which is hashed using the algorithm specified in the [app settings](/refguide/runtime-tab/#hash-algorithm). This can be used to store password hashes, for example, so that the original password is not recorded in the database. | String |
| Integer | A whole number that can be positive (maximum 2³¹-1, thus 2147483647), negative (minimum -2³¹, thus -2147483648), or zero. | Integer/Long² |
| Long | A whole number that can be positive (maximum 2⁶³-1), negative (minimum -2⁶³), or zero. | Integer/Long |
| String *(default)* | A text containing letters, spaces, numbers and other characters. | String |

{{< /expandable-table >}}

¹ The approximate maximum size that can be stored in an attribute of type binary depends on the database:

{{< expandable-table >}}

| HSQLDB | PostgreSQL | SQL Server | Oracle |
| --- | --- | --- | --- |
| 1 MB | 1 GB | 2 GB | 128 TB or limited by hard disk of server |

{{< /expandable-table >}}

² You will get an error if you assign a value outside the permitted values for an integer to an integer attribute.

**Example**

In a web shop, you want to store the id, profile photo, level (for service quality), user name, password, activity, total of minutes spent online, year of subscription, date of birth, total amount of expenses and the standard amount of discount for a customer.

The **CustomerId** should be unique for every customer, so this attribute has type **AutoNumber**.

The **Photo** is represented by an association to an entity that specializes Image. You do not use a Binary attribute for this purpose.

**Level** has three possible values: High, Medium and Low. This is stored in an attribute of type **Enumeration**.

The **Password** itself should not be stored, but only its hash value, thus it is stored in an attribute of type **Hashed string**.

A customer can be active or inactive, which is stored in an attribute named **Active** of type **Boolean**.

{{< figure src="/attachments/refguide/modeling/domain-model/entities/attributes/customer-attribute-examples.png" class="no-border" >}}

#### Localize {#localize}

{{% alert color="info" %}}
This property is shown if **Type** is set to **Date and time**.
{{% /alert %}}

This property indicates whether the date and time should be localized when displaying (or picking) their value. By default localization is enabled. If you are NOT interested in the time component of a date and you want the date to be exactly the same all over the world (for example, a birthday), you should toggle this property off. Otherwise, the date can change because of time zone differences: a date and time early in the morning on April 2 in Europe will be on April 1 in the U.S.A.

In technical terms, this property indicates whether the client assumes that the date and time are in a local time zone (enabled) or in UTC (disabled). In the former case, the date is first converted to UTC before being sent to the server and converted from UTC before being displayed. To avoid this time zone conversion from happening twice, UTC functions and tokens like [dateTimeUTC](/refguide/date-creation/) should not be used in client-side expressions to assign values to **Date and time** attributes where localization is disabled.

Default: *enabled*

#### Enumeration

{{% alert color="info" %}}
This property is shown if **Type** is set to **Enumeration**.
{{% /alert %}}

The enumeration property indicates which enumeration defines the possible values for this attribute.

#### Length

{{% alert color="info" %}}
This property is shown if **Type** is set to **String**.
{{% /alert %}}

This property specifies whether the length of a String is limited or unlimited. In the case of a limited length, the 'Max length' property specifies the maximum (see below).

Default: *Limited*

#### Max Length (Only for String Attribute Type)

{{% alert color="info" %}}
This property is shown if **Type** is set to **String**.
{{% /alert %}}

The 'Max length' property specifies the number of characters that can be stored in the attribute.

Default: *200*

### Value Section {#value}

#### Value

The **Value** determines whether the value of the attribute is **Calculated** by a microflow or **Stored** in the database.

Take note of the following things when using **Calculated** attributes:

* Each time an object with a calculated attribute is retrieved, the attribute is calculated. Depending on the complexity of the microflow and the number of objects you retrieve this can have impact on performance.
* Attributes that are calculated by a microflow are not stored in the database.
* It is not possible to sort on an attribute for which this property is used, because sorting is done by the database engine.
* Uncommitted associated objects cannot be retrieved in calculated attributes.

#### Microflow

{{% alert color="info" %}}
This property is shown if **Value** is set to **Calculated**.
{{% /alert %}}

If the value is a computation, the **Microflow** property defines which microflow defines this computation to calculate the value of the attribute when the object is retrieved. The microflow should have a parameter of the type of the entity of the attribute and it should return a value with the same type as the attribute.

For example, in a web shop, you want to show the total expenses for each customer. These are calculated by retrieving all orders associated with the customer and adding their totals.

{{< figure src="/attachments/refguide/modeling/domain-model/entities/attributes/917570.png" class="no-border" >}}

#### Default Value

{{% alert color="info" %}}
This property is shown if **Value** is set to **Stored**.
{{% /alert %}}

The **Default value** property defines the value of this attribute when an object is created. The default value should be compatible with the type of the attribute.

{{% alert color="warning" %}}
Default value property is not supported for offline-first apps created in Mendix 9.7 and below. For such an attribute the value specified under the "Default Value When Not Specified" column will be used.
{{% /alert %}}

{{< expandable-table >}}

| Type of Attribute | Default Value When Not Specified | Additional Comments |
| --- | --- | --- |
| AutoNumber | 1 | Starting value of this attribute. If there are already objects of this entity, the AutoNumber values will be based on the right 32 bits of the id column value. This can cause gaps in the AutoNumber ranges with jumps of 100, because id values are reserved by the Runtime in blocks of 100. |
| Binary | N/A |   |
| Boolean | False |   |
| Date and time | (empty) | The default value can either be a UTC date with the format `year-month-day` (suffixed optionally by `hour:minute`, or `hours:minute:second`), or `[%CurrentDateTime%]` (which sets the value of this attribute to the date and time when the object is created). |
| Decimal | 0 |   |
| Enumeration | (empty) |   |
| Hashed string | (empty) |   |
| Integer | 0 |   |
| Long | 0 |   |
| String | (empty) |   |

{{< /expandable-table >}}

### Limitations {#limitations}

The **Limitations** property specifies whether the attribute can be used for filtering and sorting:

* **Non-sortable** – the attribute cannot be used for sorting (for example, you cannot use this attribute in the sort bar of a data grid or for sorting in a Retrieve action)
* **Non-filterable** – the attribute cannot be used for filtering (for example, you cannot use this attribute in XPath constraints or for filtering in a list operation)

Some attribute types in Mendix always have limitations:

* Hashed string attributes are non-filterable
* Binary attributes are non-sortable and non-filterable
* Calculated attributes are non-sortable and non-filterable
