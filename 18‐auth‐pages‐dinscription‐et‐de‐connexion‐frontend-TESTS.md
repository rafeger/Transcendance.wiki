### Test from Browser

Open website at http://localhost:5173

Try to acces the Lobby/Profile/Friends pages unregistered.

=> it should block the display of respectiv page and display the register form.

Once registered, the access is unlocked. 

Try to register:
- test all the entries : username, email, password :

  - empty
  - with less charaters than required
  - with more characters than required
  - with wrong characters

Once registered, redirected to login:

- same tests as register:

Then show the page unaccessible previously. 

### Test CURL
```
curl -i -X GET http://localhost:5173/api/auth/me
```

Should return:

code 401: Unauthorized

Create user via browser or test from issue 8 steps 1 + 2 then try those:
```
curl -i -X POST http://localhost:5173/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "pas-un-email", "password": "123"}'
```
or any email/password different than the one used to register.

Answer should return error code 400 Bad Request

Now try the same email/password used to login:
```
url curl -i -c cookies.txt -X POST http://localhost:5173/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "test@exemple.com", "password": "Password123!"}'
```
OR 
```
curl -i -b cookies.txt -X GET http://localhost:5173/api/auth/mealhost:5173/api/auth/me
```

Answer should be code 200 OK

TEST DECONNEXION: 
```
1. Déconnexion1. Déconnexion
curl -i -b cookies.txt -c cookies.txt -X POST http://localhost:5173/api/auth/logout

# 2. Vérifier que la session est bien détruite (doit renvoyer 401)
curl -i -b cookies.txt -X GET http://localhost:5173/api/auth/me
```

Results:
```
HTTP/1.1 204 No Content
Vary: Origin
x-powered-by: Express
set-cookie: access_token=; Path=/; Expires=Thu, 01 Jan 1970 00:00:00 GMT; HttpOnly; Secure; SameSite=Lax
date: Tue, 17 Nov 2026 14:46:06 GMT
connection: close

HTTP/1.1 401 Unauthorized
Vary: Origin
x-powered-by: Express
content-type: application/json; charset=utf-8
content-length: 43
etag: W/"2b-dGnJzt6gv1nJjX6DJ9RztDWptng"
date: Tue, 17 Nov 2026 14:46:06 GMT
connection: close

{"message":"Unauthorized","statusCode":401}
```




