Some travia concerning the game.

## PersonaIDs
This is a funny part, every persona ID that is lower than 100 and enters the game will not be able to proceed.
Seems like the game is doing something funny here.

## XMPP users
There is one "server" user which can send messages to the client, this user has the name ending with `.engine.engine`
if this somehow differs, then it will not be accepted by the client.

## Security token and userID
This is a handy trick the client uses. When authenticating with our server you will send the username and password
as arguments to the executable. When the server sends the userid and securitytoken, these credentials will be replaced,
keeping your username and password safe.