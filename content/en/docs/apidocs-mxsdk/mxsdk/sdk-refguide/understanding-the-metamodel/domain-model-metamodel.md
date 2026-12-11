---
title: "Domain Model in the Mendix Metamodel"
linktitle: "Domain Model in the Metamodel"
url: /apidocs-mxsdk/mxsdk/domain-model-metamodel/
description: "This document describes how a Domain Model works with all its components (attributes, access rules, etc.)."
weight: 2
---

## Introduction

The domain model represents the data that is stored in your app. Each module has a domain model, consisting of entities, which have attributes of a certain type and associations with other entities.

Attributes have a `value` which can either be a `StoredValue`, which is a value stored in the database, or a `CalculatedValue`, which is computed from a `Microflow`.

The entities can also relate to each other through generalizations. Finally, you can define access rules, validation rules, event handlers and indexes for entities.

### Graphical Overview

{{< figure src="/attachments/apidocs-mxsdk/mxsdk/sdk-refguide/understanding-the-metamodel/domain-model-metamodel/16842837.svg" class="no-border" >}}

{{< expandable-table >}}

| Studio Pro Guide | Model SDK API Docs |
| --- | --- |
| [Domain Model](/refguide/domain-model/) | TypeScript module [domainmodels](https://apidocs.rnd.mendix.com/modelsdk/latest/modules/domainmodels.html)  |
| [Entities](/refguide/entities/) | [DomainModel](https://apidocs.rnd.mendix.com/modelsdk/latest/classes/domainmodels.DomainModel.html) |
| [Attributes](/refguide/attributes/) | [Entity](https://apidocs.rnd.mendix.com/modelsdk/latest/classes/domainmodels.Entity.html) |
| [Associations](/refguide/associations/) | [Association](https://apidocs.rnd.mendix.com/modelsdk/latest/classes/domainmodels.Association.html) |
| | [Attribute](https://apidocs.rnd.mendix.com/modelsdk/latest/classes/domainmodels.Attribute.html) |

{{< /expandable-table >}}

## Attributes

Entities can have multiple attributes. Each attribute has a specific type.

### Graphical Overview of Non-Numeric Attributes

{{< figure src="/attachments/apidocs-mxsdk/mxsdk/sdk-refguide/understanding-the-metamodel/domain-model-metamodel/16842840.svg" class="no-border" >}}

### Graphical Overview of Numeric Attributes

{{< figure src="/attachments/apidocs-mxsdk/mxsdk/sdk-refguide/understanding-the-metamodel/domain-model-metamodel/16842841.svg" class="no-border" >}}

{{< expandable-table >}}

| Studio Pro Guide | Model SDK API docs |
| --- | --- |
| [Attributes](/refguide/attributes/) | Property [`attributes`](https://apidocs.rnd.mendix.com/modelsdk/latest/classes/domainmodels.Entity.html#attributes) of entity  |
| | [Attribute](https://apidocs.rnd.mendix.com/modelsdk/latest/classes/domainmodels.Attribute.html) |
| | [AttributeType](https://apidocs.rnd.mendix.com/modelsdk/latest/classes/domainmodels.AttributeType.html) |

{{< /expandable-table >}}

## Generalization Relationships

Entities can have a Generalization relationship with another entity. The entity is then called a Specialization. A specialization entity inherits all attributes, validation rules and access rules from its Generalization entity.

An `Entity` instance has a `generalization` property with which to define this relationship. It can either be set to a `NoGeneralization` instance if it is not a specialization of another entity, or it can be set to a `Generalization` instance. A `Generalization` instance has again a `generalization` property which must point to the entity that is the actual generalization.

### Graphical Overview

{{< figure src="/attachments/apidocs-mxsdk/mxsdk/sdk-refguide/understanding-the-metamodel/domain-model-metamodel/16842839.svg" class="no-border" >}}

{{< expandable-table >}}

| Studio Pro Guide | Model SDK API docs |
| --- | --- |
| [Entities](/refguide/entities/) | Property [`generalization`](https://apidocs.rnd.mendix.com/modelsdk/latest/classes/domainmodels.Entity.html#generalization) of Entity |
| | [GeneralizationBase](https://apidocs.rnd.mendix.com/modelsdk/latest/classes/domainmodels.GeneralizationBase.html) |
| | [Generalization](https://apidocs.rnd.mendix.com/modelsdk/latest/classes/domainmodels.Generalization.html) |
| | [NoGeneralization](https://apidocs.rnd.mendix.com/modelsdk/latest/classes/domainmodels.NoGeneralization.html) |

{{< /expandable-table >}}

## Access Rules

To secure access to the data in a Mendix app, you can define access rules for entities. An access rule is always defined for a certain module role, defines to which attribute or association members that role has access, and the retrieved data is constrained by an XPath constraint.

### Graphical Overview

{{< figure src="/attachments/apidocs-mxsdk/mxsdk/sdk-refguide/understanding-the-metamodel/domain-model-metamodel/16842835.svg" class="no-border" >}}

{{< expandable-table >}}

| Studio Pro Guide | Model SDK API docs |
| --- | --- |
| [Access rules](/refguide/access-rules/) | Property [`accessRules`](https://apidocs.rnd.mendix.com/modelsdk/latest/classes/domainmodels.entity.html#accessrules) of Entity |
| | [AccessRule](https://apidocs.rnd.mendix.com/modelsdk/latest/classes/domainmodels.AccessRule.html) |
| | Property [`xpathConstraint`](https://apidocs.rnd.mendix.com/modelsdk/latest/classes/domainmodels.AccessRule.html#xPathConstraint) of AccessRule |
| | [ModuleRole](https://apidocs.rnd.mendix.com/modelsdk/latest/classes/security.ModuleRole.html) |

{{< /expandable-table >}}

## Validation Rules

For each attribute of an entity, it is possible to define a validation rule. The validation rule is applied to a single attribute, will show some error message, and it is a certain type of rule, for example, the attribute needs to be equal to a certain value, or has a maximum length, or needs to be unique.

### Graphical Overview

{{< figure src="/attachments/apidocs-mxsdk/mxsdk/sdk-refguide/understanding-the-metamodel/domain-model-metamodel/16842834.svg" class="no-border" >}}

{{< expandable-table >}}

| Studio Pro Guide | Model SDK API docs |
| --- | --- |
| [Validation Rules](/refguide/validation-rules/) | Property [`validationRules`](https://apidocs.rnd.mendix.com/modelsdk/latest/classes/domainmodels.Entity.html#validationRules) of Entity |
| | [ValidationRule](https://apidocs.rnd.mendix.com/modelsdk/latest/classes/domainmodels.ValidationRule.html) |
| | [RuleInfo](https://apidocs.rnd.mendix.com/modelsdk/latest/classes/domainmodels.RuleInfo.html) |

{{< /expandable-table >}}

## Indexes

An entity can have multiple indexes. Each index consists of a set of indexed attributes.

### Graphical Overview

{{< figure src="/attachments/apidocs-mxsdk/mxsdk/sdk-refguide/understanding-the-metamodel/domain-model-metamodel/16842836.svg" class="no-border" >}}

{{< expandable-table >}}

| Studio Pro Guide | Model SDK API docs |
| --- | --- |
| [Indexes](/refguide/indexes/) | Property [`indexes`](https://apidocs.rnd.mendix.com/modelsdk/latest/classes/domainmodels.Entity.html#indexes) of Entity |
| | [Index](https://apidocs.rnd.mendix.com/modelsdk/latest/classes/domainmodels.Index.html) |
| | [IndexedAttribute](https://apidocs.rnd.mendix.com/modelsdk/latest/classes/domainmodels.IndexedAttribute.html) |

{{< /expandable-table >}}
