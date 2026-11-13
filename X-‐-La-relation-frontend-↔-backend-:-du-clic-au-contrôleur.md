# La relation frontend ↔ backend : du clic au contrôleur

> Fiche de synthèse : comment les outils du projet s'enchaînent. Les fiches « un fichier à la fois » sont dans
> `notes/revisions backend/`.

## Schéma : le trajet complet d'une inscription

```
 NAVIGATEUR (le code React tourne ici)
 ┌────────────────────────────────────────────────────────────────────────────┐
 │ 1. L'utilisateur remplit le formulaire et clique sur « S'inscrire »        │
 │ 2. La page appelle apiFetch("/auth/register", { method: "POST", body })    │
 │ 3. apiFetch ajoute le préfixe "/api" et appelle fetch() du navigateur      │
 └──────────────────────────────────┬─────────────────────────────────────────┘
                                    │  requête HTTP :
                                    │    POST /api/auth/register      ← verbe + adresse
                                    │    Content-Type: application/json
                                    │    {"email":..., "userName":..., "password":...}  ← corps
                                    ▼
 PORTE D'ENTRÉE   prod : nginx (https://localhost:8443)  ·  dev : Vite (http://localhost:5173)
                  l'adresse commence par /api/ → transmise au backend (http://backend:3000)
                                    │
                                    ▼
 BACKEND NestJS
   a. table des routes (construite au démarrage) : POST /api/auth/register → AuthController.register
   b. guards (JwtAuthGuard : route @Public → passe ; ThrottlerGuard : compte les essais)
   c. paramètres de la méthode : register(@Body() body: RegisterDto)
        → req.body passe par le ValidationPipe (règles de RegisterDto) → 400 si invalide
   d. AuthController.register → AuthService.register → Prisma → PostgreSQL
                                    │
                                    ▼
 RÉPONSE   201 + {"id":1,"email":...,"userName":...}   → reçue par apiFetch → la page l'affiche
```

---

## 1. Une requête HTTP contient deux informations distinctes

| Partie | Exemple | Rôle |
|---|---|---|
| **Le verbe + l'adresse** | `POST /api/auth/register` | Dire au serveur **quelle action** exécuter (quelle méthode de contrôleur) |
| **Le corps** (*body*) | `{"email":"jen@test.fr", ...}` | Les **données** à transmettre à cette action |

**Analogie** : une lettre. L'**adresse sur l'enveloppe** dit à qui la remettre ; le **contenu** est ce que le
destinataire lit. Le facteur ne lit pas la lettre pour savoir où la porter : **le corps ne sert jamais à choisir la méthode**.

Ce qui part réellement sur le réseau :
```
POST /api/auth/register HTTP/1.1          ← 1re ligne : le verbe + l'adresse
Host: localhost:8443                      ← les en-têtes
Content-Type: application/json
Cookie: access_token=…                    (si l'utilisateur en a déjà un ; ajouté automatiquement par le navigateur)

{"email":"jen@test.fr","userName":"jen","password":"Abcdefg1"}   ← le corps
```

Les verbes courants : **GET** (lire), **POST** (créer / déclencher une action), **PUT/PATCH** (modifier), **DELETE** (supprimer).

---

## 2. Qui écrit le verbe et l'adresse ? Le code du frontend

C'est le **développeur du front** qui les écrit dans le code de la page. Quand l'utilisateur clique, le formulaire
appelle une fonction qui **fabrique la requête** :

```ts
// dans la page d'inscription, à l'envoi du formulaire (pseudo-code)
apiFetch("/auth/register", {
  method: "POST",                                     // le VERBE
  body: JSON.stringify({ email, userName, password }) // le CORPS
});
```

`apiFetch` (`frontend/src/lib/api.ts`) ajoute le préfixe et appelle **`fetch`**, la fonction du **navigateur** qui
envoie une requête HTTP :
```ts
const API_URL = "/api";
fetch(`${API_URL}${path}`, { ...options, credentials: "include", headers: { "Content-Type": "application/json" } })
// "/api" + "/auth/register" = "/api/auth/register"   ← l'ADRESSE
```
- L'adresse est **relative** (`/api/...`, sans `http://localhost:3000`) : elle part vers le site sur lequel on se trouve.
  Le front n'a pas besoin de connaître l'adresse du backend.
- `credentials: "include"` : le navigateur joint les **cookies** à la requête (dont `access_token`).
- `Content-Type: application/json` : dit au backend que le corps est du JSON (Express le transforme alors en objet `req.body`).

