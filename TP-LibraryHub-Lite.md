# TP LibraryHub Lite — Monolithe pas à pas (version commentée pour débutants)

Nov 28, 2026

## Le parcours

Vous construisez **LibraryHub Lite**, une application de bibliothèque en trois parties : un **frontend React** (devoir), un **backend Express** (fait ensemble) et une **base PostgreSQL**, lancés avec **Docker**.

```text
libraryhub-lite/
├── backend/              API REST Express (ensemble)
├── frontend/             React ou autre (devoir)
├── postman/              collection de tests
├── docker-compose.yml    lance la base et le backend
└── .env                  réglages et secrets
```

Cochez chaque étape terminée :

- [ ] **Phase 1, logique métier** : 1. comprendre, 2. créer
- [ ] **Phase 2, MVC** : 3. comprendre, 4. créer la structure
- [ ] **Phase 3, backend** : 5. serveur, 6. base, 7. erreurs, 8. modèles et repositories, 9. services, 10. JWT, 11. API REST, 12. SOLID
- [ ] **Phase 4, Docker** : 13. Dockerfile, 14. Docker Compose
- [ ] **Phase 5, tests** : 15. collection Postman
- [ ] **Phase 6, devoir** : 16. frontend

## Comment lire chaque étape

Chaque étape commence par **« En ce moment »** (ce que nous faisons et pourquoi). Chaque **fichier de code** suit ensuite toujours le même plan :

1. **Objectif** : à quoi sert ce fichier, en une ou deux phrases.
2. **Pourquoi maintenant ?** : pourquoi on l'écrit à ce moment précis, et de quoi il dépend.
3. **Le code commenté** : les lignes qui commencent par `//` (JavaScript), `--` (SQL) ou `#` (Docker, YAML, `.env`) sont des **commentaires**. L'ordinateur les ignore : ils sont là pour vous expliquer.
4. **Comprendre** : ce qu'il faut retenir.
5. **Vérifier** : une commande qui prouve que ça marche.

Les commandes se lancent depuis `libraryhub-lite`, dans le terminal PowerShell de VS Code, sous Windows.

**À installer** : [Node.js](https://nodejs.org) 22 ou plus, [Docker Desktop](https://www.docker.com/products/docker-desktop/), [Postman](https://www.postman.com/downloads/), VS Code et Git.

**Réglages Windows**

- Pendant son installation, Docker Desktop propose **WSL 2** : acceptez, redémarrez, puis ouvrez Docker Desktop avant les étapes 13 à 15.
- Dans VS Code, ouvrez le terminal avec **Terminal**, puis **Nouveau terminal** : l'invite commence par `PS`.
- Créez les fichiers avec VS Code. Le Bloc-notes peut ajouter `.txt` à `.env`, `.gitignore` ou `Dockerfile`.

## Mini-lexique JavaScript (à garder sous la main)

Vous croiserez ces écritures dans tout le TP. Revenez ici dès qu'une ligne vous surprend.

| Écriture | Ce que ça veut dire | Exemple |
| --- | --- | --- |
| `const x = 5` | Crée une variable `x` qui ne sera pas réassignée | `const port = 3000;` |
| `function f(a) { ... }` | Crée une fonction : un bloc de code réutilisable qui reçoit `a` | `function dire(nom) { ... }` |
| `(a) => a + 1` | Fonction « flèche » : écriture courte d'une fonction | `const plusUn = (a) => a + 1;` |
| `{ a, b }` dans un paramètre | **Déstructuration** : on reçoit un objet et on en sort directement `a` et `b` | `function f({ titre, auteur })` |
| `require('./fichier')` | **Importer** ce qu'un autre fichier met à disposition | `const { conflict } = require('./errors');` |
| `module.exports = { ... }` | **Exporter** : décider ce que les autres fichiers peuvent importer | `module.exports = { conflict };` |
| `class Nom { ... }` | Un **moule** pour fabriquer des objets (avec `new Nom()`) | `new BookService(repo)` |
| `this` | « cet objet-ci », à l'intérieur d'une classe | `this.books = repo;` |
| `throw erreur` | **Lancer** une erreur : on arrête tout et on remonte jusqu'à quelqu'un qui la traite | `throw notFound('...')` |
| `try { } catch (e) { }` | Essayer du code ; si une erreur est lancée, la rattraper dans `catch` | |
| `async` / `await` | Une opération **lente** (base de données…) : `await` attend le résultat sans bloquer le programme | `const livres = await repo.findAll();` |
| `Promise` | Ce que renvoie une fonction `async` : « le résultat arrivera plus tard » | |
| `a ?? b` | Prend `a`, sauf s'il est absent (`null` ou `undefined`) : alors prend `b` | `req.body ?? {}` |
| `a?.b` | Lit `b` dans `a` **seulement si `a` existe** (sinon `undefined`, sans planter) | `req.body?.bookId` |
| `` `texte ${x}` `` | Texte avec une valeur insérée (accents graves, pas guillemets) | `` `Port ${port}` `` |
| `{ ...a, b: 1 }` | Copie l'objet `a`, puis ajoute ou remplace `b` | |
| `tableau.map(f)` | Applique `f` à chaque élément et renvoie un nouveau tableau | `rows.map(toBook)` |

## Phase 1 — La logique métier

### Étape 1 — Comprendre la logique métier

> **En ce moment** (phase 1, étape 1 sur 16) : nous réfléchissons au métier. Aucun code.

La **logique métier**, ce sont les règles qui resteraient vraies **même sans ordinateur**. Une bibliothèque sur papier refuse déjà de prêter un livre absent des rayons.

| Phrase | Logique métier ? |
| --- | --- |
| On ne prête pas un livre sans exemplaire disponible | Oui |
| Seul le bibliothécaire ajoute un livre au catalogue | Oui |
| Les données sont stockées dans PostgreSQL | Non : choix technique |
| La réponse est envoyée en JSON | Non : choix technique |

Pour la trouver, posez quatre questions : **qui** agit ? sur **quoi** ? quelles **actions** ? dans quels cas faut-il **refuser** ?

**Pourquoi commencer par là ?** Si on écrit d'abord le serveur ou la base, on mélange tout : les règles se retrouvent dispersées dans des requêtes SQL ou des routes web. En commençant par le métier, on obtient un cœur d'application simple, testable seul, qui ne changera pas si on change de base de données ou de framework.

**Les réponses pour LibraryHub**

| Acteur | Actions |
| --- | --- |
| Visiteur | consulter le catalogue, s'inscrire, se connecter |
| Adhérent | emprunter, voir ses emprunts, rendre |
| Bibliothécaire | ajouter un livre, rendre n'importe quel emprunt |

| Entité | Informations |
| --- | --- |
| Utilisateur | email, mot de passe, rôle |
| Livre | titre, auteur, exemplaires possédés, exemplaires disponibles |
| Emprunt | livre, adhérent, statut, date d'emprunt, date de retour |

| Règle | Énoncé |
| --- | --- |
| R1 | On emprunte seulement s'il reste au moins 1 exemplaire |
| R2 | Un adhérent n'emprunte pas deux fois le même livre en même temps |
| R3 | Un emprunt rendu ne se rend pas une seconde fois |
| R4 | Un emprunt retire 1 au stock, un retour ajoute 1 |
| R5 | Seul un bibliothécaire ajoute des livres |
| R6 | Un emprunt est rendu par son propriétaire ou un bibliothécaire |

**Vérifier** : Sara tient le dernier exemplaire et le redemande. Quelle règle citer ? R2 est la réponse la plus utile pour elle : nous la vérifierons avant R1.

### Étape 2 — Créer la logique métier

> **En ce moment** (phase 1, étape 2 sur 16) : nous traduisons les règles en JavaScript pur, sans serveur ni base.

**Ordre des fichiers de cette étape.** Nous écrivons quatre fichiers, dans cet ordre précis, parce que chacun s'appuie sur le précédent :

| Ordre | Fichier | Rôle | Dépend de |
| --- | --- | --- | --- |
| 1 | `errors.js` | Savoir **dire non** | rien |
| 2 | `loanRules.js` | Règles R1, R2, R3, R6 (emprunts) | `errors.js` |
| 3 | `bookRules.js` | Valider un livre | `errors.js` |
| 4 | `userRules.js` | Valider un utilisateur | `errors.js` |

#### 2.0 — Préparer le projet

**Objectif.** Créer le dossier du projet, ses sous-dossiers et le dépôt Git.

Ouvrez **PowerShell** (menu Démarrer), puis lancez ces commandes. La dernière ouvre le projet dans VS Code : continuez ensuite dans son terminal.

```powershell
# Aller dans votre dossier personnel
cd $HOME
# Créer le dossier du projet, puis entrer dedans
mkdir libraryhub-lite
cd libraryhub-lite
# Créer d'un coup les dossiers utiles (domain contiendra nos règles métier)
mkdir backend\src\domain, frontend, postman
# Démarrer un dépôt Git : il suivra l'historique de vos modifications
git init
# Ouvrir le projet dans VS Code
code .
```

#### 2.1 — `backend/src/domain/errors.js`

**Objectif.** Définir **comment l'application dit « non »**. Les règles R1 à R6 consistent presque toutes à refuser quelque chose (« pas d'exemplaire », « déjà emprunté », « ce n'est pas votre emprunt »). Il faut donc un moyen unique et propre de signaler un refus.

**Pourquoi commencer par lui ?** Les trois autres fichiers l'importent, alors que lui n'a besoin de rien. On construit toujours les briques qui **ne dépendent de rien** avant celles qui s'appuient dessus, comme on pose les fondations avant les murs.

**Ce qu'il produit** : cinq « fabriques de refus ».

| Fonction | Signifie | Exemple |
| --- | --- | --- |
| `invalid(...)` | La demande est mal formée | titre vide |
| `unauthorized(...)` | Je ne sais pas qui vous êtes | mot de passe faux |
| `forbidden(...)` | Je sais qui vous êtes, mais c'est interdit | rendre l'emprunt d'un autre |
| `notFound(...)` | Ça n'existe pas | livre inconnu |
| `conflict(...)` | Ça contredit une règle | plus d'exemplaire |

```js
// ─────────────────────────────────────────────────────────────
// BUT : définir comment l'application signale un refus.
// Ici, ni Express, ni HTTP, ni base de données : on décrit
// seulement QU'IL Y A UN PROBLÈME et DE QUEL TYPE.
// (L'étape 7 traduira ces types en codes HTTP : 400, 404...)
// ─────────────────────────────────────────────────────────────

// "class" = un moule pour fabriquer des objets.
// "extends Error" = notre erreur est une erreur JavaScript normale,
// à laquelle on ajoute ce dont on a besoin : un "code".
class DomainError extends Error {
  // Le constructeur s'exécute à chaque création d'une erreur.
  //   code    : le TYPE du refus ('NOT_FOUND', 'CONFLICT'...)
  //   message : la phrase lisible ('Livre introuvable')
  constructor(code, message) {
    super(message); // confie le message à la classe Error de JavaScript
    this.code = code; // garde le type dans l'objet pour le retrouver plus tard
  }
}

// "make" est une FABRIQUE : on lui donne un code, elle rend une
// fonction spécialisée pour ce code.
//   make('CONFLICT') rend (message) => new DomainError('CONFLICT', message)
// Sans elle, on réécrirait cinq fois presque le même code.
const make = (code) => (message) => new DomainError(code, message);

// "module.exports" = ce que ce fichier met à disposition des autres.
// Un autre fichier écrira : const { conflict } = require('./errors');
module.exports = {
  DomainError, // le moule : sert à reconnaître une erreur métier (étape 7)
  invalid: make('INVALID'), // demande incorrecte
  unauthorized: make('UNAUTHORIZED'), // identité inconnue
  forbidden: make('FORBIDDEN'), // identité connue, action interdite
  notFound: make('NOT_FOUND'), // élément inexistant
  conflict: make('CONFLICT'), // contradiction avec une règle
};
```

**Comprendre** : on ne fait jamais `throw new Error('...')` dans le métier. On écrit `throw conflict('...')` : le message reste lisible **et** le type du refus est conservé.

**Vérifier** (affiche `CONFLICT Déjà pris`) :

```powershell
cd backend
node -e "const {conflict}=require('./src/domain/errors'); const e=conflict('Déjà pris'); console.log(e.code, e.message)"
cd ..
```

#### 2.2 — `backend/src/domain/loanRules.js`

**Objectif.** Écrire les règles sur les **emprunts** : R1 (stock), R2 (doublon), R3 (déjà rendu), R6 (propriétaire ou bibliothécaire).

**Pourquoi maintenant ?** C'est le cœur du métier : le fichier qui justifie tout le projet. Il vient juste après `errors.js` parce qu'il s'en sert pour refuser.

**Comment ça marche.** Ce sont des fonctions « garde-fous » : elles **ne renvoient rien** si tout va bien, et **lancent une erreur** dès qu'une règle est violée. Elles ne lisent pas la base : on leur **donne** les informations déjà récupérées.

```js
// ─────────────────────────────────────────────────────────────
// BUT : les règles métier sur les emprunts (R1, R2, R3, R6).
// Aucune base de données ici : on reçoit des données, on juge.
// ─────────────────────────────────────────────────────────────

// On importe seulement trois des cinq fabriques de refus.
const { forbidden, notFound, conflict } = require('./errors');

// Vérifie qu'on a le droit d'EMPRUNTER.
// Reçoit un objet avec deux informations (déstructuration) :
//   book            : le livre trouvé (ou undefined s'il n'existe pas)
//   alreadyBorrowed : true si l'adhérent a déjà ce livre en cours
function assertCanBorrow({ book, alreadyBorrowed }) {
  // "!book" est vrai quand book est absent : le livre n'existe pas.
  if (!book) throw notFound('Livre introuvable');
  // R2 est testée AVANT R1 : si Sara tient déjà le dernier exemplaire,
  // le message "vous l'avez déjà" est plus utile que "plus de stock".
  if (alreadyBorrowed) throw conflict('Vous avez déjà emprunté ce livre'); // R2
  // R1 : il faut au moins 1 exemplaire disponible.
  if (book.availableCopies < 1) throw conflict('Aucun exemplaire disponible'); // R1
}

// Vérifie qu'on a le droit de RENDRE.
//   loan : l'emprunt trouvé (ou undefined)
//   user : la personne connectée { id, role }
function assertCanReturn({ loan, user }) {
  if (!loan) throw notFound('Emprunt introuvable');
  // R6 : refus si ce n'est PAS son emprunt ET qu'il n'est PAS bibliothécaire.
  // "&&" = "et" ; "!==" = "est différent de".
  if (loan.userId !== user.id && user.role !== 'librarian') {
    throw forbidden("Cet emprunt n'est pas le vôtre"); // R6
  }
  // R3 : un emprunt déjà rendu ne se rend pas deux fois.
  if (loan.status === 'rendu') throw conflict('Ce livre a déjà été rendu'); // R3
}

module.exports = { assertCanBorrow, assertCanReturn };
```

**Comprendre** : l'**ordre des `if` compte**. On vérifie d'abord que la chose existe (404), puis les droits (403), puis les règles de fond (409).

**Vérifier** (affiche `Aucun exemplaire disponible`) :

```powershell
cd backend
node -e "try { require('./src/domain/loanRules').assertCanBorrow({book:{availableCopies:0}, alreadyBorrowed:false}) } catch (e) { console.log(e.message) }"
cd ..
```

#### 2.3 — `backend/src/domain/bookRules.js`

**Objectif.** Vérifier qu'un **livre** (ou un identifiant) est valide avant d'aller plus loin.

**Pourquoi maintenant ?** Même raison que le précédent : une règle métier pure, qui n'a besoin que de `errors.js`. Elle protège la base de données contre les valeurs absurdes (titre vide, 1 000 000 d'exemplaires…).

