## Client -> Server = Cmd_DeleteChar (84)

* The character name to delete (Max 42-bytes)
* The character id to delete
* Unknown 4-Bytes (Always 82 and 3 as integers)

This is the answer packet to [Cmd_DeleteChar (84)](Cmd_DeleteChar)

Answer Packet: [Cmd_DeleteChar (84)](Cmd_DeleteChar)

### Raw packet data sent by server

```h
000000: 41 00 64 00 6D 00 69 00 6E 00 00 00 00 01 00 00  A · d · m · i · n · · · · · · ·
000016: 00 40 00 00 00 00 00 00 01 00 00 00 00 00 00 00  · @ · · · · · · · · · · · · · ·
000032: 00 00 00 00 00 00 00 00 00 00 02 00 00 00 00 00  · · · · · · · · · · · · · · · ·
000048: 00 00 52 00 00 00 03 00 00 00  · · R · · · · · · ·
```

### Pseudo struct

```c
typedef struct
{
    wstring_t CharacterName;
    unsigned long CharacterId;
    byte unknown1[4]; // 52 00 00 00 03 00 00 00
};
```

### Pseudo C# Class

### Receiving

```csharp
public class DeleteCharacterPacket
{
    public string CharacterName;
    public ulong CharacterId;
    
    public DeleteCharacterPacket(Packet packet)
    {
        CharacterName = packet.Reader.ReadUnicodeStatic(21);

        CharacterId = packet.Reader.ReadUInt64();
    }
}
```

### Sending
```csharp
public class DeleteCharacterAckPacket
{
    public string CharacterName;

    public void Send(Client client)
    {
        var ack = new Packet(Packets.DeleteCharAck);
        ack.Writer.WriteUnicodeStatic(CharacterName, 21);
        client.Send(ack);
    }
}
```