Stagnum bases its work entirely on commands that require input. For more detailed information about each group of commands, you can follow the links in the names of the commands themselves.

### Using Commands

Stagnum accepts commands both in private messages and on any server where he is and in any channel to which he has access. The bot responds to messages only if there is a command prefix, which the bot host can change in the config file.

### Commands Groups

Commands are divided into 4 types: 3 user-defined types, which are used on a permanent basis, and 1 system type, which is indicated only in this documentation, and an ordinary user does not know about it, although he can use it.

**Information Commands**

Information commands do not differ in heavy data entry or format. These commands perform the functionality of information requests, which is why they are the simplest ones inside the bot. They look for information about such API objects as: repository, service user, commit, etc.

**Array commands**

Array commands differ from informational commands only in that the former return an array of objects with the shortest information about each. This group of commands supports the page system in displaying large arrays of API objects due to restrictions imposed by the Discord API.

**Search commands**

Search commands support a filter system, which makes them difficult to use. They include some of the array commands due to the fact that some of them use filters to highlight API objects. These commands also support a paging system, for the same reason as array commands.

**Postfix** `\-exe`

This postfix is ​​available with a special prefix, they output a random example of using the command specified in the text. There is no separate documentation for this kind of commands, but they support examples for all commands, except for itself. To use it, just use the command with a special command prefix and then specify the postfix as a separate argument. Required prefix for use: `*[] `.