```js
// ─────────────────────────────────────────────────────────────
// BUT : valider les données d'un livre et les identifiants.
// ─────────────────────────────────────────────────────────────
const { invalid } = require('./errors');

// Fonction utilitaire (non exportée : privée à ce fichier).
// Vrai si v est un texte non vide, de 200 caractères maximum.
//   typeof v === 'string' : v est bien du texte
//   v.trim()              : enlève les espaces au début et à la fin
const isText = (v) => typeof v === 'string' && v.trim().length > 0 && v.trim().length <= 200;

// Vérifie qu'un identifiant est un entier valide.
// 2147483647 = le plus grand entier accepté par PostgreSQL (type INTEGER).
function requireId(value) {
  if (!Number.isInteger(value) || value < 1 || value > 2147483647) {
    throw invalid('Identifiant invalide');
  }
  return value; // on le renvoie pour pouvoir l'utiliser directement
}

// Vérifie les informations d'un NOUVEAU livre et renvoie une version nettoyée.
function validateNewBook({ title, author, totalCopies }) {
  if (!isText(title) || !isText(author)) {
    throw invalid("Le titre et l'auteur sont obligatoires (200 caractères maximum)");
  }
  if (!Number.isInteger(totalCopies) || totalCopies < 1 || totalCopies > 1000) {
    throw invalid('totalCopies doit être un entier entre 1 et 1000');
  }
  // On renvoie des données NETTOYÉES (espaces retirés) et seulement
  // les trois champs attendus : tout champ en trop est ignoré.
  return { title: title.trim(), author: author.trim(), totalCopies };
}

module.exports = { requireId, validateNewBook };
```

**Comprendre** : on ne fait **jamais confiance** à ce que le client envoie. Chaque donnée entrante est contrôlée.

**Vérifier** (affiche `Identifiant invalide`) :

```powershell
cd backend
node -e "try { require('./src/domain/bookRules').requireId('abc') } catch (e) { console.log(e.message) }"
cd ..
```

#### 2.4 — `backend/src/domain/userRules.js`

**Objectif.** Vérifier l'email et le mot de passe, pour l'inscription et la connexion.

**Pourquoi maintenant ?** Dernière règle pure du domaine. Elle complète le trio de fichiers « règles » avant de passer à l'architecture.

```js
// ─────────────────────────────────────────────────────────────
// BUT : valider les informations d'un utilisateur.
// ─────────────────────────────────────────────────────────────
const { invalid } = require('./errors');

// Lit l'email et le mot de passe d'une demande (connexion ou inscription).
function readCredentials({ email, password }) {
  // Les deux doivent être du texte (pas un nombre, pas absent).
  if (typeof email !== 'string' || typeof password !== 'string') {
    throw invalid('Email et mot de passe obligatoires');
  }
  // On normalise l'email : sans espaces, en minuscules.
  // Ainsi "Sara@Test.fr " et "sara@test.fr" sont le même compte.
  return { email: email.trim().toLowerCase(), password };
}

// Contrôles supplémentaires pour une INSCRIPTION.
function validateNewUser(data) {
  const { email, password } = readCredentials(data);
  // Contrôle minimal : un email contient "@" et reste raisonnable.
  if (!email.includes('@') || email.length > 254) throw invalid('Email invalide');
  // 72 = limite de bcrypt (étape 10) : au-delà, le reste serait ignoré.
  if (password.length < 8 || password.length > 72) {
    throw invalid('Mot de passe : entre 8 et 72 caractères');
  }
  return { email, password };
}

module.exports = { readCredentials, validateNewUser };
```

**Comprendre** : ces fonctions reçoivent des données et refusent ce qui est interdit. Elles ignorent Express et PostgreSQL : on peut les lire et les essayer seules. R4 sera appliquée à l'étape 9 (elle modifie le stock) et R5 à l'étape 11 (elle protège une route).

**Vérifier** (affiche `Mot de passe : entre 8 et 72 caractères`) :

```powershell
cd backend
node -e "try { require('./src/domain/userRules').validateNewUser({email:'a@b.fr',password:'123'}) } catch (e) { console.log(e.message) }"
cd ..
```

## Phase 2 — L'architecture MVC

### Étape 3 — Comprendre MVC

> **En ce moment** (phase 2, étape 3 sur 16) : nous apprenons où ranger chaque responsabilité. Aucun code.

**MVC** sépare une application en trois rôles. Dans notre projet, la **vue n'est pas dans Express** : c'est le frontend React, une application séparée qui reçoit du JSON.

| Rôle | Mission | Dans notre projet |
| --- | --- | --- |
| **M**odèle | Les données et les règles | `models`, `domain`, `services`, `repositories` |
| **V**ue | Ce que voit l'utilisateur | `frontend/` (React) |
| **C**ontrôleur | Recevoir la demande et répondre | `controllers` |

Le chemin d'un clic sur « Emprunter » :

1. **Vue React** : envoie `POST /api/loans`.
2. **Route** : choisit le contrôleur.
3. **Middleware** : vérifie le badge (JWT).
4. **Contrôleur** : lit la demande.
5. **Service** : applique les règles du domaine.
6. **Repository** : lit et écrit dans **PostgreSQL**.
7. La réponse JSON remonte jusqu'à la vue.

**Pourquoi ce découpage ?** Quand un bug apparaît, on sait où chercher : une règle fausse ? dans `domain`. Une requête SQL fausse ? dans `repositories`. Une mauvaise réponse HTTP ? dans `controllers`.

**Pourquoi PostgreSQL seul ?** Nos données sont liées (un emprunt relie un utilisateur et un livre) et le stock doit rester exact. Une base relationnelle avec **transactions** convient bien. MongoDB servirait à des documents de forme libre ; nous n'en avons pas besoin.

**Vérifier** : où écrit-on une requête SQL ? Dans un repository. Où dessine-t-on un bouton ? Dans le frontend.

### Étape 4 — Créer la structure et installer les dépendances

> **En ce moment** (phase 2, étape 4 sur 16) : nous créons les dossiers vides et installons les outils.

**Pourquoi maintenant ?** Les étapes suivantes écrivent des fichiers dans ces dossiers et importent ces bibliothèques. Il faut qu'ils existent avant.

**À faire**

