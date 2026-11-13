# `backend/src/auth/auth.module.ts` : l'assemblage du module d'authentification

> Fiche d'une série (`notes/revisions backend/`, une fiche par fichier) : j'explique ce que j'ai compris, Claude corrige
> et précise. Objectif : savoir expliquer chaque ligne en soutenance et la modifier sans aide.

## Schéma : ce que le module assemble

```
                            ┌──────────────────────── AuthModule ────────────────────────┐
  importé par AppModule ──► │                                                            │
                            │ imports                                                    │
                            │   JwtModule.registerAsync ── lit JWT_SECRET via ConfigService (global)
                            │     → fournit JwtService (secret, HS256, 1 h)              │
                            │   ThrottlerModule.forRoot ── 5 requêtes / 60 000 ms        │
                            │     → fournit la config utilisée par ThrottlerGuard        │
                            │                                                            │
                            │ controllers                                                │
                            │   AuthController  (/api/auth/register, login, logout, me)  │
                            │       │ reçoit par injection                               │
                            │       ▼                                                    │
                            │ providers                                                  │
                            │   AuthService ◄── JwtService, PrismaService (global)       │
                            │   APP_GUARD → JwtAuthGuard ◄── JwtService, Reflector       │
                            │       └─► guard GLOBAL : s'applique à TOUTE l'application  │
                            └────────────────────────────────────────────────────────────┘
```

---

## 1. Le rôle du module

`AuthModule` **regroupe** les pièces de l'authentification (son contrôleur, son service, son guard) et **configure**
les modules extérieurs dont elles ont besoin (JWT, throttler). Il est importé par `AppModule`, ce qui le branche à
l'application.

L'ordre des clés dans `@Module({...})` (`providers`, `controllers`, `imports`) n'a pas d'importance.
Il n'y a pas d'`exports` : `AuthService` n'est utilisé nulle part ailleurs (à ajouter si un autre module en a besoin un jour).

---

## 2. `providers` : le service et le guard global

```ts
providers: [AuthService, { provide: APP_GUARD, useClass: JwtAuthGuard }],
```

- **`AuthService`** : le service de la logique (argon2, Prisma, JWT). NestJS le crée et l'injecte dans `AuthController`.
- **`{ provide: APP_GUARD, useClass: JwtAuthGuard }`** : **enregistre le guard global**.
  - `provide` = **sous quel nom** on fournit quelque chose ; `APP_GUARD` est un nom **réservé** de NestJS : tout ce qui
    est fourni sous ce nom devient un guard **pour toute l'application**.
  - `useClass` = **quoi** fournir : une instance de `JwtAuthGuard`.
  - **Pourquoi ici et pas dans `AppModule`** : le guard a besoin de `JwtService`, configuré **dans ce module**.
    NestJS sait ainsi le construire. Il s'applique pourtant à **toutes** les routes (`/api/ping`, `/api/health`…).
  - Même mécanique `provide` / `useClass` / `useValue` que dans les tests (faux `PrismaService`).

---

## 3. `controllers`

```ts
controllers: [AuthController],
```
Déclare le contrôleur : sans cette ligne, NestJS **ne crée pas ses routes** (404).
Piège vécu : `AuthController` rangé dans `providers` → aucune route.

---

## 4. `imports` : la configuration du JWT

```ts
JwtModule.registerAsync({
  inject: [ConfigService],
  useFactory: (config: ConfigService) => ({
    secret: config.getOrThrow<string>('JWT_SECRET'),
    signOptions: { expiresIn: '1h', algorithm: 'HS256' },
    verifyOptions: { algorithms: ['HS256'] },
  }),
}),
```

- **Ce que ça fournit** : `JwtService`, utilisé par `AuthService` (pour **signer** au login) et par `JwtAuthGuard`
  (pour **vérifier** à chaque requête). Les deux utilisent donc **la même configuration**.
- **`registerAsync` + `useFactory`** : le secret n'est connu **qu'au démarrage**, une fois `ConfigModule` chargé.
  On donne à NestJS une **fonction** (`useFactory`) qu'il appellera à ce moment-là pour construire la configuration,
  au lieu d'une valeur fixe écrite dans le code.
- **`inject: [ConfigService]`** : la liste des services que NestJS passe en paramètres à cette fonction
  (`ConfigService` est disponible car `ConfigModule` est global).
- **`secret: config.getOrThrow('JWT_SECRET')`** : le secret de signature, lu dans l'environnement (`.env` injecté par
  compose) ; **erreur au démarrage** s'il manque (en plus de la validation ≥ 32 caractères de `env.validation.ts`).
- **`signOptions`** (à la **signature**, au login) :
  - `expiresIn: '1h'` : ajoute la date `exp` dans le jeton → valable 1 heure (même durée que le `maxAge` du cookie,
    dans le contrôleur : **les deux doivent être modifiés ensemble**) ;
  - `algorithm: 'HS256'` : l'algorithme de **signature** (HMAC-SHA256), **pas de chiffrement** : le contenu du jeton
    reste lisible par tous ; la signature garantit seulement qu'il n'a **pas été modifié**.
- **`verifyOptions: { algorithms: ['HS256'] }`** (à la **vérification**, dans le guard) : on **impose** l'algorithme
  accepté. Un jeton qui annonce lui-même un autre algorithme (ex. `alg: none`, « pas de signature ») est refusé.

---

## 5. `imports` : la configuration du throttler

```ts
ThrottlerModule.forRoot([{ ttl: 60_000, limit: 5 }]),
```

- **`ttl: 60_000`** : la **durée de la fenêtre**, en **millisecondes** → 60 000 ms = **1 minute**.
  Le `_` est un **séparateur de milliers** pour la lecture (JavaScript l'ignore) : `60_000` = `60000`.
- **`limit: 5`** : **5 requêtes** maximum par fenêtre, par IP et par route. Au-delà → **429 Too Many Requests**.
- **`forRoot`** ne fait que **définir** les limites. Elles ne s'appliquent **qu'aux routes** qui portent
  `@UseGuards(ThrottlerGuard)` : `register` et `login` (pas `/me`, appelé souvent par le front).
- La vraie IP du client (et non celle de nginx) est connue grâce à `trust proxy` (`main.ts`) et `X-Forwarded-For` (nginx).

---

## 6. Questions pour me tester

1. Pourquoi `JwtModule.registerAsync` et pas `JwtModule.register({ secret: '…' })` ?
2. Que veut dire `APP_GUARD`, et pourquoi le guard est-il déclaré ici plutôt que dans `AppModule` ?
3. HS256 est-il un algorithme de chiffrement ? Que garantit-il exactement ?
4. À quoi sert `verifyOptions`, alors que `signOptions` précise déjà l'algorithme ?
5. Que vaut `ttl: 60_000`, et pourquoi le `_` ?
6. Le throttler est configuré ici : pourquoi ne s'applique-t-il pas à `/me` ?
7. Modification en direct : passer à 3 tentatives toutes les 2 minutes. Quelle ligne, quelles valeurs ?
