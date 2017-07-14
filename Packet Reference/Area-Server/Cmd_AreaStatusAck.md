## Server -> Client = Cmd_AreaStatusAck (683)

This is the answer packet to [Cmd_AreaStatus (682)](Cmd_AreaStatus)

### Raw packet data sent by server

```h

```

### Decompiled

```c
for ( i = 0; i < 100; ++i )
{
    pArea = BS_AreaGet(i);
    if ( pArea )
        lpAckMsg->m_UserCnt[i] = pArea->m_member.m_nCount;
    else
        lpAckMsg->m_UserCnt[i] = 0;
}
```

### Pseudo struct

```c
typedef struct
{
    unsigned int[] UserCount;
};
```

### Pseudo C# Class
```csharp
public class AreaStatusAnswerPacket
{
    public uint[] UserCount = new uint[100];

    public void Send(Client client)
    {
        var ack = new Packet(Packets.AreaStatusAck);
        for (var i = 0; i < 100; ++i)
        {
            ack.Writer.Write(UserCount[i]);
        }
        client.Send(ack);
    }
}
```