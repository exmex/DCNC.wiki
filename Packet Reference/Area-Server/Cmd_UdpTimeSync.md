## Client -> Server = Cmd_UdpTimeSync (540)

Answer Packet: [Cmd_UdpTimeSyncAck (540)](Cmd_UdpTimeSyncAck)

### Raw packet data sent by client

```h
000000: 74 12 57 46 6A 00 00 00 t · W F j · · · 
```

### Pseudo struct

```c
typedef struct
{
    unsigned int LocalTime;
};
```

### Pseudo C# Class
```csharp
public class TimeSyncPacket
{
    public uint LocalTime;
}
```