```powershell
# Dossiers de la base (db) et de chaque couche de l'application
mkdir backend\db, backend\src\db, backend\src\models, backend\src\repositories
mkdir backend\src\services, backend\src\controllers, backend\src\routes
mkdir backend\src\middlewares, backend\src\security
# Entrer dans backend et créer package.json (la "carte d'identité" du projet)
cd backend
npm init -y
# Installer les 5 dépendances, en précisant la version majeure voulue (@5, @8...)
npm install express@5 pg@8 jsonwebtoken@9 bcryptjs@3 cors@2
# Ajouter la commande "npm start" qui lance le serveur
npm pkg set "scripts.start=node src/server.js"
cd ..
```

#### Fichier `.gitignore` (à la racine)

**Objectif.** Dire à Git quels éléments **ne jamais enregistrer**.

```text
# node_modules : des milliers de fichiers, qu'on peut réinstaller avec npm
node_modules
# .env : contient des mots de passe, ne doit JAMAIS être publié
.env
```

| Dépendance | Rôle |
| --- | --- |
| `express` | Serveur web et routes |
| `pg` | Parler à PostgreSQL |
| `jsonwebtoken` | Créer et vérifier les JWT |
| `bcryptjs` | Transformer les mots de passe en empreintes |
| `cors` | Autoriser le frontend à appeler l'API depuis une autre adresse |

**Comprendre** : `package.json` liste les dépendances ; `package-lock.json` fige leurs versions exactes ; `node_modules` contient leur code et ne va pas dans Git.

**Vérifier** : la commande affiche les cinq dépendances.

```powershell
cd backend
npm ls --depth=0
cd ..
```

## Phase 3 — Le backend

**Plan de la phase.** Nous construisons de **bas en haut** : d'abord de quoi démarrer (5), puis la base (6), les erreurs (7), l'accès aux données (8), la logique d'application (9), la sécurité (10), et enfin l'assemblage (11). Chaque étape ne dépend que de ce qui existe déjà.

### Étape 5 — Le premier serveur Express

> **En ce moment** (phase 3, étape 5 sur 16) : nous vérifions qu'une requête reçoit une réponse.

**Pourquoi maintenant ?** Avant de construire de gros morceaux, on vérifie que l'outil de base fonctionne. Si ce petit serveur répond, l'installation est bonne.

#### `backend/src/app.js` (provisoire, remplacé à l'étape 11)

**Objectif.** **Construire** l'application Express et lui apprendre une première route.

```js
// Express est la bibliothèque qui gère les requêtes web.
const express = require('express');

// Une fonction qui fabrique et renvoie l'application.
function createApp() {
  // Crée l'application Express.
  const app = express();
  // Route : quand quelqu'un demande GET /api/health, on répond en JSON.
  //   req = la requête reçue, res = la réponse à envoyer
  app.get('/api/health', (req, res) => res.json({ status: 'ok' }));
  return app;
}

module.exports = { createApp };
```

#### `backend/src/server.js` (provisoire aussi)

**Objectif.** **Démarrer** l'application : la mettre à l'écoute sur un port.

```js
const { createApp } = require('./app');
// listen(3000) : le serveur attend les requêtes sur le port 3000.
// La fonction fléchée est appelée une fois le serveur prêt.
createApp().listen(3000, () => console.log('API sur http://localhost:3000'));
```

**Comprendre** : `app.js` **construit** l'application, `server.js` la **démarre**. Cette séparation permettra, plus tard, de tester l'application sans ouvrir de port.

**Vérifier** : lancez la commande, ouvrez `http://localhost:3000/api/health`, lisez `{"status":"ok"}`, puis `Ctrl + C`.

```powershell
cd backend
npm start
# après Ctrl + C, revenez à la racine :
cd ..
```

### Étape 6 — La base de données

> **En ce moment** (phase 3, étape 6 sur 16) : nous décrivons les tables et la connexion. La base démarrera à l'étape 14.

**Pourquoi maintenant ?** Les repositories (étape 8) écrivent du SQL : il faut d'abord savoir **quelles tables et quelles colonnes** existent. On prépare aussi la configuration et la connexion.

#### `backend/db/init.sql`

**Objectif.** Décrire les **trois tables** (`users`, `books`, `loans`) et leurs contraintes. PostgreSQL exécutera ce fichier tout seul au premier démarrage (étape 14).

```sql
-- TABLE DES UTILISATEURS
CREATE TABLE users (
  -- SERIAL : numéro automatique (1, 2, 3...) ; PRIMARY KEY : identifiant unique
  id            SERIAL PRIMARY KEY,
  -- NOT NULL : obligatoire ; UNIQUE : deux comptes ne partagent pas le même email
  email         VARCHAR(254) NOT NULL UNIQUE,
  -- On ne stocke JAMAIS le mot de passe, seulement son empreinte (étape 10)
  password_hash VARCHAR(100) NOT NULL,
  -- DEFAULT : valeur si on n'en donne pas ; CHECK : seules ces deux valeurs sont permises
  role          VARCHAR(20)  NOT NULL DEFAULT 'member' CHECK (role IN ('member', 'librarian'))
);

-- TABLE DES LIVRES
CREATE TABLE books (
  id               SERIAL PRIMARY KEY,
  title            VARCHAR(200) NOT NULL,
  author           VARCHAR(200) NOT NULL,
  -- Exemplaires possédés : au moins 1
  total_copies     INTEGER NOT NULL CHECK (total_copies > 0),
  -- Exemplaires disponibles : jamais négatif, jamais plus que le total
  available_copies INTEGER NOT NULL CHECK (available_copies BETWEEN 0 AND total_copies)
);

-- TABLE DES EMPRUNTS
CREATE TABLE loans (
  id          SERIAL PRIMARY KEY,
  -- REFERENCES : clé étrangère, le livre / l'utilisateur doit exister
  book_id     INTEGER NOT NULL REFERENCES books(id),
  user_id     INTEGER NOT NULL REFERENCES users(id),
  status      VARCHAR(20) NOT NULL DEFAULT 'en_cours' CHECK (status IN ('en_cours', 'rendu')),
  -- NOW() : date et heure actuelles, remplies automatiquement
  loaned_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  -- Pas de NOT NULL : vide tant que le livre n'est pas rendu
  returned_at TIMESTAMPTZ
);

-- La base protège aussi R2 : un seul emprunt en cours par adhérent et par livre.
-- Index UNIQUE partiel : il ne s'applique qu'aux lignes dont status = 'en_cours'.
-- C'est une ceinture de sécurité si deux demandes arrivent en même temps.
CREATE UNIQUE INDEX one_active_loan ON loans (user_id, book_id) WHERE status = 'en_cours';
```

**Comprendre** : les `CHECK` et `UNIQUE` sont une **seconde protection**. Même si le code avait un bug, la base refuserait des données incohérentes.

#### `backend/src/config.js`

