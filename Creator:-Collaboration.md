## Abstract

This specification defines the model for user collaboration on the [Creator](https://github.com/microsoft/fast-dna/wiki/Creator) application.

## Status of this document
- [x] **DRAFT**
- [x] **In Progress**

## Background

If a user is logged in to an [account](https://github.com/microsoft/fast-dna/wiki/Creator:-User-Accounts) they should be able to collaborate with other users on a project. This should work in a similar manner as other web applications to allow for multiple users to access and contribute assets and data to a project at the same time. This collaboration should be able to scope within teams and larger organizations.

## Definition

Data that can be stored on a server falls into the following structures:
- [User Accounts](https://github.com/microsoft/fast-dna/wiki/Creator:-User-Accounts)
- [Projects](https://github.com/microsoft/fast-dna/wiki/Creator:-Projects)
- [Teams](https://github.com/microsoft/fast-dna/wiki/Creator:-Teams)
- [Organizations](https://github.com/microsoft/fast-dna/wiki/Creator:-Organizations)

### Sharing a project

A project can be shared via an email address which can be to an existing or non-existing profile. It can also be shared via a public link.

### Storing the version history

When changes are occurring, there should be a cadence of 5-15 minutes where the current state of the project is saved to the server.

### Moving projects

Projects can exist either tied to a user account or a team account. If a project is on a user account it should be able to move that project to a team account. This should still preserve any original history associated with that project.


