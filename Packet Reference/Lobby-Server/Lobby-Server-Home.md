# Lobby Server
The lobby server is the second server that has contact with the client. In the following document I'll list packets the server is receiving and sending out in the order of occurence.
All pseudo structs are in order of the occurence in the packet.

1. [Cmd_CheckInLobby (41)](Cmd_CheckInLobby)
2. [Cmd_CheckInLobbyAck (42)](Cmd_CheckInLobbyAck)
3. [Cmd_LobbyTimeAck (47)](Cmd_LobbyTimeAck)
4. [Cmd_UserInfo (60)](Cmd_UserInfo)
5. [Cmd_GameSetting (30)](Cmd_GameSetting)
6. [Cmd_UserInfoAck (61)](Cmd_UserInfoAck)

# Unordered Auth server packets
This is a list of packets that are not sent in an order.

## Client -> Server
* [Cmd_CheckCharName (80)](Cmd_CheckCharName)
* [Cmd_CreateChar (82)](Cmd_CreateChar)
* [Cmd_DeleteChar (84)](Cmd_DeleteChar)

### Already listed ones:
* [Cmd_CheckInLobbyAck (42)](Cmd_CheckInLobbyAck)
* [Cmd_LobbyTimeAck (47)](Cmd_LobbyTimeAck)
* [Cmd_GameSetting (30)](Cmd_GameSetting)
* [Cmd_UserInfoAck (61)](Cmd_UserInfoAck)

## Server -> Client
* [Cmd_CheckCharNameAck (81)](Cmd_CheckCharNameAck)
* [Cmd_CreateCharAck (83)](Cmd_CreateCharAck)
* [Cmd_DeleteChar (84)](Cmd_DeleteChar)

### Already listed ones:
* [Cmd_CheckInLobby (41)](Cmd_CheckInLobby)
* [Cmd_UserInfo (60)](Cmd_UserInfo)