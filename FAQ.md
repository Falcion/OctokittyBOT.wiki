## FAQ

### 1. Where can I download the bot, or its source code?

Instructions for installing the source code, or a compiled application for launching the bot, are located on the main page of the repository. You can follow the link to see: [bot installation instructions](https://github.com/Falcion/Stratum#installing-stratum).

### 2. Why is this bot needed at all?
Initially, this bot was created as an experiment of interacting with the GitHub API and was used for one purpose: tracking updates on a single repository. I decided to take the idea of ​​interacting with the GitHub API through Discord to a new level, because I noticed that some developers on separate servers are forced to dig into repositories, look for links and do other nonsense and distract from communication, rather than just write a command so that another person can see immediately Git (or its objects).

### 3. The bot doesn't support all GitHub functionality, why?
The bot's capabilities are limited by several APIs at once, such as: GitHub API and Discord API, including limitations of the Discord.net and Octokit.net libraries (for example, insufficient support for languages ​​and file types, in contrast to the real situation, or a limitation of 25 fields). Also, some functionality can simply "kill" the user's RAM, override the chat, or is simply an inconvenient function for using the bot.