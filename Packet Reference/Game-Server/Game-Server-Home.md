# Game Server (THIS PAGE IS STILL WIP. INFORMATION HERE IS NOT FINISHED!)

In the following document I'll list packets the server is receiving and sending out in the order of occurence.
All pseudo structs are in order of the occurence in the packet.

1. [Cmd_CheckInGame (120)](Cmd_CheckInGame)
2. [Cmd_CheckInGameAck (121)](Cmd_CheckInGameAck)
3. [Cmd_LoadChar_Thread (123)](Cmd_LoadChar_Thread)
4. [Cmd_LoadCharAck (124)](Cmd_LoadCharAck)
5. [Cmd_MyQuestList (272)](Cmd_MyQuestList)
6. [Cmd_MyQuestListAck (273)](Cmd_MyQuestListAck)
7. [Cmd_ItemList (400)](Cmd_ItemList)
8. [Cmd_ItemListAck (401)](Cmd_ItemListAck)
9. [Cmd_VisualItemList (1200)](Cmd_VisualItemList)
10. [Cmd_VisualItemListAck (1201)](Cmd_VisualItemListAck) <- Special case please see content.
11. [Cmd_MyStickerList (1350)](Cmd_MyStickerList)
12. [Cmd_MyStickerListAck (1351)](Cmd_MyStickerListAck) <- Sepcial case please see content.
13. [Cmd_MyAuctionList (580)](Cmd_MyAuctionList)
14. [Cmd_MyAuctionListAck (581)](Cmd_MyAuctionListAck) <- Special case please see content.
15. [Cmd_MyAuctionVSList (1600)](Cmd_MyAuctionVSList)
16. -- Missing Answers
17. [Cmd_MyAuctionCarList (1700)](Cmd_MyAuctionCarList)
18. [Cmd_MyAuctionCarListAck (1701)](Cmd_MyAuctionCarListAck) <- Special case please see content.
19. [Cmd_GetCouponForVar (1011)](Cmd_GetCouponForVar)
20. [Cmd_GetCouponForVarAck (1012)](Cmd_GetCouponForVarAck)
21. [Cmd_UpdateCouponParam (1021)](Cmd_UpdateCouponParam)
22. [Cmd_GetCouponStampList (1013)](Cmd_GetCouponStampList)
23. [Cmd_GetCouponStampListAck (1014)](Cmd_GetCouponStampListAck)
24. [Cmd_JoinChannel (125)](Cmd_JoinChannel)
25. [Cmd_JoinChannelAck (126)](Cmd_JoinChannelAck)
26. [Cmd_Weather (640)](Cmd_Weather)
27. -- Missing rest.


# Unordered Ranking server packets
This is a list of packets that are not sent in an order.

## Client -> Server

### Already listed ones:

## Server -> Client

### Already listed ones: