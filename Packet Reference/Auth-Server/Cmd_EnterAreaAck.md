## Server -> Client = Cmd_EnterAreaAck (563)

This is the answer packet to [Cmd_EnterArea (562)](Cmd_EnterArea)

### Raw packet data sent by server

```h

```

### Pseudo struct

```c
typedef struct
{
    unsigned int AreaId; 
    unsigned int LocalTime;
    unsigned int SystemTick;
};
```

### Pseudo C# Class
```csharp
public class EnterAreaAnswerPacket
{
    public uint LocalTime;

    public uint SystemTick;

    public uint AreaId;

    public void Send(Client client)
    {
        var ack = new Packet(Packets.EnterAreaAck);
        ack.Writer.Write(AreaId);
        ack.Writer.Write(LocalTime);
        ack.Writer.Write(Environment.TickCount); //SystemTick
        client.Send(ack);
    }
}
```