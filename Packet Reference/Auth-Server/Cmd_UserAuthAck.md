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
  * RankingUpdateTime?????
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

### Disassembled (Pre-Alpha)

```c
/* 2681 */
struct __cppobj __unaligned __declspec(align(2)) BS_PktUserAuthAck : BS_PktBody
{
  unsigned int m_Ticket;
  unsigned int m_Ret;
  unsigned int m_Time;
  char m_STicket[64];
};

Ticket = (unsigned int)BS_TicketMgr::CreateTicket(v10, v9, 0, v8);
if ( !BS_AuthDB::UserAuth(v7, v6, &Serial, &nRet, v5) )

msg.Content->m_Ticket = Ticket;
msg.Content->m_Ret = nRet;

ServerTable::SendServerList(&g_ServerTable, pAuthDispatch);
```

### Pseudo struct

```c
typedef struct 
{
    unsigned int Ticket;
    int Result;
    int Time;
    wstring_t sTicket;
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

### Pseudo C# Class

```csharp
public class UserAuthAckPacket
{
    public struct Server
    {
        public string ServerName;
        public uint ServerId;
        public float PlayerCount;
        public float MaxPlayers;
        public int ServerState;
        public int GameTime;
        public int LobbyTime;
        public int Area1Time;
        public int Area2Time;
        public int RankingUpdateTime;
        public byte[] GameServerIp;
        public byte[] LobbyServerIp;
        public byte[] AreaServer1Ip;
        public byte[] AreaServer2Ip;
        public byte[] RankingServerIp;
        public ushort GameServerPort;
        public ushort LobbyServerPort;
        public ushort AreaServerPort;
        public ushort AreaServer2Port;
        public ushort AreaServerUdpPort;
        public ushort AreaServer2UdpPort;
        public ushort RankingServerPort;
    };
    public uint Ticket;
    public int Result;
    public int Time;
    public string sTicket;
    public ushort ServerListId;
    public int ServerCount;
    public Server[] Servers;

    public UserAuthAckPacket()
    {
        Ticket = 0;
        Result = 0;
        Time = Environment.TickCount;
        ServerListId = 23;
        ServerCount = 1;
        Servers = new Server[1];
        Servers[0] = new Server
        {
            ServerName = "Test",
            ServerId = 1,
            PlayerCount = 0.0f,
            MaxPlayers = 7000.0f,
            ServerState = 1,
            GameTime = Environment.TickCount,
            LobbyTime = Environment.TickCount,
            Area1Time = Environment.TickCount,
            Area2Time = Environment.TickCount,
            RankingUpdateTime = Environment.TickCount,
            GameServerIp = IPAddress.Parse("127.0.0.1").GetAddressBytes(),
            LobbyServerIp = IPAddress.Parse("127.0.0.1").GetAddressBytes(),
            AreaServer1Ip = IPAddress.Parse("127.0.0.1").GetAddressBytes(),
            AreaServer2Ip = IPAddress.Parse("127.0.0.1").GetAddressBytes(),
            RankingServerIp = IPAddress.Parse("127.0.0.1").GetAddressBytes(),
            GameServerPort = 11021,
            LobbyServerPort = 11011,
            AreaServerPort = 11031,
            AreaServer2Port = 11041,
            AreaServerUdpPort = 10701,
            AreaServer2UdpPort = 10702,
            RankingServerPort = 11078
        };
    }

    public void Send(ushort packetId, Client client)
    {
        Packet pkt = new Packet(packetId);

        pkt.Writer.Write(Ticket);
        pkt.Writer.Write(Result);
        pkt.Writer.Write(Time);
        pkt.Writer.WriteAsciiStatic(sTicket, 32);
        pkt.Writer.Write(ServerListId);
        pkt.Writer.Write(ServerCount);
        for (int i = 0; i < Servers.Length; i++)
        {
            pkt.Writer.WriteUnicodeStatic(Servers[i].ServerName, 32);
            pkt.Writer.Write(Servers[i].ServerId);
            pkt.Writer.Write(Servers[i].PlayerCount);
            pkt.Writer.Write(Servers[i].MaxPlayers);
            pkt.Writer.Write(Servers[i].ServerState);
            pkt.Writer.Write(Servers[i].GameTime);
            pkt.Writer.Write(Servers[i].LobbyTime);
            pkt.Writer.Write(Servers[i].Area1Time);
            pkt.Writer.Write(Servers[i].Area2Time);
            pkt.Writer.Write(Servers[i].RankingUpdateTime);
            pkt.Writer.Write(Servers[i].GameServerIp);
            pkt.Writer.Write(Servers[i].LobbyServerIp);
            pkt.Writer.Write(Servers[i].AreaServer1Ip);
            pkt.Writer.Write(Servers[i].AreaServer2Ip);
            pkt.Writer.Write(Servers[i].RankingServerIp);
            pkt.Writer.Write(Servers[i].GameServerPort);
            pkt.Writer.Write(Servers[i].LobbyServerPort);
            pkt.Writer.Write(Servers[i].AreaServerPort);
            pkt.Writer.Write(Servers[i].AreaServer2Port);
            pkt.Writer.Write(Servers[i].AreaServerUdpPort);
            pkt.Writer.Write(Servers[i].AreaServer2UdpPort);
            pkt.Writer.Write(Servers[i].RankingServerPort);
        }

        client.Send(pkt);
    }
}
```