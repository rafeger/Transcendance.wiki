Comment tester
Le schéma et les dépendances ont changé avec la https://github.com/rafeger/Transcendance/pull/75. Pars d'un environnement propre :

make fclean-dev && make dev

Parcours dans le navigateur (http://localhost:5173)

Crée un compte, connecte-toi, puis ouvre Profile : 
la silhouette bleue par défaut s'affiche, sans bouton « Retirer ».

« Changer l'avatar » avec une image non carrée → aperçu recadré, avec « Enregistrer » et « Annuler ». « Annuler » remet l'avatar d'avant, et aucune requête ne part (vérifie dans l'onglet Réseau). Choisis à nouveau l'image, puis « Enregistrer » → l'avatar est remplacé et « Retirer » apparaît.

Recharge la page : l'avatar reste.
Choisis un .gif ou un .txt (dans la fenêtre de choix, passe le filtre sur « Tous les fichiers ») : un message d'erreur rouge s'affiche, et rien n'est envoyé.

Envoie deux images de suite, puis clique sur « Retirer » : 
l'avatar par défaut revient, et le dossier des avatars est vide. 

Pour le vérifier :

docker compose -f dev/compose.yml -p transcendance_dev exec backend ls uploads/avatars

Envoie une image, lance make down-dev && make dev, puis recharge la page : 
l'avatar est toujours là, grâce au volume.

Sécurité, avec curl (remplace l'email et le mot de passe par ceux de ton compte)
```
TOKEN=$(curl -si http://localhost:5173/api/auth/login -H 'Content-Type: application/json' -d '{"email":"ton@mail.fr","password":"TonMotDePasse1"}' | sed -n 's/^set-cookie: access_token=\([^;]*\).*/\1/Ip')
IMG=$(find /usr/share/icons -name '*.png' -size +5k 2>/dev/null | head -n 1)
U=http://localhost:5173/api/users/me/avatar
```

Un faux PNG doit renvoyer 400 avec le message Avatar must be a PNG, JPEG or WebP image :
```
echo '<script>alert(1)</script>' > /tmp/fake.png && curl -s -w ' [%{http_code}]\n' -X POST $U -H "Cookie: access_token=$TOKEN" -F "avatar=@/tmp/fake.png"
```

Un fichier de plus de 2 Mo doit renvoyer 413 avec le message File too large :
```
{ cat "$IMG"; head -c 2500000 /dev/urandom; } > /tmp/big.png && curl -s -w ' [%{http_code}]\n' -X POST $U -H "Cookie: access_token=$TOKEN" -F "avatar=@/tmp/big.png"
```

Une requête sans cookie doit renvoyer 401 :
```
curl -s -w ' [%{http_code}]\n' -X POST $U -F "avatar=@$IMG"
```

Les en-têtes des images doivent contenir X-Content-Type-Options: nosniff et Content-Security-Policy: default-src 'none'; sandbox :
curl -sI http://localhost:5173/api/avatars/default.svg

Prod (make, puis https://localhost:8443)

11. Refais les étapes 1 à 3. Ça vérifie que l'utilisateur node peut écrire dans le volume, et que default.svg est bien copié dans l'image.

12. Envoie un fichier de 1,5 Mo avec le compte créé à l'étape 11. Le -k accepte le certificat auto-signé :
```
bash P=https://localhost:8443/api TOKEN_PROD=$(curl -sik $P/auth/login -H 'Content-Type: application/json' -d 
'{"email":"ton@mail.fr","password":"TonMotDePasse1"}' | sed -n 's/^set-cookie: access_token=\([^;]*\).*/\1/Ip') { cat "$IMG"; head -c 1500000 /dev/urandom; } > /tmp/mid.png && curl -sk -w ' [%{http_code}]\n' -X POST $P/users/me/avatar -H "Cookie: access_token=$TOKEN_PROD" -F "avatar=@/tmp/mid.png"
``` 
La réponse doit être 201, ce qui prouve que Nginx laisse passer plus de 1 Mo.