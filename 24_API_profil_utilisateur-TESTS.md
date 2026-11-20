### In the Browser

#### Test Backend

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
* SEARCH

http://localhost:5173/api/users?search=
```
{"data":[{"id":1,"userName":"Alice","bio":null,"createdAt":"2026-11-19T18:43:45.950Z","avatarUrl":null,"totalScore":0,"gamesPlayed":0},{"id":2,"userName":"Bob","bio":null,"createdAt":"2026-11-19T18:43:45.950Z","avatarUrl":null,"totalScore":0,"gamesPlayed":0},{"id":3,"userName":"testuser","bio":null,"createdAt":"2026-11-19T19:12:00.512Z","avatarUrl":null,"totalScore":0,"gamesPlayed":0}],"meta":{"total":3,"page":1,"limit":10,"totalPages":1}}
```
Display all users in the database, in public, so without email or password.

-total: nbr of displayed profiles
-page: nbr of pages
-limit: nbr of profiles  

Create 5 or 6 new users with close usernames like Alicia, test1, test2, test3, jean, jeanne

http://localhost:5173/api/users?search=alic
19T19:12:00.512Z","avatarUrl":null,"totalScore":0,"gamesPlayed":0}],"meta":{"total":3,"page":1,"limit":10,"totalPages":1}}
```
{"data":[{"id":1,"userName":"Alice","bio":null,"createdAt":"2026-11-19T18:43:45.950Z","avatarUrl":null,"totalScore":0,"gamesPlayed":0},{"id":6,"userName":"Alicia","bio":null,"createdAt":"2026-11-19T19:49:37.848Z","avatarUrl":null,"totalScore":0,"gamesPlayed":0}],"meta":{"total":2,"page":1,"limit":10,"totalPages":1}}
19T19:12:00.512Z","avatarUrl":null,"totalScore":0,"gamesPlayed":0}],"meta":{"total":3,"page":1,"limit":10,"totalPages":1}}
```

http://localhost:5173/api/users?search=jean
```
{"data":[{"id":7,"userName":"Jean","bio":null,"createdAt":"2026-11-19T19:52:16.369Z","avatarUrl":null,"totalScore":0,"gamesPlayed":0},{"id":8,"userName":"Jeanne","bio":null,"createdAt":"2026-11-19T19:53:29.980Z","avatarUrl":null,"totalScore":0,"gamesPlayed":0}],"meta":{"total":2,"page":1,"limit":10,"totalPages":1}}
```
http://localhost:5173/api/users?search=test&page=1&limit=2
```
{"data":[{"id":9,"userName":"test1","bio":null,"createdAt":"2026-11-19T19:59:26.371Z","avatarUrl":null,"totalScore":0,"gamesPlayed":0},{"id":10,"userName":"test2","bio":null,"createdAt":"2026-11-19T20:00:41.154Z","avatarUrl":null,"totalScore":0,"gamesPlayed":0}],"meta":{"total":4,"page":1,"limit":2,"totalPages":2}}
```
=> search all the users with "test" (testuser, test1, test2, test3 : 4, "total:"4) and limit display at 2 profiles

http://localhost:5173/api/users?search=test&page=2&limit=2
```
{"data":[{"id":11,"userName":"test3","bio":null,"createdAt":"2026-11-19T20:02:01.311Z","avatarUrl":null,"totalScore":0,"gamesPlayed":0},{"id":3,"userName":"testuser","bio":null,"createdAt":"2026-11-19T19:12:00.512Z","avatarUrl":null,"totalScore":0,"gamesPlayed":0}],"meta":{"total":4,"page":2,"limit":2,"totalPages":2}}
```

http://localhost:5173/api/users?search=test&page=50&limit=2
```
{"data":[],"meta":{"total":4,"page":50,"limit":2,"totalPages":2}}
```
=> empty array

http://localhost:5173/api/users?search=%25

=> must display empty array as well, '%' is a jocker for PostgresSQL that display the entirety of the database

#### Test Frontend

Register -> Login -> Profile

Profile should have the username filled with the correct name.

Avatar filled with first letter, if no picture

Check errors on fields

Modifications should be persistent (stays on if you change page)

### in VS Code

in test/users.http, click sur Send Request directly in Vs Code to test each request.
