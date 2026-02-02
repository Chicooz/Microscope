# Main Module Documentation

## Overview
The main module of the Microscope application is responsible for initializing the client-side application and setting up the necessary configurations and templates.

## Files and Responsibilities

### client/main.js
This file serves as the entry point for the client-side application. It is responsible for bootstrapping the application and ensuring all necessary components are loaded.

### client/helpers/config.js
This file configures the user accounts UI, specifically setting the signup fields to 'USERNAME_ONLY'.

### client/templates/application/layout.html
Defines the main layout template for the application, including the header, error messages, and the main content area.

### client/templates/application/layout.js
Handles the rendering of the layout template, including animations for inserting and removing elements from the DOM.

## Key Concepts

- **Routing**: Managed by the Iron Router package, allowing for dynamic content loading and URL management.
- **User Accounts**: Configured to use usernames only for signup, leveraging the accounts-password and ian:accounts-ui-bootstrap-3 packages.
- **Error Handling**: Implemented via a local (client-only) Mongo collection to display error messages to users.

## Getting Started
To start developing with the main module, ensure you have Meteor installed and run the application using the `meteor` command. This will start the server and allow you to view the application in your browser.

## Additional Resources
- [Meteor Documentation](https://docs.meteor.com/)
- [Iron Router Documentation](https://github.com/iron-meteor/iron-router)
- [Accounts UI Documentation](https://github.com/ianmartorell/meteor-accounts-ui-bootstrap-3)
