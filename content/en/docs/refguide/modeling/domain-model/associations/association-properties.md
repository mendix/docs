---
title: "Association Properties"
url: /refguide/association-properties/
weight: 10
#If moving or renaming this doc file, implement a temporary redirect and let the respective team know they should update the URL in the product. See Mapping to Products for more details.
---

## Introduction

There are two ways to edit the properties of an [association](/refguide/associations/). This page describes the properties you can edit in the properties pane of the association in the domain model, or from opening the association properties dialog directly from the association or the association tab in the entity properties.

You can also edit an association directly within the association tab in the entity properties. For more information see [Association Tab Properties](/refguide/association-member-properties/).

{{% alert color="info" %}}
Attributes properties for associated external entities are defined in the originating app and the only local changes that can be applied to these entities is a local name and description. For further information, see the [Attributes](/refguide/external-entities/#attributes) section of *External Entities*.
{{% /alert %}}

## Association Properties

An example of the association properties is represented in the image below:

{{< figure src="/attachments/refguide/modeling/domain-model/associations/association-properties/association-properties.png" alt="Association Properties" >}}

Associations have the following properties:

* [Name](#name) 
* [Import visibility](#export-level)
* [Documentation](#documentation)
* [Multiplicity](#multiplicity)
* [Navigability](#navigability)
* [On Delete Behavior](#delete-behavior)
* [Association storage](#storage)

### Name {#name}

The name used to refer to the association. For example, in forms or microflows.

### Import Visibility {#export-level}

**Import visibility** defines whether the association is meant to be used outside its module. For more information, see [Import Visibility](/refguide/import-visibility/).

{{< expandable-table >}}

| Value              | Description                                                  |
| ------------------ | ------------------------------------------------------------ |
| Public *(default)* | Other modules can use the association. In an add-on or solution module, consumers can see the association in the domain model and use it in their app. |
| Private            | The association is internal to its module. It is not suggested in other modules, and it is hidden from consumers of an add-on or solution module. |

A new association is private by default when one of the entities it connects is private.

{{% alert color="info" %}}
In Studio Pro 11.17 and below, this property is called **Export level** and is only available for add-on and solution modules. Its values are **Hidden** (the default) and **Usable**.
{{% /alert %}}

{{< /expandable-table >}}

### Documentation {#documentation}

You can write notes and documentation in the **Documentation** property.

### Multiplicity {#multiplicity}

Multiplicity can be of the following types:

{{< expandable-table >}}

| Multiplicity | Meaning | Equivalent of |
| --- | --- | --- |
| One-to-one | One X object is associated with one Y object | An association of type **Reference** with owner set to **Both** |
| One-to-many *(default)*| One X object is associated with multiple Y object | An association of type **Reference** with owner set to **Default** |
| Many-to-many | Multiple X objects are associated with multiple Y objects |  An association of type **Reference set** – in this case ownership is set by the **Navigability** property |

{{< /expandable-table >}}

For more information about association types, see the [Type](/refguide/association-member-properties/#type) section in *Association Tab Properties*, and for information on ownership, see the [Owner](/refguide/association-member-properties/#owner) section in *Association Tab Properties*.

### Navigability {#navigability}

{{< expandable-table >}}

| Navigability | Meaning | Equivalent of |
| --- | --- | --- |
| X objects refer to Y objects *(default)* | The owner of the association is X | An association of type **Reference set** with owner set to **Default** |
| X and Y objects refer to each other | Both entities are owners | An association of type **Reference set** with owner set to **Both** |

{{< /expandable-table >}}

This corresponds to the **Owner** property for **Reference sets**. See the [Owner](/refguide/association-member-properties/#owner) section of *Association Tab Properties* for a more detailed discussion of the impact of changing navigability.

Despite its name, navigability is usually only important when adding or changing associations. Making one object owner of an association does not prevent you reading the association from the non-owner end.

#### One-Way Navigable Associations {#one-way-navigable}

One-way navigable associations are associations that allow navigation to associated entities only in a single direction: from [parent to child](/refguide/association-member-properties/#parent-child). These associations are typically introduced by integration using [external entities](/refguide/external-entities/#associations). The major implications of one-way navigability are related to XPath use cases such as constraints and queries.

You can retrieve data from all other domain model associations in both directions.

One-way navigable associations are represented by an icon next to the association name showing the direction of its navigability. In Mendix versions below 11.6.0, they are also shown with a dashed arrow.

### On Delete Behavior {#delete-behavior}

When you delete an object, there are three ways to treat associated objects:

* Keep associated object(s) *(default)*
* Delete associated object(s) as well
* Delete the object only if there are no associated object(s)

These options are described in more detail below.

#### On Delete of ‘{Name of Entity}’ Object Keep ‘{Name of Associated Entity}’ Object(s) *(default)*

When an object is deleted, the associated object( or objects) are not deleted. This is the default.

#### On Delete of ‘{Name of Entity}’ Object Delete ‘{Name of Associated Entity}’ Object(s) as Well

When an object is deleted, the associated object (or objects) are also deleted.

This delete behavior is used, for example, if you want to delete any associated **Profile** when a **Customer** is deleted:

{{< figure src="/attachments/refguide/modeling/domain-model/associations/association-properties/association-delete-both.png" >}}

{{% alert color="info" %}}
This option is not available for associations that involve an external entity.
{{% /alert %}}

#### On Delete of ‘{Name of Entity}’ Object Delete ‘{Name of Entity}’ Object Only If It Is Not Associated with ‘{Name of Associated Entity}’ Object(s)

An object can only be deleted if it is not associated with any other object (or objects).

This delete behavior is used, for example, if you want to be able to delete a **Customer** only if it is not associated with any **Order**. In this case you will be asked to enter an **Error message if 'Customer' object cannot be deleted** to inform the end user that this customer cannot be deleted and perhaps suggest a next course of action:

{{< figure src="/attachments/refguide/modeling/domain-model/associations/association-properties/association-prevent-delete.png" >}}

{{% alert color="info" %}}
This option is not available for an external entity that is the [child](/refguide/association-member-properties/#parent-child) of an association to a local entity.
{{% /alert %}}

### Association Storage{#storage}

You can choose to store associations directly in the owning entity, thus removing the need for an extra association table. For more information, see [Association Storage Options](/refguide/association-storage/).

{{< expandable-table >}}

| Association storage | Description | Notes |
| --- | --- | --- |
| Direct associations | The associations to other entities are stored as columns in the table of the owner entity | Not available for many-to-many associations |
| Association tables | Associations are stored in separate association tables | *Default* |

{{< /expandable-table >}}

## Read More

* [Associations](/refguide/associations/)
