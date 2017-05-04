## Server -> Client = Cmd_CreateCharAck (83)

* The character name that was created.

This is the answer packet to [Cmd_CreateChar (82)](Cmd_CreateChar)

### Raw packet data sent by server

```h
000000: 53 00 4C 00 79 00 73 00 65 00 72 00 67 00 69 00  S · L · y · s · e · r · g · i · 
000016: 63 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  c · · · · · · · · · · · · · · · 
000032: 00 00 00 00 00 00 00 00 00 00 00 00  · · · · · · · · · · · · 
```

### Pseudo struct

```c
typedef struct
{
    wstring_t CharacterName;
};
```

### Pseudo C# Class

```csharp
public class CreateCharAckPacket
{
    public string CharacterName;
    
    public void Send(ushort packetId, Client client)
    {
        var ack = new Packet(packetId);
        ack.Writer.WriteUnicodeStatic(CharacterName, 21);
        client.Send(ack);
    }
}
```