**Objectif.** Lire les réglages (variables d'environnement) **en un seul endroit** et refuser de démarrer s'il en manque.

```js
// "env" = les variables d'environnement (venues de .env via Docker).
// Par défaut on lit process.env, mais on peut passer un autre objet pour tester.
function loadConfig(env = process.env) {
  // Pour chacun de ces noms, on vérifie que la variable existe.
  for (const name of ['DATABASE_URL', 'JWT_SECRET', 'ADMIN_EMAIL', 'ADMIN_PASSWORD']) {
    // "!env[name]" : variable absente ou vide -> on arrête avec un message clair
    if (!env[name]) throw new Error(`Variable manquante : ${name}`);
  }
  // Un secret trop court se devine facilement : 32 caractères minimum.
  if (env.JWT_SECRET.length < 32) throw new Error('JWT_SECRET : 32 caractères minimum');
  // On renvoie un objet bien rangé, avec des valeurs par défaut pour certains réglages.
  return {
    port: env.PORT || 3000, // "||" : sinon 3000
    databaseUrl: env.DATABASE_URL,
    jwtSecret: env.JWT_SECRET,
    corsOrigin: env.CORS_ORIGIN || 'http://localhost:5173', // adresse du frontend autorisée
    admin: { email: env.ADMIN_EMAIL, password: env.ADMIN_PASSWORD }, // compte bibliothécaire
  };
}
module.exports = { loadConfig };
```

**Comprendre** : échouer **tout de suite** avec un message clair vaut mieux qu'un plantage mystérieux plus tard.

#### `backend/src/db/pool.js`

**Objectif.** Créer le **pool de connexions** vers PostgreSQL.

```js
// "Pool" vient de la bibliothèque pg.
const { Pool } = require('pg');
// Un pool = un groupe de connexions déjà ouvertes, réutilisées.
// C'est plus rapide que d'ouvrir une nouvelle connexion à chaque requête.
const createPool = (databaseUrl) => new Pool({ connectionString: databaseUrl });
module.exports = { createPool };
```

#### `backend/src/db/unitOfWork.js`

**Objectif.** Exécuter plusieurs opérations dans **une seule transaction** : tout réussit, ou tout est annulé. C'est ce qui garantit qu'un emprunt et la baisse du stock sont enregistrés **ensemble**.

```js
// Une transaction : tout réussit, ou tout est annulé.
// pool              : le pool de connexions
// buildRepositories : une fonction qui fabrique les repositories à partir d'une connexion
function createUnitOfWork(pool, buildRepositories) {
  return {
    // "work" = le travail à faire, fourni par l'appelant (voir LoanService)
    async run(work) {
      // On emprunte UNE connexion du pool pour toute la transaction.
      const client = await pool.connect();
      try {
        await client.query('BEGIN'); // début de la transaction
        // On exécute le travail avec des repositories branchés sur CETTE connexion.
        const result = await work(buildRepositories(client));
        await client.query('COMMIT'); // tout s'est bien passé : on valide
        return result;
      } catch (err) {
        await client.query('ROLLBACK'); // un problème : on annule TOUT
        throw err; // on relance l'erreur pour que l'appelant la voie
      } finally {
        client.release(); // dans tous les cas, on rend la connexion au pool
      }
    },
  };
}
module.exports = { createUnitOfWork };
```

**Comprendre** : le **pool** garde des connexions prêtes. La **transaction** garantit qu'un emprunt et la baisse du stock sont enregistrés ensemble. `finally` s'exécute **toujours**, succès ou échec.

**Vérifier** (affiche `Variable manquante : DATABASE_URL`) :

```powershell
cd backend
node -e "try { require('./src/config').loadConfig({}) } catch (e) { console.log(e.message) }"
cd ..
```

### Étape 7 — Gérer les erreurs

> **En ce moment** (phase 3, étape 7 sur 16) : nous transformons chaque refus métier en réponse HTTP claire.

**Pourquoi maintenant ?** Les étapes 8 à 11 vont lancer des erreurs (`throw`). Il faut décider **à l'avance** ce que le client reçoit quand cela arrive.

#### `backend/src/middlewares/errorHandler.js`

**Objectif.** Un **gardien unique** : toute erreur lancée n'importe où dans l'application finit ici, et devient une réponse JSON avec le bon code HTTP.

```js
const { DomainError } = require('../domain/errors');

// Correspondance entre le TYPE d'erreur métier et le code HTTP.
const STATUS = { INVALID: 400, UNAUTHORIZED: 401, FORBIDDEN: 403, NOT_FOUND: 404, CONFLICT: 409 };

// Les 4 paramètres indiquent à Express que cette fonction traite les erreurs.
//   err = l'erreur, req/res = requête et réponse, next = (inutilisé ici)
function errorHandler(err, req, res, next) {
  // Cas 1 : un refus métier (créé avec invalid(), conflict()...)
  // "instanceof" : est-ce bien une DomainError ?
  if (err instanceof DomainError) {
    return res.status(STATUS[err.code]).json({ error: err.message });
  }
  // Cas 2 : le client a envoyé un JSON mal écrit (détecté par express.json())
  if (err.type === 'entity.parse.failed') {
    return res.status(400).json({ error: 'JSON invalide' });
  }
  // Cas 3 : bug imprévu. On écrit les détails dans les journaux du serveur,
  // mais on ne les montre PAS au client (ils pourraient révéler des secrets).
  console.error(err);
  res.status(500).json({ error: 'Erreur serveur' });
}
module.exports = { errorHandler };
```

| Code | Sens |
| --- | --- |
| 400 | Demande incorrecte |
| 401 | Je ne sais pas qui vous êtes |
| 403 | Je sais qui vous êtes, mais c'est interdit |
| 404 | Introuvable |
| 409 | Conflit avec une règle |
| 500 | Bug du serveur : les détails restent dans les journaux |

**Comprendre** : les contrôleurs n'ont **pas** besoin de `try/catch`. Ils laissent l'erreur remonter, et c'est ce fichier qui répond.

**Vérifier** (affiche `409 { error: 'Déjà pris' }`) :

```powershell
cd backend
node -e "const {errorHandler}=require('./src/middlewares/errorHandler'); const {conflict}=require('./src/domain/errors'); errorHandler(conflict('Déjà pris'),{},{status(c){this.c=c;return this},json(b){console.log(this.c,b)}})"
cd ..
```

### Étape 8 — Les modèles et les repositories

> **En ce moment** (phase 3, étape 8 sur 16) : nous écrivons les seuls fichiers qui parlent SQL.

**Pourquoi maintenant ?** Les tables existent (étape 6) : on peut écrire le code qui les lit et les modifie. Les services (étape 9) s'en serviront sans jamais voir de SQL.

**Ordre** : d'abord les **modèles** (traduire une ligne SQL en objet JavaScript), puis les **repositories** (les requêtes).

#### `backend/src/models/Book.js`

**Objectif.** La base nomme ses colonnes `total_copies` (style SQL). Notre code préfère `totalCopies`. Ce fichier **traduit** une ligne de la base en objet utilisable.

```js
// Reçoit une ligne de la base (row) et renvoie un objet "livre".
// "row && (...)" : si row n'existe pas (livre introuvable), on renvoie
// tel quel undefined au lieu de planter.
const toBook = (row) => row && ({
  id: row.id,
  title: row.title,
  author: row.author,
  totalCopies: row.total_copies, // snake_case (SQL) -> camelCase (JavaScript)
  availableCopies: row.available_copies,
});
module.exports = { toBook };
```

#### `backend/src/models/Loan.js`

**Objectif.** Même traduction pour un emprunt. `book_title` n'est pas dans la table `loans` : il vient d'une jointure avec `books` (voir `LoanRepository`).

```js
const toLoan = (row) => row && ({
  id: row.id,
  bookId: row.book_id,
  bookTitle: row.book_title, // titre du livre, ajouté par la jointure
  userId: row.user_id,
  status: row.status,
  loanedAt: row.loaned_at,
  returnedAt: row.returned_at,
});
module.exports = { toLoan };
```

#### `backend/src/models/User.js`

**Objectif.** Traduire un utilisateur, **et** fournir une version publique qui ne montre jamais l'empreinte du mot de passe.

```js
const toUser = (row) => row && ({
  id: row.id,
  email: row.email,
  passwordHash: row.password_hash,
  role: row.role,
});
// Version à montrer au client : on ne garde que id, email et role.
// Le passwordHash n'est jamais renvoyé.
const toPublicUser = ({ id, email, role }) => ({ id, email, role });
module.exports = { toUser, toPublicUser };
```

#### `backend/src/repositories/BookRepository.js`

**Objectif.** Toutes les opérations SQL sur les **livres**.

```js
const { toBook } = require('../models/Book');

class BookRepository {
  // "db" = ce qui sait exécuter du SQL : le pool, ou une connexion de transaction.
  // On le reçoit de l'extérieur (on ne le crée pas ici).
  constructor(db) {
    this.db = db;
  }

  // Tous les livres, triés par identifiant.
  async findAll() {
    // query() renvoie un objet dont "rows" est le tableau des lignes.
    const { rows } = await this.db.query('SELECT * FROM books ORDER BY id');
    return rows.map(toBook); // chaque ligne devient un objet livre
  }

  // Un livre par son identifiant.
  // $1 est remplacé par id : jamais de texte collé dans la requête (anti-injection SQL).
  async findById(id) {
    const { rows } = await this.db.query('SELECT * FROM books WHERE id = $1', [id]);
    return toBook(rows[0]); // rows[0] = première ligne, ou undefined s'il n'y en a pas
  }

  // FOR UPDATE : les autres transactions attendent leur tour sur ce livre.
  // Évite que deux personnes empruntent en même temps le dernier exemplaire.
  async findByIdForUpdate(id) {
    const { rows } = await this.db.query('SELECT * FROM books WHERE id = $1 FOR UPDATE', [id]);
    return toBook(rows[0]);
  }

  // Ajoute un livre. À sa création, tous les exemplaires sont disponibles :
  // $3 est utilisé deux fois (total_copies ET available_copies).
  // RETURNING * : la base nous renvoie la ligne créée.
  async create({ title, author, totalCopies }) {
    const { rows } = await this.db.query(
      'INSERT INTO books (title, author, total_copies, available_copies) VALUES ($1, $2, $3, $3) RETURNING *',
      [title, author, totalCopies]
    );
    return toBook(rows[0]);
  }

  // Change le stock de "delta" (-1 pour un emprunt, +1 pour un retour) : R4.
  async changeStock(id, delta) {
    await this.db.query('UPDATE books SET available_copies = available_copies + $2 WHERE id = $1', [id, delta]);
  }
}
module.exports = { BookRepository };
```

#### `backend/src/repositories/LoanRepository.js`

**Objectif.** Toutes les opérations SQL sur les **emprunts**.

```js
const { toLoan } = require('../models/Loan');

// Requête de base réutilisée : on joint "books" pour récupérer le titre.
// "l" et "b" sont des alias (noms courts) pour loans et books.
const SELECT = 'SELECT l.*, b.title AS book_title FROM loans l JOIN books b ON b.id = l.book_id';

class LoanRepository {
  constructor(db) {
    this.db = db;
  }

  // Les emprunts d'un utilisateur, du plus récent au plus ancien.
  async findByUser(userId) {
    const { rows } = await this.db.query(`${SELECT} WHERE l.user_id = $1 ORDER BY l.id DESC`, [userId]);
    return rows.map(toLoan);
  }

  // Un emprunt, verrouillé pendant la transaction (comme pour les livres).
  // "OF l" : on ne verrouille que la table loans, pas books.
  async findByIdForUpdate(id) {
    const { rows } = await this.db.query(`${SELECT} WHERE l.id = $1 FOR UPDATE OF l`, [id]);
    return toLoan(rows[0]);
  }

  // Cet utilisateur a-t-il déjà ce livre en cours ? (pour R2)
  async hasActive(userId, bookId) {
    const { rows } = await this.db.query(
      "SELECT 1 FROM loans WHERE user_id = $1 AND book_id = $2 AND status = 'en_cours'",
      [userId, bookId]
    );
    return rows.length > 0; // au moins une ligne = oui
  }

  // Crée un emprunt. Le titre n'est pas dans la ligne insérée,
  // alors on l'ajoute à la main avec { ...rows[0], book_title }.
  async create({ userId, book }) {
    const { rows } = await this.db.query(
      'INSERT INTO loans (user_id, book_id) VALUES ($1, $2) RETURNING *',
      [userId, book.id]
    );
    return toLoan({ ...rows[0], book_title: book.title });
  }

  // Marque un emprunt comme rendu, avec la date de retour.
  async markReturned(loan) {
    const { rows } = await this.db.query(
      "UPDATE loans SET status = 'rendu', returned_at = NOW() WHERE id = $1 RETURNING *",
      [loan.id]
    );
    return toLoan({ ...rows[0], book_title: loan.bookTitle });
  }
}
module.exports = { LoanRepository };
```

#### `backend/src/repositories/UserRepository.js`

**Objectif.** Toutes les opérations SQL sur les **utilisateurs**.

```js
const { toUser } = require('../models/User');

class UserRepository {
  constructor(db) {
    this.db = db;
  }

  // Cherche un utilisateur par email (pour la connexion).
  async findByEmail(email) {
    const { rows } = await this.db.query('SELECT * FROM users WHERE email = $1', [email]);
    return toUser(rows[0]);
  }

  // Renvoie undefined si l'email est déjà pris.
  // ON CONFLICT (email) DO NOTHING : si l'email existe déjà, la base n'insère rien.
  // On évite ainsi de tester "existe ?" puis "crée", qui laisserait un trou
  // si deux inscriptions arrivaient en même temps.
  async createIfEmailFree({ email, passwordHash, role }) {
    const { rows } = await this.db.query(
      'INSERT INTO users (email, password_hash, role) VALUES ($1, $2, $3) ON CONFLICT (email) DO NOTHING RETURNING *',
      [email, passwordHash, role]
    );
    return toUser(rows[0]);
  }
}
module.exports = { UserRepository };
```

**Comprendre** : un **modèle** traduit une ligne SQL en objet. Les `$1`, `$2` séparent les valeurs de la requête et empêchent l'injection SQL. Chaque repository **reçoit** `db` : il ne sait pas si c'est le pool ou une transaction.

**Vérifier** avec une fausse base (affiche `Dune 2`) :

```powershell
cd backend
node -e "const {BookRepository}=require('./src/repositories/BookRepository'); const faux={query:async()=>({rows:[{id:1,title:'Dune',available_copies:2}]})}; new BookRepository(faux).findById(1).then(b=>console.log(b.title,b.availableCopies))"
cd ..
```

### Étape 9 — Les services

> **En ce moment** (phase 3, étape 9 sur 16) : nous enchaînons les règles et les données.

**Pourquoi maintenant ?** Nous avons d'un côté les **règles** (étape 2) et de l'autre l'**accès aux données** (étape 8). Le service est le chef d'orchestre qui les relie. Il ne contient ni SQL ni HTTP.

**Recette de tout service** : 1. **lire** les données, 2. **vérifier** les règles, 3. **écrire**.

#### `backend/src/services/BookService.js`

**Objectif.** Les actions sur les livres : lister, consulter, ajouter.

```js
const { requireId, validateNewBook } = require('../domain/bookRules');
const { notFound } = require('../domain/errors');

class BookService {
  // Le service reçoit son repository : il ne le crée pas lui-même
  // (c'est app.js qui décidera quel repository lui donner, étape 11).
  constructor(bookRepository) {
    this.books = bookRepository;
  }

  // Liste de tous les livres : rien à vérifier, on transmet.
  list() {
    return this.books.findAll();
  }

  // Un livre : on valide l'id, on lit, on refuse s'il n'existe pas.
  async get(id) {
    const book = await this.books.findById(requireId(id)); // 1. valider + lire
    if (!book) throw notFound('Livre introuvable'); // 2. règle : il doit exister
    return book;
  }

  // Ajout : on valide d'abord (titre, auteur, exemplaires), puis on écrit.
  // (La règle R5, "seul un bibliothécaire", est vérifiée par la route, étape 11.)
  async add(data) {
    return this.books.create(validateNewBook(data));
  }
}
module.exports = { BookService };
```

#### `backend/src/services/LoanService.js`

**Objectif.** Emprunter et rendre. C'est ici que **R4** (le stock bouge) est appliquée.

```js
const { requireId } = require('../domain/bookRules');
const { assertCanBorrow, assertCanReturn } = require('../domain/loanRules');

class LoanService {
  // On reçoit : un repository (lecture simple) et l'unité de travail (transactions).
  constructor(loanRepository, unitOfWork) {
    this.loans = loanRepository;
    this.unitOfWork = unitOfWork;
  }

  // Les emprunts de l'utilisateur connecté.
  listFor(user) {
    return this.loans.findByUser(user.id);
  }

  async borrow(user, bookId) {
    const id = requireId(bookId); // vérifier que l'identifiant est correct
    // Tout ce qui suit est UNE transaction : tout réussit ou tout est annulé.
    // run() nous donne des repositories { books, loans } branchés sur la transaction.
    return this.unitOfWork.run(async ({ books, loans }) => {
      // 1. LIRE (le livre est verrouillé : personne d'autre ne le modifie en même temps)
      const book = await books.findByIdForUpdate(id);
      const alreadyBorrowed = await loans.hasActive(user.id, id);
      // 2. VÉRIFIER les règles R1 et R2 (lance une erreur si refus)
      assertCanBorrow({ book, alreadyBorrowed });
      // 3. ÉCRIRE : créer l'emprunt puis baisser le stock
      const loan = await loans.create({ userId: user.id, book });
      await books.changeStock(id, -1); // R4
      return loan;
    });
  }

  async giveBack(user, loanId) {
    const id = requireId(loanId);
    return this.unitOfWork.run(async ({ books, loans }) => {
      // 1. LIRE l'emprunt (verrouillé)
      const loan = await loans.findByIdForUpdate(id);
      // 2. VÉRIFIER R6 (droits) et R3 (pas déjà rendu)
      assertCanReturn({ loan, user });
      // 3. ÉCRIRE : marquer rendu puis remonter le stock
      const returned = await loans.markReturned(loan);
      await books.changeStock(loan.bookId, 1); // R4
      return returned;
    });
  }
}
module.exports = { LoanService };
```

**Comprendre** : le service suit toujours le même ordre : **lire**, **vérifier les règles**, **écrire**. Si une règle lance une erreur, la transaction est annulée (`ROLLBACK`) : aucun emprunt à moitié créé.

**Vérifier** avec de faux outils (affiche `Livre introuvable`) :

```powershell
cd backend
node -e "const {LoanService}=require('./src/services/LoanService'); const uow={run:(w)=>w({books:{findByIdForUpdate:async()=>undefined},loans:{hasActive:async()=>false}})}; new LoanService({},uow).borrow({id:1},9).catch(e=>console.log(e.message))"
cd ..
```

### Étape 10 — L'authentification avec JWT

> **En ce moment** (phase 3, étape 10 sur 16) : nous identifions les utilisateurs.

**Pourquoi maintenant ?** Les routes de l'étape 11 doivent savoir **qui** appelle (R5, R6). Il faut donc d'abord pouvoir inscrire, connecter et reconnaître quelqu'un.

**Comment ça marche, en bref**

1. À l'inscription, on enregistre une **empreinte** du mot de passe (jamais le mot de passe).
2. À la connexion, si le mot de passe correspond, le serveur remet un **jeton** (JWT) signé.
3. Pour chaque requête suivante, le client renvoie ce jeton dans l'en-tête `Authorization: Bearer <jeton>`. C'est son « badge ».

**Ordre des fichiers** : l'outil de hachage, l'outil de jeton, le service qui les utilise, puis le middleware qui contrôle le badge.

#### `backend/src/security/passwordHasher.js`

**Objectif.** Transformer un mot de passe en empreinte, et comparer un mot de passe à une empreinte.

```js
// bcryptjs : bibliothèque de hachage de mots de passe.
const bcrypt = require('bcryptjs');
const passwordHasher = {
  // hash : "sara123" -> "$2a$10$..." (illisible, impossible à inverser)
  // Le 10 est le coût : plus il est grand, plus c'est lent et sûr.
  hash: (password) => bcrypt.hash(password, 10),
  // compare : le mot de passe tapé correspond-il à l'empreinte ? (true / false)
  compare: (password, hash) => bcrypt.compare(password, hash),
};
module.exports = { passwordHasher };
```

#### `backend/src/security/tokenService.js`

**Objectif.** Fabriquer et vérifier les jetons JWT.

```js
const jwt = require('jsonwebtoken');

// "secret" = la clé secrète qui signe les jetons. Qui la connaît peut les falsifier.
function createTokenService(secret) {
  return {
    // Crée un jeton valable 1 heure.
    // sub (subject) = l'identifiant de l'utilisateur (en texte, comme le veut la norme JWT)
    sign: (user) => jwt.sign({ sub: String(user.id), role: user.role }, secret, { expiresIn: '1h' }),
    // Vérifie la signature et la date d'expiration ; lance une erreur si le jeton est faux.
    // algorithms: ['HS256'] : on n'accepte que l'algorithme attendu.
    verify: (token) => {
      const payload = jwt.verify(token, secret, { algorithms: ['HS256'] });
      // On rend { id, role } : Number() remet l'id en nombre.
      return { id: Number(payload.sub), role: payload.role };
    },
  };
}
module.exports = { createTokenService };
```

#### `backend/src/services/AuthService.js`

**Objectif.** Inscrire, connecter, et créer le compte bibliothécaire au premier démarrage.

```js
const { readCredentials, validateNewUser } = require('../domain/userRules');
const { unauthorized, conflict } = require('../domain/errors');

class AuthService {
  // Trois outils reçus : accès aux utilisateurs, hachage, jetons.
  constructor(userRepository, passwordHasher, tokenService) {
    this.users = userRepository;
    this.hasher = passwordHasher;
    this.tokens = tokenService;
  }

  // role ne vient jamais de la requête : personne ne se déclare bibliothécaire.
  // Par défaut 'member'. Seul ensureLibrarian() passe 'librarian'.
  async register(data, role = 'member') {
    const { email, password } = validateNewUser(data); // 1. valider
    const passwordHash = await this.hasher.hash(password); // 2. hacher
    // 3. créer, sauf si l'email existe déjà (alors user vaut undefined)
    const user = await this.users.createIfEmailFree({ email, passwordHash, role });
    if (!user) throw conflict('Cet email est déjà utilisé');
    return user;
  }

  async login(data) {
    const { email, password } = readCredentials(data);
    const user = await this.users.findByEmail(email);
    // Valide seulement si l'utilisateur existe ET que le mot de passe correspond.
    const valid = user && (await this.hasher.compare(password, user.passwordHash));
    // Même message dans les deux cas : on ne révèle pas si c'est l'email ou le mot de passe.
    if (!valid) throw unauthorized('Email ou mot de passe incorrect');
    return { token: this.tokens.sign(user), user };
  }

  // Crée le compte bibliothécaire au premier démarrage seulement.
  async ensureLibrarian(data) {
    const { email } = readCredentials(data);
    // S'il n'existe pas encore, on le crée avec le rôle 'librarian'.
    if (!(await this.users.findByEmail(email))) await this.register(data, 'librarian');
  }
}
module.exports = { AuthService };
```

#### `backend/src/middlewares/auth.js`

**Objectif.** Deux « portiers » placés devant les routes : `authenticate` (avez-vous un badge valide ?) et `requireRole` (avez-vous le bon rôle ?).

```js
const { unauthorized, forbidden } = require('../domain/errors');

// Un middleware est une fonction qui s'exécute AVANT le contrôleur.
// Elle appelle next() pour laisser passer, ou lance une erreur pour bloquer.
const authenticate = (tokenService) => (req, res, next) => {
  // L'en-tête ressemble à : "Bearer eyJhbGci..." -> on le coupe en deux au niveau de l'espace.
  const [scheme, token] = (req.headers.authorization || '').split(' ');
  if (scheme !== 'Bearer' || !token) throw unauthorized('Connexion requise');
  try {
    // Jeton valide : on retient l'utilisateur dans req.user pour la suite.
    req.user = tokenService.verify(token);
  } catch {
    // Jeton falsifié ou expiré
    throw unauthorized('Jeton invalide ou expiré');
  }
  next(); // tout va bien : on passe à l'étape suivante
};

// Autorise seulement un rôle précis (ex. 'librarian').
// S'utilise APRÈS authenticate, qui a rempli req.user.
const requireRole = (role) => (req, res, next) => {
  if (req.user.role !== role) throw forbidden('Droits insuffisants');
  next();
};
module.exports = { authenticate, requireRole };
```

**Comprendre** : on enregistre une **empreinte** du mot de passe. À la connexion, le serveur remet un **jeton** signé, que le client renvoie dans `Authorization: Bearer <jeton>`. Un JWT est signé mais **lisible** : n'y mettez aucun secret.

**Vérifier** (affiche `{ id: 7, role: 'member' }`) :

```powershell
cd backend
node -e "const t=require('./src/security/tokenService').createTokenService('essai'); console.log(t.verify(t.sign({id:7,role:'member'})))"
cd ..
```

### Étape 11 — L'API REST

> **En ce moment** (phase 3, étape 11 sur 16) : nous publions les adresses et relions tous les composants.

**Pourquoi maintenant ?** Toutes les briques existent : règles, SQL, services, sécurité. Il reste à les **exposer** (contrôleurs et routes) puis à les **assembler** (`app.js`, `server.js`).

| Méthode et adresse | Accès | Succès |
| --- | --- | --- |
| `POST /api/auth/register` | tous | 201 |
| `POST /api/auth/login` | tous | 200 |
| `GET /api/books` et `GET /api/books/:id` | tous | 200 |
| `POST /api/books` | bibliothécaire | 201 |
| `GET /api/loans` | connecté | 200 |
| `POST /api/loans` | connecté | 201 |
| `POST /api/loans/:id/return` | propriétaire ou bibliothécaire | 200 |

**Ordre** : les contrôleurs, les routes, puis l'assemblage.

#### `backend/src/controllers/AuthController.js`

**Objectif.** Faire le lien entre HTTP et `AuthService` : lire la demande, appeler le service, répondre.

```js
const { toPublicUser } = require('../models/User');

class AuthController {
  constructor(authService) {
    this.service = authService;
  }

  // POST /api/auth/register
  // "register = async (req, res) => ..." : fonction fléchée dans la classe,
  // pour que "this" reste valable quand Express l'appellera.
  register = async (req, res) => {
    // req.body = le JSON envoyé. "?? {}" : s'il est absent, on prend un objet vide.
    // Notez qu'on NE transmet PAS de rôle : toujours 'member'.
    const user = await this.service.register(req.body ?? {});
    // 201 = "créé". toPublicUser cache l'empreinte du mot de passe.
    res.status(201).json(toPublicUser(user));
  };

  // POST /api/auth/login
  login = async (req, res) => {
    const { token, user } = await this.service.login(req.body ?? {});
    res.json({ token, user: toPublicUser(user) }); // code 200 par défaut
  };
}
module.exports = { AuthController };
```

#### `backend/src/controllers/BookController.js`

**Objectif.** Les trois actions HTTP sur les livres.

```js
class BookController {
  constructor(bookService) {
    this.service = bookService;
  }

  // GET /api/books : renvoie la liste en JSON
  list = async (req, res) => res.json(await this.service.list());

  // GET /api/books/:id : ":id" de l'adresse est lu dans req.params.id (du texte).
  // Number() le transforme en nombre ; le service le validera.
  get = async (req, res) => res.json(await this.service.get(Number(req.params.id)));

  // POST /api/books : crée un livre, répond 201
  create = async (req, res) => res.status(201).json(await this.service.add(req.body ?? {}));
}
module.exports = { BookController };
```

#### `backend/src/controllers/LoanController.js`

**Objectif.** Les trois actions HTTP sur les emprunts. `req.user` a été rempli par le middleware `authenticate`.

```js
class LoanController {
  constructor(loanService) {
    this.service = loanService;
  }

  // GET /api/loans : les emprunts de la personne connectée
  list = async (req, res) => res.json(await this.service.listFor(req.user));

  // POST /api/loans avec { "bookId": 3 }. "?." évite un plantage si le corps est absent.
  create = async (req, res) =>
    res.status(201).json(await this.service.borrow(req.user, req.body?.bookId));

  // POST /api/loans/:id/return : rend l'emprunt numéro :id
  giveBack = async (req, res) =>
    res.json(await this.service.giveBack(req.user, Number(req.params.id)));
}
module.exports = { LoanController };
```

#### `backend/src/routes/index.js`

**Objectif.** Associer chaque **adresse** à son contrôleur et aux portiers qui la protègent. C'est ici que **R5** est appliquée.

```js
const { Router } = require('express');
const { authenticate, requireRole } = require('../middlewares/auth');

// Reçoit tout ce dont il a besoin (déstructuration) et renvoie un "router" Express.
function createRouter({ authController, bookController, loanController, tokenService }) {
  const router = Router();
  // "auth" = le portier "avez-vous un badge valide ?"
  const auth = authenticate(tokenService);

  // Routes publiques : aucun portier
  router.post('/auth/register', authController.register);
  router.post('/auth/login', authController.login);

  router.get('/books', bookController.list);
  router.get('/books/:id', bookController.get);
  // Les portiers s'exécutent de gauche à droite : badge, puis rôle, puis contrôleur.
  router.post('/books', auth, requireRole('librarian'), bookController.create); // R5

  // Routes réservées aux personnes connectées
  router.get('/loans', auth, loanController.list);
  router.post('/loans', auth, loanController.create);
  router.post('/loans/:id/return', auth, loanController.giveBack);

  return router;
}
module.exports = { createRouter };
```

#### `backend/src/app.js` (version finale)

Remplacez **tout** le fichier.

**Objectif.** L'**assemblage** : le seul endroit qui crée les composants et les relie entre eux.

```js
const express = require('express');
const cors = require('cors');
const { createUnitOfWork } = require('./db/unitOfWork');
const { BookRepository } = require('./repositories/BookRepository');
const { LoanRepository } = require('./repositories/LoanRepository');
const { UserRepository } = require('./repositories/UserRepository');
const { BookService } = require('./services/BookService');
const { LoanService } = require('./services/LoanService');
const { AuthService } = require('./services/AuthService');
const { AuthController } = require('./controllers/AuthController');
const { BookController } = require('./controllers/BookController');
const { LoanController } = require('./controllers/LoanController');
const { passwordHasher } = require('./security/passwordHasher');
const { createTokenService } = require('./security/tokenService');
const { createRouter } = require('./routes');
const { errorHandler } = require('./middlewares/errorHandler');

// Le seul endroit qui choisit et relie les composants.
// Reçoit : le pool de connexions, le secret JWT, l'adresse du frontend autorisée.
function createApp({ pool, jwtSecret, corsOrigin }) {
  // Pour les transactions : à chaque connexion de transaction, on fabrique
  // des repositories branchés dessus.
  const unitOfWork = createUnitOfWork(pool, (db) => ({
    books: new BookRepository(db),
    loans: new LoanRepository(db),
  }));
  const tokenService = createTokenService(jwtSecret);
  // On construit de l'intérieur vers l'extérieur : repository -> service -> contrôleur.
  const authService = new AuthService(new UserRepository(pool), passwordHasher, tokenService);
  const bookService = new BookService(new BookRepository(pool));
  const loanService = new LoanService(new LoanRepository(pool), unitOfWork);

  const app = express();
  // CORS : autorise le navigateur à appeler l'API depuis l'adresse du frontend.
  app.use(cors({ origin: corsOrigin }));
  // Lit le JSON des requêtes et le met dans req.body.
  app.use(express.json());
  // Route de santé, utilisée par Docker (étape 14).
  app.get('/api/health', (req, res) => res.json({ status: 'ok' }));
  // Toutes nos routes commencent par /api.
  app.use('/api', createRouter({
    authController: new AuthController(authService),
    bookController: new BookController(bookService),
    loanController: new LoanController(loanService),
    tokenService,
  }));
  // Aucune route n'a correspondu : 404 en JSON.
  app.use((req, res) => res.status(404).json({ error: 'Route introuvable' }));
  // TOUJOURS en dernier : attrape les erreurs de tout ce qui précède.
  app.use(errorHandler);

  // On renvoie aussi authService : server.js en a besoin pour créer le bibliothécaire.
  return { app, authService };
}
module.exports = { createApp };
```

#### `backend/src/server.js` (version finale)

Remplacez **tout** le fichier.

**Objectif.** Démarrer l'application réelle : configuration, base, compte bibliothécaire, écoute du port.

```js
const { loadConfig } = require('./config');
const { createPool } = require('./db/pool');
const { createApp } = require('./app');

// async : on utilise "await" à l'intérieur.
async function start() {
  const config = loadConfig(); // lit et vérifie les réglages (échoue si l'un manque)
  const pool = createPool(config.databaseUrl); // connexion à PostgreSQL
  // { ...config, pool } : tous les réglages, plus le pool
  const { app, authService } = createApp({ ...config, pool });
  // Crée le bibliothécaire s'il n'existe pas encore.
  await authService.ensureLibrarian(config.admin);
  const server = app.listen(config.port, () => console.log(`API sur le port ${config.port}`));
  // Arrêt propre demandé par Docker : on ferme le serveur, puis la base.
  process.on('SIGTERM', () => server.close(() => pool.end()));
}

// Si le démarrage échoue (variable manquante, base injoignable...),
// on affiche la raison et on quitte avec un code d'erreur.
start().catch((err) => {
  console.error('Démarrage impossible :', err.message);
  process.exit(1);
});
```

**Comprendre** : c'est l'**injection de dépendances**. Chaque composant reçoit ses outils au lieu de les créer. Avec Express 5, une erreur dans une fonction `async` arrive seule dans `errorHandler`.

**Vérifier** (affiche `assemblage OK`) :

```powershell
cd backend
node -e "require('./src/app').createApp({pool:{},jwtSecret:'essai'}); console.log('assemblage OK')"
cd ..
```

### Étape 12 — Relire avec SOLID

> **En ce moment** (phase 3, étape 12 sur 16) : nous mettons des noms sur nos choix. Ouvrez les fichiers cités.

**Pourquoi maintenant ?** On comprend mieux un principe quand on l'a **déjà appliqué**. Vous n'écrivez rien ici : vous relisez ce que vous avez fait.

| Principe | Idée simple | Dans notre code |
| --- | --- | --- |
| **S** : responsabilité unique | Un fichier, une raison de changer | Règles, SQL et HTTP sont séparés |
| **O** : ouvert / fermé | Ajouter sans réécrire | Un nouveau refus utilise `errors.js` sans toucher les contrôleurs |
| **L** : substitution de Liskov | Un remplaçant tient les mêmes promesses | Les faux outils des vérifications remplacent les vrais |
| **I** : séparation des interfaces | Ne dépendre que du nécessaire | `authenticate` n'utilise que `verify` |
| **D** : inversion des dépendances | La règle ne choisit pas ses outils | Les services reçoivent tout ; `createApp` décide |

**Vérifier** : si l'on remplace PostgreSQL, quels dossiers changent ? `db` et `repositories`, plus leur assemblage dans `app.js` et `server.js`.

## Phase 4 — Docker

### Étape 13 — Le Dockerfile du backend

> **En ce moment** (phase 4, étape 13 sur 16) : nous mettons le backend dans une boîte qui fonctionne pareil sur toutes les machines.

**Pourquoi maintenant ?** Le backend est terminé. On l'emballe pour qu'il tourne de la même façon chez vous, chez un collègue ou sur un serveur : fini le « ça marche sur ma machine ».

Une **image** est un modèle figé ; un **conteneur** est une image en train de tourner. Le **Dockerfile** est la recette de l'image.

#### `backend/Dockerfile`

**Objectif.** Décrire, ligne par ligne, comment fabriquer l'image du backend.

```dockerfile
# Point de départ : une petite image Linux (alpine) qui contient déjà Node 22
FROM node:22-alpine
# Dossier de travail dans l'image : toutes les commandes suivantes s'y exécutent
WORKDIR /app
# Indique le mode "production" (certaines bibliothèques s'optimisent)
ENV NODE_ENV=production
# On copie D'ABORD seulement la liste des dépendances...
COPY package.json package-lock.json ./
# ...et on les installe. "npm ci" suit exactement package-lock.json ;
# --omit=dev ignore les outils de développement.
# Docker garde cette étape en cache : tant que les dépendances ne changent pas, c'est instantané.
RUN npm ci --omit=dev
# ENSUITE on copie notre code (qui change souvent)
COPY src ./src
# Le programme tourne avec un utilisateur normal, pas en administrateur
USER node
# Documente le port utilisé par l'application
EXPOSE 3000
# Commande lancée au démarrage du conteneur
CMD ["node", "src/server.js"]
```

| Ligne | Explication |
| --- | --- |
| `FROM` | Partir d'une petite image contenant Node 22 |
| `WORKDIR` | Travailler dans le dossier `/app` |
| `ENV` | Indiquer le mode production |
| `COPY package...` puis `RUN npm ci` | Installer d'abord les dépendances : Docker réutilise cette couche tant qu'elles ne changent pas |
| `COPY src` | Copier notre code |
| `USER node` | Ne pas tourner en administrateur |
| `EXPOSE` | Documenter le port utilisé |
| `CMD` | Commande lancée au démarrage |

#### `backend/.dockerignore`

**Objectif.** Liste de ce qu'on n'envoie **pas** à Docker au moment de construire l'image.

```text
# Les dépendances sont réinstallées dans l'image (npm ci), inutile de les envoyer
node_modules
# Fichier de journal inutile
npm-debug.log
# Contient des secrets : ne jamais l'embarquer dans une image
.env
```

**Vérifier** : Docker Desktop est ouvert et la construction se termine sans erreur.

```powershell
docker build -t libraryhub-backend ./backend
```

### Étape 14 — Docker Compose

> **En ce moment** (phase 4, étape 14 sur 16) : nous lançons la base et le backend avec une seule commande.

**Pourquoi maintenant ?** L'application a besoin de **deux** conteneurs (la base et le backend) qui se parlent. Docker Compose les décrit dans un seul fichier et les démarre ensemble, dans le bon ordre.

#### `.env` (à la racine de `libraryhub-lite`)

**Objectif.** Regrouper les **secrets et réglages** au même endroit. Ce fichier n'est pas enregistré dans Git (voir `.gitignore`).

```text
# Identifiants de la base PostgreSQL
POSTGRES_USER=library
POSTGRES_PASSWORD=ChangezMoi123
# Secret qui signe les jetons JWT : 32 caractères minimum
JWT_SECRET=remplacez_par_une_longue_phrase_secrete_de_32_caracteres_ou_plus
# Compte bibliothécaire créé au premier démarrage (étape 11)
ADMIN_EMAIL=admin@library.local
ADMIN_PASSWORD=Admin1234!
```

#### `.env.example`

**Objectif.** Un **modèle sans secrets**, enregistré dans Git : un collègue sait quelles variables remplir sans voir vos mots de passe.

```text
POSTGRES_USER=library
POSTGRES_PASSWORD=
JWT_SECRET=
ADMIN_EMAIL=
ADMIN_PASSWORD=
```

Dans le mot de passe PostgreSQL, évitez les espaces et les caractères `@ : / # ? % $` : il est inséré dans une adresse de connexion, ces caractères la casseraient.

#### `docker-compose.yml` (à la racine)

**Objectif.** Décrire les deux services, leurs réglages et leur ordre de démarrage.

```yaml
services:
  # ───── SERVICE 1 : la base de données ─────
  db:
    # Image officielle téléchargée (version 16, légère)
    image: postgres:16-alpine
    environment:
      # ${...} est remplacé par la valeur lue dans le fichier .env
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      # Nom de la base créée au premier démarrage
      POSTGRES_DB: library
    volumes:
      # Volume nommé : les données survivent à l'arrêt du conteneur
      - pg_data:/var/lib/postgresql/data
      # Notre fichier SQL est placé dans le dossier magique d'initialisation.
      # ":ro" = lecture seule. Il n'est exécuté QUE si le volume est vide.
      - ./backend/db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    # Test de santé : la base est-elle prête à répondre ?
    # "$${...}" : le double $ empêche Compose de remplacer la variable lui-même ;
    # c'est le conteneur qui la lira.
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U $${POSTGRES_USER} -d library"]
      interval: 5s # on teste toutes les 5 secondes
      timeout: 5s # chaque test a 5 secondes pour répondre
      retries: 10 # après 10 échecs, le service est déclaré en panne

  # ───── SERVICE 2 : notre API ─────
  backend:
    # Construire l'image avec le Dockerfile du dossier ./backend
    build: ./backend
    ports:
      # "port de votre machine : port du conteneur" -> http://localhost:3000
      - "3000:3000"
    environment:
      PORT: 3000
      # Adresse de la base. Entre conteneurs, on utilise le NOM du service ("db"),
      # pas "localhost" (qui désignerait le conteneur backend lui-même).
      DATABASE_URL: postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/library
      JWT_SECRET: ${JWT_SECRET}
      ADMIN_EMAIL: ${ADMIN_EMAIL}
      ADMIN_PASSWORD: ${ADMIN_PASSWORD}
      # Adresse du frontend autorisée par CORS
      CORS_ORIGIN: http://localhost:5173
    # Ne démarrer le backend qu'une fois la base déclarée "healthy"
    depends_on:
      db:
        condition: service_healthy
    # Test de santé : appelle /api/health et réussit (0) ou échoue (1)
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://localhost:3000/api/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"]
      interval: 5s
      timeout: 5s
      retries: 10

# Déclaration du volume utilisé par la base
volumes:
  pg_data:
```

| Élément | Explication |
| --- | --- |
| `services` | Les conteneurs : `db` et `backend` |
| `image` / `build` | Image téléchargée / image construite avec notre Dockerfile |
| `environment` | Réglages ; `${...}` est lu dans `.env` |
| `@db:5432` | Entre conteneurs, on s'appelle par le nom du service, pas `localhost` |
| `pg_data` | Volume : les données survivent à l'arrêt |
| `init.sql` | Exécuté **seulement** quand le volume est vide |
| `ports` | Rend l'API visible sur votre machine |
| `healthcheck` et `depends_on` | Le backend attend que la base soit prête |

**Vérifier** : les deux services sont `healthy` et la liste des livres renvoie `[]`.

```powershell
# Construire, démarrer en arrière-plan (-d) et attendre que tout soit prêt (--wait)
docker compose up --build -d --wait
# Voir l'état des conteneurs
docker compose ps
# Interroger l'API (curl.exe, pas curl, sous PowerShell)
curl.exe http://localhost:3000/api/books
```

| Commande utile | Effet |
| --- | --- |
| `docker compose logs -f backend` | Lire les journaux |
| `docker compose up --build -d` | Appliquer une modification du code |
| `docker compose down` | Arrêter en gardant les données |
| `docker compose down -v` | Arrêter et **effacer** les données |

## Phase 5 — Les tests automatiques avec Postman

### Étape 15 — La collection de tests

> **En ce moment** (phase 5, étape 15 sur 16) : Postman vérifie seul les règles sur l'application lancée par Docker.

**Pourquoi maintenant ?** Les vérifications des étapes précédentes testaient un fichier à la fois, avec de faux outils. Ici, on teste **l'application complète**, comme le ferait le frontend : vraie base, vrai serveur.

Une **collection** est une liste de requêtes rangées. Chaque requête contient des **tests** (code attendu, contenu) et peut enregistrer une valeur, comme un jeton, pour les suivantes.

#### `postman/LibraryHub-Lite.postman_collection.json`

**Objectif.** Décrire tous les scénarios de test. Le JSON n'accepte pas les commentaires : la lecture guidée est donc **juste après** le fichier.

```json
{
  "info": { "name": "LibraryHub Lite", "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json" },
  "variable": [
    { "key": "baseUrl", "value": "http://localhost:3000/api" },
    { "key": "adminEmail", "value": "admin@library.local" },
    { "key": "adminPassword", "value": "Admin1234!" }
  ],
  "item": [
    { "name": "1. Préparation et connexion", "item": [
      { "name": "Santé", "request": { "method": "GET", "url": "{{baseUrl}}/health" },
        "event": [
          { "listen": "prerequest", "script": { "exec": ["pm.collectionVariables.set('run', Date.now());"] } },
          { "listen": "test", "script": { "exec": ["pm.test('200', () => pm.response.to.have.status(200));"] } }
        ] },
      { "name": "Connexion bibliothécaire", "request": { "method": "POST", "url": "{{baseUrl}}/auth/login", "body": { "mode": "raw", "raw": "{\"email\":\"{{adminEmail}}\",\"password\":\"{{adminPassword}}\"}", "options": { "raw": { "language": "json" } } } },
        "event": [{ "listen": "test", "script": { "exec": ["pm.test('200', () => pm.response.to.have.status(200));", "pm.collectionVariables.set('adminToken', pm.response.json().token);"] } }] },
      { "name": "Inscription Sara", "request": { "method": "POST", "url": "{{baseUrl}}/auth/register", "body": { "mode": "raw", "raw": "{\"email\":\"sara{{run}}@test.fr\",\"password\":\"password123\",\"role\":\"librarian\"}", "options": { "raw": { "language": "json" } } } },
        "event": [{ "listen": "test", "script": { "exec": ["pm.test('201', () => pm.response.to.have.status(201));", "pm.test('rôle adhérent, sans mot de passe', () => { pm.expect(pm.response.json().role).to.eql('member'); pm.expect(pm.response.json()).to.not.have.property('passwordHash'); });"] } }] },
      { "name": "Connexion Sara", "request": { "method": "POST", "url": "{{baseUrl}}/auth/login", "body": { "mode": "raw", "raw": "{\"email\":\"sara{{run}}@test.fr\",\"password\":\"password123\"}", "options": { "raw": { "language": "json" } } } },
        "event": [{ "listen": "test", "script": { "exec": ["pm.test('200', () => pm.response.to.have.status(200));", "pm.collectionVariables.set('saraToken', pm.response.json().token);"] } }] },
      { "name": "Inscription Karim", "request": { "method": "POST", "url": "{{baseUrl}}/auth/register", "body": { "mode": "raw", "raw": "{\"email\":\"karim{{run}}@test.fr\",\"password\":\"password123\"}", "options": { "raw": { "language": "json" } } } },
        "event": [{ "listen": "test", "script": { "exec": ["pm.test('201', () => pm.response.to.have.status(201));"] } }] },
      { "name": "Connexion Karim", "request": { "method": "POST", "url": "{{baseUrl}}/auth/login", "body": { "mode": "raw", "raw": "{\"email\":\"karim{{run}}@test.fr\",\"password\":\"password123\"}", "options": { "raw": { "language": "json" } } } },
        "event": [{ "listen": "test", "script": { "exec": ["pm.test('200', () => pm.response.to.have.status(200));", "pm.collectionVariables.set('karimToken', pm.response.json().token);"] } }] }
    ] },
    { "name": "2. Catalogue", "item": [
      { "name": "Ajout par le bibliothécaire", "request": { "method": "POST", "url": "{{baseUrl}}/books", "auth": { "type": "bearer", "bearer": [{ "key": "token", "value": "{{adminToken}}" }] }, "body": { "mode": "raw", "raw": "{\"title\":\"Dune {{run}}\",\"author\":\"Herbert\",\"totalCopies\":1}", "options": { "raw": { "language": "json" } } } },
        "event": [{ "listen": "test", "script": { "exec": ["pm.test('201', () => pm.response.to.have.status(201));", "pm.collectionVariables.set('bookId', pm.response.json().id);"] } }] },
      { "name": "R5 ajout par un adhérent", "request": { "method": "POST", "url": "{{baseUrl}}/books", "auth": { "type": "bearer", "bearer": [{ "key": "token", "value": "{{saraToken}}" }] } },
        "event": [{ "listen": "test", "script": { "exec": ["pm.test('403', () => pm.response.to.have.status(403));"] } }] },
      { "name": "Ajout sans jeton", "request": { "method": "POST", "url": "{{baseUrl}}/books" },
        "event": [{ "listen": "test", "script": { "exec": ["pm.test('401', () => pm.response.to.have.status(401));"] } }] },
      { "name": "Livre incomplet", "request": { "method": "POST", "url": "{{baseUrl}}/books", "auth": { "type": "bearer", "bearer": [{ "key": "token", "value": "{{adminToken}}" }] }, "body": { "mode": "raw", "raw": "{\"author\":\"X\"}", "options": { "raw": { "language": "json" } } } },
        "event": [{ "listen": "test", "script": { "exec": ["pm.test('400', () => pm.response.to.have.status(400));"] } }] }
    ] },
    { "name": "3. Emprunts", "item": [
      { "name": "Sara emprunte", "request": { "method": "POST", "url": "{{baseUrl}}/loans", "auth": { "type": "bearer", "bearer": [{ "key": "token", "value": "{{saraToken}}" }] }, "body": { "mode": "raw", "raw": "{\"bookId\":{{bookId}}}", "options": { "raw": { "language": "json" } } } },
        "event": [{ "listen": "test", "script": { "exec": ["pm.test('201', () => pm.response.to.have.status(201));", "pm.collectionVariables.set('loanId', pm.response.json().id);"] } }] },
      { "name": "R2 deux fois le même livre", "request": { "method": "POST", "url": "{{baseUrl}}/loans", "auth": { "type": "bearer", "bearer": [{ "key": "token", "value": "{{saraToken}}" }] }, "body": { "mode": "raw", "raw": "{\"bookId\":{{bookId}}}", "options": { "raw": { "language": "json" } } } },
        "event": [{ "listen": "test", "script": { "exec": ["pm.test('409 déjà emprunté', () => { pm.response.to.have.status(409); pm.expect(pm.response.json().error).to.include('déjà'); });"] } }] },
      { "name": "R1 stock vide", "request": { "method": "POST", "url": "{{baseUrl}}/loans", "auth": { "type": "bearer", "bearer": [{ "key": "token", "value": "{{karimToken}}" }] }, "body": { "mode": "raw", "raw": "{\"bookId\":{{bookId}}}", "options": { "raw": { "language": "json" } } } },
        "event": [{ "listen": "test", "script": { "exec": ["pm.test('409 aucun exemplaire', () => { pm.response.to.have.status(409); pm.expect(pm.response.json().error).to.include('Aucun'); });"] } }] },
      { "name": "R4 stock à 0", "request": { "method": "GET", "url": "{{baseUrl}}/books/{{bookId}}" },
        "event": [{ "listen": "test", "script": { "exec": ["pm.test('stock 0', () => pm.expect(pm.response.json().availableCopies).to.eql(0));"] } }] },
      { "name": "R6 Karim rend l'emprunt de Sara", "request": { "method": "POST", "url": "{{baseUrl}}/loans/{{loanId}}/return", "auth": { "type": "bearer", "bearer": [{ "key": "token", "value": "{{karimToken}}" }] } },
        "event": [{ "listen": "test", "script": { "exec": ["pm.test('403', () => pm.response.to.have.status(403));"] } }] },
      { "name": "Sara rend", "request": { "method": "POST", "url": "{{baseUrl}}/loans/{{loanId}}/return", "auth": { "type": "bearer", "bearer": [{ "key": "token", "value": "{{saraToken}}" }] } },
        "event": [{ "listen": "test", "script": { "exec": ["pm.test('200 rendu', () => { pm.response.to.have.status(200); pm.expect(pm.response.json().status).to.eql('rendu'); });"] } }] },
      { "name": "R3 second retour", "request": { "method": "POST", "url": "{{baseUrl}}/loans/{{loanId}}/return", "auth": { "type": "bearer", "bearer": [{ "key": "token", "value": "{{saraToken}}" }] } },
        "event": [{ "listen": "test", "script": { "exec": ["pm.test('409', () => pm.response.to.have.status(409));"] } }] },
      { "name": "R4 stock revenu à 1", "request": { "method": "GET", "url": "{{baseUrl}}/books/{{bookId}}" },
        "event": [{ "listen": "test", "script": { "exec": ["pm.test('stock 1', () => pm.expect(pm.response.json().availableCopies).to.eql(1));"] } }] },
      { "name": "Liste des emprunts de Sara", "request": { "method": "GET", "url": "{{baseUrl}}/loans", "auth": { "type": "bearer", "bearer": [{ "key": "token", "value": "{{saraToken}}" }] } },
        "event": [{ "listen": "test", "script": { "exec": ["pm.test('un emprunt', () => pm.expect(pm.response.json()).to.have.lengthOf(1));"] } }] }
    ] },
    { "name": "4. Erreurs", "item": [
      { "name": "Livre inexistant", "request": { "method": "GET", "url": "{{baseUrl}}/books/999999999" },
        "event": [{ "listen": "test", "script": { "exec": ["pm.test('404', () => pm.response.to.have.status(404));"] } }] },
      { "name": "JSON invalide", "request": { "method": "POST", "url": "{{baseUrl}}/auth/login", "body": { "mode": "raw", "raw": "{oups", "options": { "raw": { "language": "json" } } } },
        "event": [{ "listen": "test", "script": { "exec": ["pm.test('400', () => pm.response.to.have.status(400));"] } }] }
    ] }
  ]
}
```

**Lecture guidée du fichier**

| Élément du JSON | Rôle |
| --- | --- |
| `variable` | Valeurs réutilisables partout avec `{{nom}}` : adresse de l'API, compte administrateur |
| `item` | Les requêtes, rangées en 4 dossiers qui s'exécutent **dans l'ordre** |
| `request` | La requête envoyée : méthode, adresse, corps JSON (`body`), jeton (`auth` / `bearer`) |
| `event` → `test` | Le code exécuté **après** la réponse : `pm.test('nom', () => ...)` vérifie un code ou un contenu |
| `event` → `prerequest` | Le code exécuté **avant** la requête (ici : fabriquer un numéro unique `run`) |
| `pm.collectionVariables.set(...)` | Mémoriser une valeur (jeton, identifiant) pour les requêtes suivantes |

**Ce que prouve chaque scénario**

| Dossier | Requêtes | Ce qui est vérifié |
| --- | --- | --- |
| 1. Préparation | Santé, connexions, inscriptions | L'API répond ; on obtient les jetons de l'administrateur, de Sara et de Karim. `run` (l'heure actuelle) rend les emails uniques, donc la collection est relançable à volonté. |
| 1. Préparation | Inscription Sara | On envoie `"role":"librarian"` **exprès** : l'API doit l'ignorer. Sara reste `member` et aucun `passwordHash` ne fuit. |
| 2. Catalogue | Ajout, ajout par Sara, sans jeton, incomplet | Le bibliothécaire ajoute (201) ; R5 : un adhérent est refusé (403) ; sans jeton : 401 ; données incomplètes : 400. |
| 3. Emprunts | Du premier emprunt au dernier contrôle | Le livre n'a **qu'un exemplaire** : Sara l'emprunte (201), R2 la bloque si elle recommence (409), R1 bloque Karim (409), R4 le stock passe à 0, R6 Karim ne peut pas rendre l'emprunt de Sara (403), Sara rend (200), R3 un second retour est refusé (409), R4 le stock revient à 1. |
| 4. Erreurs | Livre inexistant, JSON invalide | Le gardien d'erreurs répond 404 et 400 proprement. |

**À faire dans Postman**

1. **Import** puis choisissez le fichier JSON.
2. Si vous avez changé le compte administrateur dans `.env`, modifiez les variables de la collection.
3. Ouvrez le menu de la collection, **Run**, puis lancez-la dans l'ordre.

**Vérifier** : tous les tests sont verts. La même collection se lance aussi en ligne de commande avec [Newman](https://www.npmjs.com/package/newman) :

```powershell
npx --yes newman@6 run postman/LibraryHub-Lite.postman_collection.json
```

**Comprendre** : cassez une règle (supprimez la ligne R3 de `loanRules.js`), reconstruisez avec `docker compose up --build -d --wait`, relancez, lisez l'échec, puis réparez. C'est exactement à cela que servent les tests : vous avertir quand un changement casse une règle.

## Phase 6 — Devoir : le frontend

### Étape 16 — Créer la vue

> **En ce moment** (phase 6, étape 16 sur 16) : vous construisez seuls la vue, dans `frontend/`. Le backend ne change pas.

**Pourquoi maintenant ?** L'API est terminée, testée et documentée par les tests Postman. Le frontend n'a plus qu'à **consommer** cette API : c'est la partie « Vue » de MVC.

React est conseillé, un autre framework est accepté. Pour démarrer avec [Vite](https://vite.dev/guide/) :

```powershell
# Créer le projet React dans le dossier frontend
npm.cmd create vite@latest frontend -- --template react
cd frontend
# Installer les dépendances
npm install
# Lancer le serveur de développement (http://localhost:5173)
npm run dev
```

L'adresse `http://localhost:5173` est autorisée par le backend. Avec un autre port, changez `CORS_ORIGIN`.

| Écran | Contenu | Appels API |
| --- | --- | --- |
| Inscription et connexion | email, mot de passe | `/auth/register`, `/auth/login` |
| Catalogue | livres, stock, bouton Emprunter | `GET /books`, `POST /loans` avec `{ bookId }` |
| Mes emprunts | statut, bouton Rendre | `GET /loans`, `POST /loans/:id/return` |
| Ajout d'un livre | visible pour le bibliothécaire | `POST /books` avec `{ title, author, totalCopies }` |

**Exemple d'appel protégé**, commenté :

```js
// fetch() envoie une requête HTTP. "await" attend la réponse.
// Le jeton, obtenu à la connexion, est placé dans l'en-tête Authorization
// sous la forme "Bearer <jeton>" : c'est le badge que le backend vérifie.
const response = await fetch('http://localhost:3000/api/loans', {
  headers: { Authorization: `Bearer ${token}` },
});
// On lit le JSON de la réponse.
const data = await response.json();
// response.ok est faux pour les codes 4xx et 5xx.
// Dans ce cas l'API a renvoyé { error: "..." } : on lance une erreur
// avec ce message pour pouvoir l'afficher à l'utilisateur.
if (!response.ok) throw new Error(data.error);
```

**Livrables**

- [ ] Les quatre écrans fonctionnent avec l'application lancée par Docker.
- [ ] Les messages d'erreur de l'API sont affichés.
- [ ] La déconnexion oublie le jeton ; un jeton expiré renvoie à la connexion.
- [ ] Un fichier `frontend/README.md` explique comment lancer le projet.
- [ ] Bonus : un `Dockerfile` frontend et un service ajouté à `docker-compose.yml`.

Masquer un bouton ne protège rien : c'est toujours le backend qui vérifie les droits.

## Problèmes fréquents

| Symptôme | Solution |
| --- | --- |
| `port is already allocated` | Un programme utilise le port 3000 : arrêtez-le |
| `relation "users" does not exist` ou table non mise à jour | Le volume est ancien : `docker compose down -v` (efface les données) |
| Mot de passe PostgreSQL refusé après modification de `.env` | Même cause, même solution |
| Le backend redémarre ou s'arrête | `docker compose logs backend` |
| Erreur CORS dans le navigateur | L'adresse du frontend doit être égale à `CORS_ORIGIN` |

**Propres à Windows**

- `npm.ps1 cannot be loaded because running scripts is disabled` : lancez `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, ou tapez `npm.cmd` à la place de `npm` (de même `npx.cmd`). Sur un poste géré, demandez à l'administrateur.
- `error during connect` avec Docker : Docker Desktop n'est pas démarré.
- `curl` affiche un résultat inattendu : tapez `curl.exe`.

Avant une mise en ligne réelle, il resterait à ajouter HTTPS, une limite des tentatives de connexion et des sauvegardes de la base.
