## Abstract

This specification defines the requirements for user accounts in the [Creator]() application.

## Status of this document
- [x] **DRAFT**
- [x] **In Progress**

This document is currently a draft and in progress, it is not considered a final guideline.

## Background

Anonymous users can create projects in the Creator application. In order to facilitate the ability to save data and application configurations to allow for personalization of such items as shortcuts, application theme, and so on, there is a need for users to be able to create accounts. This would also facilitate the ability to add teams or other collaborative groupings and share stored assets.

## Definition

### Account Details

Required details associated with the account should include:
- First name
- Last name
- Username
- Password

Optional details:
- Image
  - An image can be uploaded to use as an avatar for the account, if one is not provided a randomly generated color and the users initials will be used

#### First name & Last name
The first name and last name are required but do not have to be verified.

#### Username
The username will be used as an identifier, before a username can be created there should be a service to verify that it is unique.

#### Password
The password associated with the user should conform to some password requirement standards such as using at least one special character, number and upper and lower case strings and have a minimum character length.

### Creating an account
If a user is not logged in, a button or link should be provided for account creation. This should take them to an interface that allows them to enter their account details and should also send a verification email to complete the creation process.

### Editing an account
The user should be able to update their account details at any time. This should be provided as a profile page which should be accessible as a button or link to be pressed in the tool bar of the application.

### Deleting an account

If a user wishes to delete an account this should be available on their profile page.

### Logging in

A log in button or link should be made available in the tool bar.

### Logging out

If the user is logged in a log out button or link should be made available in the tool bar.

### Single sign on

If the user belongs to the Microsoft organization, make [single sign on](https://docs.microsoft.com/en-us/azure/active-directory/manage-apps/what-is-single-sign-on) available.