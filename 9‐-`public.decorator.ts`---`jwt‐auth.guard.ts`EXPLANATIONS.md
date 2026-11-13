# `public.decorator.ts` + `jwt-auth.guard.ts` : l'étiquette et le vigile

> Fiche d'une série (`notes/revisions backend/`, une fiche par fichier) : j'explique ce que j'ai compris, Claude corrige
> et précise. Objectif : savoir expliquer chaque ligne en soutenance et la modifier sans aide.

## Schéma : ce que fait le guard pour chaque requête

```
requête ──► JwtAuthGuard.canActivate(context)            (guard GLOBAL : s'exécute pour TOUTES les routes)
              │
              ├─ 1. La route (ou son contrôleur) porte-t-elle l'étiquette @Public() ?   (Reflector)
              │       └─ OUI → return true → la requête passe, SANS lire le cookie ni vérifier de jeton
              │
              ├─ 2. NON → lire le cookie : req.cookies.access_token                     (rempli par cookie-parser)
              │       └─ pas de cookie → 401
              │
              ├─ 3. jwt.verifyAsync(token) : signature (JWT_SECRET) + algorithme (HS256) + date d'expiration
              │       └─ un des trois est faux → 401 (sans dire lequel)
              │
              └─ 4. OK → req.user = { sub, iat, exp }    → return true → la requête continue
                                                                (ThrottlerGuard éventuel → pipe → contrôleur)
```

**Analogie** : `@Public()` est un panneau « entrée libre » posé sur certaines portes ; le guard est le vigile.
Devant chaque porte, il regarde d'abord s'il y a le panneau ; sinon, il demande le badge (le jeton) et le vérifie.

---

## 1. Le partage des rôles

| Fichier | Rôle | Analogie |
|---|---|---|
| `public.decorator.ts` | **Fabrique l'étiquette** `@Public()`. Elle ne fait **rien** toute seule | Le panneau « entrée libre » |
| `jwt-auth.guard.ts` | **Lit l'étiquette**, puis si besoin **vérifie le jeton** et laisse passer ou bloque | Le vigile |

Point clé : **une route `@Public()` passe SANS aucune vérification de jeton**. C'est voulu : `register` et `login`
doivent être accessibles à quelqu'un qui **n'a pas encore** de jeton. Le JWT n'est vérifié **que** pour les routes
**sans** `@Public()`.

---

## 2. `public.decorator.ts`

```ts
import { SetMetadata } from '@nestjs/common';

export const IS_PUBLIC_KEY = 'isPublic';
export const Public = () => SetMetadata(IS_PUBLIC_KEY, true);
```

- **`SetMetadata(clé, valeur)`** : fonction **fournie** par NestJS qui **colle une information** (une *métadonnée*) sur
  une méthode ou une classe. Ici : `isPublic = true`.
- **`IS_PUBLIC_KEY`** est **exporté** pour que le guard lise **exactement la même clé**. Une faute de frappe dans une
  chaîne écrite deux fois rendrait l'étiquette invisible, **sans aucune erreur**.
- **`Public` est une fonction qui renvoie un décorateur** : d'où les parenthèses, `@Public()`, comme `@Post()`.
- Cette étiquette **ne fait rien seule** : tant que personne ne la lit, elle n'a aucun effet.

---

## 3. `jwt-auth.guard.ts`, ligne par ligne

### Le type du contenu du jeton
```ts
export interface JwtPayload {
  sub: number;
}
```
**Mon** type : il décrit ce que **j'ai mis** dans le jeton au login (`signAsync({ sub })`). Une `interface` suffit
ici : on n'en a besoin que pour TypeScript (pas de décorateurs à lire à l'exécution).
**Il doit rester aligné avec `signAsync`** : quand `role` a été supprimé (2026-11-09), il fallait aussi le retirer ici,
sinon le type annonce un champ que le jeton ne contient plus (`req.user.role` vaudrait `undefined`, sans erreur TypeScript).

### La classe et son contrat
```ts
@Injectable()
export class JwtAuthGuard implements CanActivate {
  constructor(private readonly jwt: JwtService, private readonly reflector: Reflector) {}
```
- **`@Injectable()`** : NestJS peut créer cette classe et lui injecter ses dépendances.
- **`implements CanActivate`** : le **contrat** d'un guard. Il impose une méthode `canActivate` qui répond
  **`true`** (la requête passe) ou **lance une exception** (la requête est bloquée).
