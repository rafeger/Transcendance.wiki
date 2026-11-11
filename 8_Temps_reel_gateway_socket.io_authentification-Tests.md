Before starting testing make sure you have this variables in your .env:

VITE_API_URL=http://localhost:3000
JWT_SECRET=generate_with__openssl_rand_-base64_32

Do in your terminal to generate the needed seed to hash:

openssl rand -base64 32

Add the result to your .env.


### To create user:
```
docker compose -f dev/compose.yml -p transcendance_dev exec backend \
  node -e 'fetch("http://localhost:3000/api/auth/register", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      email: "test@exemple.com",
      userName: "testuser",
      password: "Password123!"
    })
  }).then(async r => console.log(r.status, await r.text()))'
```

Results sould be :
```
201 {"id":1,"email":"test@exemple.com","userName":"testuser","createdAt":"2026-11-10T15:05:29.323Z"}
```

### To login + get cookie JWT:
```
docker compose -f dev/compose.yml -p transcendance_dev exec backend \
  node -e 'fetch("http://localhost:3000/api/auth/login", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      email: "test@exemple.com",
      password: "Password123!"
    })
  }).then(async r => {
    console.log("Status:", r.status);
    console.log("Cookie:", r.headers.get("set-cookie"));
    console.log("Body:", await r.text());
  })'
```

Results should be:
```
Status: 200
Cookie: access_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOjEsImlhdCI6MTc5NDMyMzgxOCwiZXhwIjoxNzk0MzI3NDE4fQ.D_EdVrJhv8v-CQbb5DdS7Iepv9ClFC4jzevp90W5TIo; Max-Age=3600; Path=/; Expires=Tue, 10 Nov 2026 16:16:58 GMT; HttpOnly; Secure; SameSite=Lax
Body: {"message":"Logged in"}
```

### To test the cookie (+ temporarly install socket.io-client in /tmp so we can check the front):
```
docker compose -f dev/compose.yml -p transcendance_dev exec backend \
  sh -c 'npm install --prefix /tmp socket.io-client --no-save && NODE_PATH=/tmp/node_modules node -e '\''
  const { io } = require("socket.io-client");
  const socket = io("http://localhost:3000", {
    extraHeaders: {
      Cookie: "access_token=COLLEZ_ICI_LA_VALEUR_DU_TOKEN_JWT"
    }
  });
  socket.on("connect", () => {
    console.log("Connecté ! Socket ID:", socket.id);
    socket.emit("chatMessage", { content: "Hello depuis le terminal !" });
  });
  socket.on("chatMessage", (msg) => console.log("Message reçu:", msg));
  socket.on("disconnect", (reason) => console.log("Déconnecté:", reason));
  '\'''
```

Result should be:
```
added 9 packages in 623ms
Connecté ! Socket ID: n3nPYM3ouvAZW8gTAAAA
```

### To test multiples connections from 1 user:

Open another terminal:

```
docker compose -f dev/compose.yml -p transcendance_dev exec backend \
  sh -c 'NODE_PATH=/tmp/node_modules node -e '\''
  const { io } = require("socket.io-client");
  const socket = io("http://localhost:3000", {
    extraHeaders: {
      Cookie: "access_token=COLLEZ_ICI_LA_VALEUR_DU_TOKEN_JWT"
    }
  });
  socket.on("connect", () => {
    console.log("Client 2 Connecté ! Socket ID:", socket.id);
    socket.emit("chatMessage", { content: "Message depuis la fenêtre 2 !" });
  });
  socket.on("chatMessage", (msg) => console.log("Message reçu:", msg));
  socket.on("disconnect", (reason) => console.log("Déconnecté:", reason));
  socket.on("exception", (err) => console.log("⚠️ Erreur ValidationPipe:", err));
  '\'''
```
Results should be:
```
Client 2 Connecté ! Socket ID: qVhrufKFvX3OdrHfAAAB
```

### To verify logs from backend:
docker compose -f dev/compose.yml -p transcendance_dev logs -f backend

Results should look like this:
```
[backend] | {"level":"log","pid":180,"timestamp":1794325494477,"message":"Connected : user=1 socket=o_z-f31rxHZSJGFiAAAD \n                (3 socket(s))","context":"EventsGateway"}
```
It must be only 1 user and the number of sockets should correspond with the number of open terminals.


### To tests payload:

```
docker compose -f dev/compose.yml -p transcendance_dev exec backend \
  sh -c 'NODE_PATH=/tmp/node_modules node -e '\''
  const { io } = require("socket.io-client");
  const socket = io("http://localhost:3000", {
    extraHeaders: {
      Cookie: "access_token=YOUR_TOKEN"
    }
  });

  socket.on("exception", (err) => console.log("Blocked as expected:", JSON.stringify(err)));
  socket.on("chatMessage", (msg) => console.log("Valid message broadcast:", msg));

  socket.on("connect", () => {
    // 1. Test empty string (should fail @IsNotEmpty)
    socket.emit("chatMessage", { content: "" });

    // 2. Test wrong type (should fail @IsString)
    socket.emit("chatMessage", { content: 12345 });

    // 3. Test extra/spoofed field (should fail forbidNonWhitelisted)
    socket.emit("chatMessage", { content: "Spoof attempt", from: 999 });

    // 4. Test valid payload (should succeed)
    setTimeout(() => {
      socket.emit("chatMessage", { content: "Valid message!" });
    }, 500);
  });
  '\'''
```

### EXTRA TEST IN THE BROWSER

I put some code temporarly in the front, in order to test in the browser too.

Go to the Register page on the website, and open the Console(F12) in order the see the validation codes (200, 101) or error codes (400,401,403) on the Network tab.

You can now register and the page login will open. Check for the jwt token in the tab Cookie, and for the log WS connected  user=... in the log in the Console.
