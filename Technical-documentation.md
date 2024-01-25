## Introduction

The goal of this section is to explain the deep and technical parts of this project.
It structure can be a bit complex or confusing so the more comprehensive this documentation is, the better.

The project is currently under development so it should be updated with every new version. We'll try to make sure nothing is outdated but please let us know it you find a suspicious part.
Also, if you think about a better version of this architecture, please let us know in a new issue. We have put a lot of thoughts into this project but surely it can be improved.

## Architecture

This bot is written with the awesome [Discord.py](https://discordpy.readthedocs.io/en/stable/) library. It should be run with the bot.py file.
It contains a lot of extensions, modules and helpers.

### Extensions

[Extensions](https://discordpy.readthedocs.io/en/stable/ext/commands/extensions.html) are files that brings new functionnalities to the core bot. They can also implement new commands (to trigger the bot with discord chat) or triggered events (eg : when someone enter the server).
They inherit from the [Cog class](https://discordpy.readthedocs.io/en/stable/ext/commands/extensions.html).
The extensions represents all of the core functionnnalities of this bot so most of them will have their own page describing their structure and process.

### Modules

Modules are files that contains functions about a topic that can be invoked without being instanciated. You should just pass some parameters and let them handle the work. They are mostly self explanatory.

### Helpers

Helpers are modules that are supposed to be called only once (at the initialisation or when resuming a run).