- **Dépendances injectées** : `JwtService` (vérifier le jeton) et **`Reflector`** (lire les étiquettes posées par `SetMetadata`).

### Étape 1 : la route est-elle publique ?
```ts
const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC_KEY, [
  context.getHandler(),
  context.getClass(),
]);
if (isPublic) {
  return true;
}
```
- **`context`** (`ExecutionContext`) décrit **la requête en cours** et **la route visée**.
- **`getHandler()`** = la **méthode** du contrôleur visée ; **`getClass()`** = son **contrôleur**.
- **`getAllAndOverride`** cherche l'étiquette sur la méthode **puis** sur la classe → `@Public()` fonctionne posé sur
  une seule route **ou** sur tout un contrôleur.
- Si l'étiquette est trouvée → **on laisse passer tout de suite**, sans rien vérifier.

### Étape 2 : lire le cookie
```ts
const req = context.switchToHttp().getRequest<Request & { user?: JwtPayload }>();
const token: string | undefined = req.cookies?.access_token;
if (!token) {
  throw new UnauthorizedException();
}
```
- **`switchToHttp()`** : un guard peut servir pour HTTP ou pour des WebSockets ; on précise qu'on veut la requête **HTTP**.
- **`Request & { user?: JwtPayload }`** : une requête Express, avec **en plus** un champ `user` (le `?` : pas encore rempli).
- **`req.cookies?.access_token`** : le cookie, découpé par **`cookie-parser`** (activé dans `main.ts`). `?.` évite de
  planter si `cookies` n'existe pas.
- **Pas de cookie → 401.**

### Étape 3 : vérifier le jeton, étape 4 : l'accrocher à la requête
```ts
try {
  req.user = await this.jwt.verifyAsync<JwtPayload>(token);
} catch {
  throw new UnauthorizedException();
}
return true;
```
- **`verifyAsync`** vérifie **trois choses**, avec la configuration de `JwtModule` (dans `auth.module.ts`) :
  1. la **signature**, recalculée avec `JWT_SECRET` → un jeton modifié (ex. `"sub":1` remplacé par `"sub":2` pour se faire passer pour un autre) est refusé ;
  2. l'**algorithme** : seulement **HS256** (`verifyOptions`) → parade à l'attaque `alg: none` ;
  3. la **date d'expiration** (`exp`) → un jeton de plus d'1 h est refusé.
- Si l'une échoue, `verifyAsync` lève une erreur → **401**, **sans dire laquelle** (message générique).
- **`req.user = …`** : le contenu vérifié du jeton est **accroché à la requête**. Les contrôleurs le lisent ensuite
  (`/me` utilise `req.user.sub`) **sans** relire le cookie ni revérifier la signature.
- **`return true`** : la requête continue vers la suite (ThrottlerGuard éventuel, pipe, contrôleur).
- `async` / `await` : `verifyAsync` renvoie une promesse ; on attend son résultat pour savoir si on laisse passer.

---

## 4. Ce qui n'est pas dans ces fichiers mais fait marcher le tout

- **Le guard devient global** grâce à `{ provide: APP_GUARD, useClass: JwtAuthGuard }` dans **`auth.module.ts`**.
  Déclaré là (où `JwtService` est configuré), il s'applique pourtant à **toutes** les routes de l'application.
- **Sécurité par défaut (*fail closed*)** : tout est fermé, on **ouvre** les routes une par une avec `@Public()`.
  Un oubli donne une route **fermée** (bug visible, 401), jamais une route **ouverte** par erreur.
  Routes publiques actuelles : `register`, `login`, `logout`, `/api/health`, `/api/ping`.
- **L'ordre** : le guard global passe **avant** les guards de route (`ThrottlerGuard` sur `login` / `register`),
  qui passent **avant** le pipe de validation, puis le contrôleur.
- **Piège vécu** : `/api/health` doit être `@Public()`, sinon le healthcheck reçoit 401 → backend `unhealthy` → nginx
  ne démarre pas.

---

## 4 bis. Ce que le guard couvre, et ses limites

### HTTP : toutes les routes, même celles des coéquipier·es
Le guard est **global** (`APP_GUARD`) : il s'exécute pour **toutes les routes de tous les contrôleurs**, y compris celles
écrites plus tard par l'équipe, **sans qu'ils aient rien à ajouter**. Une nouvelle route est **fermée par défaut**.
Ce qu'ils doivent quand même savoir :
- pour **ouvrir** une route : poser `@Public()` (sinon 401) ;
- le guard fait l'**authentification** (*qui es-tu ?*), **pas l'autorisation** (*as-tu le droit ?*) : pour « mon profil »,
  « mes parties », utiliser **`req.user.sub`**, jamais un id envoyé par le client (faille **IDOR**).

