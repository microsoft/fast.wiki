# Abstract

The `Navigation` and `Form` components in `@microsoft/fast-tooling-react` are currently using the same data blob which a JSON schema can validate against. Unfortunately individual pieces of data are difficult to track while in this data blob, thus making it difficult to sync the two components and provide reliable functionality in the `Navigation` as it must re-interpret after every update to the data.

Decisions on updating data should be extrapolated to another utility. This will also aid in the syncing of all potential components that wish to interact with the system and should open the door to other contributions from the community.

This will also be beneficial when a keystroke system is implemented for such data manipulation actions as "duplicate", "copy", "paste", etc.

## Status of this document

- [x] **Draft**
- [x] **In Progress**

## Introduction

This document outlines the implementation of the upcoming `@microsoft/fast-tooling-react` messaging system. This is the core logic behind how the tooling ecosystem of components communicates with each other.

- [Introduction](#introduction)
- [Abstract](#abstract)
- [Messaging system](#messaging-system)
- [Messaging system initialization](#messaging-system-initialization)
- [Component registration lifecycle](#component-registration-lifecycle)
- [Component deregistration lifecycle](#component-deregistration-lifecycle)
- [Types of message](#types-of-message)
    - [Register a component](#register-a-component)
    - [Deregister a component](#deregister-a-component)
    - [Update data](#update-data)
    - [Move data](#move-data)
    - [Duplicate data](#duplicate-data)
- [Messaging system data storage](#messaging-system-data-storage)
    - [Data](#data)
    - [Dictionary](#dictionary)

## Messaging system

The messaging utility will use `onMessage` and `postMessage` as it will need to initialized as a WebWorker. This should allow for more performance during data manipulation operations.

Once initialized, this instance will listen for components to register to it.

## Messaging system initialization

Initializing:
```tsx
// main.tsx
let fastMessageSystemWebWorker: Worker | void = undefined;

if (window.Worker) {
    fastMessageSystemWebWorker = new Worker("message-system-web-worker.js");
}

// insert the messaging system to components

<Form
    messagingSystem={fastMessageSystemWebWorker}
    // ...other properties
/>
```

Implementation (DRAFT):
```js
// message-system-web-worker.js
const registeredComponents = {};

onmessage = function(e) {
    // logic containing postMessage calls,
    // see https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers
    switch (e.data.type) {
        case "component":
            switch (e.data.action) {
                case "register":
                    registeredComponents[e.data.id] = {
                        self: e.data.id
                    };

                    postMessage({
                        type: "component",
                        action: "registered",
                        id: e.data.id
                    });
                break;
                case "deregister":
                    delete registeredComponents[e.data.id];

                    postMessage({
                        type: "component",
                        action: "deregistered",
                        id: e.data.id
                    });
                break;
            }
        case "data":
            // data manipulation actions
    }
}
```

## Component registration lifecycle

A component adding itself to the ecosystem will need to register to the messaging system. It should go through the following:

1. A component is mounted, it sends a registration message to the messaging system
2. The messaging system registers the component and sends back an acknowledgement to the component that it has been registered, and gives it a unique identifier

## Component de-registration lifecycle

1. The component is unmounted, it sends a de-registration message to the messaging system
2. The messaging system deregisters the component and sends back an acknowledgement to the component that it has been deregistered, with the unique identifier that it had been registered with

## Types of message
---

Messages to the messaging system should be specific in the `type` of message and the specific `action` the message should indicate is to be performed. The `type` of message can be a `component` or `data` message, each of these types have their own unique actions. Here are a set of samples of initial types and actions which will be part of the messaging system.

### Components

Components can subscribe to changes in data with an included subset of actions otherwise all updates of that type are included.

#### Register a component

Registering a component allows the component to receive messages from the messaging utility.

Example:
```typescript
{
    type: "component",
    action: "register",
    subscribe: [
        {
            type: "data", // subscribe to data updates
            actions: ["duplicate", "update"] // if actions are specified, only postMessage for these actions
        }
    ],
    id: uniqueId()
}
```

#### De-register a component

Deregistering a component removes the component from receiving messages from the messaging utility.

Example:
```typescript
{
    type: "component",
    action: "de-register",
    id: myId
}
```

### Data

#### Update data

Example:
```typescript
// postMessage
{
    type: "data",
    action: "update",
    dataLocation: "foo",
    value: "bar"
}

// data after action
{
    foo: "bar"
}
```

#### Move data

Example:
```typescript
// postMessage
{
    type: "data",
    action: "move",
    sourceDataLocation: "foo",
    targetDataLocation: "bar"
}

// data after action
{
    bar: "hello world"
}
```

#### Duplicate data

Example:
```typescript
// postMessage
{
    type: "data",
    action: "duplicate",
    sourceDataLocation: "foo[0]"
}

// data after action
{
    foo: [
        "bar",
        "bar"
    ]
}
```

## Messaging system data storage

The messaging system will store data and perform actions on it. If a component has subscribed to actions/types it will receive a postMessage when the action is completed.

Data comes in two formats, the "[data](#data)" which is in the form which can be interpreted by a JSON schema, and the "[dictionary](#dictionary)" which is a flat object with keys, intended to be used as a faster and more accurate method of data manipulation.

### Data

Uses:
- Interpretation by the `Form` for JSON schema validation
- Generates components via the `ViewerContent`

Example from a button component:

Data:
```javascript
{
    text: "Click me!",
    backgroundColor: "blue",
    icons: [
        "chevron"
    ]
}
```

JSON Schema:
```json
{
    "id": "button",
    "type": "object",
    "properties": {
        "text": {
            "type": "string"
        },
        "backgroundColor": {
            "type": "string",
            "enum": [
                "blue",
                "green"
            ]
        },
        "icons": {
            "type": "array",
            "items": {
                "type": "string",
                "enum": [
                    "chevron",
                    "checkmark"
                ]
            }
        }
    }
}
```

### Dictionary
This is the proposed structure, providing a flat mapping of data to use for tracking.

Uses:
- Passed to the `Navigation` to provide structure
- Passed to the `Form` to be reconstructed for JSON schema validation
- Stored in a higher state to be kept in sync between the two components

Example from a button component:
```javascript
{
    id1: {
        self: "id1",
        parent: null,
        relativeDataLocation: "",
        schemaLocation: "",
        label: "Root location",
        data: {
            text: "Click me!",
            backgroundColor: "blue",
            icons: [
                "chevron"
            ]
        },
        items: ["id2", "id3"]
    },
    id2: {
        self: "id2",
        parent: "id1",
        relativeDataLocation: "text",
        schemaLocation: "properties.text",
        label: "Text",
        data: "Click me!",
        items: []
    },
    id3: {
        self: "id3",
        parent: "id1",
        relativeDataLocation: "backgroundColor",
        schemaLocation: "properties.backgroundColor",
        label: "Background color",
        data: "blue",
        items: []
    },
    id4: {
        self: "id4",
        parent: "id1",
        relativeDataLocation: "icons",
        schemaLocation: "properties.icons",
        label: "Icons",
        data: [
            "chevron"
        ],
        items: [
            "id5"
        ]
    },
    id5: {
        self: "id5",
        parent: "id4",
        relativeDataLocation: "icons[0]",
        schemaLocation: "properties.icons.items",
        label: "Icon",
        text: "chevron",
        items: []
    }
}
```