# Révision — `backend/src/auth/auth.controller.ts` : les routes de l'authentification

> Fiche d'une série (`notes/revisions backend/`, une fiche par fichier) : j'explique ce que j'ai compris, Claude corrige
> et précise. Objectif : savoir expliquer chaque ligne en soutenance et la modifier sans aide.

## Schéma : les 4 routes et ce qui s'exécute avant chacune

```
                     JwtAuthGuard     ThrottlerGuard   ValidationPipe   méthode du contrôleur  → service
                     (global)         (@UseGuards)     (DTO)
POST /register   →   @Public: passe → 5/min/IP      → RegisterDto    → register(body)        → authService.register
                                                                           ↳ réponse 201 + utilisateur
POST /login      →   @Public: passe → 5/min/IP      → LoginDto       → login(body, res)      → authService.login
                                                                           ↳ pose le cookie, 200 {"message":"Logged in"}
GET  /me         →   vérifie cookie →  (aucun)      →  (aucun DTO)   → me(req)               → authService.me(req.user.sub)
                     sinon 401                                             ↳ 200 + utilisateur
POST /logout     →   @Public: passe →  (aucun)      →  (aucun DTO)   → logout(res)
                                                                           ↳ efface le cookie, 204 (sans contenu)

(toutes préfixées par /api/auth : setGlobalPrefix('api') + @Controller('auth'))
```

---

## 1. Le rôle du contrôleur

Le contrôleur **déclare les routes** de l'authentification et **parle HTTP** : il reçoit la requête, choisit le code de
réponse, pose ou efface le cookie, et renvoie la réponse. Il **délègue** toute la logique (hachage, base, JWT) au
**service** : c'est un contrôleur **mince**.

**La table des routes** : au **démarrage** de l'application (`NestFactory.create`, pendant l'exécution — pas à la
compilation, qui ne fait que traduire le TypeScript en JavaScript), NestJS lit les décorateurs `@Controller` / `@Post` /
`@Get` de tous les contrôleurs et construit la liste des routes **existantes** (logs `Mapped {...}`).
Ce n'est pas une liste de routes « autorisées » : les autorisations sont le travail des **guards**.

**L'ordre, à chaque requête** : NestJS cherche le verbe + l'adresse dans sa table → trouve la méthode → passe par les
guards → fait valider le corps par le pipe → **appelle la méthode** avec l'instance validée → la méthode **transmet au
service**. Ce n'est pas le contrôleur qui choisit la méthode : c'est NestJS.

---

## 2. Les lignes du début

- **`@Controller('auth')`** : décorateur **fourni** par NestJS ; `'auth'` est **mon choix** : le préfixe de toutes les
  routes de la classe → `/api/auth/...`.
- **`export class AuthController`** : **ma** classe ; NestJS la reconnaît comme contrôleur grâce au décorateur.
- **`constructor(private readonly authService: AuthService) {}`** : **injection de dépendances**. NestJS crée
  `AuthService` et me le donne ; `private readonly` le range dans `this.authService`. Je n'écris jamais `new`.
- **`import type { Request, Response } from 'express'`** : on n'importe que les **types**, pour TypeScript.

---

## 3. Les 4 routes

