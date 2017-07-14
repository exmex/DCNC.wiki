## Server -> Client = Cmd_EnterAreaAck (563)

This is the answer packet to [Cmd_EnterArea (562)](Cmd_EnterArea)

### Raw packet data sent by server

```h

```

### Decompiled

```c
*(_WORD *)lpAckPkt = 563;
*(_DWORD *)(lpAckPkt + 2) = lpMsg->m_Area;
*(_DWORD *)(lpAckPkt + 6) = 1;
*(_DWORD *)(lpAckPkt + 10) = lpMsg->m_nLocalTime;
*(_DWORD *)(lpAckPkt + 14) = GetSystemTick();
```

### Pseudo struct

```c
typedef struct
{
    unsigned int LocalTime;
    unsigned int SystemTick;
    unsigned int AreaId;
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
        ack.Writer.Write(Environment.TickCount);

        client.Send(ack);
    }
}
```