## Server -> Client = Cmd_LobbyTimeAck (47)

Not much information here currently.

### Raw packet data sent by server

```h
000000: 2F 00 EB 2F 8D 00 EB 2F 8D 00  / · · / · · · / · · 
```

### Pseudo struct

```c
typedef struct
{
    int LocalTime;
    int TimeT;
};
```