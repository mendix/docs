---
title: "Property Types"
url: /apidocs-mxsdk/apidocs/pluggable-widgets-property-types/
description: A guide for understanding pluggable widgets' property types in Mx11.
weight: 10
aliases:
- /apidocs-mxsdk/apidocs/property-types-pluggable-widgets
---

## Introduction

In order to be configurable, pluggable widgets use a [widget properties definition](/apidocs-mxsdk/apidocs/pluggable-widgets/#properties-definition) which describes the properties available to pluggable widgets. To see examples of pluggable widgets in action, see [How To Build Pluggable Widgets](/howto/extensibility/pluggable-widgets/).

The common structure of a property definition is as follows:

```xml
<property key="propertyKey" type="propertyType">
	<caption>My Property</caption>
	<description>This is my property</description>
</property>
```

### XML Attributes

#### Key (required) {#key}

This defines the prop `key` in the client component props which are supplied to the widget client component. Each property must have a unique `key` which can contain letters of all cases, digits, or underscores. However, a `key` attribute cannot *start* with a digit.

#### AllowUpload (Optional) {#allow-upload}

{{% alert color="info" %}}
AllowUpload was introduced in Mendix [11.8](/releasenotes/studio-pro/11.8/). Support for native widgets was introduced in Mendix [11.11](/releasenotes/studio-pro/11.11/).
{{% /alert %}}

This optional attribute applies only to [file](#file) and [image](#image) properties and determines whether users can upload and edit files. When set to the default value of `false`, properties use read-only behavior. Setting it to `true` unlocks upload and edit capabilities by passing `EditableFileValue<FileValue>` and `EditableImageValue<ImageValue>` types, as props to a client component.

Be aware of behavioral differences between the read-only mode (`false`) and the editable mode (`true`).

#### Type (Required)

This defines a property's type. A `type` must be one of the following: 

* Static Types
    * [string](#string)
    * [boolean](#boolean)
    * [integer](#integer)
    * [decimal](#decimal)
    * [enumeration](#enumeration)
* Component Types
    * [icon](#icon)
    * [image](#image)
    * [widgets](#widgets)
* Dynamic Types
    * [expression](#expression)
    * [textTemplate](#texttemplate)
    * [action](#action)
    * [attribute](#attribute)
    * [association](#association)
    * [object](#object)
    * [file](#file)
    * [datasource](#datasource)
        * [List data source](#list-datasource)
        * [Object data source](#object-datasource)
    * [selection](#selection)

### XML Elements

`<caption>` (required) – This defines the property name visible for the user (not the end-user) while configuring the widget in Studio Pro.

`<description>` (required) – This is a description which explains a property's purpose.

## Static Types

Static types are made to pass values configured in Studio Pro to the widget. They do not depend on any dynamic data. Static properties are passed to the widget client component as simple primitive values.

### String {#string}

The string property type is represented as a simple text input in Studio Pro. It is passed as a `string` prop to a client component.

#### XML Attributes

{{< expandable-table >}}

| Attribute      | Required | Attribute Type | Description                                                           |
|----------------|----------|----------------|-----------------------------------------------------------------------|
| `type`         | Yes      | String         | Must be `string`                                                      |
| `key`          | Yes      | String         | See [key](#key)                                                       |
| `defaultValue` | No       | String         | Default value for the property                                        |
| `multiline`    | No       | Boolean        | `true` to enable multiline input, `false` otherwise          |
| `required`     | No       | Boolean        | Whether the property must be specified by the user, `true` by default |

{{< /expandable-table >}}

#### Studio Pro UI

When the property is defined as follows:

```xml
<property key="myString" type="string">
	<caption>My string</caption>
	<description>My string setting</description>
</property>
```

Then the Studio Pro UI for the property appears like this:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/pluggable-widgets/pluggable-widgets-property-types/string.png" class="no-border" >}}

When the property is defined as follows:

```xml
<property key="myStringMultiline" type="string" multiline="true">
	<caption>My string multiline</caption>
	<description>My string multiline setting</description>
</property>
```

Then the Studio Pro UI for the property appears like this:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/pluggable-widgets/pluggable-widgets-property-types/string-multiline.png" class="no-border" >}}

### Boolean {#boolean}

Properties of type Boolean are represented as a toggle in Studio Pro. They are passed as `boolean` props to a client component.

#### XML Attributes

{{< expandable-table >}}

| Attribute | Required | Attribute Type | Description |
| - | - | - | - |
| `type` | Yes | String | Must be `boolean` |
| `key` | Yes | String | See [key](#key) |
| `defaultValue` | Yes | Boolean | Default value for the property, `true` or `false` |

{{< /expandable-table >}}

#### Studio Pro UI

When the property is defined as follows:

```xml
<property key="myBoolean" type="boolean" defaultValue="false">
	<caption>My boolean</caption>
	<description>My boolean setting</description>
</property>
```

Then the Studio Pro UI for the property appears like this:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/pluggable-widgets/pluggable-widgets-property-types/boolean.png" class="no-border" >}}

### Integer {#integer}

Integer is represented as a number input in Studio Pro. It is passed as a `number` prop to a client component.

#### XML Attributes 

{{< expandable-table >}}

| Attribute      | Required | Attribute Type | Description                    |
|----------------|----------|----------------|--------------------------------|
| `type`         | Yes      | String         | Must be `integer`              |
| `key`          | Yes      | String         | See [key](#key)                |
| `defaultValue` | Yes      | Integer        | Default value for the property |

{{< /expandable-table >}}

#### Studio Pro UI

When the property is defined as follows:

```xml
<property key="myInteger" type="integer" defaultValue="1000">
	<caption>My integer</caption>
	<description>My integer setting</description>
</property>
```

Then the Studio Pro UI for the property appears like this:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/pluggable-widgets/pluggable-widgets-property-types/integer.png" class="no-border" >}}

### Decimal {#decimal}

Properties of type decimal are represented as a number input in Studio Pro. They are passed as a `Big` prop to a client component.

#### XML Attributes

{{< expandable-table >}}

| Attribute      | Required | Attribute Type | Description                    |
|----------------|----------|----------------|--------------------------------|
| `type`         | Yes      | String         | Must be `decimal`              |
| `key`          | Yes      | String         | See [key](#key)                |
| `defaultValue` | Yes      | Integer        | Default value for the property |

{{< /expandable-table >}}

#### Studio Pro UI

When the property is defined as follows:

```xml
<property key="myDecimal" type="decimal" defaultValue="50.4">
	<caption>My decimal</caption>
	<description>My decimal setting</description>
</property>
```

Then the Studio Pro UI for the property appears like this:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/pluggable-widgets/pluggable-widgets-property-types/decimal.png" alt="decimal" class="no-border" >}}

### Enumeration {#enumeration}

The enumeration property type allows a user to select one out of multiple options defined in the XML. The `key` of a selected enumeration element is passed as `string` prop to a client component.

#### XML Attributes

{{< expandable-table >}}

| Attribute      | Required | Attribute Type | Description                    |
|----------------|----------|----------------|--------------------------------|
| `type`         | Yes      | String         | Must be `enumeration`          |
| `key`          | Yes      | String         | See [key](#key)                |
| `defaultValue` | Yes      | Integer        | Default value for the property |

{{< /expandable-table >}}

#### XML Elements

`<enumerationValues>` (required) – One `<enumerationValues>` element must be declared with multiple `<enumerationValue>` elements inside in order to define possible enumeration values. A `key` attribute is required for every enumeration value as well as a caption. Enter enumeration values like this:

```xml
<enumerationValue key="myEnumOption">My enum option caption</enumerationValue>
```

The `key` of a selected element will be passed to the client component. `key` should not be changed since it is used to identify options used in an app.

#### Studio Pro UI

When the property is defined as follows:

```xml
	<property key="myEnumeration" type="enumeration" defaultValue="blue">
		<caption>My enumeration</caption>
		<description>My enumeration setting</description>
		<enumerationValues>
			<enumerationValue key="red">Red</enumerationValue>
			<enumerationValue key="green">Green</enumerationValue>
			<enumerationValue key="blue">Blue</enumerationValue>
		</enumerationValues>
	</property>
```

Then the Studio Pro UI for the property appears like this:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/pluggable-widgets/pluggable-widgets-property-types/enumeration.png" class="no-border" >}}

## Component Types

### Icon {#icon}

Properties of type icon allows a user to configure an icon similar to one used by a [button](/refguide/button-properties/#icon). It is passed as `DynamicValue<IconValue>` prop to a client component. For more information, see the [IconValue](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis/#icon-value) section of *Client APIs Available to Pluggable Widgets*.

#### XML Attributes

{{< expandable-table >}}

| Attribute  | Required | Attribute Type | Description                                                           |
|------------|----------|----------------|-----------------------------------------------------------------------|
| `type`     | Yes      | String         | Must be `icon`                                                        |
| `key`      | Yes      | String         | See [key](#key)                                                       |
| `required` | No       | Boolean        | Whether the property must be specified by the user, `true` by default |

{{< /expandable-table >}}

#### Studio Pro UI

When the component is defined as follows:

```xml
<property key="cardIcon" type="icon" required="false">
	<caption>Icon</caption>
	<description>Card icon</description>
</property>
```

Then the Studio Pro UI for the component appears like this:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/pluggable-widgets/pluggable-widgets-property-types/icon.png" class="no-border" >}}

### Image {#image}

Image allows a user to configure an image from an object that is a specialization of **System.Image**. It is passed as an [`EditableImageValue<ImageValue>`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis/#editable-image-value) prop to a client component. For more information about supported image formats, see the [Images Reference Guide](/refguide/images/).

The user can use the optional attribute [`allowUpload`](#allow-upload) with default value `false` to use the [`Dynamic<FileValue>`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis/#filevalue) prop. Beware of behavioral differences based on the `allowUpload` attribute.

#### XML Attributes

{{< expandable-table >}}

| Attribute      | Required | Attribute Type | Description                                                           |
|---------------|----------|----------------|-----------------------------------------------------------------------|
| `type`         | Yes      | String         | Must be `image`                                                       |
| `key`          | Yes      | String         | See [key](#key)                                                       |
| `required`     | No       | Boolean        | Whether the property must be specified by the user, `true` by default |
| `allowUpload` | No       | Boolean        | See [allowUpload](#allow-upload)                                      |

{{< /expandable-table >}}

#### Studio Pro UI

When the component is defined as follows:

```xml
<property key="bgImage" type="image" required="false" allowUpload="true" >
	<caption>Background Image</caption>
	<description>Image shown blurred in a background</description>
</property>
```

Then the Studio Pro UI for the component appears like this:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/pluggable-widgets/pluggable-widgets-property-types/image.png" class="no-border" >}}

### Widgets {#widgets}

The widgets property allows a user to place multiple widgets inside a pluggable widget, similar to the content of a [container](/refguide/container/) widget. It is passed as a `ReactNode` prop to a client component if a `dataSource` attribute is not specified, otherwise it is passed as a [`ListWidgetValue`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis-list-values/#listwidgetvalue). For more information, see the [Datasource](#datasource) section below.

{{% alert color="warning" %}}
Some widgets are not yet supported inside pluggable widgets. Placing unsupported widgets inside a pluggable widget results in a consistency error in Studio Pro.
{{% /alert %}}

#### XML Attributes

{{< expandable-table >}}

| Attribute    | Required | Attribute Type | Description                                                                                    |
|--------------|----------|----------------|------------------------------------------------------------------------------------------------|
| `type`       | Yes      | String         | Must be `widgets`                                                                              |
| `key`        | Yes      | String         | See [key](#key)                                                                                |
| `dataSource` | No       | Property Path  | Specifies the path to a [`datasource`](#datasource) property linked to this `widgets` property |
| `required`   | No       | Boolean        | Whether a user must provide at least one widget, `true` by default                             |

{{< /expandable-table >}}

#### Studio Pro UI

When the component is defined without the `dataSource` attribute as follows:

```xml
<property key="content" type="widgets" required="false">
	<caption>Content</caption>
	<description>Content of a box</description>
</property>
```

then the Studio Pro UI for the component appears like this:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/pluggable-widgets/pluggable-widgets-property-types/widgets.png" alt="studio pro ui" class="no-border" >}}

#### Using the DataSource Attribute

When the component is defined with the `dataSource` attribute, assuming `myDataSource` is key of a [`datasource`](#datasource) property defined elsewhere for this widget:

```xml
<property key="content" type="widgets" required="false" dataSource="myDataSource">
	<caption>Content</caption>
	<description>Widgets using data source</description>
</property>
```

then the Studio Pro UI for the component appears like this:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/pluggable-widgets/pluggable-widgets-property-types/widgets_with_ds.png" alt="studio pro ui" class="no-border" >}}

## Dynamic Types

### Expression {#expression}

The expression property allows a user to configure an [expression](/refguide/expressions/).

If a `dataSource` attribute is not specified, the client will receive a `DynamicValue<T>` where `T` depends on the expression's return type.

When a `dataSource` attribute is specified and configured by the user, it is passed as a [`ListExpressionValue<T>`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis-list-values/#listexpressionvalue) where `T` depends on the expression's return type. For more information, see the [Datasource](#datasource) section below.

#### XML Attributes

{{< expandable-table >}}

| Attribute      | Required | Attribute Type      | Description                                                                                     |
|----------------|----------|---------------------|-------------------------------------------------------------------------------------------------|
| `type`         | Yes      | String              | Must be `expression`                                                                            |
| `key`          | Yes      | String              | See [key](#key)                                                                                 |
| `defaultValue` | No       | String (Expression) | Default value for the property                                                                  |
| `required`     | No       | Boolean             | Whether the property must be specified by the user, `true` by default                           |
| `dataSource`   | No       | Property Path       | Specifies the path to a [`datasource`](#datasource) property linked to this expression property |

{{< /expandable-table >}}

#### XML Elements

`<returnType>` (required) – An expression property must contain a `<returnType>` element in order to define the return type of the expression. The Mendix Platform will ensure the that configured expression returns the correct data type.

The return type of the expression must be defined using either the `type` or the `assignableTo` attribute. It is not allowed to specify both.

{{< expandable-table >}}

| Attribute      | Required | Attribute Type | Description                                                                                                      |
|----------------|----------|----------------|------------------------------------------------------------------------------------------------------------------|
| `type`         | No       | String         | A fixed return type, which must be one of the supported fixed return types                                       |
| `assignableTo` | No       | Property Path  | Specifies the path to an [`attribute`](#attribute) property which will determine the return type when configured |

{{< /expandable-table >}}

##### Fixed Return Type

You can set a fixed return type for your expression property with one of the supported types from below.

{{< expandable-table >}}

| Supported Return Types | Corresponding Types Client Components Receive                                           |
|------------------------|-----------------------------------------------------------------------------------------|
| `Boolean`              | `DynamicValue<boolean>`                                                                 |
| `DateTime`             | `DynamicValue<Date>`                                                                    |
| `Decimal`              | `DynamicValue<BigJS>`                                                                   |
| `Integer`              | `DynamicValue<BigJS>`                                                                   |
| `String`               | `DynamicValue<string>`                                                                  |

{{< /expandable-table >}}

##### Return Type Assignable to an Attribute

You can use `assignableTo` to specify that the return type of the expression property should depend on the attribute property with the given property path. This means that the value of the expression will be assignable to the attribute configured for that attribute property (using [`setValue`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis/#editable-value)).

The client component will receive a `DynamicValue<T>` where `T` depends on the possible types of the target attribute. If the attribute property allows for more than one type, the type of the actual value depends on the attribute that has been configured.

For example, when properties are defined as follows:

```xml
<property key="myAttribute" type="attribute">
	<caption>My string</caption>
	<description>My string setting</description>
    <attributeTypes>
        <attributeType name="String" />
        <attributeType name="Boolean" />
    </attributeTypes>
</property>
```

```xml
<property key="myExpression" type="expression">
	<caption>My string</caption>
	<description>My string setting</description>
    <returnType assignableTo="myAttribute" />
</property>
```

The client component will receive a `myExpression` prop of type `DynamicValue<string | boolean>`.

This is a union type of all possible value types for the expression. The actual type of the value depends on the attribute configured for the `myAttribute` property. For an attribute of type `String`, the value will be a `string`; otherwise, it will be a `boolean`.

#### Studio Pro UI

When the property is defined as follows:

```xml
<property key="progressBarColor" type="expression" defaultValue="'red'">
	<caption>Color</caption>
	<description>Progress bar CSS color</description>
	<returnType type="String" />
</property>
```

Then the Studio Pro UI for the property appears like this:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/pluggable-widgets/pluggable-widgets-property-types/expression.png" class="no-border" >}}

### TextTemplate {#texttemplate}

The TextTemplate property allows a user to configure a translatable text template similar to the [Caption](/refguide/text/#caption) of a text widget.

If a `dataSource` attribute is not specified, the interpolated string will be passed to the client component as `DynamicValue<string>`.

When a `dataSource` attribute is specified and configured by the user, it is passed as a [`ListExpressionValue<string>`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis-list-values/#listexpressionvalue). For more information, see the [Datasource](#datasource) section below.

#### XML Attributes

{{< expandable-table >}}

| Attribute    | Required | Attribute Type | Description                                                                                        |
|--------------|----------|----------------|----------------------------------------------------------------------------------------------------|
| `type`       | Yes      | String         | Must be `textTemplate`                                                                             |
| `key`        | Yes      | String         | See [key](#key)                                                                                    |
| `multiline`  | No       | Boolean        | `true` to enable multiline input, `false` otherwise                                      |
| `required`   | No       | Boolean        | Whether the property must be specified by the user, `true` by default                              |
| `dataSource` | No       | Property Path  | Specifies the path to a [`datasource`](#datasource) property linked to this text template property |

{{< /expandable-table >}}

#### XML Elements

`<translations>` – Allows a user to set a default value for text templates for different languages using `<translation>` elements with a `lang` attribute representing [ISO 639](https://en.wikipedia.org/wiki/ISO_639) code of the language. Available languages are listed in the [Languages Tab](/refguide/languages-tab/) in Studio Pro.

#### Studio Pro UI

When the property is defined as follows:

```xml
<property key="myBlockTitle" type="textTemplate">
	<caption>Input title</caption>
	<description>Title for the color input</description>
	<translations>
		<translation lang="en_US">Color</translation>
		<translation lang="nl_NL">Kleur</translation>
		<translation lang="uk_UA">Колір</translation>
	</translations>
</property>
```

Then the Studio Pro UI for the property appears like this:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/pluggable-widgets/pluggable-widgets-property-types/text.png" class="no-border" >}}

### Action {#action}

The action property type allows a user to configure an action which can do things like call nanoflows, save changes, and open pages.

If a `dataSource` attribute is not specified, the client will receive an [`ActionValue`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis/#actionvalue) representing the action or `undefined` if the **Do nothing** action was selected.

When a `dataSource` attribute is specified and configured by the user, it is passed as a [`ListActionValue`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis-list-values/#listactionvalue). For more information, see the [Datasource](#datasource) section below.

Action properties can be preconfigured using the `defaultValue` and `defaultType` attributes. This is particularly useful when the widget is intended to be used with a specific microflow, nanoflow, or page. When the property [exposes action variables](#action-xml-elements), they are automatically mapped to parameters of matching name and type.

#### XML Attributes {#xml-attributes}

{{< expandable-table >}}

| Attribute      | Required | Attribute Type | Description                                                                                             |
|----------------|----------|----------------|---------------------------------------------------------------------------------------------------------|
| `type`         | Yes      | String         | Must be `action`                                                                                        |
| `key`          | Yes      | String         | See [key](#key)                                                                                         |
| `dataSource`   | No       | Property Path  | Specifies path to a [`datasource`](#datasource) property linked to this action property                 |
| `defaultValue` | No       | String         | Default value for the property, the format should be `<ModuleId>.<DocumentId>`                          |
| `defaultType`  | No       | String         | Default type for the property, supported values are `None`, `OpenPage`, `CallNanoflow`, `CallMicroflow` |

{{< /expandable-table >}}

#### XML Elements {#action-xml-elements}

`<actionVariables>` – Defines variables a widget provides when calling [execute() on an ActionValue](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis/#execute). The variables are made available in Studio Pro when configuring [Call a Microflow](/refguide/on-click-event/#call-microflow) and [Call a Nanoflow](/refguide/on-click-event/#call-nanoflow) actions. Action variables are automatically mapped to parameters of the same name (`key`) and type.

`<actionVariable>` (required one or more) – Represents a primitive value provided by the widget as an argument when calling `ActionValue.execute()`. The variable is defined by the following attributes:

* `key` (required) – The identifier of the variable used in Studio Pro and the Pluggable Widgets API.
* `type` (required) – The type of the value that the variable represents. Supported types and their corresponding Typescript type are listed in the table below.
* `caption` (required) – A short description of the variable that is displayed in Studio Pro.

{{< expandable-table >}}

| Action Variable Type | Client Type  |
| -------------------- | --------- |
| `String`             | `string`  |
| `Integer`            | `Big`  |
| `Decimal`            | `Big`  |
| `DateTime`           | `Date`    |
| `Boolean`            | `boolean` |

{{< /expandable-table >}}

#### Studio Pro UI

When the property is defined as follows:

```xml
<property key="buttonAction" type="action">
	<caption>On click</caption>
	<description>Action to be performed when button is clicked</description>
</property>
```

Then the Studio Pro UI for the property appears like this:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/pluggable-widgets/pluggable-widgets-property-types/action.png" class="no-border" >}}

When the action exposes variables with the following XML:

```xml
<property key="actionWithVariable" type="action">
	<caption>On click</caption>
	<description>Action to be performed when button is clicked</description>
	<actionVariables>
		<actionVariable key="random" type="Decimal" caption="Random number between 0 and 1" />
	</actionVariables>
</property>
```

The variable appears in the UI like this:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/pluggable-widgets/pluggable-widgets-property-types/action-variable.png" class="no-border" >}}

### Attribute {#attribute}

The attribute property type allows a widget to work directly with entities' attributes, both reading and writing attributes. Depending on the widget's purposes, a widget should define attribute types it supports. 

If a `dataSource` attribute is not specified, the client will receive an `EditableValue<T>` where `T` depends on a configured `<attributeType>`. For more information, see the [EditableValue](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis/#editable-value) section of *Client APIs Available to Pluggable Widgets*.

When a `dataSource` attribute is specified and configured by the user, it is passed as a [`ListAttributeValue`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis-list-values/#listattributevalue). For more information, see the [Datasource](#datasource) section below.

#### XML Attributes

{{< expandable-table >}}

| Attribute    | Required | Attribute Type | Description                                                                                                                      |
|--------------|----------|----------------|----------------------------------------------------------------------------------------------------------------------------------|
| `type`       | Yes      | String         | Must be `attribute`                                                                                                              |
| `key`        | Yes      | String         | See [key](#key)                                                                                                                  |
| `onChange`   | No       | Property Path  | The path to an [`action`](#action) property that will be run by the Mendix Platform when the value is changed by the widget |
| `required`   | No       | Boolean        | Decides if the property must be specified by the user, `true` by default                                                         |
| `dataSource` | No       | Property Path  | Specifies the path to a [`datasource`](#datasource) property linked to this attribute property                                   |
| `setLabel`   | No       | Boolean        | `true` to enable setting [`Label`](#setLabel) value automatically with configured attribute, false `otherwise`                   |

{{< /expandable-table >}}

#### XML Elements

`<attributeTypes>` (required) – This element encapsulates `<attributeType>` elements which declare supported attribute types available while configuring the attribute property in Studio Pro.

`<attributeType>` (required one or more) – This element defines the allowed attribute type in the `name` attribute.

{{< expandable-table >}}

| Supported Attribute Types | Corresponding Types Client Components Receive |
|---------------------------|-----------------------------------------------|
| `AutoNumber`              | `EditableValue<string>`                       |
| `Binary`                  | `EditableValue<string>`                       |
| `Boolean`                 | `EditableValue<boolean>`                      |
| `DateTime`                | `EditableValue<Date>`                         |
| `Enum`                    | `EditableValue<string>`                       |
| `HashString`              | `EditableValue<string>`                       |
| `Integer`                 | `EditableValue<BigJS>`                        |
| `Long`                    | `EditableValue<BigJS>`                        |
| `String`                  | `EditableValue<string>`                       |
| `Decimal`                 | `EditableValue<BigJS>`                        |

{{< /expandable-table >}}

#### Studio Pro UI

When the property is defined as follows:

```xml
<property key="percentage" type="attribute" onChange="onPercentageChange">
	<caption>Percentage</caption>
	<description>Progress percentage</description>
	<attributeTypes>
		<attributeType name="Decimal"/>
		<attributeType name="Integer"/>
	</attributeTypes>
</property>
    
<property key="onPercentageChange" type="action">
	<caption>On change</caption>
	<description/>
</property>
```

Then the Studio Pro UI for the property appears like this:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/pluggable-widgets/pluggable-widgets-property-types/attribute.png" class="no-border" >}}

### Association {#association}

The association property type allows a widget to work directly with both reading and writing associations between entities. Depending on the widget's purposes, a widget should define association types it supports.

If a `dataSource` attribute is not specified the client will receive a `ReferenceValue` for references (singular references), a `ReferenceSetValue` for reference sets (multiple references), or a union of them. For more information, see the [ModifiableValue](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis/#modifiable-value) section of *Client APIs Available to Pluggable Widgets*.

When a `dataSource` attribute is specified and configured by the user, it is passed as a [`ListReferenceValue` or `ListReferenceSetValue`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis-list-values/#listassociationvalue) depending on the configuration of the property. For more information, see the [Datasource](#datasource) section below.

#### XML Attributes {#xml-attributes}

{{< expandable-table >}}

| Attribute           | Required | Attribute Type | Description                                                                                                                      |
|---------------------|----------|----------------|----------------------------------------------------------------------------------------------------------------------------------|
| `type`              | Yes      | String         | Must be `association`                                                                                                            |
| `key`               | Yes      | String         | See [key](#key)                                                                                                                  |
| `onChange`          | No       | Property Path  | The path to an [`action`](#action) property that will be run by the Mendix Platform when the value is changed by the widget |
| `required`          | No       | Boolean        | Decides if the property must be specified by the user, `true` by default                                                         |
| `selectableObjects` | Yes      | Property Path  | Specifies the path to a [`datasource`](#datasource) property that will provide selectable objects for the association            |
| `dataSource`        | No       | Property Path  | Specifies the path to a [`datasource`](#datasource) property linked to this association property                                 |
| `setLabel`          | No       | Boolean        | `true` to enable setting [`Label`](#setLabel) value automatically with configured entity, false `otherwise`                      |

{{< /expandable-table >}}

#### XML Elements

`<associationTypes>` (required) – This element encapsulates `<associationType>` elements which declare supported association types available while configuring the association property in Studio Pro.

`<associationType>` (required one or more) – This element defines the allowed association type in the `name` attribute.

{{< expandable-table >}}

| Supported Attribute Types | Corresponding Types Client Components Receive |
|---------------------------|-----------------------------------------------|
| `Reference`               | `ReferenceValue`                              |
| `ReferenceSet`            | `ReferenceSetValue`                           |

{{< /expandable-table >}}

#### Studio Pro UI

When the property is defined as follows:

```xml
<property key="ref" type="association" selectableObjects="objectsDatasource">
    <caption>Reference</caption>
    <description>Reference</description>
    <associationTypes>
        <associationType name="Reference"/>
        <associationType name="ReferenceSet"/>
    </associationTypes>
</property>

<property key="objectsDatasource" type="datasource" isList="true">
    <caption>Selectable objects</caption>
    <description/>
</property>
```

Then the Studio Pro UI for the property appears like this:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/pluggable-widgets/pluggable-widgets-property-types/association.png" class="no-border" >}}

### Object {#object}

The object property type allows to create an arbitrary list of properties.

#### XML Attributes

{{< expandable-table >}}

| Attribute  | Required | Attribute Type | Description                                                                          |
|------------|----------|----------------|--------------------------------------------------------------------------------------|
| `type`     | Yes      | String         | Must be `object`                                                                     |
| `key`      | Yes      | String         | See [key](#key)                                                                      |
| `isList`   | Yes      | Boolean        | Must be `true`                                                                       |
| `required` | No       | Boolean        | This decides if the user is required to specify items in the list, `true` by default |

{{< /expandable-table >}}

#### XML Elements

`<properties>` (required) – This encapsulates the list or properties to be configured. For more information on property groups, see the [Property Groups](/apidocs-mxsdk/apidocs/pluggable-widgets/#property-groups) section of *Pluggable Widgets API*. Properties must be grouped by `<propertyGroup>` elements. Nested object properties are not supported.

#### Studio Pro UI

When the property is defined as follows:

```xml
<property key="myObject" type="object" isList="true">
	<caption>My object list</caption>
	<description/>
	<properties>
		<propertyGroup caption="Object list group">
			<property key="myObjectBool" type="boolean" defaultValue="true">
				<caption>My boolean</caption>
				<description>My boolean setting</description>
			</property>
			<property key="myObjectAction" type="action">
				<caption>My action</caption>
				<description>My action setting</description>
			</property>
		</propertyGroup>
	</properties>
</property>
```

Then the Studio Pro UI for the property appears like this:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/pluggable-widgets/pluggable-widgets-property-types/object.png" >}}

### File {#file}

The file property type allows a user to configure and edit a file from and to an object that is a specialization of **System.File**. It is passed as a [`EditableFileValue<FileValue>`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis/#editable-file-value) prop to a client component.

The user can use the optional attribute [`allowUpload`](#allow-upload) with default value `false` to use the [`Dynamic<FileValue>`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis/#filevalue) prop. Beware of behavioral differences based on the `allowUpload` attribute.

#### XML Attributes

{{< expandable-table >}}

| Attribute     | Required | Attribute Type | Description                      |
|---------------|----------|----------------|----------------------------------|
| `type`        | Yes      | String         | Must be `file`                   |
| `key`         | Yes      | String         | See [key](#key)                  |
| `allowUpload` | No       | Boolean        | See [allowUpload](#allow-upload) |

{{< /expandable-table >}}

#### Studio Pro UI

When the property is defined as follows:

```xml

<property key="file" type="file" required="false" allowUpload="true">
	<caption>File</caption>
	<description>Sample text file</description>
</property>
```

Then the Studio Pro UI for the property appears like this:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/pluggable-widgets/pluggable-widgets-property-types/file.png" >}}

### Datasource {#datasource}

The datasource property allows widgets to work with data from the Mendix Platform. It comes in two variants controlled by the `isList` attribute: a **list data source** (`isList="true"`) for working with collections of objects, and an **object data source** (`isList="false"`) for working with a single object.

If no data source has been configured by the user, any properties that are linked to the datasource property are automatically omitted from the props passed to the client component (even if they are marked as required).

#### XML Attributes

{{< expandable-table >}}

| Attribute      | Required | Attribute Type | Description                                                                                                |
|----------------|----------|----------------|------------------------------------------------------------------------------------------------------------|
| `type`         | Yes      | String         | Must be `datasource`                                                                                       |
| `key`          | Yes      | String         | See [key](#key)                                                                                            |
| `isList`       | Yes      | Boolean        | `true` for a list data source, `false` for an object data source                                           |
| `required`     | No       | Boolean        | This decides if the user is required to specify a datasource, `true` by default                            |
| `defaultType`  | No       | String         | Default type for the property, see [Default Data Sources](#data-source-defaults)                           |
| `defaultValue` | No       | String         | Default value for the property, see [Default Data Sources](#data-source-defaults)                          |

{{< /expandable-table >}}

##### Data Source Defaults {#data-source-defaults}

You can use the `defaultType` and `defaultValue` attributes to configure default data sources for your widget. Unless overridden in Studio Pro, the widget will attempt to configure the data source according to its defaults. Both attributes need to be set for the defaults to be applied.

The format of `defaultValue` depends on the chosen `defaultType`:

{{< expandable-table >}}

| Data source type         | Format      | Example                                                               | Supported For                      |
|--------------------------|-------------|-----------------------------------------------------------------------|------------------------------------|
| `Database` `Association` | Entity Path | `ModuleName.EntityName` or `ModuleName.A/ModuleName.A_B/ModuleName.B` | List data source                   |
| `Microflow` `Nanoflow`   | Document ID | `ModuleName.DocumentName`                                             | List and object data source |

{{< /expandable-table >}}

#### List Data Source {#list-datasource}

A list data source (`isList="true"`) allows a widget to work with a collection of objects. The client component receives a prop of type [`ListValue`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis-list-values/#listvalue). For more information on available data source type, see [Data Sources](/refguide/data-sources/#list-widgets).

##### Studio Pro UI

When the property is defined as follows:

```xml
<property key="data" type="datasource" isList="true" required="false">
	<caption>Data source</caption>
	<description />
</property>
```

Then the Studio Pro UI for the property appears like this:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/pluggable-widgets/pluggable-widgets-property-types/datasource-list.png" class="no-border" >}}

#### Object Data Source {#object-datasource}

{{% alert color="info" %}}
The object data source was introduced in Mendix [11.11](/releasenotes/studio-pro/11.11/).
{{% /alert %}}

An object data source (`isList="false"`) allows a widget to work with a single object. The client component receives a prop of type [`DynamicValue<ObjectItem>`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis/#dynamic-value).

A widget may have, at maximum, **one** object data source property.

The available source types differ from list data sources:

{{< expandable-table >}}

| Platform | Available Source Types                                    |
|----------|-----------------------------------------------------------|
| Web      | Context, Microflow, Nanoflow, Listen to widget            |
| Native   | Context, Microflow, Nanoflow                              |

{{< /expandable-table >}}

##### Studio Pro UI

When the property is defined as follows:

```xml
<property key="data" type="datasource" isList="false" required="false">
	<caption>Data source</caption>
	<description />
</property>
```

Then the Studio Pro UI for the property appears like this:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/pluggable-widgets/pluggable-widgets-property-types/datasource-single-object.png" class="no-border" >}}

#### Linking Properties to Data Sources {#datasource-linking}

The [`action`](#action), [`attribute`](#attribute), [`association`](#association), [`expression`](#expression), [`text template`](#texttemplate), [`widgets`](#widgets), and [`selection`](#selection) properties can be linked to a data source using the `dataSource` attribute on those properties. The client type received by the component depends on the data source type:

{{< expandable-table >}}

| Property type  | List data source client type | Object data source client type |
|:---------------|:-----------------------------|:--------------------------------------|
| `action`       | [`ListActionValue`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis-list-values/#listactionvalue) | [`ActionValue`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis/#actionvalue) |
| `attribute`    | [`ListAttributeValue<T>`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis-list-values/#listattributevalue) | [`EditableValue<T>`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis/#editable-value) |
| `association`  | [`ListReferenceValue` or `ListReferenceSetValue`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis-list-values/#listassociationvalue) | `ReferenceValue` or `ReferenceSetValue` |
| `expression`   | [`ListExpressionValue<T>`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis-list-values/#listexpressionvalue) | [`DynamicValue<T>`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis/#dynamic-value) |
| `textTemplate` | [`ListExpressionValue<string>`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis-list-values/#listexpressionvalue) | [`DynamicValue<string>`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis/#dynamic-value) |
| `widgets`      | [`ListWidgetValue`](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis-list-values/#listwidgetvalue) | `ReactNode` |
| `selection`    | `SelectionSingleValue` or `SelectionMultiValue` | *Not supported* |

{{< /expandable-table >}}

### Selection {#selection}

The selection property allows a widget to read and set a selection that can be used in actions, expressions, or a `Listen to` data source of a data view.

#### XML Attributes

{{< expandable-table >}}

| Attribute      | Required | Attribute Type      | Description                                                                                                                     |
|----------------|----------|---------------------|---------------------------------------------------------------------------------------------------------------------------------|
| `type`         | Yes      | String              | Must be `selection`                                                                                                             |
| `key`          | Yes      | String              | See [key](#key)                                                                                                                 |
| `dataSource`   | Yes      | Property Path       | Specifies the path to a [`datasource`](#datasource) property linked to this selection property                                  |
| `defaultValue` | No       | String (Expression) | Default value for the property                                                                                                  |
| `onChange`     | No       | Property Path       | The path to an [`action`](#action) property that will be run by the Mendix Platform when the selection is changed by the widget |

{{< /expandable-table >}}

{{% alert color="warning" %}}
The `dataSource` attribute must refer to a [list data source](#list-datasource). Linking a selection property to an object data source is not supported.
{{% /alert %}}

#### XML Elements

`<selectionTypes>` (required) – This element encapsulates `<selectionType>` elements which declare supported selection types available while configuring the selection property in Studio Pro.

`<selectionType>` (required one or more) – This element defines the selection type in the `name` attribute.

{{< expandable-table >}}

| Supported Selection Types | Corresponding Types Client Components Receive |
|---------------------------|-----------------------------------------------|
| `None`                    | `undefined`                                   |
| `Single`                  | `SelectionSingleValue`                        |
| `Multi`                   | `SelectionMultiValue`                         |

{{< /expandable-table >}}

For more information, see the [SelectionValue](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis/#selection-value) section of *Client APIs Available to Pluggable Widgets*.

#### Studio Pro UI

When the property is defined as follows:

```xml
<property key="selection" type="selection" dataSource="datasource">
  <caption>Selection</caption>
  <description />
  <selectionTypes>
    <selectionType name="None" />
    <selectionType name="Single" />
    <selectionType name="Multi" />
  </selectionTypes>
</property>
```

Then the Studio Pro UI for the property appears like this:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/pluggable-widgets/pluggable-widgets-property-types/selection.png" >}}

## System Properties {#system-properties}

System properties is a way for a pluggable widget to adopt extended widget functionality provided by Mendix Platform. System properties should be defined as `<systemProperty>` elements. The only property XML attribute `<systemProperty>` requires is `key` attribute, which defines a system property's type. The following values are allowed:

* `Label`
* `Name`
* `TabIndex`
* `Visibility`
* `Editability`

### Label {#label}

Label property allows a pluggable widget to have labeling functionality similar to a [core input widget](/refguide/text-box/#label). This allows a user to set a label, a label orientation, and a label width. If a widget has a label configured, its client component will automatically be wrapped into a correct markup.

```xml
<systemProperty key="Label"/>
```

{{% alert color="info" %}}
Overriding the label orientation and width was introduced in Mendix [11.18](/releasenotes/studio-pro/11.18/).
{{% /alert %}}

In Studio Pro, the **Label orientation** property of the widget controls how the label is placed. For the first two values, Studio Pro adds the resulting orientation in parentheses, for example **Based on data view (Horizontal)** or **Not enclosed by a data view (Vertical)**.

| Value | Description |
| --- | --- |
| Based on data view | The label follows the [form orientation](/refguide/data-view/#orientation) of the data view around the widget. It is placed next to the widget when a horizontal data view surrounds the widget: and is placed above the widget in all other cases. *(Default value for widgets inside a data view)* |
| Not enclosed by a data view | The label is placed above the widget. *(Default value for widgets outside a data view)* |
| Inherited from snippet call | The label follows the data view around the snippet call, and is placed above the widget when the snippet call is not enclosed by a data view. *(Default value for widgets outside a data view inside a snippet)* |
| Horizontal | The label is placed next to the widget. You set the width of the label in **Label width (weight)**, using column weights from 1 to 11. The default is 3. |
| Vertical | The label is placed above the widget, even when inside a data view with a horizontal orientation. |

#### DefaultShown (Optional) {#defaultShown}

{{% alert color="info" %}}
`defaultShown` was introduced in Mendix [11.18](/releasenotes/studio-pro/11.18/).
{{% /alert %}}

When a user adds a widget with the `Label` system property to a page, Studio Pro shows the label by default. Set the `defaultShown` attribute to `false` to add new instances of the widget without a label:

```xml
<systemProperty key="Label" defaultShown="false"/>
```

Users can still turn on the label by setting **Show label** to **Yes** in the properties of the widget. The default value of `defaultShown` is `true`. You can use this attribute only on the `Label` system property.

#### setLabel {#setLabel}

You can use `setLabel` to specify which properties can be used to set the `Label` property value. 

Configuring the value of a property with the `setLabel` attribute will automatically update the value of `Label`.

Only attribute and association properties can use the `setLabel` attribute. 

The `Label` value is set only if it lacks a non-default value when you set it. If a property become hidden, the `Label` value is reverted back to default. More than one property can set the label. However if multiple properties with the `setLabel` attribute are visible simultaneously, the first one updated sets the label. This occurs, for example, when properties are defined as follows:

```xml
<property key="myAttribute" setLabel="true" type="attribute">
	<caption>My string</caption>
	<description>My string setting</description>
    <attributeTypes>
        <attributeType name="String" />
        <attributeType name="Boolean" />
    </attributeTypes>
</property>
<property key="myAssociation" setLabel="true" type="association" selectableObjects="objectsDatasource">
    <caption>Reference</caption>
    <description>Reference</description>
    <associationTypes>
        <associationType name="Reference"/>
        <associationType name="ReferenceSet"/>
    </associationTypes>
</property>
<property key="objectsDatasource" type="datasource" isList="true">
    <caption>Selectable objects</caption>
    <description/>
</property>
```

In the above example, the `Label` property will be set by the first property configured. 

### Name {#name}

Every widget have a name by default. This property can be used to control position of the widget name input. If this property is not specified, input will be placed in **Common** tab. A widget’s name is also used for locating it during [automated tests](/howto/integration/selenium-support/). For that purpose in web apps, a widget name is automatically appended to a `class` prop a component receives, and in native mobile apps is passed as a separate `name` prop.

```xml
<systemProperty key="Name"/>
```

### TabIndex {#tabindex}

The TabIndex property allows pluggable widgets to implement the **Tab index** setting similar to a [core input widget](/refguide/common-widget-properties/#tab-index). Every selectable or input-like widget should opt for this to provide a consistent developing experience and an accessible app for an end-user. A widget’s tab index, when it is not zero, is passed to a client component in a `tabIndex` prop.

```xml
<systemProperty key="TabIndex"/>
```

### Visibility {#visibility}

Every pluggable widget can be [conditionally hidden](/refguide/common-widget-properties/#visibility-properties). This property can be used to control a position of the widget visibility inputs.

```xml
<systemProperty key="Visibility"/>
```

### Editability {#editability}

The editability property allows a pluggable widget to have an editable configuration similar to a [core input widget](/refguide/text-box/#editability). When a widget is marked as read-only or conditionally editable with condition being false, all [editable values](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis/#editable-value) its client component receives will have `readOnly` flag.

```xml
<systemProperty key="Editability"/>
```

### Text {#text}

The system text property allows a pluggable widget to define and use translatable texts. The translations are made available through a `texts` property added to the widget's container props with a [SystemTextsValue](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis/#systemtexts).

The widget may define [its own texts](#widget-texts), or declare the use of [external texts](#external-texts).

{{% alert color="info" %}}
The text system property was introduced in Mendix [11.15](/releasenotes/studio-pro/11.15/).
{{% /alert %}}

#### XML Elements

##### Text {#widget-texts}

A `<text>` element represents a single translatable string. Each text is identified by its `key` attribute.

{{< expandable-table >}}

| Attribute      | Required | Attribute Type  | Description                   |
|----------------|----------|---------------------|------------------------------|
| `key`          | Yes      | String              | Identifier of the text.         |
| `replaces`     | No       | String              | Key of a removed `textTemplate` property that [this text replaces](#replacing-text-templates). |

{{< /expandable-table >}}

###### Caption

The `<caption>` element defines the caption used in Studio Pro.

###### Translations

The `<translations>` element takes a list of `<translation>` elements, which define the default translations for the text.

{{< expandable-table >}}

| Attribute      | Required | Attribute Type      | Description     |
|----------------|----------|---------------------|----------------|
| `lang`         | Yes   | String  | Code of the language for the translation. Must be `en_US` or `nl_NL`.     |

{{< /expandable-table >}}

###### Parameters

The `<parameters>` element takes a list of `<parameter>` elements. Each parameter defines a variable that can be used in the text.

System text parameters are positional. Numbered placeholders indicate where the parameter is substituted in a translation. For example, `{2}` would get substituted by the value of the second parameter. Parameter values are [passed by the widget](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis/#parameters).

{{< expandable-table >}}

| Attribute      | Required | Attribute Type      | Description |
|----------------|----------|---------------------|------------------------|
| `caption` | Yes | String  | Caption of the parameter. Displayed in Studio Pro and used to generate types for the `translate()` method.  |

{{< /expandable-table >}}

##### External Texts {#external-texts}

The `<externalTexts>` element declares a set of texts that the widget uses which belong to a different namespace.

By adding `<text>` elements as children, the set of texts is restricted to those texts. If no `<text>` elements are added, the full namespace is imported for the widget. The benefit of restricting the set of texts is more precise type and consistency checking.

```xml
<systemProperty key="Text">
  <externalTexts namespace="example.widgeta.widgetA" />
  <externalTexts namespace="example.widgetb.widgetB">
      <text key="greeting" />
      <text key="goodbye" />
  </externalTexts>
</systemProperty>
```

The example above would import all texts from the `example.widgeta.widgetA` namespace, but only the texts `greeting` and `goodbye` from the `example.widgetb.widgetB` namespace.

{{< expandable-table >}}

| Attribute      | Required | Attribute Type      | Description  |
|----------------|----------|---------------------|------------|
| `namespace`  | Yes | String | Identifier of the namespace. May be any system text namespace, including other widget IDs. |

{{< /expandable-table >}}

###### Text

A `<text>` element represents a single translatable string that belongs to the namespace defined by `<externalTexts>`.

{{< expandable-table >}}

| Attribute      | Required | Attribute Type      | Description |
|----------------|----------|--------|-----------|
| `key`          | Yes      | String              | Identifier of the text. |
| `replaces`     | No       | String              | Key of a removed `textTemplate` property that [this text replaces](#replacing-text-templates). |

{{< /expandable-table >}}

#### Studio Pro UI

When the property is defined as follows:

```xml
<systemProperty key="Text">
    <text key="greeting">
        <caption>Greeting</caption>
        <translations>
            <translation lang="en_US">Welcome, {1}!</translation>
            <translation lang="nl_NL">Welkom, {1}!</translation>
        </translations>
        <parameters>
            <parameter caption="Username" />
        </parameters>
    </text>
    <text key="notification_count">
        <caption>Notification Count</caption>
        <translations>
            <translation lang="en_US">You have {1} unread notifications.</translation>
            <translation lang="nl_NL">Je hebt {1} ongelezen berichten.</translation>
        </translations>
        <parameters>
            <parameter caption="Count" />
        </parameters>
    </text>
    <externalTexts namespace="mxui.common">
        <text key="true" />
        <text key="false" />
    </externalTexts>
</systemProperty>
```

Then the Studio Pro UI for the property appears like this:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/pluggable-widgets/pluggable-widgets-property-types/widget-system-texts-properties-dialog.png" alt="The Studio Pro properties dialog box showing the widget's system texts" class="no-border" >}}

The overview lists both the widget's own texts and its external texts. When an `<externalTexts>` element has no `<text>` elements, all texts of that namespace are listed.

From this overview, the user can [override a system text](/refguide/common-widget-properties/#override-system-texts) for a single widget instance. When a text is overridden, `translate()` returns the override instead of the system text. This is transparent to the widget.

{{% alert color="info" %}}
Overriding system texts was introduced in Mendix 11.17.
{{% /alert %}}

Clicking **Go to system texts** opens the system texts editor, where the texts appear categorized under the widget's name:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/pluggable-widgets/pluggable-widgets-property-types/widget-system-texts-editor.png" alt="The system texts editor showing the widget's texts categorized under the widget's name" class="no-border" >}}

## Converting Properties {#converting-properties}

When a pluggable widget's property type changes, the Mendix Platform will automatically migrate the value of the property to the new type. The following table lists the property type changes that are supported:

{{< expandable-table >}}

| From           | To             |
|----------------|----------------|
| `TextTemplate` | `Expression`   |
| `Expression`   | `TextTemplate` |
| `Expression`   | `String`       |
| `Expression`   | `Boolean`      |
| `Expression`   | `Integer`      |
| `Expression`   | `Decimal`      |
| `String`       | `Expression`   |
| `Boolean`      | `Expresson`    |
| `Integer`      | `Expression`   |
| `Decimal`      | `Expression`   |
| `Decimal`      | `Integer`      |
| `Integer`      | `Decimal`      |
| `Attribute`    | `Expression`   |
| `Attribute`    | `TextTemplate` |

{{< /expandable-table >}}

{{% alert color="warning" %}}
When converting from `decimal` to `integer`, the value will be rounded to the closest integer.

When converting from `TextTemplate` to `Expression`, only the text template of the active language is migrated; fallback texts are not included.
{{% /alert %}}

### Replacing Text Template Properties with System Texts {#replacing-text-templates}

A widget can replace a [text template](#texttemplate) property with a [system text](#text). This allows translations to be managed centrally in the app. The conversion is performed when the user updates the widget.

The conversion will create [overrides](/refguide/common-widget-properties/#override-system-texts) for text template translations that do not match the system text translation. The conversion may update the system text if it did not have a translation for that language yet.

To replace a text template property, do the following:

1. Add a system text to the widget definition.
1. Set the `replaces` attribute of the `text` element to the key of the text template property it is replacing.
1. Remove the text template property from the widget definition.
1. Update your widget code to use the new system text instead of the removed property.

In the example below, version 1 of the widget defines a `pageLabel` text template property:

```xml
<property key="pageLabel" type="textTemplate">
    <caption>Page label</caption>
    <description>Label of the current page</description>
    <translations>
        <translation lang="en_US">Page %d</translation>
        <translation lang="nl_NL">Pagina %d</translation>
    </translations>
</property>
```

Version 2 of the widget removes the property and replaces it with the `page_label` system text:

```xml
<systemProperty key="Text">
    <text key="page_label" replaces="pageLabel">
        <caption>Page label</caption>
        <translations>
            <translation lang="en_US">Page {1}</translation>
            <translation lang="nl_NL">Pagina {1}</translation>
        </translations>
        <parameters>
            <parameter caption="Page number" />
        </parameters>
    </text>
</systemProperty>
```

Update the widget's code to use the new system text instead of the text template property:

```diff
- <span>{props.pageLabel.value?.replace("%d", pageNumber) ?? ""}</span>
+ <span>{props.texts.translate("page_label", [ pageNumber.toString() ])}</span>
```

{{% alert color="warning" %}}
When the system text has parameters, `%d` placeholders are mapped to the first system text parameter.
{{% /alert %}}

{{% alert color="info" %}}
Replacing text template properties with system texts was introduced in Mendix 11.18.
{{% /alert %}}

## Read More

* [Pluggable Widgets API](/apidocs-mxsdk/apidocs/pluggable-widgets/)
* [Client APIs Available to Pluggable Widgets](/apidocs-mxsdk/apidocs/pluggable-widgets-client-apis/)
* [Build Pluggable Widgets](/howto/extensibility/pluggable-widgets/)
