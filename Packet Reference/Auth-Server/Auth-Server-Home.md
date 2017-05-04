# Auth Server

The auth server is always the "point of entrance" it is the first server the client has contact with. In the following document I'll list packets the authserver is receiving and sending out in the order of occurence.
All pseudo structs are in order of the occurence in the packet.

1. [Cmd_UserAuth (20)](Cmd_UserAuth)
2. [Cmd_ServerList (23)](Cmd_ServerList)
3. [Cmd_UserAuthAck (22)](Cmd_UserAuthAck)

# Unordered Auth server packets
This is a list of packets that are not sent in an order.

## Client -> Server
* [Cmd_ServerMessage (24)](Cmd_ServerMessage)

### Already listed ones:
* [Cmd_UserAuth (20)](Cmd_UserAuth)

## Server -> Client
* [Cmd_ServerMessageAck (25)](Cmd_ServerMessageAck)

### Already listed ones:
* [Cmd_ServerList (23)](Cmd_ServerList)
* [Cmd_UserAuthAck (22)](Cmd_UserAuthAck)