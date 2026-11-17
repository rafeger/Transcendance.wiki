### Test front

Open website at http://localhost:5173
Try to acces the Lobby/Profile/Friends pages unregistered.

=> it should block the display of respectiv page and display the register form.

Once registered, the acces is unlocked. 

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

curl -i -X GET http://localhost:5173/api/auth/me

Should return:

code 401: Unauthorized