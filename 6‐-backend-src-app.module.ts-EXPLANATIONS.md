# `backend/src/app.module.ts` : le module racine

> Fiche d'une série (`notes/revisions backend/`, une fiche par fichier) : j'explique ce que j'ai compris, Claude corrige
> et précise. Objectif : savoir expliquer chaque ligne en soutenance et la modifier sans aide.

## Schéma : l'arbre des modules de l'application

```
main.ts : NestFactory.create(AppModule)
                    │
                    ▼
┌─────────────────────────── AppModule (racine) ───────────────────────────┐
│ controllers: AppController   → GET /api , GET /api/ping                   │
│ providers:   AppService                                                   │
│ imports:                                                                  │
│                                                                           │
│  ┌ ConfigModule.forRoot ┐  ┌ PrismaModule @Global ┐  ┌ HealthModule ────┐ │
│  │ isGlobal: true       │  │ PrismaService        │  │ HealthController │ │
│  │ validate (env)       │  │ (exporté, dispo      │  │ → GET /api/health│ │
│  │ → ConfigService      │  │  partout)            │  │ HealthService    │ │
│  │   dispo partout      │  └──────────┬───────────┘  └────────┬─────────┘ │
│  └──────────┬───────────┘             │ SQL                   │ SELECT 1   │
│             │                         ▼                       ▼           │
│             │                    PostgreSQL ◄────────────────┘            │
│             │                                                             │
│  ┌──────────┴──────────────── AuthModule ───────────────────────────────┐ │
│  │ imports: JwtModule (secret via ConfigService), ThrottlerModule       │ │
│  │ controllers: AuthController → /api/auth/register, login, logout, me  │ │
│  │ providers: AuthService (argon2, Prisma, JWT)                         │ │
│  │            APP_GUARD → JwtAuthGuard  (s'applique à TOUTE l'appli)    │ │
│  └──────────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────────────────────┘
```

---

## 1. Qu'est-ce qu'un module ?

Un **module** regroupe les **contrôleurs** et les **services** d'une même famille de fonctionnalités
(l'authentification, la santé du backend, l'accès à la base…). Il se déclare avec le décorateur **`@Module({...})`** :

| Propriété | Contenu |
|---|---|
| `imports` | Les **autres modules** dont celui-ci a besoin |
| `controllers` | **Ses** contrôleurs (les routes HTTP) |
| `providers` | **Ses** services (la logique), que NestJS crée et injecte |
| `exports` | Ceux de ses services qu'il **partage** avec les modules qui l'importent |

**Encapsulation** : les services d'un module sont **privés par défaut**. Un autre module ne peut les utiliser que
s'ils sont **exportés** (et que le module est importé), ou si le module est déclaré **`@Global()`**.

---

## 2. Le rôle de `AppModule`

`AppModule` est le **module racine** : c'est lui que `main.ts` passe à `NestFactory.create`. NestJS part de lui et
suit ses `imports` pour construire **toute** l'application.

La classe `export class AppModule {}` est **vide** : toute l'information est dans le décorateur `@Module({...})`.

Il déclare :
- **`imports`** : ConfigModule, PrismaModule, HealthModule, AuthModule ;
- **`controllers: [AppController]`** : ses propres routes de test, `GET /api` (fermée par le guard) et `GET /api/ping` (`@Public()`) ;
- **`providers: [AppService]`** : le service utilisé par `AppController`.

---

## 3. Les modules importés

### `ConfigModule.forRoot({ isGlobal: true, validate })`
Gère les **variables d'environnement**.
- **`forRoot(...)`** : on configure ce module **une seule fois, à la racine**, en lui passant des options.
- **`isGlobal: true`** : `ConfigService` est disponible **dans tous les modules** sans réimporter `ConfigModule`.
  C'est pour ça que `AuthModule` (secret du JWT) et `PrismaService` (`DATABASE_URL`) peuvent l'utiliser.
- **`validate`** : la fonction de `config/env.validation.ts`. Elle vérifie les variables **au démarrage**
  (`NODE_ENV`, `PORT`, `DATABASE_URL`, `JWT_SECRET` ≥ 32 caractères) et **bloque le lancement** si l'une manque ou est
  invalide (*fail fast*). Vécu : backend lancé sur le Mac au lieu du conteneur → aucune variable → démarrage bloqué
  avec la liste de toutes les variables manquantes.
- Les variables ne viennent pas d'un fichier `.env` dans le conteneur (il n'y en a pas) : c'est **compose** qui les injecte
  (`env_file`). `ConfigModule` lit l'environnement du processus (et un `.env` seulement s'il en trouve un).

### `PrismaModule`
Fournit **`PrismaService`**, le client Prisma connecté à PostgreSQL.
- **Prisma est un ORM** (*Object-Relational Mapping*) : une bibliothèque qui traduit des appels TypeScript
  (`prisma.user.create(...)`) en **requêtes SQL**, et les résultats SQL en objets TypeScript.
- Prisma n'est **pas un middleware** : dans notre code, un *middleware* est une fonction Express exécutée sur chaque
  requête (comme `cookieParser`).
- Déclaré **`@Global()`** et `PrismaService` **exporté** : disponible dans tous les modules sans importer `PrismaModule`.

### `HealthModule`
Expose **`GET /api/health`** (`@Public()`), qui fait un `SELECT 1` en base et répond `{"status":"ok","database":"up"}`
(ou 503 si la base ne répond pas). Le **healthcheck du compose** l'appelle toutes les 5 secondes : le backend n'est
`healthy` que si la base répond, et nginx attend cet état pour démarrer.

### `AuthModule`
Gère l'**inscription**, la **connexion**, la **déconnexion** et **`/me`**. Il contient aussi :
- la **configuration du JWT** (`JwtModule.registerAsync` : secret lu via `ConfigService`, HS256, 1 h) ;
- la **configuration du throttler** (`ThrottlerModule.forRoot` : 5 requêtes / minute) ;
- l'enregistrement du **guard global** (`{ provide: APP_GUARD, useClass: JwtAuthGuard }`) : déclaré dans `AuthModule`
  (là où `JwtService` existe), il s'applique pourtant à **toutes** les routes de l'application.

---

## 4. Les commentaires du fichier

- **Ligne 18, *« PrismaModule needs ConfigModule so order matters »*** : à ma connaissance, l'**ordre** des `imports`
  ne compte pas pour l'injection : NestJS construit d'abord le graphe complet des modules, puis crée les services dans
  le bon ordre. **À vérifier** (doc NestJS, *Modules*) ou à demander à la collègue qui l'a écrit.
- **Ligne 22, *« loads .env file »*** : inexact dans le conteneur (voir ConfigModule ci-dessus).

---

## 5. Questions pour me tester

1. Pourquoi `AuthService` peut-il utiliser `PrismaService` sans que `AuthModule` importe `PrismaModule` ?
2. Que se passerait-il si on retirait `isGlobal: true` de `ConfigModule` ?
3. Le guard global est déclaré dans `AuthModule` : pourquoi protège-t-il aussi `GET /api` d'`AppController` ?
4. Si on oublie d'ajouter un nouveau `QuizModule` aux `imports` d'`AppModule`, que se passe-t-il pour ses routes ?
5. Quelle différence entre un ORM comme Prisma et un middleware comme `cookieParser` ?
