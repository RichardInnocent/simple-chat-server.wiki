
# Chat Client
## Overview
This client is a simple terminal-based client design for use with the Simple Chat Server.

## Running the Client
The client can be run on the command line as follows:
```java ChatClient```

It can also take several command line arguments. These are described in the table below.
| Parameter | Description | Required |
| --------- | ----------- | -------- |
| `cca`     | Chat client address - the hostname of the *server* that the client should try to connect to. | No. If unspecified, this will be localhost. |
| `ccp`     | Chat client port - the port of the *server* that the client should try to connect to. | No. If unspecified, this will be 14001. |

For example, to connect the client to a server located at 192.168.1.14:8080, the client would be started as follows:
```java ChatClient -cca 192.168.1.14 -ccp 8080```

## Interacting with the Client
The client will prompt for a username at start-up. If the username is deemed unacceptable by
the server, the user will be asked to enter a different username. Once this has been specified,
the user can begin to send messages to other users in the group. By default, messages will be
sent to all participants, although this can be modified through the use of the @ character. If
placed at the start of the input, the @ character can be followed by one or more users (separated by commas) to send the message privately. For an example, consider the examples shown in the table below.
| Input             | Message      | Recipients             |
| ----------------- | ------------ | ---------------------- |
| Hello world!      | Hello world! | All users in the group |
| @Ben Hello!       | Hello!       | Ben                    |
| @Ben,Alice Hello! | Hello!       | Ben, Alice             |

The user can enter text and receive messages at the same time.

Assuming that the terminal this is used on is ANSI-compatible, the client uses colours to
help users to quickly identify the senders of messages. These colours aren't meant to be unique, but can help to distinguish users nonetheless. A complete list of the colours used by this client implementation can be found in `Colour.java`.

## Closing the Client
The client can be closed by pressing Ctrl + C.