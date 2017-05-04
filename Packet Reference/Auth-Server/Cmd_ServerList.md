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