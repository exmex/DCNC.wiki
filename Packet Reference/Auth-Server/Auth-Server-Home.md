# Auth Server

The auth server is always the "point of entrance" it is the first server the client has contact with. In the following document I'll list packets the authserver is receiving and sending out in the order of occurence.
All pseudo structs are in order of the occurence in the packet.

1. [Cmd_UserAuth](Cmd_UserAuth.md)
2. [Cmd_ServerList](Cmd_ServerList.md)
3. [Cmd_UserAuthAck](Cmd_UserAuthAck.md)

# Unordered Auth server packets
This is a list of packets that are not sent in an order.

* [Cmd_ServerMessage](Cmd_ServerMessage.md)
* [Cmd_ServerMessageAck](Cmd_ServerMessageAck.md)