# TP LibraryHub Lite — Monolithe pas à pas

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

Chaque étape commence par **« En ce moment »** (ce que nous faisons et pourquoi), puis donne le travail, l'explication et la vérification. Les commandes se lancent depuis `libraryhub-lite`, dans le terminal PowerShell de VS Code, sous Windows.

**À installer** : [Node.js](https://nodejs.org) 22 ou plus, [Docker Desktop](https://www.docker.com/products/docker-desktop/), [Postman](https://www.postman.com/downloads/), VS Code et Git.

**Réglages Windows**

- Pendant son installation, Docker Desktop propose **WSL 2** : acceptez, redémarrez, puis ouvrez Docker Desktop avant les étapes 13 à 15.
- Dans VS Code, ouvrez le terminal avec **Terminal**, puis **Nouveau terminal** : l'invite commence par `PS`.
- Créez les fichiers avec VS Code. Le Bloc-notes peut ajouter `.txt` à `.env`, `.gitignore` ou `Dockerfile`.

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

**À faire.** Ouvrez **PowerShell** (menu Démarrer), puis créez le dossier du projet `libraryhub-lite`, ses sous-dossiers et le dépôt Git. La dernière commande ouvre le projet dans VS Code : continuez ensuite dans son terminal.

```powershell
cd $HOME
mkdir libraryhub-lite
cd libraryhub-lite
mkdir backend\src\domain, frontend, postman
git init
code .
```

Fichier `backend/src/domain/errors.js` :

```js
// Une erreur métier décrit un refus, sans parler de HTTP
class DomainError extends Error {
  constructor(code, message) {
    super(message);
    this.code = code;
  }
}

const make = (code) => (message) => new DomainError(code, message);

module.exports = {
  DomainError,
  invalid: make('INVALID'),
  unauthorized: make('UNAUTHORIZED'),
  forbidden: make('FORBIDDEN'),
  notFound: make('NOT_FOUND'),
  conflict: make('CONFLICT'),
};
```

Fichier `backend/src/domain/loanRules.js` :

```js
const { forbidden, notFound, conflict } = require('./errors');

function assertCanBorrow({ book, alreadyBorrowed }) {
  if (!book) throw notFound('Livre introuvable');
  if (alreadyBorrowed) throw conflict('Vous avez déjà emprunté ce livre'); // R2
  if (book.availableCopies < 1) throw conflict('Aucun exemplaire disponible'); // R1
}

function assertCanReturn({ loan, user }) {
  if (!loan) throw notFound('Emprunt introuvable');
  if (loan.userId !== user.id && user.role !== 'librarian') {
    throw forbidden("Cet emprunt n'est pas le vôtre"); // R6
  }
  if (loan.status === 'rendu') throw conflict('Ce livre a déjà été rendu'); // R3
}

module.exports = { assertCanBorrow, assertCanReturn };
```

Fichier `backend/src/domain/bookRules.js` :

```js
const { invalid } = require('./errors');

const isText = (v) => typeof v === 'string' && v.trim().length > 0 && v.trim().length <= 200;

function requireId(value) {
  if (!Number.isInteger(value) || value < 1 || value > 2147483647) {
    throw invalid('Identifiant invalide');
  }
  return value;
}

function validateNewBook({ title, author, totalCopies }) {
  if (!isText(title) || !isText(author)) {
    throw invalid("Le titre et l'auteur sont obligatoires (200 caractères maximum)");
  }
  if (!Number.isInteger(totalCopies) || totalCopies < 1 || totalCopies > 1000) {
    throw invalid('totalCopies doit être un entier entre 1 et 1000');
  }
  return { title: title.trim(), author: author.trim(), totalCopies };
}

module.exports = { requireId, validateNewBook };
```

Fichier `backend/src/domain/userRules.js` :

```js
const { invalid } = require('./errors');

function readCredentials({ email, password }) {
  if (typeof email !== 'string' || typeof password !== 'string') {
    throw invalid('Email et mot de passe obligatoires');
  }
  return { email: email.trim().toLowerCase(), password };
}

function validateNewUser(data) {
  const { email, password } = readCredentials(data);
  if (!email.includes('@') || email.length > 254) throw invalid('Email invalide');
  if (password.length < 8 || password.length > 72) {
    throw invalid('Mot de passe : entre 8 et 72 caractères');
  }
  return { email, password };
}

module.exports = { readCredentials, validateNewUser };
```

**Comprendre** : ces fonctions reçoivent des données et refusent ce qui est interdit. Elles ignorent Express et PostgreSQL : on peut les lire et les essayer seules. R4 sera appliquée à l'étape 9 (elle modifie le stock) et R5 à l'étape 11 (elle protège une route).

**Vérifier** (affiche `Aucun exemplaire disponible`) :

```powershell
cd backend
node -e "try { require('./src/domain/loanRules').assertCanBorrow({book:{availableCopies:0}, alreadyBorrowed:false}) } catch (e) { console.log(e.message) }"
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

**Pourquoi PostgreSQL seul ?** Nos données sont liées (un emprunt relie un utilisateur et un livre) et le stock doit rester exact. Une base relationnelle avec **transactions** convient bien. MongoDB servirait à des documents de forme libre ; nous n'en avons pas besoin.

**Vérifier** : où écrit-on une requête SQL ? Dans un repository. Où dessine-t-on un bouton ? Dans le frontend.

### Étape 4 — Créer la structure et installer les dépendances

> **En ce moment** (phase 2, étape 4 sur 16) : nous créons les dossiers vides et installons les outils.

**À faire**

```powershell
mkdir backend\db, backend\src\db, backend\src\models, backend\src\repositories
mkdir backend\src\services, backend\src\controllers, backend\src\routes
mkdir backend\src\middlewares, backend\src\security
cd backend
npm init -y
npm install express@5 pg@8 jsonwebtoken@9 bcryptjs@3 cors@2
npm pkg set "scripts.start=node src/server.js"
cd ..
```

Fichier `.gitignore` (à la racine) :

```text
node_modules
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

### Étape 5 — Le premier serveur Express

> **En ce moment** (phase 3, étape 5 sur 16) : nous vérifions qu'une requête reçoit une réponse.

Fichier `backend/src/app.js` (provisoire, remplacé à l'étape 11) :

```js
const express = require('express');

function createApp() {
  const app = express();
  app.get('/api/health', (req, res) => res.json({ status: 'ok' }));
  return app;
}

module.exports = { createApp };
```

Fichier `backend/src/server.js` (provisoire aussi) :

```js
const { createApp } = require('./app');
createApp().listen(3000, () => console.log('API sur http://localhost:3000'));
```

**Comprendre** : `app.js` **construit** l'application, `server.js` la **démarre**.

**Vérifier** : lancez la commande, ouvrez `http://localhost:3000/api/health`, lisez `{"status":"ok"}`, puis `Ctrl + C`.

```powershell
cd backend
npm start
# après Ctrl + C, revenez à la racine :
cd ..
```

### Étape 6 — La base de données

> **En ce moment** (phase 3, étape 6 sur 16) : nous décrivons les tables et la connexion. La base démarrera à l'étape 14.

Fichier `backend/db/init.sql` :

```sql
CREATE TABLE users (
  id            SERIAL PRIMARY KEY,
  email         VARCHAR(254) NOT NULL UNIQUE,
  password_hash VARCHAR(100) NOT NULL,
  role          VARCHAR(20)  NOT NULL DEFAULT 'member' CHECK (role IN ('member', 'librarian'))
);

CREATE TABLE books (
  id               SERIAL PRIMARY KEY,
  title            VARCHAR(200) NOT NULL,
  author           VARCHAR(200) NOT NULL,
  total_copies     INTEGER NOT NULL CHECK (total_copies > 0),
  available_copies INTEGER NOT NULL CHECK (available_copies BETWEEN 0 AND total_copies)
);

CREATE TABLE loans (
  id          SERIAL PRIMARY KEY,
  book_id     INTEGER NOT NULL REFERENCES books(id),
  user_id     INTEGER NOT NULL REFERENCES users(id),
  status      VARCHAR(20) NOT NULL DEFAULT 'en_cours' CHECK (status IN ('en_cours', 'rendu')),
  loaned_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  returned_at TIMESTAMPTZ
);

-- La base protège aussi R2 : un seul emprunt en cours par adhérent et par livre
CREATE UNIQUE INDEX one_active_loan ON loans (user_id, book_id) WHERE status = 'en_cours';
```

Fichier `backend/src/config.js` :

```js
function loadConfig(env = process.env) {
  for (const name of ['DATABASE_URL', 'JWT_SECRET', 'ADMIN_EMAIL', 'ADMIN_PASSWORD']) {
    if (!env[name]) throw new Error(`Variable manquante : ${name}`);
  }
  if (env.JWT_SECRET.length < 32) throw new Error('JWT_SECRET : 32 caractères minimum');
  return {
    port: env.PORT || 3000,
    databaseUrl: env.DATABASE_URL,
    jwtSecret: env.JWT_SECRET,
    corsOrigin: env.CORS_ORIGIN || 'http://localhost:5173',
    admin: { email: env.ADMIN_EMAIL, password: env.ADMIN_PASSWORD },
  };
}
module.exports = { loadConfig };
```

Fichier `backend/src/db/pool.js` :

```js
const { Pool } = require('pg');
const createPool = (databaseUrl) => new Pool({ connectionString: databaseUrl });
module.exports = { createPool };
```

Fichier `backend/src/db/unitOfWork.js` :

```js
// Une transaction : tout réussit, ou tout est annulé
function createUnitOfWork(pool, buildRepositories) {
  return {
    async run(work) {
      const client = await pool.connect();
      try {
        await client.query('BEGIN');
        const result = await work(buildRepositories(client));
        await client.query('COMMIT');
        return result;
      } catch (err) {
        await client.query('ROLLBACK');
        throw err;
      } finally {
        client.release();
      }
    },
  };
}
module.exports = { createUnitOfWork };
```

**Comprendre** : le **pool** garde des connexions prêtes. La **transaction** garantit qu'un emprunt et la baisse du stock sont enregistrés ensemble.

**Vérifier** (affiche `Variable manquante : DATABASE_URL`) :

```powershell
cd backend
node -e "try { require('./src/config').loadConfig({}) } catch (e) { console.log(e.message) }"
cd ..
```

### Étape 7 — Gérer les erreurs

> **En ce moment** (phase 3, étape 7 sur 16) : nous transformons chaque refus métier en réponse HTTP claire.

Fichier `backend/src/middlewares/errorHandler.js` :

```js
const { DomainError } = require('../domain/errors');

const STATUS = { INVALID: 400, UNAUTHORIZED: 401, FORBIDDEN: 403, NOT_FOUND: 404, CONFLICT: 409 };

// Les 4 paramètres indiquent à Express que cette fonction traite les erreurs
function errorHandler(err, req, res, next) {
  if (err instanceof DomainError) {
    return res.status(STATUS[err.code]).json({ error: err.message });
  }
  if (err.type === 'entity.parse.failed') {
    return res.status(400).json({ error: 'JSON invalide' });
  }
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

**Vérifier** (affiche `409 { error: 'Déjà pris' }`) :

```powershell
cd backend
node -e "const {errorHandler}=require('./src/middlewares/errorHandler'); const {conflict}=require('./src/domain/errors'); errorHandler(conflict('Déjà pris'),{},{status(c){this.c=c;return this},json(b){console.log(this.c,b)}})"
cd ..
```

### Étape 8 — Les modèles et les repositories

> **En ce moment** (phase 3, étape 8 sur 16) : nous écrivons les seuls fichiers qui parlent SQL.

Fichier `backend/src/models/Book.js` :

```js
const toBook = (row) => row && ({
  id: row.id,
  title: row.title,
  author: row.author,
  totalCopies: row.total_copies,
  availableCopies: row.available_copies,
});
module.exports = { toBook };
```

Fichier `backend/src/models/Loan.js` :

```js
const toLoan = (row) => row && ({
  id: row.id,
  bookId: row.book_id,
  bookTitle: row.book_title,
  userId: row.user_id,
  status: row.status,
  loanedAt: row.loaned_at,
  returnedAt: row.returned_at,
});
module.exports = { toLoan };
```

Fichier `backend/src/models/User.js` :

```js
const toUser = (row) => row && ({
  id: row.id,
  email: row.email,
  passwordHash: row.password_hash,
  role: row.role,
});
// Ce qu'on a le droit de montrer : jamais passwordHash
const toPublicUser = ({ id, email, role }) => ({ id, email, role });
module.exports = { toUser, toPublicUser };
```

Fichier `backend/src/repositories/BookRepository.js` :

```js
const { toBook } = require('../models/Book');

class BookRepository {
  constructor(db) {
    this.db = db;
  }

  async findAll() {
    const { rows } = await this.db.query('SELECT * FROM books ORDER BY id');
    return rows.map(toBook);
  }

  async findById(id) {
    const { rows } = await this.db.query('SELECT * FROM books WHERE id = $1', [id]);
    return toBook(rows[0]);
  }

  // FOR UPDATE : les autres transactions attendent leur tour sur ce livre
  async findByIdForUpdate(id) {
    const { rows } = await this.db.query('SELECT * FROM books WHERE id = $1 FOR UPDATE', [id]);
    return toBook(rows[0]);
  }

  async create({ title, author, totalCopies }) {
    const { rows } = await this.db.query(
      'INSERT INTO books (title, author, total_copies, available_copies) VALUES ($1, $2, $3, $3) RETURNING *',
      [title, author, totalCopies]
    );
    return toBook(rows[0]);
  }

  async changeStock(id, delta) {
    await this.db.query('UPDATE books SET available_copies = available_copies + $2 WHERE id = $1', [id, delta]);
  }
}
module.exports = { BookRepository };
```

Fichier `backend/src/repositories/LoanRepository.js` :

```js
const { toLoan } = require('../models/Loan');

const SELECT = 'SELECT l.*, b.title AS book_title FROM loans l JOIN books b ON b.id = l.book_id';

class LoanRepository {
  constructor(db) {
    this.db = db;
  }

  async findByUser(userId) {
    const { rows } = await this.db.query(`${SELECT} WHERE l.user_id = $1 ORDER BY l.id DESC`, [userId]);
    return rows.map(toLoan);
  }

  async findByIdForUpdate(id) {
    const { rows } = await this.db.query(`${SELECT} WHERE l.id = $1 FOR UPDATE OF l`, [id]);
    return toLoan(rows[0]);
  }

  async hasActive(userId, bookId) {
    const { rows } = await this.db.query(
      "SELECT 1 FROM loans WHERE user_id = $1 AND book_id = $2 AND status = 'en_cours'",
      [userId, bookId]
    );
    return rows.length > 0;
  }

  async create({ userId, book }) {
    const { rows } = await this.db.query(
      'INSERT INTO loans (user_id, book_id) VALUES ($1, $2) RETURNING *',
      [userId, book.id]
    );
    return toLoan({ ...rows[0], book_title: book.title });
  }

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

Fichier `backend/src/repositories/UserRepository.js` :

```js
const { toUser } = require('../models/User');

class UserRepository {
  constructor(db) {
    this.db = db;
  }

  async findByEmail(email) {
    const { rows } = await this.db.query('SELECT * FROM users WHERE email = $1', [email]);
    return toUser(rows[0]);
  }

  // Renvoie undefined si l'email est déjà pris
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

**Comprendre** : un **modèle** traduit une ligne SQL en objet. Les `$1`, `$2` séparent les valeurs de la requête et empêchent l'injection SQL. Chaque repository **reçoit** `db`.

**Vérifier** avec une fausse base (affiche `Dune 2`) :

```powershell
cd backend
node -e "const {BookRepository}=require('./src/repositories/BookRepository'); const faux={query:async()=>({rows:[{id:1,title:'Dune',available_copies:2}]})}; new BookRepository(faux).findById(1).then(b=>console.log(b.title,b.availableCopies))"
cd ..
```

### Étape 9 — Les services

> **En ce moment** (phase 3, étape 9 sur 16) : nous enchaînons les règles et les données.

Fichier `backend/src/services/BookService.js` :

```js
const { requireId, validateNewBook } = require('../domain/bookRules');
const { notFound } = require('../domain/errors');

class BookService {
  constructor(bookRepository) {
    this.books = bookRepository;
  }

  list() {
    return this.books.findAll();
  }

  async get(id) {
    const book = await this.books.findById(requireId(id));
    if (!book) throw notFound('Livre introuvable');
    return book;
  }

  async add(data) {
    return this.books.create(validateNewBook(data));
  }
}
module.exports = { BookService };
```

Fichier `backend/src/services/LoanService.js` :

```js
const { requireId } = require('../domain/bookRules');
const { assertCanBorrow, assertCanReturn } = require('../domain/loanRules');

class LoanService {
  constructor(loanRepository, unitOfWork) {
    this.loans = loanRepository;
    this.unitOfWork = unitOfWork;
  }

  listFor(user) {
    return this.loans.findByUser(user.id);
  }

  async borrow(user, bookId) {
    const id = requireId(bookId);
    return this.unitOfWork.run(async ({ books, loans }) => {
      const book = await books.findByIdForUpdate(id);
      const alreadyBorrowed = await loans.hasActive(user.id, id);
      assertCanBorrow({ book, alreadyBorrowed });
      const loan = await loans.create({ userId: user.id, book });
      await books.changeStock(id, -1); // R4
      return loan;
    });
  }

  async giveBack(user, loanId) {
    const id = requireId(loanId);
    return this.unitOfWork.run(async ({ books, loans }) => {
      const loan = await loans.findByIdForUpdate(id);
      assertCanReturn({ loan, user });
      const returned = await loans.markReturned(loan);
      await books.changeStock(loan.bookId, 1); // R4
      return returned;
    });
  }
}
module.exports = { LoanService };
```

**Comprendre** : le service suit toujours le même ordre : **lire**, **vérifier les règles**, **écrire**. Il ne contient ni SQL ni HTTP.

**Vérifier** avec de faux outils (affiche `Livre introuvable`) :

```powershell
cd backend
node -e "const {LoanService}=require('./src/services/LoanService'); const uow={run:(w)=>w({books:{findByIdForUpdate:async()=>undefined},loans:{hasActive:async()=>false}})}; new LoanService({},uow).borrow({id:1},9).catch(e=>console.log(e.message))"
cd ..
```

### Étape 10 — L'authentification avec JWT

> **En ce moment** (phase 3, étape 10 sur 16) : nous identifions les utilisateurs.

Fichier `backend/src/security/passwordHasher.js` :

```js
const bcrypt = require('bcryptjs');
const passwordHasher = {
  hash: (password) => bcrypt.hash(password, 10),
  compare: (password, hash) => bcrypt.compare(password, hash),
};
module.exports = { passwordHasher };
```

Fichier `backend/src/security/tokenService.js` :

```js
const jwt = require('jsonwebtoken');

function createTokenService(secret) {
  return {
    sign: (user) => jwt.sign({ sub: String(user.id), role: user.role }, secret, { expiresIn: '1h' }),
    verify: (token) => {
      const payload = jwt.verify(token, secret, { algorithms: ['HS256'] });
      return { id: Number(payload.sub), role: payload.role };
    },
  };
}
module.exports = { createTokenService };
```

Fichier `backend/src/services/AuthService.js` :

```js
const { readCredentials, validateNewUser } = require('../domain/userRules');
const { unauthorized, conflict } = require('../domain/errors');

class AuthService {
  constructor(userRepository, passwordHasher, tokenService) {
    this.users = userRepository;
    this.hasher = passwordHasher;
    this.tokens = tokenService;
  }

  // role ne vient jamais de la requête : personne ne se déclare bibliothécaire
  async register(data, role = 'member') {
    const { email, password } = validateNewUser(data);
    const passwordHash = await this.hasher.hash(password);
    const user = await this.users.createIfEmailFree({ email, passwordHash, role });
    if (!user) throw conflict('Cet email est déjà utilisé');
    return user;
  }

  async login(data) {
    const { email, password } = readCredentials(data);
    const user = await this.users.findByEmail(email);
    const valid = user && (await this.hasher.compare(password, user.passwordHash));
    if (!valid) throw unauthorized('Email ou mot de passe incorrect');
    return { token: this.tokens.sign(user), user };
  }

  // Crée le compte bibliothécaire au premier démarrage seulement
  async ensureLibrarian(data) {
    const { email } = readCredentials(data);
    if (!(await this.users.findByEmail(email))) await this.register(data, 'librarian');
  }
}
module.exports = { AuthService };
```

Fichier `backend/src/middlewares/auth.js` :

```js
const { unauthorized, forbidden } = require('../domain/errors');

const authenticate = (tokenService) => (req, res, next) => {
  const [scheme, token] = (req.headers.authorization || '').split(' ');
  if (scheme !== 'Bearer' || !token) throw unauthorized('Connexion requise');
  try {
    req.user = tokenService.verify(token);
  } catch {
    throw unauthorized('Jeton invalide ou expiré');
  }
  next();
};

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

| Méthode et adresse | Accès | Succès |
| --- | --- | --- |
| `POST /api/auth/register` | tous | 201 |
| `POST /api/auth/login` | tous | 200 |
| `GET /api/books` et `GET /api/books/:id` | tous | 200 |
| `POST /api/books` | bibliothécaire | 201 |
| `GET /api/loans` | connecté | 200 |
| `POST /api/loans` | connecté | 201 |
| `POST /api/loans/:id/return` | propriétaire ou bibliothécaire | 200 |

Fichier `backend/src/controllers/AuthController.js` :

```js
const { toPublicUser } = require('../models/User');

class AuthController {
  constructor(authService) {
    this.service = authService;
  }

  register = async (req, res) => {
    const user = await this.service.register(req.body ?? {});
    res.status(201).json(toPublicUser(user));
  };

  login = async (req, res) => {
    const { token, user } = await this.service.login(req.body ?? {});
    res.json({ token, user: toPublicUser(user) });
  };
}
module.exports = { AuthController };
```

Fichier `backend/src/controllers/BookController.js` :

```js
class BookController {
  constructor(bookService) {
    this.service = bookService;
  }

  list = async (req, res) => res.json(await this.service.list());

  get = async (req, res) => res.json(await this.service.get(Number(req.params.id)));

  create = async (req, res) => res.status(201).json(await this.service.add(req.body ?? {}));
}
module.exports = { BookController };
```

Fichier `backend/src/controllers/LoanController.js` :

```js
class LoanController {
  constructor(loanService) {
    this.service = loanService;
  }

  list = async (req, res) => res.json(await this.service.listFor(req.user));

  create = async (req, res) =>
    res.status(201).json(await this.service.borrow(req.user, req.body?.bookId));

  giveBack = async (req, res) =>
    res.json(await this.service.giveBack(req.user, Number(req.params.id)));
}
module.exports = { LoanController };
```

Fichier `backend/src/routes/index.js` :

```js
const { Router } = require('express');
const { authenticate, requireRole } = require('../middlewares/auth');

function createRouter({ authController, bookController, loanController, tokenService }) {
  const router = Router();
  const auth = authenticate(tokenService);

  router.post('/auth/register', authController.register);
  router.post('/auth/login', authController.login);

  router.get('/books', bookController.list);
  router.get('/books/:id', bookController.get);
  router.post('/books', auth, requireRole('librarian'), bookController.create); // R5

  router.get('/loans', auth, loanController.list);
  router.post('/loans', auth, loanController.create);
  router.post('/loans/:id/return', auth, loanController.giveBack);

  return router;
}
module.exports = { createRouter };
```

Remplacez **tout** le fichier `backend/src/app.js` :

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

// Le seul endroit qui choisit et relie les composants
function createApp({ pool, jwtSecret, corsOrigin }) {
  const unitOfWork = createUnitOfWork(pool, (db) => ({
    books: new BookRepository(db),
    loans: new LoanRepository(db),
  }));
  const tokenService = createTokenService(jwtSecret);
  const authService = new AuthService(new UserRepository(pool), passwordHasher, tokenService);
  const bookService = new BookService(new BookRepository(pool));
  const loanService = new LoanService(new LoanRepository(pool), unitOfWork);

  const app = express();
  app.use(cors({ origin: corsOrigin }));
  app.use(express.json());
  app.get('/api/health', (req, res) => res.json({ status: 'ok' }));
  app.use('/api', createRouter({
    authController: new AuthController(authService),
    bookController: new BookController(bookService),
    loanController: new LoanController(loanService),
    tokenService,
  }));
  app.use((req, res) => res.status(404).json({ error: 'Route introuvable' }));
  app.use(errorHandler);

  return { app, authService };
}
module.exports = { createApp };
```

Remplacez **tout** le fichier `backend/src/server.js` :

```js
const { loadConfig } = require('./config');
const { createPool } = require('./db/pool');
const { createApp } = require('./app');

async function start() {
  const config = loadConfig();
  const pool = createPool(config.databaseUrl);
  const { app, authService } = createApp({ ...config, pool });
  await authService.ensureLibrarian(config.admin);
  const server = app.listen(config.port, () => console.log(`API sur le port ${config.port}`));
  // Arrêt propre demandé par Docker
  process.on('SIGTERM', () => server.close(() => pool.end()));
}

start().catch((err) => {
  console.error('Démarrage impossible :', err.message);
  process.exit(1);
});
```

**Comprendre** : c'est l'**injection de dépendances**. Chaque composant reçoit ses outils. Avec Express 5, une erreur dans une fonction `async` arrive seule dans `errorHandler`.

**Vérifier** (affiche `assemblage OK`) :

```powershell
cd backend
node -e "require('./src/app').createApp({pool:{},jwtSecret:'essai'}); console.log('assemblage OK')"
cd ..
```

### Étape 12 — Relire avec SOLID

> **En ce moment** (phase 3, étape 12 sur 16) : nous mettons des noms sur nos choix. Ouvrez les fichiers cités.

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

Une **image** est un modèle figé ; un **conteneur** est une image en train de tourner. Le **Dockerfile** est la recette de l'image.

Fichier `backend/Dockerfile` :

```dockerfile
FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY src ./src
USER node
EXPOSE 3000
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

Fichier `backend/.dockerignore` (ce qu'on n'envoie pas à Docker) :

```text
node_modules
npm-debug.log
.env
```

**Vérifier** : Docker Desktop est ouvert et la construction se termine sans erreur.

```powershell
docker build -t libraryhub-backend ./backend
```

### Étape 14 — Docker Compose

> **En ce moment** (phase 4, étape 14 sur 16) : nous lançons la base et le backend avec une seule commande.

Fichier `.env` (à la racine de `libraryhub-lite`) :

```text
POSTGRES_USER=library
POSTGRES_PASSWORD=ChangezMoi123
JWT_SECRET=remplacez_par_une_longue_phrase_secrete_de_32_caracteres_ou_plus
ADMIN_EMAIL=admin@library.local
ADMIN_PASSWORD=Admin1234!
```

Fichier `.env.example` (modèle sans secrets, enregistré dans Git) :

```text
POSTGRES_USER=library
POSTGRES_PASSWORD=
JWT_SECRET=
ADMIN_EMAIL=
ADMIN_PASSWORD=
```

Dans le mot de passe PostgreSQL, évitez les espaces et les caractères `@ : / # ? % $`.

Fichier `docker-compose.yml` (à la racine) :

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: library
    volumes:
      - pg_data:/var/lib/postgresql/data
      - ./backend/db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U $${POSTGRES_USER} -d library"]
      interval: 5s
      timeout: 5s
      retries: 10

  backend:
    build: ./backend
    ports:
      - "3000:3000"
    environment:
      PORT: 3000
      DATABASE_URL: postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/library
      JWT_SECRET: ${JWT_SECRET}
      ADMIN_EMAIL: ${ADMIN_EMAIL}
      ADMIN_PASSWORD: ${ADMIN_PASSWORD}
      CORS_ORIGIN: http://localhost:5173
    depends_on:
      db:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://localhost:3000/api/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"]
      interval: 5s
      timeout: 5s
      retries: 10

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
docker compose up --build -d --wait
docker compose ps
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

Une **collection** est une liste de requêtes rangées. Chaque requête contient des **tests** (code attendu, contenu) et peut enregistrer une valeur, comme un jeton, pour les suivantes.

Fichier `postman/LibraryHub-Lite.postman_collection.json` :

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

**À faire dans Postman**

1. **Import** puis choisissez le fichier JSON.
2. Si vous avez changé le compte administrateur dans `.env`, modifiez les variables de la collection.
3. Ouvrez le menu de la collection, **Run**, puis lancez-la dans l'ordre.

**Vérifier** : tous les tests sont verts. La même collection se lance aussi en ligne de commande avec [Newman](https://www.npmjs.com/package/newman) :

```powershell
npx --yes newman@6 run postman/LibraryHub-Lite.postman_collection.json
```

**Comprendre** : cassez une règle (supprimez la ligne R3 de `loanRules.js`), reconstruisez avec `docker compose up --build -d --wait`, relancez, lisez l'échec, puis réparez.

## Phase 6 — Devoir : le frontend

### Étape 16 — Créer la vue

> **En ce moment** (phase 6, étape 16 sur 16) : vous construisez seuls la vue, dans `frontend/`. Le backend ne change pas.

React est conseillé, un autre framework est accepté. Pour démarrer avec [Vite](https://vite.dev/guide/) :

```powershell
npm.cmd create vite@latest frontend -- --template react
cd frontend
npm install
npm run dev
```

L'adresse `http://localhost:5173` est autorisée par le backend. Avec un autre port, changez `CORS_ORIGIN`.

| Écran | Contenu | Appels API |
| --- | --- | --- |
| Inscription et connexion | email, mot de passe | `/auth/register`, `/auth/login` |
| Catalogue | livres, stock, bouton Emprunter | `GET /books`, `POST /loans` avec `{ bookId }` |
| Mes emprunts | statut, bouton Rendre | `GET /loans`, `POST /loans/:id/return` |
| Ajout d'un livre | visible pour le bibliothécaire | `POST /books` avec `{ title, author, totalCopies }` |

Exemple d'appel protégé :

```text
const response = await fetch('http://localhost:3000/api/loans', {
  headers: { Authorization: `Bearer ${token}` },
});
const data = await response.json();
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