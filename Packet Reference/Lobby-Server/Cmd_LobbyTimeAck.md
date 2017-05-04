## Server -> Client = Cmd_LobbyTimeAck (47)

Not much information here currently.

### Raw packet data sent by server

```h
000000: 2F 00 EB 2F 8D 00 EB 2F 8D 00  / · · / · · · / · · 
```

### Pseudo struct

```c
typedef struct
{
    int LocalTime;
    int TimeT;
};
```

### Pseudo C# Class

```csharp
public class LobbyTimeAckPacket
{
    public int LocalTime;
    public int TimeT;

    public LobbyTimeAckPacket()
    {
        LocalTime = Environment.TickCount;
        TimeT = Environment.TickCount;
    }
    
    public void Send(ushort packetId, Client client)
    {
        Packet packet = new Packet(packetId);
        packet.Writer.Write(LocalTime);
        packet.Writer.Write(TimeT);
        client.Send(packet);
    }
}
```