### In the Browser

Paste directly in the browser:

http://localhost:5173/api/users/bob

try also Bob, BOB

```
{"id":2,"userName":"Bob","bio":null,"createdAt":"2026-11-19T18:43:45.950Z","avatarUrl":null,"totalScore":0,"gamesPlayed":0}
```
http://localhost:5173/api/users/Alice

try also Alice, ALICE

```
{"id":1,"userName":"Alice","bio":null,"createdAt":"2026-11-19T18:43:45.950Z","avatarUrl":null,"totalScore":0,"gamesPlayed":0}
```

http://localhost:5173/api/users/me // not registered

```
{"message":"User not found","error":"Not Found","statusCode":404}
```

then register and try again:
```
{"id":3,"userName":"testuser","bio":null,"createdAt":"2026-11-19T19:12:00.512Z","avatarUrl":null,"totalScore":0,"gamesPlayed":0,"email":"test@exemple.com"}
```

=> email visible because that is our profile 

Test with an unknown user:
```
{"message":"User Luc not found","error":"Not Found","statusCode":404}
```

### in VS Code