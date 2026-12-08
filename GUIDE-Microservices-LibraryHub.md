# Guide : transformer LibraryHub Lite en microservices

| Rubrique | Détail |
| -------- | ------ |
| Public | Débutants qui découvrent les microservices pour la première fois |
| Point de départ | Le monolithe LibraryHub Lite terminé (étapes 1 à 15 du TP), avec la collection Postman entièrement verte |
| Durée | Environ 3 h (deux séances possibles) |
| Système | Windows, terminal PowerShell de VS Code |
| Résultat | 3 services, 1 passerelle et 3 bases de données. **La collection Postman et le frontend restent identiques** |

---

## Lisez ceci d’abord

**Ce que vous allez faire.** Votre application est aujourd’hui **un seul programme** (le monolithe) qui gère les comptes, les livres et les emprunts, avec **une seule base**. Vous allez la découper en **trois petits programmes indépendants**, un par métier.

**Notre règle d’or : on ne réinvente rien.**

1. On **copie** le backend 3 fois.
2. Dans chaque copie, on **supprime** ce qui ne sert pas à ce métier.
3. On **adapte** le strict minimum.

Résultat : chaque service garde **exactement la même structure MVC** que le monolithe, celle que vous connaissez déjà :

![structure mvc](images/image_rcss93rcss93rcss.jpeg)

## Description des dossiers

- "domain/" : contient les règles métier, sans aucune dépendance technique (ni SQL, ni HTTP).
  Exemple : "loanRules.js" contient les règles R1, R2, R3 et R6, tandis que "errors.js" définit les types de refus (400, 404, 409…).

- "models/" : définit la forme des données. Il transforme une ligne de la base de données en un objet propre et exploitable.
  Exemple : "Book.js" transforme "available_copies" en "availableCopies".

- "repositories/" : constitue le seul endroit qui contient du SQL. Il permet de lire et d'écrire dans la base de données.
  Exemple : "BookRepository.js".

- "services/" : contient la logique des actions, de la lecture à l'écriture, en appliquant les règles définies dans "domain/".
  Exemple : "LoanService.borrow()" lit le livre, vérifie les règles R1 et R2, puis enregistre l'emprunt.

- "controllers/" : joue le rôle de serveur du restaurant. Il reçoit la requête, appelle le service correspondant et renvoie une réponse JSON. Il ne contient ni règles métier ni SQL.

- "routes/" : définit les adresses de l'API. Il associe une URL et une méthode HTTP à un contrôleur, tout en indiquant les protections nécessaires.
  Exemple : "POST /books" exige le rôle de bibliothécaire.

- "middlewares/" : contient des fonctions qui s'exécutent avant ou après le traitement d'une route.
  Exemple : "auth.js" vérifie le jeton et le rôle de l'utilisateur, tandis que "errorHandler.js" transforme les erreurs en réponses JSON claires.

- "security/" : regroupe les outils liés à la sécurité.
  Exemple : "passwordHasher.js" hache les mots de passe et "tokenService.js" crée et vérifie les jetons JWT.

- "db/" : contient la connexion à la base de données et les outils associés.
  Exemples :
  
  - "pool.js" ouvre et gère la connexion à la base de données.
  - "unitOfWork.js" regroupe plusieurs opérations d'écriture dans une transaction (« tout ou rien »).
  - "init.sql" crée les tables de la base de données.

Le trajet d'une requête

Une requête suit généralement le parcours suivant :

