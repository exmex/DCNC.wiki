# Auth Server

The auth server is always the "point of entrance" it is the first server the client has contact with. In the following document I'll list packets the authserver is receiving and sending out in the order of occurence.
All pseudo structs are in order of the occurence in the packet.

## Client->Server = Cmd_UserAuth (20)

The first packet the auth server is receiving is the `Cmd_UserAuth` packet.
This packet contains information about the user that is trying to log-in.

* The first 4-Bytes is an int containing the protocol version the client is talking in
* It follows by 80 bytes/chars of data for the username (UNICODE! So 40-Bytes * 2)
* Then the password follows (ASCII! Null-terminated!)
* At the end are 62-Bytes that are currently unknown

### Raw packet data sent by client

```h
000000: 09 28 00 00 61 00 64 00 6D 00 69 00 6E 00 00 00  · ( · · a · d · m · i · n · · · 
000016: 00 00 80 3F 00 00 00 00 00 00 00 00 00 00 80 3F  · · · ? · · · · · · · · · · · ? 
000032: 00 00 00 00 00 00 00 00 00 00 80 3F 00 00 00 00  · · · · · · · · · · · ? · · · · 
000048: 00 00 00 00 00 00 80 3F 00 00 00 00 00 00 00 00  · · · · · · · ? · · · · · · · · 
000064: 00 00 80 3F 00 00 00 00 00 00 00 00 00 00 80 3F  · · · ? · · · · · · · · · · · ? 
000080: 00 00 00 00 61 64 6D 69 6E 00 00 00 00 00 00 00  · · · · a d m i n · · · · · · · 
000096: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  · · · · · · · · · · · · · · · · 
000112: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  · · · · · · · · · · · · · · · · 
000128: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  · · · · · · · · · · · · · · · · 
000144: 00 00 00 00 47 7E 10 00  · · · · G · · · 
```

### Pseudo struct
```c
typedef struct 
{
	DWORD protocolVersion;
	CHAR username[80];
	string password;
    BYTE unknown1[62];
} UserAuth;
```

## Server->Client = Cmd_ServerList (23)

I'm unsure if this packet is needed. Since it gets already sent by the UserAuthAck packet. But in the leaked ZoneServer it gets sent *before* the UserAuthAck packet and *after* UserAuth.

This packet contains only informations about the servers available. The pseudo struct should be self-explaining.

## Raw packet data sent by server

```h
000000: 17 00 01 00 00 00 54 00 65 00 73 00 74 00 00 00  · · · · · · T · e · s · t · · · 
000016: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  · · · · · · · · · · · · · · · · 
000032: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  · · · · · · · · · · · · · · · · 
000048: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  · · · · · · · · · · · · · · · · 
000064: 00 00 00 00 00 00 01 00 00 00 00 00 00 00 00 C0  · · · · · · · · · · · · · · · · 
000080: DA 45 01 00 00 00 A7 FC D1 00 A7 FC D1 00 A7 FC  · E · · · · · · · · · · · · · · 
000096: D1 00 A7 FC D1 00 A7 FC D1 00 7F 00 00 01 7F 00  · · · · · · · · · · · · · · · · 
000112: 00 01 7F 00 00 01 7F 00 00 01 7F 00 00 01 0D 2B  · · · · · · · · · · · · · · · + 
000128: 03 2B 17 2B 21 2B CD 29 CE 29 46 2B  · + · + ! + · ) · ) F + 
```

```c
typedef struct
{
    int ServerCount
    typedef struct
    {
        char ServerName[32];
        unsigned int ServerId;
        float PlayerCount;
        float MaxPlayers;
        int ServerState;
        int GameTime
        int LobbyTime;
        int Area1Time;
        int Area2Time;
        int RankingUpdateTime;
        unsigned char GameServerIp[];
        unsigned char LobbyServerIp[];
        unsigned char AreaServer1Ip[];
        unsigned char AreaServer2Ip[];
        unsigned char RankingServerIp[];
        unsigned short GameServerPort;
        unsigned short LobbyServerPort;
        unsigned short AreaServerPort;
        unsigned short AreaServer2Port;
        unsigned short AreaServerUdpPort;
        unsigned short AreaServer2UdpPort;
        unsigned short RankingServerPort;
    } Server;
    Server serverList[ServerCount];
};
```


## Server->Client = Cmd_UserAuthAck (22)

