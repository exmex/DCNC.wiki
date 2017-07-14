## Client -> Server = Cmd_AreaChat (571)

Answer Packet: [Cmd_AreaChatAck (572)](Cmd_AreaChatAck)

### Raw packet data sent by server

```h

```

### Pseudo struct

```c
typedef struct
{
    wstring_t Type;
    wstring_t Sender;
    wstring_t Message;
};
```

### Pseudo C# Class
```csharp
public class AreaChatPacket
{
    public readonly string Type;
    
    public readonly string Sender;
    
    public readonly string Message;

    public AreaChatPacket(Packet packet)
    {
        Type = packet.Reader.ReadUnicodeStatic(10);
        Sender = packet.Reader.ReadUnicodeStatic(18);
        Message = packet.Reader.ReadUnicodePrefixed();
    }
}
```