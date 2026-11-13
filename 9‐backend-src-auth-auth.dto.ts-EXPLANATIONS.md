
# `backend/src/auth/auth.dto.ts` : les règles des données reçues

## Schéma : le trajet d'un corps de requête jusqu'au service

```
Le navigateur envoie :  POST /api/auth/register
                        Content-Type: application/json
                        {"email":"Jen@Test.fr","userName":"jen","password":"Abcdefg1","role":"ADMIN"}
        │
        ▼
 Deux informations différentes arrivent dans la requête :
   - l'ADRESSE + le VERBE : POST /api/auth/register   → sert à trouver QUELLE méthode appeler
   - le CORPS (body)      : {"email": ...}            → les données, qui seront passées à cette méthode
        │
        ▼
 1. Express lit le corps JSON ──────────►  req.body = { email, userName, password, role }   (objet brut)
        │
        ▼
 2. NestJS cherche la méthode dans sa TABLE DES ROUTES (construite au démarrage, cf. logs "Mapped {...}") :
      POST /api/auth/register  →  AuthController.register
        │
        ▼
 3. NestJS regarde les PARAMÈTRES de cette méthode :   register(@Body() body: RegisterDto)
        │   @Body()        → « remplis ce paramètre avec req.body »
        │   : RegisterDto  → « il doit respecter les règles de la classe RegisterDto »
        ▼
 ValidationPipe (global, main.ts)
        1. class-transformer : objet brut → instance de RegisterDto
        2. class-validator   : lit les décorateurs de chaque propriété, vérifie chaque champ
        3. whitelist + forbidNonWhitelisted : "role" n'est pas déclaré → REFUS
        │
        ├── une règle non respectée → 400 Bad Request (détail des erreurs), le contrôleur n'est PAS appelé
        │
        └── tout est valide → transform: true → l'instance validée est passée en paramètre
                                                 │
                                                 ▼
                                    AuthController.register(body) ──► AuthService.register(body)
```

---

## 1. Qu'est-ce qu'un DTO ?

**DTO = Data Transfer Object** (objet de transfert de données).

Dans notre backend, un DTO décrit **la forme des données qu'un client envoie au serveur** — le **corps de la requête** —
et **les règles** que chaque champ doit respecter. Il sert à **valider ce qui entre**.

Ce fichier en définit deux, pour le module d'authentification :
- **`RegisterDto`** : le corps attendu par `POST /api/auth/register` ;
- **`LoginDto`** : le corps attendu par `POST /api/auth/login`.

À ne pas confondre :
| Mécanisme | Contrôle | Où |
|---|---|---|
| **DTO + ValidationPipe** | ce qui **entre** (forme, format) | avant le contrôleur |
| **`select` de Prisma** | ce qui **sort** (jamais `passHash`) | dans le service |
| **Guard** | **qui a le droit** d'accéder à la route | avant le pipe |

---

## 2. Les règles, champ par champ

Les décorateurs (`@IsEmail()`…) viennent du paquet **`class-validator`**. Ils sont posés **sur chaque propriété** :
ce sont des **décorateurs de propriété**. Chacun ajoute une règle ; un champ doit respecter **toutes** ses règles.

### `RegisterDto`
| Champ | Règle | Pourquoi |
|---|---|---|
| `email` | `@IsEmail()` | Format d'adresse valide (ne vérifie **pas** qu'elle existe) |
| | `@MaxLength(254)` | Longueur maximale d'une adresse selon la norme |
| `userName` | `@IsString()` | Doit être une chaîne |
| | `@Length(3, 20)` | Entre 3 et 20 caractères |
| | `@Matches(/^[a-zA-Z0-9_-]+$/)` | Seulement lettres, chiffres, `_` et `-` (expression régulière : du début `^` à la fin `$`, au moins un caractère `+`) |
| `password` | `@IsStrongPassword({...})` | Au moins 8 caractères, 1 minuscule, 1 majuscule, 1 chiffre (pas de caractère spécial obligatoire) |
| | `@MaxLength(128)` | argon2 est volontairement lent : un mot de passe géant surchargerait le serveur |

### `LoginDto`
| Champ | Règle | Pourquoi |
|---|---|---|
| `email` | `@IsEmail()`, `@MaxLength(254)` | Comme à l'inscription |
| `password` | `@IsString()`, `@MaxLength(128)` | **Pas de règle de complexité** : au login on **vérifie** un mot de passe existant, on n'en **crée** pas (sinon on refuserait d'anciens mots de passe valides et on dévoilerait la règle). Mais `MaxLength` reste : `argon2.verify` est aussi lent que le hachage |

---

## 3. Deux détails de syntaxe

- **`export class RegisterDto`** et non `interface` : les décorateurs ont besoin d'une classe qui **existe pendant
  l'exécution**. Une `interface` TypeScript **disparaît à la compilation** : il n'y aurait plus rien sur quoi lire les règles.
