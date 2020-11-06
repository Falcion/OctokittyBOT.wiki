## Welcome to the Stratum wiki!

This project is a Discord bot that accepts special commands and makes requests to the GitHub API of some types, such as information and search. It implies knowledge of the base of Git itself for an easier understanding of the work of the bot itself, because some commands have an extremely large syntax.

The bot's work is divided into several stages: processing a message and receiving command arguments **(1)**, processing them in the case of advanced syntax **(2)**, initializing a request and returning data or an array of the same data **(3)**.

## Processing

### (1). Processing the message.

Bots belonging to the standard libraries based on the Discord API receive and scan each message in the guild, and then process it accordingly for the necessary conditions (such as: prefix, forbidden words, or the like).
It (the bot) receives the message and analyzes it at the time of the command, and if it exists in the bot's registry, then it then checks the arguments of the command itself, where the library itself is already involved in the division (in this case, the division into arguments is performed by Discord.net itself). Further, when the necessary conditions are met, it simply executes the block of code inside the corresponding method attached to the command.

### (2). Argument handling for advanced syntax.

The simplest commands do not require special requirements for the arguments, some of them have only a slight difficulty in understanding what exactly needs to be specified, but the documentation provides a detailed description of each argument, so you shouldn't have any problems.

The main difficulty of introducing advanced syntax arguments is that the user must adhere to a specific input format for each of the arguments: each advanced query parameter is initially equivalent to a variable constructor or a null value, therefore, when entering an empty command, the query will still be initialized, but its result either will cause an error, or it will return nothing. This means that the user is not required to enter every syntax argument, this is the difference between simple and advanced commands.

In the code, the advanced syntax is represented by a string supporting an empty value, then, during the execution of the code, this string is split into an array of other strings, processing each element in parallel, inserting the missing space at the beginning and converting each character to lower case. Further, a special loop receives "raw" strings, processes them by the argument tag, passes them through the handler depending on the argument and returns the required command parameter. You can read about the advanced syntax in the dedicated page.

### (3). Initializing a request and returning data or an array of the same data.

During the final processing of the input data and when they have all successfully passed all the necessary checks: the bot creates the necessary request, either informational or search. When creating a request, it takes all the arguments from the method, no matter if they have the values ​​of the standard constructor or are assigned by the user, Octokit.net allows you to skip such properties using special variable values.

## Contributing to Stratum

To contribute to Stratum, follow these steps:

	1. Fork this repository.
	2. Create a branch: `git checkout -b main`.
	3. Make your changes and commit them: `git commit -m '<message>'`
	4. Push to the original branch: `git push origin Stratum`
	5. Create the pull request.

## Navigation on Wiki