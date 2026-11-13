# `backend/src/auth/auth.service.ts` : la logique de l'authentification

> Fiche d'une série (`notes/revisions backend/`, une fiche par fichier) : j'explique ce que j'ai compris, Claude corrige
> et précise. Objectif : savoir expliquer chaque ligne en soutenance et la modifier sans aide.

## Schéma : ce que fait chaque méthode

```
register(dto)                         login(dto)                                 me(userId)
─────────────                         ──────────                                 ──────────
1. argon2.hash(mot de passe)          1. findUnique(email normalisé)             1. findUnique(id) + select
      → passHash (sel inclus)                → user ou null                            (sans passHash)
2. prisma.user.create(                2. hash = user.passHash                     2. pas d'utilisateur → 401
     email normalisé, userName,             OU faux hash si user inconnu          3. renvoie l'utilisateur
     passHash) + select                3. argon2.verify(hash, mot de passe)
   ├─ OK → renvoie l'utilisateur       4. !user ou mot de passe faux → 401
   │      (sans passHash)                   "Invalid credentials" (même chemin,
   └─ P2002 (doublon) → 409                  même durée dans les deux cas)
      autre erreur → relancée          5. jwt.signAsync({ sub })
                                          → renvoie le JETON au contrôleur
                                             (qui le range dans le cookie)

        │                                       │                                  │
        ▼                                       ▼                                  ▼
   PrismaService ─────────────────────► PostgreSQL (requêtes SQL paramétrées)
```

---

## 1. Le rôle du service

Le service contient la **logique métier** de l'authentification : hacher, vérifier, enregistrer, signer le jeton.
Il ne sait **rien** de HTTP (pas de cookie, pas de code de statut à choisir à part les exceptions) : c'est le travail du
contrôleur. Ses méthodes sont regroupées dans la classe `AuthService`.

---

## 2. `@Injectable()` et le constructeur

```ts
@Injectable()
export class AuthService {
  constructor(private readonly prisma: PrismaService, private readonly jwt: JwtService) {}
```

- **`@Injectable()`** dit à NestJS : « **cette classe est un *provider*** : tu peux la créer et l'**injecter** ailleurs ».
  C'est ce qui permet :
  - au **contrôleur** de recevoir `AuthService` dans son constructeur ;
  - à NestJS de fournir **à son tour** à `AuthService` les services dont il a besoin.
  Ça n'a **rien à voir** avec l'accès aux données.
- **Le constructeur** reçoit des **services** (pas des modules), **injectés** par NestJS :
  - **`PrismaService`** : le client de la base, fourni par `PrismaModule` (global) ;
  - **`JwtService`** : signe et vérifie les jetons, fourni par `JwtModule`, importé et configuré dans `AuthModule`
    (secret, HS256, 1 h).
- `private readonly` les range dans `this.prisma` et `this.jwt`, sans pouvoir les remplacer ensuite.

---

## 3. Le faux hash (ligne 12)

```ts
private readonly dummyHash = argon2.hash('…', { type: argon2.argon2id });
```