**Pendant mes tests**, je jouais le rôle du front : avec
`wget --post-data='{...}' http://localhost:3000/api/auth/register`, j'écrivais **à la main** le verbe
(`--post-data` implique un POST), l'adresse et le corps.

> État au 2026-11-09 : le front n'appelle pas encore les routes d'auth (seule la page *Friends* utilise `apiFetch`).
> Brancher les formulaires d'inscription et de connexion reste à faire côté front.

---

## 3. La porte d'entrée : nginx (prod) ou Vite (dev)

Le navigateur ne parle **jamais directement** au backend :
- **en prod** : `https://localhost:8443` → **nginx** → `location /api/` → `proxy_pass http://backend:3000` ;
- **en dev** : `http://localhost:5173` → **Vite** → proxy `/api` → `http://backend:3000`.

Le même code front (adresses relatives) fonctionne donc dans les deux cas.

---

## 4. Comment NestJS trouve la bonne méthode

**Au démarrage**, NestJS parcourt les contrôleurs et construit une **table des routes** à partir des décorateurs :
```
setGlobalPrefix('api') + @Controller('auth') + @Post('register')  →  POST /api/auth/register  →  AuthController.register
```
C'est la liste affichée dans les logs : `Mapped {/api/auth/register, POST} route`.

**À chaque requête**, NestJS :
1. cherche **le verbe + l'adresse** dans sa table → trouve la méthode (sinon **404**) ;
2. fait passer la requête par les **guards** (droit d'accès, limite d'essais) ;
3. regarde les **paramètres** de la méthode : `@Body() body: RegisterDto` = « mets le corps ici, vérifié avec `RegisterDto` » ;
4. fait valider le corps par le **ValidationPipe**, puis appelle la méthode.

---

## 5. Le contrat d'API

Le front doit utiliser **exactement** le verbe et l'adresse déclarés par le back, et envoyer un corps conforme au DTO.
Cet accord s'appelle le **contrat d'API**. Pour l'auth (ticket #9) :

| Verbe + adresse | Corps attendu | Réponse |
|---|---|---|
| `POST /api/auth/register` | `{ email, userName, password }` | 201 + l'utilisateur · 400 · 409 · 429 |
| `POST /api/auth/login` | `{ email, password }` | 200 + cookie `access_token` · 400 · 401 · 429 |
| `POST /api/auth/logout` | aucun | 204 + cookie effacé |
| `GET /api/auth/me` | aucun (le cookie suffit) | 200 + l'utilisateur · 401 |

Fixer ce contrat **à l'avance** (dans le ticket) permet au front et au back d'avancer **en parallèle**.
Les **codes HTTP** font partie du contrat : le front réagit au code (401 → renvoyer vers la page de connexion, 400 →
afficher les erreurs du formulaire), sans avoir à lire le message.

---

## 6. HTTP ou WebSocket ?

|                      | Requête HTTP (`fetch`)                     | WebSocket (`socket.io`)                                         |
|---|---|---|
| Fonctionnement       | Une question, une réponse, puis c'est fini | Une connexion **qui reste ouverte**, dans les deux sens         |
| Qui parle en premier | Toujours le **client**                     | Le **serveur** peut envoyer un message sans qu'on lui demande   |
| Passe par            | `location /api/`                           | `location /socket.io/` (en-têtes `Upgrade` / `Connection`)      |
| Dans le projet       | Inscription, connexion, profil, amis…      | Le **temps réel du quiz** : question suivante, scores en direct |

S'inscrire est une action ponctuelle : HTTP suffit. Les WebSockets servent quand le **serveur** doit prévenir les
joueurs **à n'importe quel moment**.

---

## 7. Questions pour me tester

1. Dans une requête, qu'est-ce qui permet à NestJS de choisir la méthode à appeler ? Et à quoi sert le corps ?
2. Qui décide que l'inscription se fait en `POST /api/auth/register` : le front ou le back ? Comment se mettent-ils d'accord ?
3. Pourquoi le front écrit-il `/api/auth/register` et pas `http://localhost:3000/api/auth/register` ?
4. Que répond le backend si le front envoie `POST /api/auth/signup` ? Pourquoi ?
5. Pourquoi l'inscription n'utilise-t-elle pas une WebSocket ?
6. Que fait `credentials: "include"`, et pourquoi est-ce indispensable pour `GET /api/auth/me` ?
