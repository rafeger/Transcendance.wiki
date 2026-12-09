
## Ce qui change : connexion avec API 42 en utilisateur distant 
(la connexion en localhost marche toujours)
- L'adresse tapée dans le navigateur → décide, au runtime, du redirect_uri envoyé (localhost ou IP). C'est le code dynamique, rien à changer.
- Le .env → décide quelle app 42 est utilisée (son CLIENT_ID/SECRET).
- La config de cette app sur l'intra 42 → doit whitelister le callback correspondant à l'hôte utilisé

## Comment tester

1. taper : **ip a** dans le terminal => recup adresse ip de la machine (exemple : 10.171.60.34)

2. crée une API sur ton intra42 **(login->settings->API->REGISTER NEW APP)**
- Name: QUIZZARENA, 
- Description: Quizz game for transcendance,
- Application type: **42 Pedagogical Project** 
- Website: https://10.171.60.34:8443 (attention mettre l'adresse ip de ton poste)
- Redirect URI: https://10.171.60.34:8443/api/auth/42/callback (attention mettre l'adresse ip de ton poste)

3. adapter le .env:
- récupérer UID et SECRET générés par 42 et les coller dans .env dans les champs OAUTH_CLIENT_UID et OAUTH_CLIENT_SECRET
- OAUTH_REDIRECT_URI= https://10.171.60.34:8443/api/auth/42/callback (attention mettre l'adresse ip de ton poste)

4. make 

5. tester la connexion 42 sur ton poste qui heberge l'appli
- dans le navigateur, tapper https://10.171.60.34:8443 (attention mettre l'adresse ip de ton poste a la place de localhost)
- se connecter avec 42 => fonctionnel

6. tester la connexion 42 sur un poste distant
- demande a un.e collegue de se connecter a ton application quizzarena avec
**https://10.171.60.34:8443 (attention mettre l'adresse ip de ton poste** a la place de localhost)
- il.elle se connecte avec 42 => fonctionnel
