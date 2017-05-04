## Server -> Client = Cmd_CheckInLobbyAck (42)

* Result of the operation
  * 0 = no error
  * 1 = error
* Permission flags
  *  Administrator = 0x8000
  * PowerUser = 0x4000
  * RemoteClientUser = 0x2000
  * Developer = 0x1000
  * User = 0x0

This is the answer packet to [Cmd_CheckInLobby (41)](Cmd_CheckInLobby)

### Raw packet data sent by server

```h
000000: 2A 00 00 00 00 00 00 80 00 00  * · · · · · · · · · 
```

### Pseudo struct

```c
typedef struct
{
    int Result;
    int Permission;
};
```