- C'est une **propriété de la classe** (pas une partie de `register`), calculée **une seule fois**, quand NestJS crée le service.
- C'est une **promesse** (`argon2.hash` est asynchrone) : on l'attend avec `await` au moment où on en a besoin.
- Il sert **uniquement au login, quand l'e-mail n'existe pas** (si l'utilisateur existe, on vérifie avec son vrai hash).
- **But** : que le login prenne **le même temps** que l'e-mail existe ou non. Sinon, un e-mail inconnu répondrait
  beaucoup plus vite (pas de calcul argon2) et un attaquant pourrait **deviner quels e-mails sont inscrits** en
  mesurant les temps de réponse (*timing attack*).

---

## 4. `register(dto)` — créer un compte

```ts
async register(dto: RegisterDto) {
  const passHash = await argon2.hash(dto.password, { type: argon2.argon2id });
  try {
    return await this.prisma.user.create({
      data: { email: dto.email.trim().toLowerCase(), userName: dto.userName, passHash },
      select: { id: true, email: true, userName: true, createdAt: true },
    });
  } catch (e) {
    if (e instanceof Prisma.PrismaClientKnownRequestError && e.code === 'P2002') {
      throw new ConflictException('Registration failed');
    }
    throw e;
  }
}
```

1. **Hacher d'abord** (`argon2id`), **avant** de toucher à la base : le mot de passe en clair n'est jamais stocké.
   Le **sel** est généré automatiquement et rangé **dans** le hash (`$argon2id$v=19$m=65536,t=3,p=4$<sel>$<hash>`).
   `async` / `await` : le hachage est volontairement lent ; on attend son résultat sans bloquer le serveur.
2. **Créer l'utilisateur** avec Prisma :
   - e-mail **normalisé** (`trim().toLowerCase()`) : sinon `Jen@mail.fr` et `jen@mail.fr` feraient deux comptes
     (`@unique` est sensible à la casse) ;
   - **`select`** : choisit les colonnes renvoyées, **sans `passHash`** → le hash ne part jamais vers le client.
3. **Inscriptions simultanées** : on ne vérifie **pas** si l'e-mail existe avant le `create` (deux requêtes simultanées
   passeraient toutes les deux la vérification). C'est la **contrainte `@unique` de PostgreSQL** qui tranche, de façon
   atomique : la seconde insertion échoue avec le code Prisma **P2002** (violation d'unicité).
4. **Gestion des erreurs** :
   - **P2002** → **409 Conflict** avec un message générique `Registration failed` (ne dit pas « e-mail déjà pris ») ;
   - **toute autre erreur** (ex. base en panne) → **relancée** (`throw e`), pour ne pas la cacher derrière un faux conflit.
   - **Limite** : le message est générique, mais **le code 409 révèle quand même** qu'un e-mail ou un pseudo existe
     (seule vraie parade : une vérification par e-mail, hors périmètre).
5. **Détail subtil : `return await` dans le `try`.** Sans le `await`, la fonction renverrait la promesse **avant**
   qu'elle échoue ; l'erreur P2002 arriverait **après** la sortie du `try`, et le `catch` ne l'attraperait jamais.

---

## 5. `login(dto)` — se connecter

```ts
async login(dto: LoginDto) {
  const user = await this.prisma.user.findUnique({ where: { email: dto.email.trim().toLowerCase() } });
  const hash = user?.passHash ?? (await this.dummyHash);
  const isPasswordValid = await argon2.verify(hash, dto.password);
  if (!user || !isPasswordValid) {
    throw new UnauthorizedException('Invalid credentials');
  }
  return this.jwt.signAsync({ sub: user.id });
}
```

1. **Chercher l'utilisateur** par son e-mail (venu du **DTO**, déjà validé), **normalisé** comme à l'inscription.
   `findUnique` fonctionne parce que `email` est `@unique`.
2. **Choisir le hash** : `user?.passHash ?? (await this.dummyHash)`
   - `?.` : si `user` est `null`, donne `undefined` au lieu de planter ;
   - `??` : si la valeur de gauche est `null`/`undefined`, prend celle de droite → le faux hash.
3. **Vérifier** : `argon2.verify(hash, motDePasse)` relit **le sel et les paramètres** rangés dans le hash, recalcule
   le hash du mot de passe saisi, et compare. (On ne « déchiffre » jamais un hash.) L'ordre des arguments compte :
   d'abord le hash stocké, puis le mot de passe saisi.
4. **Un seul `if` pour les deux échecs** (utilisateur inconnu **ou** mauvais mot de passe) → même chemin, même
   **401**, même message générique `Invalid credentials` : on ne révèle pas lequel des deux est faux.
5. **Signer le JWT** si tout est bon : `jwt.signAsync({ sub: user.id })`
   - avec le secret, l'algorithme (HS256) et la durée (1 h) configurés dans `AuthModule` ; `iat` et `exp` sont ajoutés
     automatiquement ;
   - contenu **minimal** : seulement l'`id` (`sub`) ; rien de personnel (le contenu d'un JWT est lisible par tous).
     (Il contenait aussi `role` : le champ a été supprimé du schéma le 2026-11-09, décision d'équipe.)
   - le service **renvoie le jeton au contrôleur**, qui le range dans le cookie.

---

## 6. `me(userId)` — qui est connecté ?

```ts
async me(userId: number) {
  const user = await this.prisma.user.findUnique({
    where: { id: userId },
    select: { id: true, email: true, userName: true, createdAt: true },
  });
  if (!user) {
    throw new UnauthorizedException();
  }
  return user;
}
```

- Reçoit l'**`id` lu dans le jeton** (`req.user.sub`, accroché par le guard) — jamais un id envoyé par le client.
- **Renvoie les informations** de l'utilisateur (sans le hash, grâce au `select`) : le jeton ne contient que `sub` ;
  l'e-mail et le pseudo sont lus en base (toujours à jour).
- **Compte supprimé** depuis la connexion (jeton encore valide) → **401**.

---

## 7. Prisma et les injections SQL

Prisma écrit le SQL à ma place et envoie les valeurs **séparément** de la requête (**requêtes paramétrées**) :
un e-mail comme `'; DROP TABLE "User"; --` reste un simple texte, jamais exécuté comme du SQL.
Nuance : Prisma propose aussi **`$queryRawUnsafe`**, qui **peut** être vulnérable si on y colle du texte de l'utilisateur.
Le `$queryRaw` (avec des accents graves) du healthcheck est sûr.

---

## 8. Les exceptions renvoyées

| Exception | Code | Quand |
|---|---|---|
| `ConflictException('Registration failed')` | 409 | Inscription : e-mail ou pseudo déjà pris (P2002) |
| `UnauthorizedException('Invalid credentials')` | 401 | Login : e-mail inconnu ou mauvais mot de passe |
| `UnauthorizedException()` | 401 | `me` : le compte n'existe plus |

Toutes viennent de `@nestjs/common` ; NestJS les transforme automatiquement en réponse HTTP avec le bon code.

---

## 9. À nettoyer avant la PR

- Lignes 6-7 : deux imports du même fichier → `import { RegisterDto, LoginDto } from './auth.dto.js';`
- Ligne 37 : ancien `return` commenté, à supprimer.
- Ligne 40 : indentation de `me` décalée.

---

## 10. Questions pour me tester

1. Pourquoi `@Injectable()` est-il nécessaire ? Que se passerait-il sans lui ?
2. Pourquoi ne fait-on pas un `findUnique` avant le `create` dans `register` ?
3. Que se passerait-il si on écrivait `return this.prisma.user.create(...)` sans `await` dans le `try` ?
4. Pourquoi le faux hash n'est-il utilisé que si l'utilisateur n'existe pas ?
5. Que contient le JWT, et pourquoi ni l'e-mail ni le pseudo ?
   Un joueur connecté **avant** la suppression de `role` a un jeton `{ sub, role }` : est-il refusé ? (Non : la
   signature est valide ; le champ en trop est ignoré jusqu'à l'expiration.)
6. Que se passerait-il si on retirait le `select` de `register` ?
7. Modification en direct : ajouter `createdAt` dans le jeton. Est-ce une bonne idée ? Pourquoi ?
