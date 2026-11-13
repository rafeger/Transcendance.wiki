# `backend/src/main.ts` : le démarrage du serveur

> Fiche d'une série (`notes/revisions backend/`, une fiche par fichier) : j'explique ce que j'ai compris, Claude corrige
> et précise. Objectif : savoir expliquer chaque ligne en soutenance et la modifier sans aide.

### Schéma : ce que fait `main.ts`, dans l'ordre

```
 docker compose démarre le conteneur backend
            │
            ▼
 ┌─────────────────────────────────────────────────────────────────────┐
 │ main.ts — fonction bootstrap()                                      │
 │                                                                     │
 │ 1. NestFactory.create(AppModule, { logger })                        │
 │       └─ construit toute l'appli à partir du module racine          │
 │          (Config, Prisma, Health, Auth…) + configure les logs       │
 │                                                                     │
 │ 2. app.set('trust proxy', 1)       → req.ip = vraie IP du client    │
 │ 3. app.use(cookieParser())         → req.cookies rempli             │
 │ 4. app.setGlobalPrefix('api')      → toutes les routes en /api/...  │
 │ 5. app.useGlobalPipes(Validation)  → DTO vérifiés avant contrôleur  │
 │ 6. app.listen(PORT du .env)        → le serveur écoute (port 3000)  │
 └─────────────────────────────────────────────────────────────────────┘
            │
            ▼
 Ensuite, pour CHAQUE requête qui arrive (déjà passée par nginx) :

  requête ──► middleware ──► guards ──────────────► pipe ─────────► contrôleur ──► service
              cookieParser   JwtAuthGuard (global)   ValidationPipe
              (req.cookies)  ThrottlerGuard (login,  (DTO)
                             register)
```

Les étapes 2 à 6 **configurent** l'application une seule fois, au démarrage.
Le bas du schéma montre ce qui se passe ensuite **à chaque requête**.

---

### 1.1 Les imports

On importe d'abord tout ce dont le code a besoin. Tout ne vient pas de NestJS :

| Import | D'où il vient | À quoi il sert |
|---|---|---|
| `NestFactory` | `@nestjs/core` (NestJS) | Fabriquer l'application |
| `ConfigService` | `@nestjs/config` (NestJS) | Lire les variables d'environnement |
| `ConsoleLogger`, `ValidationPipe` | `@nestjs/common` (NestJS) | Les logs, la validation des DTO |
| `AppModule` | `./app.module.js` (**notre code**) | Le module racine de l'application |
| `cookieParser` | `cookie-parser` (paquet **Express**, pas NestJS) | Lire les cookies |
| `type NestExpressApplication` | `@nestjs/platform-express` | **Seulement un type**, utile à TypeScript (disparaît à la compilation) |

---

### 1.2 `async function bootstrap()` et `await bootstrap()`

Tout le démarrage est rangé dans une fonction `bootstrap` (« amorçage »), lancée par la dernière ligne du fichier.

**Qu'est-ce qu'une fonction asynchrone ?**
Certaines opérations prennent du temps parce qu'elles **attendent** quelque chose d'extérieur : une base de données,
le réseau, un calcul lourd comme argon2. Node.js n'a qu'**un seul fil d'exécution** pour toutes les requêtes :
s'il restait bloqué à attendre, plus aucune autre requête ne serait traitée pendant ce temps.

- Une opération asynchrone renvoie tout de suite une **promesse** (`Promise`) : « le résultat arrivera plus tard ».
- `await` veut dire : « attends le résultat de cette promesse avant de passer à la ligne suivante » — **sans bloquer**
  le reste du programme : pendant l'attente, Node.js peut traiter d'autres choses.
- Une fonction qui utilise `await` doit être déclarée **`async`**. Elle renvoie elle-même une promesse.

Comparaison avec le C : c'est comme si, au lieu d'un `read()` bloquant, le programme disait « préviens-moi quand
les données sont là » et continuait à travailler en attendant (comme une boucle `poll()`/`select()`,
gérée automatiquement par Node.js).

Ici : `NestFactory.create(...)` et `app.listen(...)` prennent du temps → on les attend avec `await`,
dans une fonction `async`. La dernière ligne `await bootstrap();` lance le tout.

---

### 1.3 `NestFactory.create<NestExpressApplication>(AppModule, { logger: … })`

On crée **l'instance de l'application NestJS**. Les deux paramètres :

1. **`AppModule`** : le module racine. NestJS part de lui et suit ses `imports` pour construire
   **toute** l'application (ConfigModule, PrismaModule, HealthModule, AuthModule…), avec leurs contrôleurs et services.
