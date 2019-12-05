# Migration to Tooling Version 2

There are a few breaking changes between version 1 and version 2, detailed in this migration document which will show the changes that will be necessary for any upgrades.

- [Messaging system](#migrate-to-the-messaging-system)
- [BareForm](#migrate-the-implementation-of-the-bareform)

## Status of this document

- [x] **Draft**
- [x] **In Progress**

## Migrate to the messaging system

The messaging system which is introduced in v2 of the `@microsoft/fast-tooling-react` package is one of the breaking changes. This change necessitates the addition of a prop on the following components which will accept the `messagingSystem`.

Components:
- Form
- BareForm
- Navigation
- Viewer
- ViewerContent

The messaging system will need to be initialized as a WebWorker, an example can be found of the `Form` using this new implementation [here](https://github.com/microsoft/fast-dna/wiki/Tooling:-Messaging-system#messaging-system-initialization).

## Migrate the implementation of the `BareForm`

Version 2 of the tooling bumps the major version of the drag and drop dependency, `react-dnd` from v7 to v9. This requires the user to adopt the updated provider instead of the higher order component (HOC) that was in v7.

The `BareForm`, which is the context-less version of the `Form` export will now need to be implemented in the following way:

```tsx
import HTML5Backend from "react-dnd-html5-backend";
import { DndProvider } from "react-dnd";

// Implementation
<DndProvider backend={HTML5Backend}>
    <BareForm {...bareFormProps} />
</DndProvider>
```