### Raw packet data sent by server

This packet gets sent as response to Cmd_UserAuth (20).

* session ticket as unsigned int is used to authenticate the client by our other servers
* the result code
  * 0 = No error
  * 1 = Username password error?
  * 2 = Unknown Error?
  * 11 = Database error?
* Current server time
* ?? Unknown always 23 in our case.
* The total number of servers

Server:
  * The name of the server
  * The id of the server
  * Number of Players on the server
  * The total amount of players that can fit on this server
  * A server state, 100 means maintenance
  * The current time of the gameserver
  * The current time of the lobbyserver
  * The current time of the area1server
  * The current time of the area2server
  * ?????
  * The Ip of the gameserver
  * The Ip of the lobbyserver
  * The Ip of the areaserver1
  * The Ip of the areaserver2
  * The Ip of the ranking server
  * The port of the gameserver
  * The port of the lobbyserver
  * The port of the areaserver1
  * The port of the areaserver2
  * The udp port of the areaserver1
  * The udp port of the areaserver2
  * The port of the ranking server

```h
000000: 16 00 23 95 D5 9C 00 00 00 00 16 26 50 02 00 00  · · # · · · · · · · · & P · · · 
000016: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  · · · · · · · · · · · · · · · · 
000032: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  · · · · · · · · · · · · · · · · 
000048: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  · · · · · · · · · · · · · · · · 
000064: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 17 00  · · · · · · · · · · · · · · · · 
000080: 01 00 00 00 54 00 65 00 73 00 74 00 00 00 00 00  · · · · T · e · s · t · · · · · 
000096: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  · · · · · · · · · · · · · · · · 
000112: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  · · · · · · · · · · · · · · · · 
000128: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  · · · · · · · · · · · · · · · · 
000144: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 20 41  · · · · · · · · · · · · · ·   A 
000160: 01 00 00 00 64 26 50 02 64 26 50 02 64 26 50 02  · · · · d & P · d & P · d & P · 
000176: 64 26 50 02 64 26 50 02 7F 00 00 01 7F 00 00 01  d & P · d & P · · · · · · · · · 
000192: 7F 00 00 01 7F 00 00 01 7F 00 00 01 0D 2B 03 2B  · · · · · · · · · · · · · + · + 
000208: 17 2B 21 2B CD 29 CE 29 46 2B  · + ! + · ) · ) F + 
```

### Pseudo struct

```c
typedef struct 
{
    unsigned int Ticket;
    int Result;
    int Time;
    unsigned short ServerListId;
    int ServerCount
    typedef struct
    {
        char ServerName[32];
        unsigned int ServerId;
        float PlayerCount;
        float MaxPlayers;
        int ServerState;
        int GameTime
        int LobbyTime;
        int Area1Time;
        int Area2Time;
        int RankingUpdateTime;
        unsigned char GameServerIp[];
        unsigned char LobbyServerIp[];
        unsigned char AreaServer1Ip[];
        unsigned char AreaServer2Ip[];
        unsigned char RankingServerIp[];
        unsigned short GameServerPort;
        unsigned short LobbyServerPort;
        unsigned short AreaServerPort;
        unsigned short AreaServer2Port;
        unsigned short AreaServerUdpPort;
        unsigned short AreaServer2UdpPort;
        unsigned short RankingServerPort;
    } Server;
    Server serverList[ServerCount];
} UserAuthAck;
```

# Unordered Auth server packets
This is a list of packets that are not sent in an order.

## Client -> Server = Cmd_ServerMessage (24)

This packet gets sent whenever you leave the character selection and go back to the "server select screen".

In response to this packet, the server sents out packet Cmd_ServerList (23) and then Cmd_ServerMessageAck (25)

**Since NeoCity only every has one server available, is this packet to be ignored.**

### Raw packet data sent by client

```
000000: 00 00 00 00  · · · · 
```

### Pseudo struct

```c
typedef struct
{
    int serverId;
};
```

## Server -> Client = Cmd_ServerMessageAck (25)

This packet is a response to Cmd_ServerMessage.

**Since NeoCity only every has one server available, is this packet redundant and should not be sent.**

### Raw packet data sent by server

```
000000: 19 00 00 00 00 00 00 00 00 00  · · · · · · · · · · 
```

### Pseudo struct

```c
typedef struct
{
    int serverId;
    unsigned int messageLength;
    char message[messageLength];
};
```