2. **`{ logger: new ConsoleLogger({...}) }`** : la configuration des **logs** :
   - `prefix: 'MyQuiz'` : le nom affiché dans chaque ligne de log ;
   - `json: true` : chaque log est une ligne au format JSON (ce qu'on voit dans `make logs-backend-dev`) ;
   - `logLevels: ['log', 'warn', 'error', 'fatal']` : les niveaux affichés ; `debug` et `verbose` sont masqués.

**`<NestExpressApplication>`** : on précise à TypeScript que l'application tourne **sur Express**.
C'est ce qui autorise `app.set(...)` juste après, une fonction propre à Express.

---

### 1.4 `app.set('trust proxy', 1)`

Permet de récupérer **la vraie adresse IP du client** derrière nginx.

- En prod, toutes les requêtes arrivent au backend **depuis nginx** : sans ce réglage, `req.ip` serait l'IP de nginx
  pour tout le monde.
- nginx ajoute l'IP réelle du client (celle de la connexion, infalsifiable) **à la fin** de l'en-tête `X-Forwarded-For`.
- Le client peut aussi écrire lui-même un `X-Forwarded-For` (faux). Avec la valeur **`1`** (« faire confiance au
  premier intermédiaire, et à lui seul »), Express ne garde que **la dernière IP de la liste**, celle ajoutée par nginx.
  C'est elle qui devient `req.ip`.
- Utilisé par le **throttler**, qui compte les requêtes par IP.
- Sûr seulement parce que le backend **n'expose aucun port** : on ne peut le joindre que via nginx.

---

### 1.5 `app.use(cookieParser())`

Active un **middleware** Express : une fonction exécutée sur **chaque requête**, **avant** les guards et les contrôleurs.
Il lit l'en-tête brut `Cookie: access_token=…; autre=…`, le découpe, et range le résultat dans **`req.cookies`**.

- **Qui s'en sert** : le guard `JwtAuthGuard`, qui lit `req.cookies.access_token`.
- **Pas besoin pour poser un cookie** : le contrôleur utilise `res.cookie(...)`, qui fonctionne sans `cookie-parser`.

---

### 1.6 `app.setGlobalPrefix('api')`

Ajoute **`/api` devant toutes les routes** déclarées dans les contrôleurs :
`@Controller('auth')` + `@Post('login')` → **`/api/auth/login`**.

Attention : ce n'est pas lui qui décide **quelles requêtes arrivent** au backend. C'est **nginx**, avec
`location /api/`, qui transmet au backend les requêtes commençant par `/api/` (et Vite en dev, avec son proxy).
nginx transmet le chemin **tel quel** : les deux doivent donc être d'accord sur le préfixe.

Piège vécu : cette ligne supprimée par erreur → routes en `/health` au lieu de `/api/health` → healthcheck en 404 →
backend `unhealthy`. Les lignes `Mapped {...}` des logs au démarrage montrent les routes réelles.

---

### 1.7 `app.useGlobalPipes(new ValidationPipe({...}))`

Configure **un pipe global de validation**. Il ne reçoit pas « tout le trafic » : il s'applique aux paramètres décorés
(`@Body()`, `@Param()`, `@Query()`) **dont le type est une classe**, c'est-à-dire un DTO. Une route sans DTO n'est pas validée.

Pour chacun, il vérifie les règles du DTO (`@IsEmail`, `@Length`…) **avant** d'appeler le contrôleur ; en cas d'erreur,
il répond **400** et le contrôleur n'est jamais appelé.

- **`whitelist: true`** : **retire** les champs qui ne sont pas déclarés dans le DTO.
- **`forbidNonWhitelisted: true`** : au lieu de les retirer, **refuse la requête** (400). Ne fonctionne qu'avec `whitelist`.
  Exemple : `"role": "ADMIN"` envoyé à l'inscription → refusé.
- **`transform: true`** : la méthode du contrôleur reçoit une **vraie instance** du DTO, avec les **types convertis**
  (`"42"` → `42` pour un paramètre d'URL déclaré `number`).

---

### 1.8 `const config = app.get(ConfigService)` puis `await app.listen(config.getOrThrow('PORT'))`

- **`ConfigService`** sert à **lire les variables d'environnement**. Elles ne viennent pas d'un fichier lu par le backend :
  c'est **compose** qui les injecte dans le conteneur (`env_file: .env`). `ConfigModule` (déclaré dans `app.module.ts`)
  les charge et les **valide** au démarrage (`env.validation.ts`).
- **`app.get(ConfigService)`** récupère ce service dans le **conteneur d'injection de dépendances** de NestJS.
  On ne peut pas passer par un constructeur ici, car `bootstrap` n'est pas une classe.
- **`getOrThrow('PORT')`** : si la variable n'existe pas, il **lève une erreur** et l'application s'arrête, au lieu de
  tourner avec un problème silencieux. C'est un **deuxième filet de sécurité** : le premier est la validation
  de `ConfigModule`, qui a déjà bloqué le démarrage si `PORT` manquait.
- **`app.listen(...)`** démarre le serveur Express : l'application est prête à recevoir des requêtes.
  Le port n'est pas écrit en dur : il vient de `PORT` dans le `.env` (3000). Il écoute **dans le conteneur** ;
  depuis l'extérieur, on ne le joint que via nginx (`proxy_pass http://backend:3000`).

---

### 1.9 Questions pour me tester

1. Que se passe-t-il si on retire `await` devant `app.listen(...)` ?
2. Pourquoi l'ordre `cookieParser` → guard est-il important ?
3. Quelle différence entre `whitelist` seul et `whitelist` + `forbidNonWhitelisted` ?
4. Si `PORT` manque dans le `.env`, quelle ligne arrête le démarrage en premier ?
5. Pourquoi `trust proxy` vaut `1` et pas « tout croire » ?
