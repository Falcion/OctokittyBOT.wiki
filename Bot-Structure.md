## Introduction

Below is the internal structure and work of the bot from the inside.

In addition, some processes or departments of the bot, such as command modules, are not described in this block. in their inventory are not needed.

### Core

The bot core is responsible for several primary tasks, including initializing the application, reading commands and messages.

* **Application initialization**

The core launches all secondary methods, starts loading the configuration, or stops the application if it is missing, calls and disables the debugger if necessary, connects the logger to the system. The kernel also runs Discord API support.

* **Reading commands and messages**

When connecting the Discord API, calling all the primary methods and classes, the kernel starts reading all messages, checking them for a prefix, and checking the command result ahead of schedule.

### Debugger

The debugger checks tokens from the API at the time of the correct format, their presence, and so on. It can be disabled in the bot config.

### Configurator

The configurator is engaged in setting up and reading the bot config, it is on a par with the bot core in importance.

* **Create config file**

If the configuration file is not present in the bot folder, the configurator will create it, fill it in the required format and send a signal to close the application to the kernel.

* **Read config**

The configurator reads data from a file, transforms it into the required form of variables, and allows other departments of the bot to receive it using getters and setters.

### Logger

Logger has been introducing bot auditing in its full scope, replacing even the classic Discord API. It supports three classic output formats: error (red), warning (yellow), inform (dark gray).