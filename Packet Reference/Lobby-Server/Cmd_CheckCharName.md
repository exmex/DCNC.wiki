## Client -> Server = Cmd_CheckCharName (80)

This packet get sends when the client wants to create a character
and check if the name is available or not.

* The character name to check.
**Note: At max 42-Bytes long, if the name is shorter than 42 bytes, it leaks memory**

Answer packet: [Cmd_CheckCharNameAck (81)](Cmd_CheckCharNameAck)

### Raw packet data sent by server

```h
000000: 4C 00 79 00 73 00 65 00 72 00 67 00 69 00 63 00  L · y · s · e · r · g · i · c · 
000016: 00 00 00 00 63 00 68 00 61 00 72 00 4E 00 61 00  · · · · c · h · a · r · N · a · 
000032: 6D 00 65 00 00 00 00 00 00 00  m · e · · · · · · · 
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
public class CheckCharacterNamePacket
{
    public string CharacterName;

    public CheckCharacterNamePacket(Packet packet)
    {
        CharacterName = packet.Reader.ReadUnicode();
    }
}
```