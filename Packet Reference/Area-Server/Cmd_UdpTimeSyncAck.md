## Server -> Client = Cmd_UdpTimeSyncAck (540)

This is the answer packet to [Cmd_UdpTimeSync (540)](Cmd_UdpTimeSync)

### Raw packet data sent by server

```h

```

### Pseudo struct

```c
typedef struct
{
    unsigned int GlobalTime;
    unsigned int SystemTick;
};
```

### Pseudo C# Class
```csharp
public class TimeSyncAnswerPacket
{
    public uint GlobalTime;
    public uint SystemTick = 0;

    public void Send(Client client)
    {
        var ack = new Packet(Packets.UdpTimeSyncAck);
        ack.Writer.Write(GlobalTime); // Relay?
        ack.Writer.Write(SystemTick); // System Tick.
        client.Send(ack);
    }
}
```