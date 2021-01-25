Some travia concerning the game.

There are 3 parts to this game.
1. The SOAP api
2. The XMPP server for chat and presence detection
3. The UDP servers for RTC.

About userIDs, it seems that if the userID is below 100 the game will not accept your ID,
and strange things happen.

When submitting something else as securitytoken and userid you can use them as username and password.
The client will use the userid and token supplied in the response of the get permanentsession request.