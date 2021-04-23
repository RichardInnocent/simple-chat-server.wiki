
# Chat Server
## Overview
The Chat Server is a server that users can connect to so that they can chat with their friends or
colleagues.

## Running the Server
The chat server can be run on the command line as follows:
```java ChatServer```

It can also take several command line arguments. These are described in the table below.
| Parameter | Description | Required? |
| --------- | ----------- | --------- |
| `csp` | The port that the server should try to listen for connections on. | No. If unspecified, this will be 14001. |

For example, to start the server on port 14002, the server would be started as follows:
```java ChatServer -csp 14002```

## Data Transfer Protocol
All data sent to the server (referred to in future as "chat requests") from clients is
expected to be in XML format, in the form of one of the following request types:
- `ConnectionRequest` (see `ConnectionRequest.java`)
- `ChatEntryRequest` (see `ChatEntryRequest.java`)

The server will also send data to the clients (herein referred to as notifications) in XML
format, matching in one of the following types:
- `ChatEntryNotification` (see `ChatEntryNotification.java`)
- `ConnectionNotification` (see `ConnectionNotification.java`)
- `DisconnectNotification` (see `DisconnectNotification.java`)
- `RequestFailedNotification` (see `RequestFailedNotification.java`)
- `SystemNotification` (see `SystemNotification.java`)

## Interacting with the Server
This implementation of the chat server has only one group that users can connect to. After
establishing a successful connection, clients are expected to send a `ConnectionRequest`,
stating the username that they would like to use. They will not receive notifications until this
process is completed. Usernames must be distinct, so username requests specifying username
that are already in use in the group will be rejected.

Once a username has been specified, the user will begin to receive notifications. The client
can also send messages to other users in the group in the form of a `ChatEntryRequest`.
These requests can be sent publicly (to all recipients), or privately.

When a user disconnects, they will be removed from the group and all other users will be
notified that they have left.

This server is synchronous - all requests received (or produced by the server internally) are
processed sequentially.

## Closing the Server
The server can be closed by typing the command "EXIT", or by pressing Ctrl + C.