### WebSockets : PAS protégées en l'état
Vérifié dans la doc NestJS ([websockets/guards](https://docs.nestjs.com/websockets/guards),
[gateways](https://docs.nestjs.com/websockets/gateways), 2026-11-10) :

| Point | Ce que dit la doc | Conséquence pour nous |
|---|---|---|
| Le guard global s'applique-t-il aux **gateways** (l'équivalent des contrôleurs pour les WebSockets) ? | Oui : *« Global guards registered with `app.useGlobalGuards()` or the `APP_GUARD` token apply to gateways as well »* | Il tournera sur les messages WebSocket |
| **Quand** tourne-t-il ? | Sur les **messages** (`@SubscribeMessage`), pas à la **connexion**. `handleConnection()` « n'est pas une barrière » | Un client **sans jeton** peut **ouvrir** la connexion et rester connecté |
| Comment refuser **dès la connexion** ? | Un **middleware socket.io** : `server.use()` dans `afterInit()` | Mécanisme à écrire dans la gateway |
| Quelle exception ? | `WsException` (de `@nestjs/websockets`), pas `HttpException` | Notre `UnauthorizedException` n'est pas adaptée |

**Pourquoi notre guard ne marche pas tel quel** : il fait `switchToHttp()` et lit `req.cookies`. En WebSocket, il n'y a
**ni requête Express, ni `cookie-parser`** : le cookie est dans les **en-têtes de la poignée de main** (*handshake* : la
première requête HTTP qui ouvre la connexion). Avec le code actuel, chaque message serait probablement refusé.

**La bonne nouvelle** : le navigateur envoie **le même cookie `access_token`** à l'ouverture de la WebSocket, et on peut
le vérifier avec **le même `JwtService`**. Principe (à coder par la personne du temps réel) :
1. **à la connexion** : lire le cookie dans le handshake → vérifier le JWT → sinon **déconnecter** ;
2. **ranger l'utilisateur** sur le socket (l'équivalent de `req.user`) ;
3. chaque message utilise **cet** utilisateur, jamais un id envoyé dans le message.

> **À signaler** au coéquipier du temps réel **avant** qu'il écrive sa gateway en se croyant protégé.

---

## 5. Deux requêtes, étape par étape

**`GET /api/auth/me` sans cookie**
1. Étiquette `@Public()` sur `me` ou sur `AuthController` ? **Non**.
2. `req.cookies.access_token` → **absent** → **401**. La méthode `me` n'est jamais appelée.

**`POST /api/auth/login` sans cookie**
1. Étiquette `@Public()` sur `login` ? **Oui** → `return true` immédiatement (le cookie n'est même pas regardé).
2. La requête continue : `ThrottlerGuard` (5/min) → `ValidationPipe` (`LoginDto`) → `AuthController.login`, qui
   vérifie le mot de passe et **pose le cookie** avec un JWT valide pour les requêtes suivantes.

---

## 6. Questions pour me tester

1. Que se passe-t-il pour `GET /api/auth/me` avec un cookie contenant un jeton expiré ? À quelle ligne ?
2. Un utilisateur modifie `"sub":1` en `"sub":2` dans son jeton : à quelle étape est-il arrêté, et pourquoi ?
3. Pourquoi lit-on l'étiquette sur la méthode **et** sur la classe ?
4. Si je retire `@Public()` de `/api/health`, que se passe-t-il au prochain `make dev` ?
5. Pourquoi est-il plus sûr de tout fermer par défaut que de tout ouvrir ?
6. Que contient `req.user` après le guard, et qui s'en sert ?
7. Modification en direct : rendre **tout** `AppController` public d'un coup. Où poser `@Public()` ?
8. Comment déconnecter **tous** les utilisateurs d'un coup, alors que les JWT sont sans état ? (Changer `JWT_SECRET`.)
9. Un coéquipier ajoute `GET /api/quiz` : doit-il faire quelque chose pour qu'elle soit protégée ? Et pour qu'elle soit publique ?
10. Le guard est global : protège-t-il aussi les WebSockets ? Que se passe-t-il pour un client qui se connecte sans
    cookie et n'envoie aucun message ?
11. Authentification ou autorisation : que fait le guard, et que doit encore vérifier le code d'une route « modifier mon profil » ?
