The configuration of Helios is done in a single centralized config file: ```config.json```.  
In here you configure the database connection as well as features and server settings.

An example of a configuration file can be:
```json
{
    "database": {
         "host": "127.0.0.1",
         "port": 3306,
         "user": "root",
         "pass": "root",
         "name": "helios"
    },
    "servers": {
        "http": {
            "port": 3000
        },
        "chat": {
            "host": "127.0.0.1",
            "port": 5222
        },
        "freeroam": {
            "host": "127.0.0.1",
            "port": 9999
        }
    },
    "features": {
        "register": "new/"
    }
}
```

## Sections
So lets talk about all the individual sections.

### Database
I don't think this one needs more explaination.  
Keep in mind you need a MySQL server with MyISAM support!

### Servers
The system currently is build up of 3 servers, one is the main server which will hold all the logics  
this is the http server. You can bind this on any port you like, as long as you know the instructions to  
add this to the client.

Another server is the chat server, this is a custom implementation of XMPP and will be maintained by us.

The third (not last) server is a UDP server that is used in the freeroam so you can see other players and other players can see you.

### Features
This is a custom list with features you can influence apart from the database.
Currently it holds a registration prefix on usernames, if this is set and a username starts with this prefix,
it is assumed that the user wants to register on your server and will use the username with the prefix stripped.