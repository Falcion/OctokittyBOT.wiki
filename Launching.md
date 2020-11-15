**Below is an instruction for the first launch of the bot, when there is no config file in the folder.**

This instruction works on the example of restarting when the configuration file has been deleted.

### Setup

1. First launch without config file.

    When you start it for the first time without a config file, the bot automatically creates a file and informs you about it in the console. The file will be created in the same directory as the bot application itself with the name `.cfg`.

2. Setting config.

    When the configuration file has been successfully created, when you open it, you see 4: a token for authorization in the Discord API called `AUTH_TOKEN`, a token for authorization in the GitHub API called `GIT_TOKEN`, a bot command prefix under the `BOT_PREFIX` parameter, and a debugger activity parameter called `DEBUG` to which the comments are attached.

    When filling in the parameters, please keep their original appearance, such as quotes or spaces with colons, and do not include prohibited characters in tokens, such as `\` or `$`.

    The command prefix is free format.

3. Relaunching.

    On restart, if you entered the correct arguments, the bot will start successfully and start its work. Depending on the debugger setting, the tokens you enter will undergo additional validation to ensure they are formatted correctly.
    