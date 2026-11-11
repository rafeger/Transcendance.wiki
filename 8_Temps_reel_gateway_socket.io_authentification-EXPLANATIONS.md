
In this issue, I create a WebSocketGateway with Socket.io and check the authentification of a user, via the token JWT, previously generated. I also register the user, in order to allow a same user to open multiple windows. I also put in place a system a validation for every payload received. Lastly, I created logs to indicate Connection/Disconnection, accessible through the make logs-dev for the backend part, and in the Console log of the browser for the frontend part.

### What is a Gateway and why do we need it ?

In NestJS, a Gateway is an entrypoint dedicated to communicates in real time. It replaces the Controller (@Controller()) file that you can find in the HTTP part.  That's why you won't find a .controller.ts in the events folder like in auth.

- HTTP deals with request one by one:

REQUEST->RESPONSE->CLOSE CONNECTION->REPEAT

- WebSocket opens a gate to allowsthe back and forth with the client without closing the connection, until we decide to close the socket.

### Avantages of the ecosystem NestJS in a Gateway

A Gateway is a **Provider** NestJS. Meaning it integrates naturally the rest of the backend:

- Injects dependancies: JwtService, SocketRegistryService or other services like the database(PrismaService) directly into the constructor.

- Reusable security check: We can apply **Guards**(JwtAuthGuard), **Pipes**(ValidationPipe), **Filters**(WsExceptionFilter) exactly like in the REST routes.

### How a WebSocket works ?

#### 1. Manages the life cycle of a connection

On the contrary of HTTP, a WebSocket connection has a beginning and an end. Gateway gives precise hooks for those moments:

- OnGatewayInit: Executed once at the beginning.
- OnGatewayConnection (handleConnection): Executed for each new tab gets connected. For each new connection, we verify the JWT cookie, and register the socket into SocketRegistryService.
- OnGatewayDisconnect (handleDisconnect): Executed once the tab is closed ou the connection lost. We clean the memory to prevent leaks.

#### 2. Listen and Route the Events (@SubscribeMessage)

In HTTP, we use URL routes (@Get('/profile)), (@Post('/login)). In WebSocket, there is no URL: we use *events name*.

- Decorator @SubscribeMessage('chatMessage') acts like a switchman: once a package labelled 'chatMessage' arrives, NestJS starts the associated method.

- @ConnectedSocket() gives access to the object client who sent the message (with its userId and its client.data.userId ).

- @MessageBody() extracts the JSON datas sent by the client.

#### 3. Broadcast datas to the clients(@WebSocketServer)

With the instance server: Server injected by NestJS, the Gateway can speak to anyone at any given time, even without request sent first:

- Speak to every body: this.server.emit('chatMesage', payload) send the message to all the connected clients.

- Speak to a specific room(Room): this.server.to('room_123').emit(...) only send the message to the players of a precise party.

- Speak to one user(multi-tabs): With SocketRegistryService and this.server.to(socketId).emit(...), we can notify all the open tabs of the same user.
       
