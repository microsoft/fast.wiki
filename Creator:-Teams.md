## Abstract

This specification defines the model for teams on the [Creator](https://github.com/microsoft/fast-dna/wiki/Creator) application.

## Owners
@janechu

## Status of this document
- [x] **Draft**
- [x] **In Progress**

## Background

User accounts will need to be grouped into Teams, this will allow a Team to have ownership over projects and assets.

## Definition

### Creating a team

A team can be created by any logged in [user](https://github.com/microsoft/fast-dna/wiki/Creator:-User-Accounts). They will automatically become the first member (admin).

### Team administrators

A team administrator can invite/add/remove members. This can be done either by adding a username or inviting a member through email, the invitation email should surface a link to create an account, with route parameters identifying that after account creation has been completed the user then can accept the team invitation.