## Server -> Client = Cmd_ServerMessageAck (25)

This packet is a response to Cmd_ServerMessage.

**Since NeoCity only every has one server available, is this packet redundant and should not be sent.**

This is the answer packet to [Cmd_ServerMessage (24)](Cmd_ServerMessage)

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

### Pseudo C# Class

```csharp
public class ServerMessagePacket
{
    int ServerId;
    string message; // Or int message = 0;
}
```