- **`email!: string;`** : le `!` dit à TypeScript « ce champ sera rempli, ne réclame pas de valeur initiale ».
  C'est NestJS qui le remplit, à partir du corps de la requête. Sans le `!`, le mode strict du projet refuserait le champ.

---

## 4. Pourquoi ce fichier ne fait rien tout seul

`auth.dto.ts` **ne contient aucune instruction exécutée** : il **déclare** deux classes et leurs règles, c'est tout.
C'est une **liste de contrôle**, pas un contrôleur. Personne n'« appelle » ce fichier.

Au chargement, les décorateurs **enregistrent leurs règles** sur la classe (dans des *métadonnées*, des informations
attachées à la classe). Ces règles restent **inactives** tant que personne ne les lit.

Elles deviennent actives **seulement** quand une méthode de contrôleur déclare un paramètre de ce type :
```ts
register(@Body() body: RegisterDto)
```
Ce qui se passe alors :
1. **À la compilation**, l'option `emitDecoratorMetadata` (tsconfig) **conserve le type** du paramètre (`RegisterDto`),
   qui sinon disparaîtrait comme tous les types TypeScript.
2. **À chaque requête**, NestJS donne au `ValidationPipe` deux choses : la **valeur** (le corps brut) et son **type
   attendu** (`RegisterDto`).
3. Le pipe crée une instance de `RegisterDto`, **lit les règles** enregistrées sur la classe, et vérifie.

Sans contrôleur qui l'utilise, la classe est compilée mais **jamais lue** : aucune validation n'a lieu.
→ Le lien entre les fichiers : **`main.ts`** active le pipe, **`auth.dto.ts`** décrit les règles,
**`auth.controller.ts`** branche les deux avec `@Body() body: RegisterDto`.

---

## 5. Qu'est-ce que `@Body()` ?

**Le corps (*body*) d'une requête**, c'est son **contenu**, envoyé après les en-têtes. Pour un `POST` comme
`register` ou `login`, c'est l'objet JSON (`{"email": ..., "password": ...}`). Un `GET` n'a en général pas de corps :
ses informations sont dans l'adresse.

**`@Body()`** est un **décorateur de paramètre** fourni par NestJS (`@nestjs/common`). Il dit :
« **remplis ce paramètre avec le corps de la requête** ». Express a déjà transformé le texte JSON en objet
(grâce à l'en-tête `Content-Type: application/json`), NestJS le récupère et le fait passer par les pipes.

Les décorateurs de paramètre de la même famille :
| Décorateur | Ce qu'il fournit | Exemple |
|---|---|---|
| `@Body()` | Le corps entier | `{ email, password }` |
| `@Body('email')` | Un seul champ du corps | `"jen@test.fr"` |
| `@Param('id')` | Un morceau de l'adresse | `/api/users/42` → `"42"` |
| `@Query('page')` | Un paramètre après `?` | `/api/quiz?page=2` → `"2"` |
| `@Req()` / `@Res()` | La requête / la réponse Express entières | utilisés pour `req.user`, `res.cookie()` |

---

## 6. Les messages d'erreur : détaillés, et c'est voulu

- **`whitelist: true`** seul : les champs inconnus sont **retirés** en silence.
- **`forbidNonWhitelisted: true`** : au lieu de les retirer, la requête est **refusée** (400). Ex. `"role": "ADMIN"`.
- Le 400 du `ValidationPipe` est **détaillé** : il dit quel champ viole quelle règle. Exemple :
  ```json
  { "message": ["property role should not exist", "Password must be at least 8 characters long ..."],
    "error": "Bad Request", "statusCode": 400 }
  ```
  C'est **sans danger** : il ne parle que du **format** (ce que le client a envoyé), pas de ce que contient la base.
  Et il aide le front à afficher la bonne erreur.
- Les **messages génériques** sont ailleurs : dans le **service**, au login (`Invalid credentials`), pour ne pas
  révéler si un e-mail est inscrit. Ce sont deux sujets différents.

---

## 7. Pourquoi valider aussi côté backend ?

Le front valide déjà les formulaires, mais il **peut être contourné** : n'importe qui peut envoyer une requête avec
`curl`, un script ou les outils du navigateur. Le backend est le **seul point de contrôle fiable**.
Le sujet exige la validation **côté front ET côté back**. Les règles doivent être **les mêmes** des deux côtés.

---

## 8. Questions pour me tester

1. Que reçoit la méthode du contrôleur si le corps contient `"role": "ADMIN"` ? Et si on enlève `forbidNonWhitelisted` ?
2. Pourquoi `LoginDto` n'a-t-il pas `@IsStrongPassword` ? Pourquoi garde-t-il `@MaxLength(128)` ?
3. Si un contrôleur écrit `register(@Body() body: any)`, la validation a-t-elle lieu ? Pourquoi ?
4. Quelle différence entre `@Body()` et `@Param('id')` ?
5. Le 400 de validation dit précisément quel champ est faux : est-ce une fuite d'information ? Pourquoi ?
6. Modification en direct : interdire les pseudos qui commencent par un chiffre. Quelle ligne changer, et comment ?
