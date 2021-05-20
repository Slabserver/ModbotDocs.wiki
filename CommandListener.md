CommandListener is an extension (i.e. subclass) of [ExtendedListener](ExtendedListener) with support for commands. All modules with commands extend CommandListener and benefit from the same improvements made by ExtendedListener.

## Command
Command is a nested class in CommandListener. There are 3 types of commands corresponding to their default permission level: Generic, Admin, and Owner. Additionally, commands may be restricted to guilds (i.e. servers), if necessary. Each CommandListener may create new commands using its constructor or using one of the following methods:

### newCommand
Creates a new Generic command. By default, all users can run this command, even in DMs.

### newAdminCommand
Creates a new Admin command. By default, only members of permission groups with Admin privileges can run this command, even in DMs.

### newGuildAdminCommand
Same as `newAdminCommand`, but restricted to guilds.

### newOwnerCommand
Creates a new Owner command. By default, only members of permission groups with Owner privileges can run this command, even in DMs.

Each method takes two arguments: a one-word name preceded by a prefix and a Consumer written in lambda form pointing to the method to run. E.g. `this.newCommand("!help", event -> help(event));`

## CommandEvent
Every time a message is received, the CommandListener will evaluate if the first word matches one of its commands. If this is the case, it will check if the only argument is "help", in which case, it will provide help information. Otherwise, it will check if the user lacks permission to run this command or if the command is guild-only but sent in DMs, in which case, the appropriate error message will be relayed. 

If all requirements to run the command are met, the corresponding MessageReceivedEvent will be wrapped into a new CommandEvent and passed to the Consumer. The CommandEvent is a wrapper object for the Command object and the MessageReceivedEvent.

## CommandException
Exceptions thrown while running Commands are caught by the CommandListener. For most exception types, the exception is relayed to the user, and the error message either pings all bot owners (if in a guild) or instructs the user to contact one of the bot owners (if in DMs). The exception is rethrown and further handled by ExtendedListener to inform the owners of the error.

CommandExceptions are thrown as intentional error messages for the user, and so are handled differently. Instead, the accompanying message is sent in response to the user, and the owners are not notified of the exception. CommandExceptions are most useful in common utility methods used by multiple commands, such as parsing time or finding a user, role, or channel.

Currently, all exception classes in Modbot extend CommandException.