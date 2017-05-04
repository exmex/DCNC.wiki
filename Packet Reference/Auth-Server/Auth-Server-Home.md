# Auth Server

The auth server is always the "point of entrance" it is the first server the client has contact with. In the following document I'll list packets the authserver is receiving and sending out in the order of occurence.
All pseudo structs are in order of the occurence in the packet.

1. [Cmd_UserAuth](Cmd_UserAuth)
2. [Cmd_ServerList](Cmd_ServerList)
3. [Cmd_UserAuthAck](Cmd_UserAuthAck)

# Unordered Auth server packets
This is a list of packets that are not sent in an order.

## Client -> Server
* [Cmd_ServerMessage](Cmd_ServerMessage)

### Already listed ones:
* [Cmd_UserAuth](Cmd_UserAuth)

## Server -> Client
* [Cmd_ServerMessageAck](Cmd_ServerMessageAck)

### Already listed ones:
* [Cmd_ServerList](Cmd_ServerList)
* [Cmd_UserAuthAck](Cmd_UserAuthAck)