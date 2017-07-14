## Server -> Client = Cmd_ServerMessageAck (25)

This packet is a response to Cmd_ServerMessage.

**Since NeoCity only ever has one server available, is this packet redundant and should not be sent.**

This is the answer packet to [Cmd_ServerMessage (24)](Cmd_ServerMessage)

### Raw packet data sent by server

```
000000: 19 00 00 00 00 00 00 00 00 00  · · · · · · · · · · 
```

### Disassembled (Pre-Alpha)

```c
/* 2596 */
struct __cppobj BS_PktServerMessageAck : BS_PktBody
{
  __unaligned __declspec(align(1)) unsigned int m_ServerId;
  __unaligned __declspec(align(1)) unsigned int m_Size;
  wchar_t m_Message[1];
};

if ( msgtxt._Mysize <= 0x7FFFFFFF )
    StringCopyWorkerW(msg.Content->m_Message, msgtxt._Mysize, pszSrc);

msg.Content->m_ServerId = lpMsg->m_ServerId;
msg.Content->m_Size = msgtxt._Mysize + 1;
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