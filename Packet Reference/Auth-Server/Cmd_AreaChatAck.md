## Server -> Client = Cmd_AreaChatAck (572)

This is the answer packet to [Cmd_AreaChat (571)](Cmd_AreaChat)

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
public class AreaChatAnswerPacket
{
    public readonly string Type;
    
    public readonly string Sender;
    
    public readonly string Message;
    
    public void Send(Client client)
    {
        var ack = new Packet(Packets.AreaChatAck);
        
        ack.Writer.WriteUnicodeStatic(Type, 10);
        ack.Writer.WriteUnicodeStatic(Sender, 18);
        ack.Writer.WriteUnicode(Message);
    }
}
```