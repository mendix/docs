---
title: "Specify the UI of a Tab, Pane, or Dialog Using Web API"
linktitle: "UI Spec"
url: /apidocs-mxsdk/apidocs/web-extensibility-api-11/uispec/
---

## Introduction

When you open a tab, register a pane, or show a modal dialog from an extension, you pass a `UISpec` object that describes which web content to show and which data to give it. This document describes the properties of `UISpec` and explains how to pass data to your web content with `componentInput`.

## Prerequisites

Before starting this how-to, complete the following prerequisites:

* This how-to uses the results of [Get Started with the Web Extensibility API](/apidocs-mxsdk/apidocs/web-extensibility-api-11/getting-started/). Complete that how-to before starting this one.
* Be familiar with opening [tabs](/apidocs-mxsdk/apidocs/web-extensibility-api-11/tab-api/), [panes](/apidocs-mxsdk/apidocs/web-extensibility-api-11/dockable-pane-api/), and [dialogs](/apidocs-mxsdk/apidocs/web-extensibility-api-11/dialog-api/).

## UISpec Properties

`UISpec` is the second parameter of `studioPro.ui.tabs.open`, `studioPro.ui.panes.register`, and `studioPro.ui.dialogs.showModal`. It has the following properties:

* `componentName` – The name of the extension prefixed with `extension/`. For example, `extension/myextension`.
* `uiEntrypoint` – The name mapped from the `manifest.json` file.
* `componentInput` (optional) – An object with the data to pass to your web content. This property is available in Studio Pro 11.18 and above. For more information, see [Passing Data with `componentInput`](#component-input).
* `queryParams` (optional) – A key-value pair object with string values for passing data to your web content. 

{{% alert type="info" %}}
The `queryParams` property will be deprecated in an upcoming release. Use `componentInput` instead. For more information, see the [Replacing `queryParams`](#replacing-queryparams) section below.
{{% /alert %}}

## Passing Data with `componentInput` {#component-input}

{{% alert color="warning" %}}
The `componentInput` property is only available in Studio Pro 11.18 and above. An extension that uses it does not work in earlier versions. If your extension must support earlier versions, use `queryParams`, as described in [Replacing `queryParams`](#replacing-queryparams).
{{% /alert %}}

Set `componentInput` to a plain object, and Studio Pro hands that object to the web content when it loads. The object can contain nested objects, arrays, numbers, and booleans.

The following example shows how to use it in the `customers` tab, pane, and dialog of an extension that manages a customer list. The examples use the following `Customer` type, which contains nested objects and numbers, so it cannot be passed with `queryParams` without serializing it. The type is defined with [zod](https://zod.dev), so the same schema can validate the data in the web content:

```typescript
import { z } from "zod";

export const addressSchema = z.object({
    street: z.string(),
    houseNumber: z.number(),
    city: z.string(),
    postalCode: z.string(),
    country: z.string(),
    coordinates: z.object({ latitude: z.number(), longitude: z.number() })
});

export const customerSchema = z.object({ id: z.number(), name: z.string(), age: z.number(), address: addressSchema });

export type Address = z.infer<typeof addressSchema>;
export type Customer = z.infer<typeof customerSchema>;
```

### Passing Data to a Tab or Pane

In the main entry point (`src/main/index.ts`), set `componentInput` when you open the tab:

```typescript
await studioPro.ui.tabs.open(
    { title: "Customers" },
    {
        componentName: "extension/myextension",
        uiEntrypoint: "customers",
        componentInput: { customers }
    }
);
```

Registering a pane works the same way:

```typescript
const paneHandle = await studioPro.ui.panes.register(
    { title: "Customers", initialPosition: "right" },
    { componentName: "extension/myextension", uiEntrypoint: "customers", componentInput: { customers } }
);
```

In the entry point of your web content, `componentInput` is the second parameter of the `loaded` method:

```typescript
import { IComponent } from "@mendix/extensions-api";
import { z } from "zod";

import { customerSchema } from "./customer";

const inputSchema = z.object({ customers: z.array(customerSchema) });

export const component: IComponent = {
    async loaded(componentContext, componentInput) {
        const { customers } = inputSchema.parse(componentInput);

        // Render your UI with the customers
    }
};
```

{{% alert color="info" %}}
`componentInput` has the type `Readonly<Record<string, unknown>>`. Validate the data before you use it, for example, with a schema library such as [zod](https://zod.dev).
{{% /alert %}}

### Passing Data to a Dialog

Passing data to a dialog works the same way. When you open a dialog with `showModal`, Studio Pro also adds a `dialogId` property to the input. Use it to close the dialog and return a result from within the dialog.

In the main entry point, pass the customer to edit:

```typescript
const result = await studioPro.ui.dialogs.showModal(
    { title: `Edit ${customer.name}`, contentSize: { width: 440, height: 480 } },
    { componentName: "extension/myextension", uiEntrypoint: "editCustomer", componentInput: customer }
);

// The result is null if the dialog was cancelled.
if (result !== null) {
    // Save the updated customer
}
```

In the entry point of the dialog, separate the `dialogId` from the customer data. The following example renders a form with a name field. **Submit** closes the dialog and returns the updated customer, and **Cancel** closes it without a result:

```tsx
import { getStudioProApi, IComponent, StudioProApi } from "@mendix/extensions-api";
import { FormEvent, useState } from "react";
import { createRoot } from "react-dom/client";
import { z } from "zod";

import { Customer, customerSchema } from "./customer";

// The customer properties are the input properties, plus the dialogId that Studio Pro adds
const inputSchema = customerSchema.extend({ dialogId: z.string() });

function EditCustomerForm({ customer, dialogId, studioPro }: { customer: Customer; dialogId: string; studioPro: StudioProApi }) {
    const [name, setName] = useState(customer.name);

    const submit = (e: FormEvent) => {
        e.preventDefault();
        studioPro.ui.dialogs.closeWithResult(dialogId, { ...customer, name });
    };

    return (
        <form onSubmit={submit}>
            <label>
                Name: <input value={name} required onChange={e => setName(e.target.value)} />
            </label>
            <button type="button" onClick={() => studioPro.ui.dialogs.close(dialogId)}>
                Cancel
            </button>
            <button type="submit">Submit</button>
        </form>
    );
}

export const component: IComponent = {
    async loaded(componentContext, componentInput) {
        const { dialogId, ...customer } = inputSchema.parse(componentInput);

        createRoot(document.getElementById("root")!).render(
            <EditCustomerForm customer={customer} dialogId={dialogId} studioPro={getStudioProApi(componentContext)} />
        );
    }
};
```

## Passing Data with `queryParams` {#query-params}

{{% alert color="warning" %}}
The `queryParams` property will be deprecated in an upcoming release. At this time, it works in all Studio Pro versions, but use `componentInput` in new extensions if you do not need to support Studio Pro 11.17 and below. For more information, see [Replacing `queryParams`](#replacing-queryparams).
{{% /alert %}}

`queryParams` accepts an object with string values. It works for tabs, panes, and dialogs.

In the main entry point, set `queryParams` when you open a tab:

```typescript
await studioPro.ui.tabs.open(
    { title: "Rename Document" },
    {
        componentName: "extension/myextension",
        uiEntrypoint: "renameDocument",
        queryParams: { documentName: "Customer_Overview" }
    }
);
```

Registering a pane and showing a dialog work the same way:

```typescript
const paneHandle = await studioPro.ui.panes.register(
    { title: "Rename Document", initialPosition: "right" },
    { componentName: "extension/myextension", uiEntrypoint: "renameDocument", queryParams: { documentName: "Customer_Overview" } }
);

const result = await studioPro.ui.dialogs.showModal(
    { title: "Rename Document" },
    { componentName: "extension/myextension", uiEntrypoint: "renameDocument", queryParams: { documentName: "Customer_Overview" } }
);
```

In the entry point of your web content, you can read the values in two ways.

The first way is to read them from the URL with `params.get`:

```typescript
export const component: IComponent = {
    async loaded(componentContext) {
        const params = new URLSearchParams(location.search);
        const documentName = params.get("documentName")!;

        // Render a form that is prefilled with documentName
    }
};
```

The second way is to read them as properties of the `componentInput` parameter of the `loaded` method:

```typescript
export const component: IComponent = {
    async loaded(componentContext, componentInput) {
        const documentName = componentInput.documentName as string;

        // Render a form that is prefilled with documentName
    }
};
```

In a dialog, `dialogId` is also available in both ways. Use it to close the dialog and return a result. The following example closes the dialog with the new name of the document:

```typescript
export const component: IComponent = {
    async loaded(componentContext, componentInput) {
        const dialogId = componentInput.dialogId as string; // or params.get("dialogId")!
        const documentName = componentInput.documentName as string;
        const studioPro = getStudioProApi(componentContext);

        // Render a form that is prefilled with documentName. When the user submits it:
        studioPro.ui.dialogs.closeWithResult(dialogId, newName);
    }
};
```

## Replacing `queryParams` {#replacing-queryparams}

{{% alert color="warning" %}}
The `queryParams` property of `UISpec` will be deprecated in an upcoming release. Use `componentInput` instead, which is available from Studio Pro 11.18.
{{% /alert %}}

Before `componentInput` existed, extensions used `queryParams` to pass data to web content. It only supported a flat object of string values, which were sent to the web content as part of its URL. This had the following drawbacks:

* To pass anything other than a string, such as a nested object, you had to serialize it yourself with `JSON.stringify` and parse it again in the web content.
* Because the data was part of the URL, its length was limited.

`componentInput` removes both problems. It accepts structured data, so you do not need to serialize or parse anything, and the data is not sent through the URL, so there is no length limit.

To migrate, move the data from `queryParams` to `componentInput`, and remove the `JSON.stringify` and `JSON.parse` calls. 

{{% alert type="info" %}}
Migrate your data only when your extension no longer needs to support Studio Pro 11.17 and below, because `componentInput` is only available in Studio Pro 11.18 and above.
{{% /alert %}}

The following example shows the `UISpec` in the main entry point that opens the edit dialog:

```typescript
// Studio Pro 11.17 and below
{ componentName: "extension/myextension", uiEntrypoint: "editCustomer", queryParams: { customer: JSON.stringify(customer) } }

// Studio Pro 11.18 and above
{ componentName: "extension/myextension", uiEntrypoint: "editCustomer", componentInput: customer }
```

The following example shows how the entry point of the dialog reads the customer:

```typescript
// Studio Pro 11.17 and below
async loaded(componentContext, componentInput) {
    const customer = customerSchema.parse(JSON.parse(componentInput.customer as string));
    ...
}

// Studio Pro 11.18 and above
async loaded(componentContext, componentInput) {
    const customer = customerSchema.parse(componentInput);
    ...
}
```
