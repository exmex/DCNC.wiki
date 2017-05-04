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

This is the answer packet to [Cmd_UserAuth (22)](Cmd_UserAuth)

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