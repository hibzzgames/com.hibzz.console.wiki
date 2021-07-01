### Version 0.2

- Added support for Unity's new Input System package
- Added option to color messages in the console log
- Added support for console admin access
  - /admin <password> - Gives admin access
  - /admin revoke - Revokes the admin access
- Added a button that can automatically scan and populate the console with `ConsoleCommands`
- Users can mark a `ConsoleCommand` to be ignored from automatic scan
- Added default command words for existing commands
- Pressing the control key and clicking an HTTPS URL opens the link in the default browser

### Version 0.1

- Core functionality + API to create custom commands
- Custom Attribute to display tooltip in the inspector
- /version - Prints the version of the game
- /clear - Clears the in-game console logs
- /console.help - prints unity.console git URL
