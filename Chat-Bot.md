# Chat Bot
## Overview
The Simple Chat Bot is a bot client designed for use with the Simple Chat Server.

## Running the Bot
The bot can be run on the command line as follows:
```java ChatBot [args]```
It takes several command lines arguments. These are described in the table below.

| Parameter | Description | Required? |
| --------- |-------------|-----------|
| `f`       | The path to the responses file (explained in the "Response File" section). | Yes. The path must lead to a valid file. |
| `n`       | Name - the username of the bot. This must be unique on the chat group that the bot connects to, and the bot will automatically close if the name is not deemed appropriate by the server. | No. If unspecified, this will be chatbot. |
| `cca`     | Chat client address - the hostname of the *server* that the client should try to connect to. | No. If unspecified, this will be localhost. |
| `ccp`     | Chat client port - the port of the *server* that the client should try to connect to. | No. If unspecified, this will be 14001. |

For example, to connect the client to a server located at 192.168.1.14:8080, connecting with the
name "TestBot" and using a response file location at conf/scripts/twitch-style.csv, the bot
would be started as follows:
```java ChatBot -cca 192.168.1.14 -ccp 8080 -n TestBot -f conf/scripts/twitch-style.csv```

## Interacting with the Bot
Once the bot has successfully connected to a chat group, it will respond reactively to user
input.

### Responses File
A responses file must be provided to instruct the bot on when and how to respond to input
from other users in the chat group. A valid response file is a headerless CSV file consisting
of two columns: input and output. The input column defines the user input that is expected. To
trigger the bot to respond, the input must be an exact (i.e. case-sensitive) match. In turn, the
bot will respond with whatever is defined in the output column.

#### Response Variables
The response file is not limited strictly to pure text. Sometimes, an appropriate response
may change over time, or change according to which user is prompting the response. These
variables can be included in the response file, surrounded by percentage symbols. The variables
that the system currently supports are described below.

| Variable name | Description                                               |
| ------------- | --------------------------------------------------------- |
| `username`    | The username of the user that triggered the response.     |
| `currentTime` | The current time on the machine where the bot is running. |