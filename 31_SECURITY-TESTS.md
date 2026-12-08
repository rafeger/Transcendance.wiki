- **Helmet** : ajoute des en-têtes qui demandent au navigateur de se protéger (anti-clickjacking, anti-MIME-sniffing, HTTPS forcé) et masque le framework.
- **CSP** : dit au navigateur quelles sources de scripts/styles/images il a le droit de charger → limite l'injection de code (XSS).
- **Rate-limit** : plafonne le nombre de requêtes par IP → bloque le brute-force sur le login.
- **body-size / server_tokens off** : refuse les corps trop gros et masque la version de nginx.
- 
## Comment tester

**1. les en-tetes de sécurité sont présents:**
curl -k -I https://localhost:8443/api/health
# Attendu : X-Frame-Options, Strict-Transport-Security, X-Content-Type-Options
#           ET pas de ligne "X-Powered-By"

curl -k -I https://localhost:8443/
# Attendu : une ligne "Content-Security-Policy: ..."  et  "Server: nginx" SANS numéro de version

**2. le login est bien limité**
for i in $(seq 1 7); do curl -k -s -o /dev/null -w "%{http_code} " \
  -X POST https://localhost:8443/api/auth/login \
  -H "Content-Type: application/json" \
  --data '{"email":"x@y.fr","password":"Whatever1"}'; done; echo
# Attendu : 401 401 401 401 401 429 429  → bloqué dès la 6e tentative

**3. check navigateur : la CSP ne casse rien**
Ouvrir https://localhost:8443, se connecter, jouer une partie. Dans la console (F12) : aucune erreur Content-Security-Policy: … a bloqué …, et l'app fonctionne normalement (avatars affichés, partie jouable).

rmq: Le 'unsafe-eval' dans la CSP est un compromis documenté (une dépendance front utilise eval) → à durcir plus tard.
