This issue focuses on the creation of a green/red dot that describes the state of a player in the room : green connected, red disconnected. During refresh(F5),or lost signal, a message is displayed "disconnected". 

I also added a banner on the website itself if we lost connection.

The game now start when all players hit the ready button:

the event (room: ready) in GatewayEvents register that all the players are now ready and set the Room to 'PLAYING', through setReady(). Then the hook onAllReady() transmit it forward to the GatewayGame, and startRoom() start all the processes for a new game.

Also fixed the avatar in the room: now instant change, because connected to the websocket on the event ('profile: updated') in GatewayEvents.

