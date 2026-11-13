make dev, puis depuis la racine :
# 1. test de register
docker compose -f dev/compose.yml -p transcendance_dev exec backend \
  wget -qO- --header='Content-Type: application/json' \
  --post-data='{"email":"a@test.fr","userName":"alice","password":"Abcdefg1"}' \
  http://localhost:3000/api/auth/register
→ l'utilisateur, sans passHash.

# 2. Même commande → 409. Mot de passe abc → 400. Champ "role":"ADMIN" en plus → 400.
docker compose -f dev/compose.yml -p transcendance_dev exec backend \
  wget -qO- --header='Content-Type: application/json' \
  --post-data='{"email":"a@test.fr","userName":"alice","password":"Abcdefg1"}' \
  http://localhost:3000/api/auth/register.               =>409 le mail est deja pris

docker compose -f dev/compose.yml -p transcendance_dev exec backend \
  wget -qO- --header='Content-Type: application/json' \
  --post-data='{"email":"alex@test.fr","userName":"Alex","password":"Abc"}' \
  http://localhost:3000/api/auth/register                =>400 le DTO refuse un pwd faible

docker compose -f dev/compose.yml -p transcendance_dev exec backend \
  wget -qO- --header='Content-Type: application/json' \
  --post-data='{"email":"alex@test.fr","userName":"Alex","password":"Abc","role":"player"}' \
  http://localhost:3000/api/auth/register                =>400 forbidNonWhitelisted refuse un champ inconnu

# 3. POST /login avec wget -S → 200 + Set-Cookie: access_token=…; HttpOnly; Secure; SameSite=Lax.

docker compose -f dev/compose.yml -p transcendance_dev exec backend \
wget -S -qO- --header='Content-Type: application/json' \
  --post-data='{"email":"a@test.fr","password":"Abcdefg1"}' \
  http://localhost:3000/api/auth/login                 

=>200m retour attendu : {"message":"Logged in"} et dans les en-tetes Set-Cookie:             access_token=eyJ…; Max-Age=3600; Path=/; …; HttpOnly; Secure; SameSite=Lax
Ça prouve que le mot de passe est vérifié, que le JWT est signé, et qu'il est rangé dans un cookie avec les bons attributs. Le jeton n'apparaît pas dans le corps.

# 4. GET /me sans cookie → 401 ; avec le cookie du login → l'utilisateur.

B = "docker compose -f dev/compose.yml -p transcendance_dev exec backend"

#sans cookie
$B wget -S -qO- http://localhost:3000/api/auth/me
              => attendu : 401, le guard bloque 

#avec le cookie (coller le jeton à la place de COLLE_ICI)
$B wget -S -qO- --header='Cookie: access_token=COLLE_ICI' http://localhost:3000/api/auth/me
               => attendu :  200 et l'utilisateur. 

# 5. 6 logins rapides avec un mauvais mot de passe → 5 × 401 puis 429.

for i in 1 2 3 4 5 6; do
  $B wget -S -qO- --header='Content-Type: application/json' \
    --post-data='{"email":"a@test.fr","password":"Mauvais1"}' \
    http://localhost:3000/api/auth/login 2>&1 | grep 'HTTP/'
done
                     => Attendu : 5 fois 401, puis 429 Too Many Requests. Ca prouve que la protection contre le brute force fonctionne.
attendre 1 minute avant de refaire le test 3.

# 6. GET /api/health → 200 et backend healthy (make debug-dev).

$B wget -qO- http://localhost:3000/api/health
make debug-dev
                     => Attendu : {"status":"ok",…}, et le backend marqué healthy.Ça prouve que /api/health est bien @Public(). Sinon le healthcheck recevrait 401, et nginx ne démarrerait pas en prod.