![trajet d'une requête](images/image_ax59edax59edax59.png)

Les dossiers "domain/" et "models/" sont utilisés par les couches intermédiaires pour appliquer les règles métier et structurer les données.

Les dossiers "security/" et "db/" fournissent des outils utilisés par les différentes couches de l'application.

# Résumé

Chaque dossier possède une responsabilité précise :

- "domain/" : définit les règles métier.
- "models/" : structure les données.
- "repositories/" : communique avec la base de données.
- "services/" : exécute la logique métier.
- "controllers/" : gère les requêtes et les réponses HTTP.
- "routes/" : définit les points d'entrée de l'API.
- "middlewares/" : exécute les traitements intermédiaires.
- "security/" : protège l'application.
- "db/" : gère la connexion et les transactions de la base de données.

**Ce qui ne change pas du tout :**

- le frontend (même adresse d’API) ;
- la collection Postman (aucune ligne modifiée) ;
- le fichier `.env` ;
- les règles métier R1 à R6, et même le fichier `loanRules.js` ;
- les contrôleurs, les modèles, le hachage des mots de passe, la création des jetons JWT.

### Avant et après

![avant et après](images/image_5tp86r5tp86r5tp8.jpeg)

### Comment lire les tableaux de décision

Pour chaque service, un tableau liste tous les fichiers du monolithe et dit **quoi en faire, et pourquoi**.

| Mot | Sens |
| --- | ---- |
| **Garder** | Le fichier est copié tel quel : **n’y touchez pas** |
| **Modifier** | On change quelques lignes, le guide dit lesquelles |
| **Supprimer** | Le fichier ne sert plus dans ce service |
| **Ajouter** | Un nouveau fichier |

### Le parcours

Cochez chaque étape terminée :

- [ ] **Étape 1** : comprendre (aucun code)
- [ ] **Étape 2** : préparer le dépôt (copier le backend 3 fois)
- [ ] **Étape 3** : le plan : la passerelle et `docker-compose.yml`
- [ ] **Étape 4** : `auth-service` (les comptes)
- [ ] **Étape 5** : `book-service` (les livres)
- [ ] **Étape 6** : `loan-service` (les emprunts)
- [ ] **Étape 7** : tout lancer et lancer Postman
- [ ] **Étape 8** : provoquer des pannes pour comprendre l’intérêt
- [ ] **Étape 9** : nettoyer et conclure

---

## Étape 1 — Comprendre avant de coder

> **En ce moment** : nous réfléchissons au découpage. Aucun code.

### 1.1 — Le découpage : un service par métier

| Module du monolithe | Devient | Sa base | Routes | Règles métier |
| ------------------- | ------- | ------- | ------ | ------------- |
| Comptes | `auth-service` (port 3001) | `auth_db` (table `users`) | `POST /api/auth/register`, `POST /api/auth/login` | Validation des comptes |
| Livres | `book-service` (port 3002) | `book_db` (table `books`) | `GET /api/books`, `GET /api/books/:id`, `POST /api/books` | R5 |
| Emprunts | `loan-service` (port 3003) | `loan_db` (table `loans`) | `GET /api/loans`, `POST /api/loans`, `POST /api/loans/:id/return` | R1, R2, R3, R4, R6 |

Règle à retenir : **un service = un métier = une base de données**. Seul le service propriétaire lit et écrit directement dans sa base.

### 1.2 — Ce qui change vraiment (trois choses seulement)

**Changement 1 : une seule adresse pour le client.** Le navigateur ne doit pas connaître trois adresses. On ajoute une **passerelle** (*gateway*, avec nginx) : c’est la porte d’entrée unique. Elle regarde l’adresse demandée et envoie la demande au bon service. Le frontend et Postman continuent d’appeler `http://localhost:3000/api/...`, comme avant.

**Changement 2 : une base par service.** Dans le monolithe, une requête SQL pouvait relier `loans` et `books` (un `JOIN`). Maintenant ces tables sont dans **deux bases différentes** : plus de `JOIN`, plus de clé étrangère entre elles. Solution : le `loan-service` **copie le titre du livre** dans sa propre table au moment de l’emprunt.

**Changement 3 : les services se parlent par le réseau.** Dans le monolithe, `LoanService` appelait directement `BookRepository` (une simple fonction). Maintenant, le `loan-service` doit **demander** au `book-service` par une requête HTTP.

| | Monolithe | Microservices |
| --- | --------- | ------------- |
| Lire un livre depuis les emprunts | `books.findByIdForUpdate(id)` (SQL, même base) | `this.books.findById(id)` (HTTP vers le book-service) |
| Modifier le stock | `books.changeStock(id, -1)` (SQL) | `this.books.changeStock(id, -1)` (HTTP) |
| Si le service des livres tombe | Tout tombe | Seuls les emprunts sont touchés (le catalogue et la connexion marchent) |

> Les **noms des méthodes restent presque identiques** : c’est pour cela que `LoanService` change très peu.

### 1.3 — Ce qu’on duplique volontairement

Certains fichiers seront **copiés dans plusieurs services** : `errors.js`, `errorHandler.js`, `tokenService.js`, `pool.js`.

C’est voulu. **Un service n’importe jamais un fichier d’un autre service** : sinon ils seraient liés, et on ne pourrait plus les modifier ou les mettre en ligne séparément. En microservices, on préfère copier quelques fichiers que créer un lien entre services.

### 1.4 — Les jetons JWT dans trois services

- Le `auth-service` **fabrique** le jeton (il connaît les mots de passe).
- Les deux autres services **vérifient** le jeton, avec le **même `JWT_SECRET`**. Ils n’appellent jamais le `auth-service` : la signature suffit à prouver que le jeton est authentique.

### 1.5 — Vérifier que vous avez compris

1. Combien de bases de données y aura-t-il ? Combien de services ? Quel est le rôle de la passerelle ?
2. Pourquoi ne peut-on plus faire de `JOIN` entre `loans` et `books` ?
3. Quel service décide si un livre est disponible (R1) ? Quel service décide qu’un emprunt n’est pas le vôtre (R6) ?

---

## Étape 2 — Préparer le dépôt

> **En ce moment** : nous copions le backend 3 fois. On ne change encore aucun fichier.

**Pourquoi maintenant ?** Chaque service part d’une copie fidèle du monolithe. Ainsi, vous reconnaissez tous les fichiers, et les suppressions et modifications des étapes suivantes sont faciles à suivre.

À la racine de `libraryhub-lite`, dans PowerShell :

```
# 1. Travailler sur une branche : le monolithe reste intact sur main
git switch -c microservices

# 2. Arrêter le monolithe et effacer ses données
docker compose down -v

# 3. Créer le dossier qui contiendra les services
mkdir services

# 4. node_modules est inutile (Docker réinstalle les dépendances) : on l'enlève avant de copier
if (Test-Path backend\node_modules) { Remove-Item -Recurse -Force backend\node_modules }

# 5. Copier le backend 3 fois
Copy-Item -Recurse backend services\auth-service
Copy-Item -Recurse backend services\book-service
Copy-Item -Recurse backend services\loan-service

# 6. Créer le dossier de la passerelle
mkdir gateway
```

**Structure obtenue** (le dossier `backend` reste là pour l’instant, comme modèle) :

```
libraryhub-lite/
├── backend/                  l’ancien monolithe (supprimé à l’étape 9)
├── frontend/                 inchangé
├── gateway/                  nouveau, vide pour l’instant
├── services/
│   ├── auth-service/         copie complète du backend
│   ├── book-service/         copie complète du backend
│   └── loan-service/         copie complète du backend
├── postman/                  inchangé
├── docker-compose.yml        sera remplacé à l’étape 3
└── .env                      inchangé
```

**Vérifier** : la commande affiche les trois dossiers.

```
dir services
```

---

## Étape 3 — Le plan : la passerelle et Docker Compose

> **En ce moment** : nous écrivons le plan complet de l’architecture. Nous verrons les services un par un aux étapes 4 à 6.

**Pourquoi maintenant ?** Le fichier `docker-compose.yml` est la **carte** de l’architecture : on y voit d’un coup d’œil tous les morceaux. Ensuite, à chaque étape, vous pourrez démarrer le service que vous venez de préparer.

### 3.1 — `gateway/nginx.conf`

**Objectif.** Dire à la passerelle **quelle adresse va vers quel service**.

```
server {
  # nginx écoute sur le port 80 DANS son conteneur (publié sur 3000, voir docker-compose.yml)
  listen 80;

  # Si un service ne répond pas dans les 3 secondes, on abandonne
  proxy_connect_timeout 3s;

  # Quand un service est arrêté, on répond en JSON plutôt qu'avec une page HTML
  error_page 502 503 504 = @service_down;
  location @service_down {
    default_type application/json;
    return 503 '{"error":"Service indisponible"}';
  }

  # La passerelle répond elle-même à /api/health
  location = /api/health {
    default_type application/json;
    return 200 '{"status":"ok"}';
  }

  # Chaque adresse est envoyée au bon service.
  # "auth-service", "book-service", "loan-service" sont les NOMS des services
  # dans docker-compose.yml : Docker sait les retrouver sur son réseau interne.
  location /api/auth/ { proxy_pass http://auth-service:3001; }
  location /api/books { proxy_pass http://book-service:3002; }
  location /api/loans { proxy_pass http://loan-service:3003; }

  # Toute autre adresse : 404 en JSON (comme le monolithe)
  location / {
    default_type application/json;
    return 404 '{"error":"Route introuvable"}';
  }
}
```

**Comprendre**

- `location /api/books { proxy_pass ... }` signifie : « toute adresse qui commence par `/api/books` est transmise telle quelle au `book-service` ».
- Il n’existe **aucune** règle pour `/internal/...` : les routes internes entre services ne sont donc **pas joignables de l’extérieur**.

### 3.2 — `docker-compose.yml`

**Objectif.** Décrire les **7 conteneurs** : 3 bases, 3 services, 1 passerelle. Remplacez **tout** le contenu du fichier.

```
services:

  # ═════════ BASES DE DONNÉES (une par service) ═════════

  auth-db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: auth_db
    volumes:
      - auth_data:/var/lib/postgresql/data
      # Chaque base ne reçoit QUE son propre fichier init.sql
      - ./services/auth-service/db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U $${POSTGRES_USER} -d auth_db"]
      interval: 5s
      timeout: 5s
      retries: 10

  book-db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: book_db
    volumes:
      - book_data:/var/lib/postgresql/data
      - ./services/book-service/db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U $${POSTGRES_USER} -d book_db"]
      interval: 5s
      timeout: 5s
      retries: 10

  loan-db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: loan_db
    volumes:
      - loan_data:/var/lib/postgresql/data
      - ./services/loan-service/db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U $${POSTGRES_USER} -d loan_db"]
      interval: 5s
      timeout: 5s
      retries: 10

  # ═════════ LES SERVICES ═════════
  # Aucun "ports:" ici : les services ne sont PAS joignables depuis votre ordinateur.
  # Seule la passerelle l'est. Entre eux, ils se parlent par leur nom.

  auth-service:
    build: ./services/auth-service
    environment:
      PORT: 3001
      DATABASE_URL: postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@auth-db:5432/auth_db
      JWT_SECRET: ${JWT_SECRET}
      ADMIN_EMAIL: ${ADMIN_EMAIL}
      ADMIN_PASSWORD: ${ADMIN_PASSWORD}
      CORS_ORIGIN: http://localhost:5173
    depends_on:
      auth-db:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://localhost:3001/api/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"]
      interval: 5s
      timeout: 5s
      retries: 10

  book-service:
    build: ./services/book-service
    environment:
      PORT: 3002
      DATABASE_URL: postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@book-db:5432/book_db
      JWT_SECRET: ${JWT_SECRET}
      CORS_ORIGIN: http://localhost:5173
    depends_on:
      book-db:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://localhost:3002/api/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"]
      interval: 5s
      timeout: 5s
      retries: 10

  loan-service:
    build: ./services/loan-service
    environment:
      PORT: 3003
      DATABASE_URL: postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@loan-db:5432/loan_db
      JWT_SECRET: ${JWT_SECRET}
      # Adresse du service des livres, sur le réseau interne de Docker
      BOOK_SERVICE_URL: http://book-service:3002
      CORS_ORIGIN: http://localhost:5173
    depends_on:
      loan-db:
        condition: service_healthy
      book-service:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://localhost:3003/api/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"]
      interval: 5s
      timeout: 5s
      retries: 10

  # ═════════ LA PASSERELLE (la seule porte d'entrée) ═════════

  gateway:
    image: nginx:alpine
    ports:
      # http://localhost:3000 -> port 80 du conteneur nginx
      - "3000:80"
    volumes:
      - ./gateway/nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      auth-service:
        condition: service_healthy
      book-service:
        condition: service_healthy
      loan-service:
        condition: service_healthy

volumes:
  auth_data:
  book_data:
  loan_data:
```

| Ce que vous voyez | Ce que ça veut dire |
| ----------------- | ------------------- |
| 3 blocs `*-db` | Trois conteneurs PostgreSQL séparés : **une base par service** |
| `POSTGRES_DB: auth_db` | Chaque base a son nom |
| `init.sql` différent par base | Chaque base ne contient que **ses** tables |
| Pas de `ports:` sur les services | Personne ne peut les appeler directement depuis l’extérieur |
| `ports: "3000:80"` sur la passerelle | La seule porte ouverte : toujours `http://localhost:3000` |
| `BOOK_SERVICE_URL` | L’adresse que le `loan-service` utilisera pour parler au `book-service` |
| `depends_on` + `service_healthy` | Chacun démarre seulement quand ce dont il dépend est prêt |

> Le fichier `.env` ne change pas : `POSTGRES_USER`, `POSTGRES_PASSWORD`, `JWT_SECRET`, `ADMIN_EMAIL` et `ADMIN_PASSWORD` sont réutilisés tels quels.

**Vérifier** : la commande ne doit afficher **aucune erreur** (elle vérifie la syntaxe sans rien démarrer).

```
docker compose config --quiet
```

**Commit :** `git add . ; git commit -m "docs: plan microservices (compose et passerelle)"`

---

## Étape 4 — `auth-service` : les comptes

> **En ce moment** : nous transformons la première copie en service des comptes. Dossier de travail : `services/auth-service`.

**Objectif.** Ne garder que ce qui concerne les **comptes** : inscription, connexion, fabrication du jeton JWT, création du bibliothécaire.

**Pourquoi en premier ?** C’est le service le plus simple : il ne dépend d’aucun autre service. Il sert d’échauffement.

### 4.1 — Que faire de chaque fichier ?

| Fichier | Décision | Pourquoi |
| ------- | -------- | -------- |
| `domain/errors.js` | **Garder** | Tous les services « disent non » de la même façon |
| `domain/userRules.js` | **Garder** | Règles des comptes : c’est le métier de ce service |
| `domain/loanRules.js` | **Supprimer** | Règles des emprunts : métier du `loan-service` |
| `domain/bookRules.js` | **Supprimer** | Règles des livres : métier du `book-service` |
| `models/User.js` | **Garder** | Traduit une ligne de `users` |
| `models/Book.js`, `models/Loan.js` | **Supprimer** | Ce service ne manipule ni livres ni emprunts |
| `repositories/UserRepository.js` | **Garder** | Le SQL de la table `users` |
| `repositories/BookRepository.js`, `LoanRepository.js` | **Supprimer** | Ces tables ne sont plus dans sa base |
| `services/AuthService.js` | **Garder** | Inscrire, connecter, créer le bibliothécaire |
| `services/BookService.js`, `LoanService.js` | **Supprimer** | Autres métiers |
| `controllers/AuthController.js` | **Garder** | Reçoit les demandes de compte |
| `controllers/BookController.js`, `LoanController.js` | **Supprimer** | Autres métiers |
| `routes/index.js` | **Modifier** | Il ne garde que `register` et `login` |
| `middlewares/errorHandler.js` | **Garder** | Même gardien d’erreurs partout |
| `middlewares/auth.js` | **Supprimer** | Aucune route protégée ici : ce service **fabrique** le jeton, il n’a pas à le contrôler |
| `security/passwordHasher.js` | **Garder** | Hachage des mots de passe |
| `security/tokenService.js` | **Garder** | Il **signe** le jeton |
| `db/pool.js` | **Garder** | Connexion à **sa** base |
| `db/unitOfWork.js` | **Supprimer** | Aucune opération « tout ou rien » sur plusieurs repositories |
| `config.js`, `server.js` | **Garder** | Identiques (`server.js` crée le bibliothécaire au démarrage) |
| `app.js` | **Modifier** | N’assemble plus que les comptes |
| `db/init.sql` | **Modifier** | Seule la table `users` |
| `Dockerfile`, `package.json`, `.dockerignore` | **Garder** | Identiques |

### 4.2 — Supprimer ce qui ne sert pas

Dans PowerShell, à la racine du projet :

```
cd services\auth-service\src
Remove-Item domain\loanRules.js, domain\bookRules.js
Remove-Item models\Book.js, models\Loan.js
Remove-Item repositories\BookRepository.js, repositories\LoanRepository.js
Remove-Item services\BookService.js, services\LoanService.js
Remove-Item controllers\BookController.js, controllers\LoanController.js
Remove-Item db\unitOfWork.js, middlewares\auth.js
cd ..\..\..
```

> `services\BookService.js` désigne ici le dossier `src\services` du service. Le mot « services » apparaît deux fois, mais ce sont deux choses différentes : `services/` (les microservices, à la racine) et `src/services/` (la couche « services » du MVC, dans chaque microservice).

### 4.3 — `src/routes/index.js` (modifier)

**Ce qui change** : on retire les routes des livres et des emprunts, et le portier `authenticate`. Remplacez le contenu :

```js
const { Router } = require('express');

// Ce service ne gère que deux adresses publiques.
function createRouter({ authController }) {
  const router = Router();
  router.post('/auth/register', authController.register);
  router.post('/auth/login', authController.login);
  return router;
}
module.exports = { createRouter };
```

### 4.4 — `src/app.js` (modifier)

**Ce qui change** : on retire tout ce qui concerne les livres et les emprunts. Remplacez le contenu :

```js
const express = require('express');
const cors = require('cors');
const { UserRepository } = require('./repositories/UserRepository');
const { AuthService } = require('./services/AuthService');
const { AuthController } = require('./controllers/AuthController');
const { passwordHasher } = require('./security/passwordHasher');
const { createTokenService } = require('./security/tokenService');
const { createRouter } = require('./routes');
const { errorHandler } = require('./middlewares/errorHandler');

function createApp({ pool, jwtSecret, corsOrigin }) {
  const tokenService = createTokenService(jwtSecret);
  const authService = new AuthService(new UserRepository(pool), passwordHasher, tokenService);

  const app = express();
  app.use(cors({ origin: corsOrigin }));
  app.use(express.json());
  app.get('/api/health', (req, res) => res.json({ status: 'ok' }));
  app.use('/api', createRouter({ authController: new AuthController(authService) }));
  app.use((req, res) => res.status(404).json({ error: 'Route introuvable' }));
  app.use(errorHandler);

  // server.js a besoin de authService pour créer le bibliothécaire
  return { app, authService };
}
module.exports = { createApp };
```

### 4.5 — `db/init.sql` (modifier)

**Ce qui change** : seule la table `users` reste. Les tables `books` et `loans` appartiennent à d’autres services. Remplacez le contenu :

```sql
-- BASE auth_db : uniquement les comptes
CREATE TABLE users (
  id            SERIAL PRIMARY KEY,
  email         VARCHAR(254) NOT NULL UNIQUE,
  password_hash VARCHAR(100) NOT NULL,
  role          VARCHAR(20)  NOT NULL DEFAULT 'member' CHECK (role IN ('member', 'librarian'))
);
```

**Comprendre** : `auth-service` n’a modifié que **3 fichiers** (routes, app, init.sql) et supprimé ceux qui ne le concernent pas. `server.js` est **identique** à celui du monolithe.

### 4.6 — Vérifier

```
docker compose up --build -d --wait auth-db auth-service
docker compose ps
docker compose exec auth-service node -e "fetch('http://localhost:3001/api/health').then(r => r.text()).then(console.log)"
```

Attendu : les deux conteneurs sont `healthy`, et la dernière commande affiche `{"status":"ok"}`.

**Commit :** `git add . ; git commit -m "feat: auth-service"`

---

## Étape 5 — `book-service` : les livres

> **En ce moment** : nous transformons la deuxième copie en service du catalogue. Dossier de travail : `services/book-service`.

**Objectif.** Ne garder que ce qui concerne les **livres**, et ajouter une petite route **interne** pour que le `loan-service` puisse changer le stock.

**Pourquoi maintenant ?** Le `loan-service` (étape 6) aura besoin du `book-service` : on le construit donc avant.

### 5.1 — Que faire de chaque fichier ?

| Fichier | Décision | Pourquoi |
| ------- | -------- | -------- |
| `domain/errors.js` | **Garder** | Même façon de « dire non » partout |
| `domain/bookRules.js` | **Garder** | Validation des livres : le métier de ce service |
| `domain/loanRules.js`, `domain/userRules.js` | **Supprimer** | Autres métiers |
| `models/Book.js` | **Garder** | Traduit une ligne de `books` |
| `models/Loan.js`, `models/User.js` | **Supprimer** | Ce service ne les connaît pas |
| `repositories/BookRepository.js` | **Modifier** | Deux petits changements (stock et verrou) |
| `repositories/LoanRepository.js`, `UserRepository.js` | **Supprimer** | Tables absentes de sa base |
| `services/BookService.js` | **Modifier** | On ajoute `changeStock` |
| `services/LoanService.js`, `AuthService.js` | **Supprimer** | Autres métiers |
| `controllers/BookController.js` | **Modifier** | On ajoute `changeStock` |
| `controllers/LoanController.js`, `AuthController.js` | **Supprimer** | Autres métiers |
| `routes/index.js` | **Modifier** | Routes des livres + une route interne |
| `middlewares/errorHandler.js` | **Garder** | Même gardien d’erreurs |
| `middlewares/auth.js` | **Garder** | R5 : seul le bibliothécaire ajoute un livre |
| `security/tokenService.js` | **Garder** | Il **vérifie** le jeton (même `JWT_SECRET`) |
| `security/passwordHasher.js` | **Supprimer** | Ce service ne voit jamais de mot de passe |
| `db/pool.js` | **Garder** | Connexion à **sa** base |
| `db/unitOfWork.js` | **Supprimer** | Aucune transaction sur plusieurs repositories |
| `config.js` | **Modifier** | Plus de compte administrateur à lire |
| `server.js` | **Modifier** | Plus de création du bibliothécaire |
| `app.js` | **Modifier** | N’assemble plus que les livres |
| `db/init.sql` | **Modifier** | Seule la table `books` |
| `Dockerfile`, `package.json`, `.dockerignore` | **Garder** | Identiques |

### 5.2 — Supprimer ce qui ne sert pas

```
cd services\book-service\src
Remove-Item domain\loanRules.js, domain\userRules.js
Remove-Item models\Loan.js, models\User.js
Remove-Item repositories\LoanRepository.js, repositories\UserRepository.js
Remove-Item services\LoanService.js, services\AuthService.js
Remove-Item controllers\LoanController.js, controllers\AuthController.js
Remove-Item db\unitOfWork.js, security\passwordHasher.js
cd ..\..\..
```

### 5.3 — `src/config.js` (modifier)

**Ce qui change** : on n’exige plus `ADMIN_EMAIL` et `ADMIN_PASSWORD` (ce service n’a pas de compte à créer). Remplacez le contenu :

```js
function loadConfig(env = process.env) {
  // Seulement deux réglages obligatoires ici
  for (const name of ['DATABASE_URL', 'JWT_SECRET']) {
    if (!env[name]) throw new Error(`Variable manquante : ${name}`);
  }
  if (env.JWT_SECRET.length < 32) throw new Error('JWT_SECRET : 32 caractères minimum');
  return {
    port: env.PORT || 3000,
    databaseUrl: env.DATABASE_URL,
    jwtSecret: env.JWT_SECRET,
    corsOrigin: env.CORS_ORIGIN || 'http://localhost:5173',
  };
}
module.exports = { loadConfig };
```

### 5.4 — `src/repositories/BookRepository.js` (modifier)

Trois petits changements.

**Changement 1.** En haut du fichier, ajoutez une ligne :

```js
const { conflict } = require('../domain/errors');
```

**Changement 2. Supprimez** la méthode `findByIdForUpdate` en entier (avec son commentaire). Le verrou `FOR UPDATE` n’avait de sens que dans la transaction commune du monolithe : ici, il n’y en a plus.

**Changement 3. Remplacez** la méthode `changeStock` par celle-ci :

```js
  // Change le stock de "delta" (-1 pour un emprunt, +1 pour un retour) : R4.
  async changeStock(id, delta) {
    try {
      await this.db.query('UPDATE books SET available_copies = available_copies + $2 WHERE id = $1', [id, delta]);
    } catch (err) {
      // 23514 = la contrainte CHECK de la table refuse (stock négatif, ou plus que le total).
      // C'est la dernière protection si deux personnes prennent le dernier exemplaire en même temps.
      if (err.code === '23514') throw conflict('Aucun exemplaire disponible');
      throw err;
    }
  }
```

**Pourquoi ?** Dans le monolithe, le verrou empêchait deux emprunts simultanés du dernier exemplaire. Entre deux services, ce verrou n’existe plus. C’est donc la **contrainte `CHECK` de la base** (`available_copies BETWEEN 0 AND total_copies`, déjà écrite dans `init.sql`) qui refuse le deuxième.

### 5.5 — `src/services/BookService.js` (modifier)

**Changement 1.** Remplacez la ligne d’import des erreurs :

```js
const { notFound, invalid } = require('../domain/errors');
```

**Changement 2.** Ajoutez cette méthode dans la classe, après `add` :

```js
  // Appelée par le loan-service (route interne) : +1 ou -1 sur le stock.
  async changeStock(id, delta) {
    requireId(id);
    if (delta !== 1 && delta !== -1) throw invalid('delta doit valoir 1 ou -1');
    if (!(await this.books.findById(id))) throw notFound('Livre introuvable');
    await this.books.changeStock(id, delta);
    return this.books.findById(id);
  }
```

### 5.6 — `src/controllers/BookController.js` (modifier)

Ajoutez cette méthode dans la classe, après `create` :

```js
  // PATCH /internal/books/:id/stock avec { "delta": -1 }
  changeStock = async (req, res) =>
    res.json(await this.service.changeStock(Number(req.params.id), req.body?.delta));
```

### 5.7 — `src/routes/index.js` (modifier)

**Ce qui change** : on garde les routes des livres, et on ajoute **un deuxième groupe de routes**, internes. Remplacez le contenu :

```js
const { Router } = require('express');
const { authenticate, requireRole } = require('../middlewares/auth');

// Routes PUBLIQUES (envoyées ici par la passerelle sous /api)
function createRouter({ bookController, tokenService }) {
  const router = Router();
  const auth = authenticate(tokenService);
  router.get('/books', bookController.list);
  router.get('/books/:id', bookController.get);
  router.post('/books', auth, requireRole('librarian'), bookController.create); // R5
  return router;
}

// Routes INTERNES : réservées aux autres services.
// La passerelle n'a aucune règle pour /internal : elles sont injoignables de l'extérieur.
function createInternalRouter({ bookController }) {
  const router = Router();
  router.patch('/books/:id/stock', bookController.changeStock);
  return router;
}

module.exports = { createRouter, createInternalRouter };
```

### 5.8 — `src/app.js` (modifier)

```js
const express = require('express');
const cors = require('cors');
const { BookRepository } = require('./repositories/BookRepository');
const { BookService } = require('./services/BookService');
const { BookController } = require('./controllers/BookController');
const { createTokenService } = require('./security/tokenService');
const { createRouter, createInternalRouter } = require('./routes');
const { errorHandler } = require('./middlewares/errorHandler');

function createApp({ pool, jwtSecret, corsOrigin }) {
  const tokenService = createTokenService(jwtSecret);
  const bookController = new BookController(new BookService(new BookRepository(pool)));

  const app = express();
  app.use(cors({ origin: corsOrigin }));
  app.use(express.json());
  app.get('/api/health', (req, res) => res.json({ status: 'ok' }));
  app.use('/api', createRouter({ bookController, tokenService }));
  app.use('/internal', createInternalRouter({ bookController }));
  app.use((req, res) => res.status(404).json({ error: 'Route introuvable' }));
  app.use(errorHandler);

  return { app };
}
module.exports = { createApp };
```

### 5.9 — `src/server.js` (modifier)

**Ce qui change** : plus de compte bibliothécaire à créer. Remplacez le contenu :

```js
const { loadConfig } = require('./config');
const { createPool } = require('./db/pool');
const { createApp } = require('./app');

async function start() {
  const config = loadConfig();
  const pool = createPool(config.databaseUrl);
  const { app } = createApp({ ...config, pool });
  const server = app.listen(config.port, () => console.log(`book-service sur le port ${config.port}`));
  process.on('SIGTERM', () => server.close(() => pool.end()));
}

start().catch((err) => {
  console.error('Démarrage impossible :', err.message);
  process.exit(1);
});
```

### 5.10 — `db/init.sql` (modifier)

```sql
-- BASE book_db : uniquement les livres
CREATE TABLE books (
  id               SERIAL PRIMARY KEY,
  title            VARCHAR(200) NOT NULL,
  author           VARCHAR(200) NOT NULL,
  total_copies     INTEGER NOT NULL CHECK (total_copies > 0),
  available_copies INTEGER NOT NULL CHECK (available_copies BETWEEN 0 AND total_copies)
);
```

### 5.11 — Vérifier

```
docker compose up --build -d --wait book-db book-service
docker compose ps
docker compose exec book-service node -e "fetch('http://localhost:3002/api/books').then(r => r.text()).then(console.log)"
```

Attendu : `book-service` est `healthy`, et la dernière commande affiche `[]` (le catalogue est vide).

**Commit :** `git add . ; git commit -m "feat: book-service"`

---

## Étape 6 — `loan-service` : les emprunts

> **En ce moment** : nous transformons la troisième copie en service des emprunts. Dossier de travail : `services/loan-service`.

**Objectif.** Garder la logique des emprunts **intacte** (`loanRules.js` ne change pas d’une ligne) et remplacer seulement **la façon d’obtenir un livre** : au lieu de lire dans la table `books`, on demande au `book-service`.

**Pourquoi en dernier ?** C’est le seul service qui dépend d’un autre. C’est aussi celui qui montre le mieux la différence entre monolithe et microservices.

### 6.1 — Que faire de chaque fichier ?

| Fichier | Décision | Pourquoi |
| ------- | -------- | -------- |
| `domain/errors.js` | **Modifier** | On ajoute un 6ᵉ type de refus : « service indisponible » (503) |
| `domain/loanRules.js` | **Garder** | **Les règles R1, R2, R3, R6 ne changent pas** : c’est tout l’intérêt de les avoir isolées |
| `domain/bookRules.js` | **Garder** | On n’utilise que `requireId` (le reste est inutile ici mais ne gêne pas) |
| `domain/userRules.js` | **Supprimer** | Ce service ne gère pas de comptes |
| `models/Loan.js` | **Garder** | Traduit une ligne de `loans` |
| `models/Book.js`, `models/User.js` | **Supprimer** | Ces tables ne sont pas dans sa base |
| `repositories/LoanRepository.js` | **Modifier** | Plus de `JOIN` : le titre du livre est copié dans `loans` |
| `repositories/BookRepository.js`, `UserRepository.js` | **Supprimer** | Ce service ne lit **jamais** la base des livres ou des comptes |
| `clients/BookClient.js` | **Ajouter** | **Nouveau** : parle au `book-service` par HTTP |
| `services/LoanService.js` | **Modifier** | Il utilise `BookClient` à la place de `BookRepository` |
| `services/BookService.js`, `AuthService.js` | **Supprimer** | Autres métiers |
| `controllers/LoanController.js` | **Garder** | Identique |
| `controllers/BookController.js`, `AuthController.js` | **Supprimer** | Autres métiers |
| `routes/index.js` | **Modifier** | Seulement les routes des emprunts |
| `middlewares/errorHandler.js` | **Modifier** | On ajoute le code 503 |
| `middlewares/auth.js` | **Garder** | Contrôle le badge (même `JWT_SECRET`) |
| `security/tokenService.js` | **Garder** | Il **vérifie** le jeton |
| `security/passwordHasher.js` | **Supprimer** | Pas de mot de passe ici |
| `db/pool.js`, `db/unitOfWork.js` | **Garder** | La transaction sur la base des emprunts reste utile |
| `config.js` | **Modifier** | On ajoute l’adresse du `book-service` |
| `server.js` | **Modifier** | Plus de création du bibliothécaire |
| `app.js` | **Modifier** | Assemble les emprunts et le `BookClient` |
| `db/init.sql` | **Modifier** | Seule la table `loans`, sans clés étrangères |
| `Dockerfile`, `package.json`, `.dockerignore` | **Garder** | Identiques |

### 6.2 — Supprimer ce qui ne sert pas

```
cd services\loan-service\src
Remove-Item domain\userRules.js
Remove-Item models\Book.js, models\User.js
Remove-Item repositories\BookRepository.js, repositories\UserRepository.js
Remove-Item services\BookService.js, services\AuthService.js
Remove-Item controllers\BookController.js, controllers\AuthController.js
Remove-Item security\passwordHasher.js
cd ..\..\..
```

### 6.3 — `domain/errors.js` et `middlewares/errorHandler.js` (modifier)

Le monolithe ne connaissait pas la panne d’un autre service. On ajoute ce type de refus : **503, service indisponible**.

Dans `domain/errors.js`, ajoutez une ligne dans `module.exports`, après `conflict` :

```js
  unavailable: make('UNAVAILABLE'), // un autre service ne répond pas
```

Dans `middlewares/errorHandler.js`, ajoutez une entrée dans `STATUS` :

```js
const STATUS = { INVALID: 400, UNAUTHORIZED: 401, FORBIDDEN: 403, NOT_FOUND: 404, CONFLICT: 409, UNAVAILABLE: 503 };
```

### 6.4 — `src/config.js` (modifier)

**Ce qui change** : on exige `BOOK_SERVICE_URL` (l’adresse du service des livres) et on retire le compte administrateur. Remplacez le contenu :

```js
function loadConfig(env = process.env) {
  for (const name of ['DATABASE_URL', 'JWT_SECRET', 'BOOK_SERVICE_URL']) {
    if (!env[name]) throw new Error(`Variable manquante : ${name}`);
  }
  if (env.JWT_SECRET.length < 32) throw new Error('JWT_SECRET : 32 caractères minimum');
  return {
    port: env.PORT || 3000,
    databaseUrl: env.DATABASE_URL,
    jwtSecret: env.JWT_SECRET,
    bookServiceUrl: env.BOOK_SERVICE_URL,
    corsOrigin: env.CORS_ORIGIN || 'http://localhost:5173',
  };
}
module.exports = { loadConfig };
```

### 6.5 — `src/clients/BookClient.js` (ajouter)

**Objectif.** C’est **la seule vraie nouveauté** de tout le guide. Un *client* est à un autre service ce qu’un *repository* est à une base de données : il cache la façon de parler. `LoanService` ne saura pas qu’il y a du HTTP derrière.

Créez le dossier et le fichier :

```
mkdir services\loan-service\src\clients
```

```js
const { unavailable, conflict } = require('../domain/errors');

class BookClient {
  // baseUrl = adresse du book-service (variable BOOK_SERVICE_URL)
  constructor(baseUrl) {
    this.baseUrl = baseUrl;
  }

  // Demande un livre. Renvoie undefined s'il n'existe pas,
  // exactement comme le BookRepository du monolithe.
  async findById(id) {
    const response = await this.send(`/api/books/${id}`);
    if (response.status === 404) return undefined;
    if (!response.ok) throw unavailable('Le service des livres a répondu une erreur');
    return response.json();
  }

  // Ajoute delta (+1 ou -1) au stock.
  async changeStock(id, delta) {
    const response = await this.send(`/internal/books/${id}/stock`, {
      method: 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ delta }),
    });
    if (response.status === 409) throw conflict('Aucun exemplaire disponible');
    if (!response.ok) throw unavailable('Le service des livres a répondu une erreur');
  }

  // Envoie la requête avec 3 secondes maximum.
  // Si le réseau échoue (service arrêté, trop lent) : erreur 503.
  async send(path, options = {}) {
    try {
      return await fetch(`${this.baseUrl}${path}`, { ...options, signal: AbortSignal.timeout(3000) });
    } catch {
      throw unavailable('Le service des livres est indisponible');
    }
  }
}
module.exports = { BookClient };
```

| Ce que vous lisez | Ce que ça veut dire |
| ----------------- | ------------------- |
| `fetch(url, options)` | « Envoie une requête HTTP » (c’est ce que faisait Postman pour vous) |
| `AbortSignal.timeout(3000)` | « Abandonne après 3 secondes » : on n’attend pas indéfiniment |
| `catch { throw unavailable(...) }` | « Si le réseau échoue, signale une erreur 503 propre » |
| `response.status === 404` | « Le book-service dit : ce livre n’existe pas » |
| `return undefined` | Même réponse que le repository du monolithe : le reste du code ne voit **aucune différence** |

### 6.6 — `src/repositories/LoanRepository.js` (modifier)

**Ce qui change** : plus de `JOIN` avec `books`. Le titre est **copié** dans la table `loans` (colonne `book_title`) à la création de l’emprunt. Remplacez le contenu :

```js
const { toLoan } = require('../models/Loan');

class LoanRepository {
  constructor(db) {
    this.db = db;
  }

  // Les emprunts d'un utilisateur, du plus récent au plus ancien.
  async findByUser(userId) {
    const { rows } = await this.db.query('SELECT * FROM loans WHERE user_id = $1 ORDER BY id DESC', [userId]);
    return rows.map(toLoan);
  }

  // Un emprunt, verrouillé pendant la transaction.
  async findByIdForUpdate(id) {
    const { rows } = await this.db.query('SELECT * FROM loans WHERE id = $1 FOR UPDATE', [id]);
    return toLoan(rows[0]);
  }

  // Cet utilisateur a-t-il déjà ce livre en cours ? (pour R2)
  async hasActive(userId, bookId) {
    const { rows } = await this.db.query(
      "SELECT 1 FROM loans WHERE user_id = $1 AND book_id = $2 AND status = 'en_cours'",
      [userId, bookId]
    );
    return rows.length > 0;
  }

  // Crée un emprunt en copiant le titre du livre.
  async create({ userId, book }) {
    const { rows } = await this.db.query(
      'INSERT INTO loans (user_id, book_id, book_title) VALUES ($1, $2, $3) RETURNING *',
      [userId, book.id, book.title]
    );
    return toLoan(rows[0]);
  }

  // Marque un emprunt comme rendu.
  async markReturned(loan) {
    const { rows } = await this.db.query(
      "UPDATE loans SET status = 'rendu', returned_at = NOW() WHERE id = $1 RETURNING *",
      [loan.id]
    );
    return toLoan(rows[0]);
  }
}
module.exports = { LoanRepository };
```

**Ce qui a changé par rapport au monolithe :**

- la constante `SELECT` (avec le `JOIN`) a disparu : on lit directement `loans` ;
- `create` enregistre aussi `book.title` ;
- `create` et `markReturned` n’ont plus besoin d’ajouter le titre à la main : il est déjà dans la ligne.

### 6.7 — `src/services/LoanService.js` (modifier)

**C’est le fichier à regarder de près.** Comparez avec le monolithe : la **recette** est la même (lire, vérifier, écrire), seules deux choses changent.

```js
const { requireId } = require('../domain/bookRules');
const { assertCanBorrow, assertCanReturn } = require('../domain/loanRules');

class LoanService {
  // NOUVEAU : on reçoit un 3e outil, le client du book-service
  constructor(loanRepository, unitOfWork, bookClient) {
    this.loans = loanRepository;
    this.unitOfWork = unitOfWork;
    this.books = bookClient; // remplace le BookRepository du monolithe
  }

  listFor(user) {
    return this.loans.findByUser(user.id);
  }

  async borrow(user, bookId) {
    const id = requireId(bookId);
    // La transaction ne concerne plus que la base des emprunts : { loans } seulement
    return this.unitOfWork.run(async ({ loans }) => {
      // 1. LIRE : le livre vient maintenant du book-service (HTTP)
      const book = await this.books.findById(id);
      const alreadyBorrowed = await loans.hasActive(user.id, id);
      // 2. VÉRIFIER R1 et R2 : strictement identique au monolithe
      assertCanBorrow({ book, alreadyBorrowed });
      // 3. ÉCRIRE : l'emprunt, puis le stock chez le book-service (R4)
      const loan = await loans.create({ userId: user.id, book });
      await this.books.changeStock(id, -1);
      return loan;
    });
  }

  async giveBack(user, loanId) {
    const id = requireId(loanId);
    return this.unitOfWork.run(async ({ loans }) => {
      const loan = await loans.findByIdForUpdate(id);
      assertCanReturn({ loan, user }); // R6 et R3 : identiques
      const returned = await loans.markReturned(loan);
      await this.books.changeStock(loan.bookId, 1); // R4
      return returned;
    });
  }
}
module.exports = { LoanService };
```

**Ce qui a changé par rapport au monolithe :**

| Monolithe | Microservices |
| --------- | ------------- |
| `run(async ({ books, loans }) => ...)` | `run(async ({ loans }) => ...)` |
| `books.findByIdForUpdate(id)` | `this.books.findById(id)` |
| `books.changeStock(id, -1)` | `this.books.changeStock(id, -1)` |

**Pourquoi l’ordre « emprunt d’abord, stock ensuite » est sûr.** Si l’appel au `book-service` échoue (service arrêté, plus de stock), une erreur est lancée à l’intérieur de la transaction : la base annule l’emprunt qu’on venait de créer (`ROLLBACK`). On n’a donc **jamais un emprunt sans stock mis à jour**. C’est le même mécanisme que dans le monolithe.

### 6.8 — `src/routes/index.js` (modifier)

```js
const { Router } = require('express');
const { authenticate } = require('../middlewares/auth');

function createRouter({ loanController, tokenService }) {
  const router = Router();
  const auth = authenticate(tokenService);
  router.get('/loans', auth, loanController.list);
  router.post('/loans', auth, loanController.create);
  router.post('/loans/:id/return', auth, loanController.giveBack);
  return router;
}
module.exports = { createRouter };
```

### 6.9 — `src/app.js` (modifier)

```js
const express = require('express');
const cors = require('cors');
const { createUnitOfWork } = require('./db/unitOfWork');
const { LoanRepository } = require('./repositories/LoanRepository');
const { BookClient } = require('./clients/BookClient');
const { LoanService } = require('./services/LoanService');
const { LoanController } = require('./controllers/LoanController');
const { createTokenService } = require('./security/tokenService');
const { createRouter } = require('./routes');
const { errorHandler } = require('./middlewares/errorHandler');

function createApp({ pool, jwtSecret, corsOrigin, bookServiceUrl }) {
  // Les transactions ne concernent plus que les emprunts
  const unitOfWork = createUnitOfWork(pool, (db) => ({ loans: new LoanRepository(db) }));
  const tokenService = createTokenService(jwtSecret);
  // NOUVEAU : le client qui sait joindre le book-service
  const bookClient = new BookClient(bookServiceUrl);
  const loanService = new LoanService(new LoanRepository(pool), unitOfWork, bookClient);

  const app = express();
  app.use(cors({ origin: corsOrigin }));
  app.use(express.json());
  app.get('/api/health', (req, res) => res.json({ status: 'ok' }));
  app.use('/api', createRouter({ loanController: new LoanController(loanService), tokenService }));
  app.use((req, res) => res.status(404).json({ error: 'Route introuvable' }));
  app.use(errorHandler);

  return { app };
}
module.exports = { createApp };
```

### 6.10 — `src/server.js` (modifier)

Identique à celui du `book-service`, avec un autre message. Remplacez le contenu :

```js
const { loadConfig } = require('./config');
const { createPool } = require('./db/pool');
const { createApp } = require('./app');

async function start() {
  const config = loadConfig();
  const pool = createPool(config.databaseUrl);
  const { app } = createApp({ ...config, pool });
  const server = app.listen(config.port, () => console.log(`loan-service sur le port ${config.port}`));
  process.on('SIGTERM', () => server.close(() => pool.end()));
}

start().catch((err) => {
  console.error('Démarrage impossible :', err.message);
  process.exit(1);
});
```

### 6.11 — `db/init.sql` (modifier)

**Ce qui change** : plus de `REFERENCES` (les tables `books` et `users` sont dans d’autres bases), et une nouvelle colonne `book_title`.

```sql
-- BASE loan_db : uniquement les emprunts
CREATE TABLE loans (
  id          SERIAL PRIMARY KEY,
  -- Plus de REFERENCES : books et users sont dans d'autres bases.
  -- On garde seulement les numéros.
  book_id     INTEGER NOT NULL,
  -- Copie du titre au moment de l'emprunt : évite d'appeler le book-service pour l'afficher
  book_title  VARCHAR(200) NOT NULL,
  user_id     INTEGER NOT NULL,
  status      VARCHAR(20) NOT NULL DEFAULT 'en_cours' CHECK (status IN ('en_cours', 'rendu')),
  loaned_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  returned_at TIMESTAMPTZ
);

-- R2 reste protégée par la base : un seul emprunt en cours par adhérent et par livre.
CREATE UNIQUE INDEX one_active_loan ON loans (user_id, book_id) WHERE status = 'en_cours';
```

### 6.12 — Vérifier

```
docker compose up --build -d --wait loan-db loan-service
docker compose ps
docker compose exec loan-service node -e "fetch('http://localhost:3003/api/health').then(r => r.text()).then(console.log)"
```

Attendu : `loan-service` est `healthy` et la commande affiche `{"status":"ok"}`.

**Commit :** `git add . ; git commit -m "feat: loan-service"`

---

## Étape 7 — Tout lancer et lancer Postman

> **En ce moment** : nous démarrons les 7 conteneurs ensemble et vérifions que **rien n’a changé pour l’utilisateur**.

**Pourquoi maintenant ?** Chaque service a été vérifié seul. Il reste à vérifier qu’ils fonctionnent **ensemble** : la passerelle, les trois services et les jetons qui voyagent de l’un à l’autre.

### 7.1 — Démarrer

```
docker compose up --build -d --wait
docker compose ps
```

Attendu : 7 conteneurs (`auth-db`, `book-db`, `loan-db`, `auth-service`, `book-service`, `loan-service`, `gateway`), tous démarrés, les services et bases `healthy`.

```
curl.exe http://localhost:3000/api/health
curl.exe http://localhost:3000/api/books
```

Attendu : `{"status":"ok"}`, puis `[]`.

### 7.2 — Lancer la collection Postman, sans la modifier

1. Ouvrez Postman : la collection `LibraryHub Lite` est déjà importée. `baseUrl` vaut toujours `http://localhost:3000/api`.
2. Lancez **Run**.
3. Attendu : **tous les tests sont verts**, comme avec le monolithe.

Voici ce que prouve désormais chaque dossier :

| Dossier | Ce qui est maintenant vérifié |
| ------- | ----------------------------- |
| 1. Préparation | La passerelle envoie `/api/auth/...` au `auth-service` ; les jetons sont fabriqués par lui |
| 2. Catalogue | Le `book-service` accepte le jeton fabriqué par un **autre** service (même `JWT_SECRET`), et applique R5 |
| 3. Emprunts | Le `loan-service` parle au `book-service` : R1, R2, R3, R6 et le stock (R4) fonctionnent **à travers le réseau** |
| 4. Erreurs | Chaque service renvoie ses erreurs en JSON, avec les mêmes codes |

La même collection en ligne de commande :

```
npx --yes newman@6 run postman/LibraryHub-Lite.postman_collection.json
```

### 7.3 — Le frontend

Aucune modification : il appelle toujours `http://localhost:3000/api`. Il ne sait pas qu’il y a maintenant trois services derrière la passerelle.

**Vérifier** : toute la collection est verte. Sinon, consultez les « Problèmes fréquents » en fin de guide.

**Commit :** `git add . ; git commit -m "test: la collection Postman passe sur les microservices"`

---

## Étape 8 — Provoquer des pannes pour comprendre l’intérêt

> **En ce moment** : nous arrêtons volontairement un service pour voir ce qui continue de marcher. Dans le monolithe, **tout** s’arrêtait.

**Pourquoi maintenant ?** C’est la raison d’être des microservices : une panne **limitée** à un morceau. Cette étape vous le montre.

Avant de commencer, lancez la collection une fois : les variables `saraToken`, `adminToken` et `bookId` sont alors remplies, et vous pouvez envoyer les requêtes ci-dessous **à la main** dans Postman.

### 8.1 — Le `book-service` tombe

```
docker compose stop book-service
```

| N° | Requête Postman | Attendu | Ce que ça montre |
| -- | --------------- | ------- | ---------------- |
| 1 | `GET {{baseUrl}}/books` | **503** `{"error":"Service indisponible"}` après environ 3 s (réponse de la passerelle) | Le catalogue est en panne |
| 2 | `POST {{baseUrl}}/auth/login` | **200** | Les comptes ne sont **pas** touchés |
| 3 | `GET {{baseUrl}}/loans` (avec `saraToken`) | **200**, avec les titres | On consulte ses emprunts : grâce au titre **copié** dans `loans`, on n’a pas besoin du `book-service` |
| 4 | `POST {{baseUrl}}/loans` avec `{"bookId": 1}` (avec `saraToken`) | **503** `Le service des livres est indisponible` | Emprunter **dépend** du `book-service` |

Relancez le service, puis reprenez les requêtes 1 et 4 :

```
docker compose start book-service
```

> Si l’erreur 503 persiste après le redémarrage, relancez aussi la passerelle : `docker compose restart gateway`.

### 8.2 — Le `loan-service` tombe

```
docker compose stop loan-service
```

- `GET {{baseUrl}}/books` répond **200** : le catalogue ne dépend pas des emprunts.
- Toute requête sur `/loans` répond **503**.

```
docker compose start loan-service
```

### 8.3 — Regarder dans les bases

Chaque base ne contient **que ses tables**. Remplacez `library` par la valeur de `POSTGRES_USER` de votre `.env` si vous l’avez changée.

```
docker compose exec loan-db psql -U library -d loan_db -c "SELECT id, book_id, book_title, user_id, status FROM loans;"
docker compose exec book-db psql -U library -d book_db -c "SELECT id, title, total_copies, available_copies FROM books;"
docker compose exec loan-db psql -U library -d loan_db -c "SELECT * FROM books;"
```

La **troisième** commande doit échouer (`relation "books" does not exist`) : la base des emprunts ne contient pas de table `books`. C’est exactement ce que veut dire « une base par service ».

**Comprendre** : ce que vous venez de voir est un **choix d’architecture** : le titre copié permet de lister les emprunts même si le catalogue est en panne, mais emprunter exige le catalogue (il faut connaître le stock).

---

## Étape 9 — Nettoyer et conclure

> **En ce moment** : nous supprimons l’ancien monolithe et faisons le bilan.

### 9.1 — Supprimer l’ancien `backend`

Les trois services le remplacent. Le monolithe reste disponible sur la branche `main` : **rien n’est perdu**.

```
Remove-Item -Recurse -Force backend
git add .
git commit -m "refactor: supprime le monolithe, remplace par 3 microservices"
```

### 9.2 — La structure finale

```
libraryhub-lite/
├── frontend/                       inchangé
├── gateway/
│   └── nginx.conf                  la porte d’entrée
├── services/
│   ├── auth-service/               comptes      → auth_db
│   │   ├── db/init.sql
│   │   ├── src/
│   │   │   ├── domain/  models/  repositories/  services/  controllers/
│   │   │   ├── routes/  middlewares/  security/  db/
│   │   │   └── config.js  app.js  server.js
│   │   └── Dockerfile
│   ├── book-service/               livres       → book_db   (même structure)
│   └── loan-service/               emprunts     → loan_db   (même structure + clients/)
├── postman/                        inchangé
├── docker-compose.yml
└── .env                            inchangé
```

### 9.3 — Bilan chiffré

Le monolithe contenait 27 fichiers dans `src/` et `db/` ; voici ce que chaque service en a fait :

| Service | Gardés **identiques** | Modifiés | Supprimés | Ajoutés |
| ------- | --------------------- | -------- | --------- | ------- |
| `auth-service` | 12 | 3 | 12 | 0 |
| `book-service` | 7 | 8 | 12 | 0 |
| `loan-service` | 8 | 9 | 10 | 1 (`BookClient.js`) |

À la racine : `docker-compose.yml` remplacé, `gateway/nginx.conf` ajouté. Le `Dockerfile`, le `package.json`, le frontend, la collection Postman et le `.env` sont **inchangés**.

### 9.4 — Ce que vous avez appris

| Notion | Où vous l’avez vue |
| ------ | ------------------ |
| Un service = un métier = une base | Étape 1, étapes 4 à 6 |
| Passerelle (*API Gateway*) | Étape 3 : une seule porte d’entrée |
| Communication synchrone (HTTP) | `BookClient` : le `loan-service` interroge le `book-service` |
| Base de données par service | Pas de `JOIN` : on **copie** le titre |
| Jeton JWT partagé | Signé par `auth-service`, vérifié par les deux autres |
| Routes internes | `/internal/...` : injoignables de l’extérieur |
| Panne partielle | Étape 8 : seul ce qui dépend du service arrêté tombe |
| Intérêt de MVC | Les règles (`domain`) n’ont **pas changé** quand l’architecture a changé |

---

## Questions de compréhension

1. Pourquoi supprime-t-on `middlewares/auth.js` dans `auth-service`, mais le garde-t-on dans `book-service` et `loan-service` ?
2. Pourquoi le fichier `loanRules.js` n’a-t-il pas changé d’une ligne ? Que montre ce fait sur l’intérêt d’isoler les règles métier ?
3. Pourquoi copie-t-on le titre du livre dans la table `loans` au lieu de l’afficher via un `JOIN` ?
4. Pourquoi les services n’ont-ils pas de `ports:` dans `docker-compose.yml` ?
5. Quand le `book-service` est arrêté : la connexion marche-t-elle ? la liste de vos emprunts ? un nouvel emprunt ? Expliquez pourquoi ces trois réponses sont différentes.
6. Pourquoi `errors.js` est-il présent dans les trois services au lieu d’être partagé ?
7. Deux adhérents demandent le dernier exemplaire **au même instant**. Qu’est-ce qui empêche que les deux réussissent ?
8. On veut ajouter un champ « ISBN » aux livres. Quels services faut-il modifier ? Lesquels restent intacts ?

---

## Limites à connaître

Ce guide est **pédagogique**. Voici ce qu’il ne résout pas (c’est normal, ce sont les sujets des séances suivantes).

| Limite | Explication | Piste |
| ------ | ----------- | ----- |
| Cohérence en cas de panne rare | Si le `book-service` répond bien mais que la base des emprunts échoue **juste après** (au `COMMIT`), le stock a baissé sans emprunt | Messages asynchrones (RabbitMQ), compensation |
| Routes internes non authentifiées | `/internal/...` est protégée seulement par le réseau Docker (la passerelle ne les expose pas) | Clé de service entre services |
| Titre copié | Si un titre change dans le catalogue, les anciens emprunts gardent l’ancien : c’est voulu (une « photo » au moment de l’emprunt) | — |
| Jeton valable 1 h | Aucun service n’interroge le `auth-service` : un compte supprimé garde un jeton valide jusqu’à son expiration | Jetons courts, liste de révocation |
| Panne = erreur 503 | Aucune stratégie de nouvel essai ni de coupe-circuit | *Circuit breaker*, *retry* |
| Trois conteneurs PostgreSQL | Pratique pour apprendre, lourd en production | Un serveur avec trois bases |

---

## Problèmes fréquents

| Symptôme | Cause probable | Solution |
| -------- | -------------- | -------- |
| `docker compose config` signale une erreur | Indentation du YAML (espaces, pas de tabulations) | Recopiez le fichier tel quel, sans changer les retraits |
| `Variable manquante : BOOK_SERVICE_URL` | Ligne oubliée dans le bloc `loan-service` | Vérifiez `environment:` du `loan-service` dans `docker-compose.yml` |
| `Cannot find module '../domain/...'` (ou autre) | Un fichier **gardé** importe un fichier **supprimé**, ou une ligne d’import a été oubliée | Lisez le chemin dans l’erreur : le nom du fichier fautif y figure. Revérifiez le tableau de décision du service |
| `relation "..." does not exist` | `init.sql` n’est exécuté que sur un volume **vide** | `docker compose down -v`, puis `docker compose up --build -d --wait` |
| Postman : 401 sur la création de livre | `JWT_SECRET` différent entre services | Il vient de `.env` pour les trois ; après modification, `docker compose up -d --force-recreate` |
| Emprunt : toujours « service des livres indisponible » | `BOOK_SERVICE_URL` incorrect, ou `book-service` arrêté | `docker compose exec loan-service node -e "fetch('http://book-service:3002/api/health').then(r => r.text()).then(console.log)"` |
| 503 de la passerelle juste après le démarrage | Un service n’est pas encore prêt | `docker compose ps` : attendez `healthy` |
| 503 qui persiste après `docker compose start` | La passerelle garde l’ancienne adresse du service | `docker compose restart gateway` |
| `port is already allocated` | Le monolithe (ou un autre programme) utilise encore le port 3000 | `docker compose down`, puis relancez |
| `Remove-Item` : chemin introuvable | Vous n’êtes pas dans le bon dossier | Revenez à la racine du projet et relisez la commande `cd` du guide |

---

## Pour aller plus loin

- **RabbitMQ** : remplacer l’appel HTTP de retour de stock par un message asynchrone.
- **Circuit breaker** : arrêter d’appeler un service en panne pendant quelques secondes.
- **Vérification du jeton dans la passerelle** : un seul endroit pour contrôler le badge.
- **Tests** : tests unitaires de `loanRules.js` (fonctions pures), puis tests de chaque service.
- **CI/CD** et **Kubernetes** : construire et déployer automatiquement les trois services.