### `POST /api/auth/register` — créer un compte
```ts
@Post('register')
@Public()
@UseGuards(ThrottlerGuard)
register(@Body() body: RegisterDto) {
  return this.authService.register(body);
}
```
- **Publique** : un visiteur sans compte doit pouvoir s'inscrire.
- **Limitée** à 5 tentatives par minute et par IP.
- Répond **201 Created** (le code par défaut d'un `@Post`) avec l'utilisateur créé (sans `passHash`).

### `POST /api/auth/login` — se connecter
```ts
@Post('login')
@HttpCode(200)
@Public()
@UseGuards(ThrottlerGuard)
async login(@Body() body: LoginDto, @Res({ passthrough: true }) res: Response) {
  const token = await this.authService.login(body);
  res.cookie('access_token', token, { httpOnly: true, secure: true, sameSite: 'lax', maxAge: 60 * 60 * 1000, path: '/' });
  return { message: 'Logged in' };
}
```
- **Publique** et **limitée**, comme `register`.
- **`@HttpCode(200)`** : un login ne crée rien → **200** au lieu du 201 par défaut.
- Le service renvoie le **jeton** ; le contrôleur le range dans un **cookie** ; le corps de la réponse **ne contient pas**
  le jeton (inaccessible au JavaScript de la page).

### `GET /api/auth/me` — qui est connecté ?
```ts
@Get('me')
me(@Req() req: Request & { user: JwtPayload }) {
  return this.authService.me(req.user.sub);
}
```
- **Protégée** (pas de `@Public`) : sans cookie valide, le guard répond **401** et la méthode n'est jamais appelée.
- C'est un **GET** : il **lit**, il ne modifie rien. Il répond à « **qui est connecté ?** ». Le front l'appellera au
  chargement des pages pour savoir s'il affiche « Se connecter » ou le pseudo.
  (Modifier son profil serait une **autre** route, ex. `PATCH /api/users/me`, dans un autre ticket.)
- **`req.user`** a été accroché par le guard après vérification du jeton ; **`req.user.sub`** = l'`id` de l'utilisateur,
  lu dans un jeton **signé**. On ne fait jamais confiance à un id envoyé par le client (faille IDOR).
- **`Request & { user: JwtPayload }`** : « une requête Express, **avec en plus** un champ `user` du type de mon jeton ».
- **Pas de throttler** : le front l'appellera souvent ; une limite à 5/min bloquerait des joueurs normaux.

### `POST /api/auth/logout` — se déconnecter
```ts
@Post('logout')
@Public()
@HttpCode(204)
logout(@Res({ passthrough: true }) res: Response) {
  res.clearCookie('access_token', { httpOnly: true, secure: true, sameSite: 'lax', path: '/' });
}
```
- **Efface le cookie** : `clearCookie` envoie un `Set-Cookie` avec une date d'expiration dans le passé.
- **Mêmes options** que pour la création (surtout `path`) : le navigateur identifie un cookie par son **nom + path**
  (+ domaine) ; sinon il croit que c'est un autre cookie et garde l'ancien.
- **Publique** : pour pouvoir effacer le cookie **même si le jeton a expiré** (sinon le guard répondrait 401).
- **`@HttpCode(204)`** : **No Content**, succès sans corps → pas de `return`.
- Limite (JWT sans état) : une **copie** du jeton reste valable jusqu'à son expiration (≤ 1 h).

---

## 4. Les décorateurs du fichier

| Décorateur | Fourni par | Rôle |
|---|---|---|
| `@Controller('auth')` | NestJS | Déclare la classe comme contrôleur, préfixe `/auth` |
| `@Post('…')` / `@Get('…')` | NestJS | Verbe + chemin de la route |
| `@HttpCode(n)` | NestJS | Change le **code de succès** (une réponse est toujours envoyée) : 200 pour login, 204 pour logout ; register garde 201 |
| `@Public()` | **moi** (`public.decorator.ts`) | Étiquette lue par le guard global : laisse passer sans jeton |
| `@UseGuards(ThrottlerGuard)` | NestJS + `@nestjs/throttler` | Ajoute un guard **à cette route seulement** (limite d'essais) |
| `@Body()` | NestJS | Remplit le paramètre avec le corps de la requête (validé par le DTO) |
| `@Req()` | NestJS | Donne la requête Express (pour lire `req.user`) |
| `@Res({ passthrough: true })` | NestJS | Donne la réponse Express (pour poser/effacer le cookie). **`passthrough: true`** : NestJS continue d'envoyer lui-même la réponse avec mon `return` ; sans lui, il considère que je gère tout, le `return` est ignoré et la requête reste **sans réponse** |

---

## 5. `async` ou pas ? (point clé)

`async` ne veut **pas** dire « on attend en permanence qu'un utilisateur se connecte ». Attendre les requêtes, c'est
**`app.listen()`** dans `main.ts`, et c'est valable pour **toutes** les routes.

`async` signifie seulement : **cette méthode a besoin d'attendre un résultat au milieu de son travail** (avec `await`).

| Méthode | `async` ? | Pourquoi |
|---|---|---|
| `login` | **oui** | Elle doit **utiliser** le jeton (pour poser le cookie) **avant** de répondre → `await this.authService.login(body)` → une méthode contenant `await` doit être `async` |
| `register` | non | Elle **renvoie directement** la promesse du service ; **NestJS attend lui-même** une promesse renvoyée, puis envoie le résultat |
| `me` | non | Même chose que `register` |
| `logout` | non | Rien à attendre : `clearCookie` est instantané |

La seule question à se poser : **la méthode a-t-elle besoin du résultat pour continuer ?**
(Rappel : une fonction asynchrone attend sans bloquer le serveur ; voir fiche `main.ts.md`, partie 1.2.)

---

## 6. Pourquoi le cookie est posé ici et pas dans le service

Le **service** fait la logique (vérifier le mot de passe, signer le jeton) et ne sait **rien** de HTTP. Le **contrôleur**
gère tout ce qui est HTTP : la requête, les codes, **les cookies**.
Intérêt : le même `authService.login()` pourrait servir à un autre « transport » (ex. une connexion WebSocket, où il n'y
a pas de cookie) sans être modifié.

Le cookie est posé dans l'en-tête de la **réponse** (`Set-Cookie`). C'est ensuite le **navigateur** qui le renverra
tout seul dans l'en-tête des **requêtes suivantes** (`Cookie`). Ses options de sécurité :

| Option | Effet | Protège contre |
|---|---|---|
| `httpOnly: true` | Illisible par le JavaScript de la page | Vol du jeton par **XSS** |
| `secure: true` | Envoyé seulement en HTTPS (appliqué par le navigateur ; nginx fait le HTTPS) | Interception sur le réseau |
| `sameSite: 'lax'` | Pas envoyé sur les POST venant d'autres sites | **CSRF** |
| `maxAge: 3 600 000` | 1 h en millisecondes, **même durée que le JWT** | Garder un cookie contenant un jeton expiré |
| `path: '/'` | Envoyé pour toutes les adresses du site | — |

---

## 7. À nettoyer avant la PR

- Ligne 8 : `Throttle` importé mais jamais utilisé.
- Ligne 9 : `UseGuards` à regrouper avec l'import de `@nestjs/common` (ligne 2).
- À partir de la ligne 35 : indentation de `me` et `logout` décalée.
- Commentaires très longs en fin de ligne → garder une phrase courte (le détail est dans cette fiche).

---

## 8. Questions pour me tester

1. Quelle est l'adresse complète de la route `me`, et d'où vient chacun de ses morceaux ?
2. Pourquoi `login` est-il `async` alors que `register` ne l'est pas ?
3. Que se passe-t-il si on retire `passthrough: true` de `login` ?
4. Pourquoi `logout` est-il `@Public()` ? Pourquoi `me` ne l'est-il pas ?
5. Quel code renvoie `register` en cas de succès, et pourquoi pas 200 ?
6. Modification en direct : ajouter le throttler à `logout`. Quelle ligne ajouter, et où ?
7. Modification en direct : passer la durée de connexion à 30 minutes. Quels **deux** fichiers modifier ?
