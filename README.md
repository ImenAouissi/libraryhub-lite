# LibraryHub Lite

| Rubrique | Détail |
| --- | --- |
| Classe | 2DI SO |
| Matière | Architecture logicielle et Microservices |
| Durée | *à compléter* |
| Année | 2026-2027 |

**Document du TP :** [Ouvrir le TP LibraryHub Lite](TP%20LibraryHub%20Lite%20%E2%80%94%20Monolithe%20pas%20%C3%A0%20pas.md)

## Description générale

LibraryHub Lite est une application de gestion d'une petite bibliothèque. Les visiteurs consultent le catalogue et créent un compte. Les adhérents empruntent et rendent des livres. Le bibliothécaire ajoute des livres au catalogue.

L'application est un **monolithe** : un seul backend contient toute la logique métier. Elle comprend un frontend séparé, une API REST et une base de données.

## Objectif pédagogique

Renforcer la connaissance des principes suivants :

| Principe | Application dans le projet |
| --- | --- |
| Monolithe | Un seul backend pour les comptes, les livres et les emprunts |
| SOLID | Responsabilités séparées et dépendances injectées |
| MVC | Modèles et contrôleurs dans le backend, vue dans le frontend |
| API REST | Ressources exposées par des routes HTTP |
| JWT | Authentification et rôles (adhérent, bibliothécaire) |
| Logique métier | Règles isolées dans le dossier `domain` |
| Erreurs | Réponses HTTP claires et gestion centralisée |
| Dépendances | Bibliothèques npm et injection de dépendances |
| Tests automatiques | Collection Postman exécutable avec Newman |

## Technologies

| Partie | Technologie |
| --- | --- |
| Frontend (devoir) | React ou autre framework |
| Backend | Node.js 22, Express 5 |
| Base de données | PostgreSQL 16 |
| Exécution | Docker et Docker Compose |
| Tests | Postman |
| Système utilisé | Windows (PowerShell) |

## Architecture

```text
Frontend  -->  Routes  -->  Middlewares  -->  Contrôleurs
                                                  |
PostgreSQL  <--  Repositories  <--  Services (règles du domaine)
```

```text
libraryhub-lite/
├── backend/
│   ├── db/init.sql
│   ├── src/
│   │   ├── domain/          règles métier et erreurs
│   │   ├── models/          forme des données
│   │   ├── repositories/    requêtes SQL
│   │   ├── services/        cas d'utilisation
│   │   ├── controllers/     requêtes et réponses
│   │   ├── routes/          adresses de l'API
│   │   ├── middlewares/     authentification et erreurs
│   │   ├── security/        mots de passe et JWT
│   │   ├── db/              connexion et transactions
│   │   ├── app.js           assemblage
│   │   └── server.js        démarrage
│   └── Dockerfile
├── frontend/                à réaliser par les apprenants
├── postman/                 collection de tests
├── docker-compose.yml
└── .env.example
```

## Règles de gestion

| Règle | Énoncé |
| --- | --- |
| R1 | On emprunte seulement s'il reste au moins 1 exemplaire |
| R2 | Un adhérent n'emprunte pas deux fois le même livre en même temps |
| R3 | Un emprunt rendu ne se rend pas une seconde fois |
| R4 | Un emprunt retire 1 au stock, un retour ajoute 1 |
| R5 | Seul le bibliothécaire ajoute des livres |
| R6 | Un emprunt est rendu par son propriétaire ou par le bibliothécaire |

## API REST

Adresse de base : `http://localhost:3000/api`

| Méthode | Route | Accès |
| --- | --- | --- |
| GET | `/health` | Tous |
| POST | `/auth/register` | Tous |
| POST | `/auth/login` | Tous |
| GET | `/books` | Tous |
| GET | `/books/:id` | Tous |
| POST | `/books` | Bibliothécaire |
| GET | `/loans` | Utilisateur connecté |
| POST | `/loans` | Utilisateur connecté |
| POST | `/loans/:id/return` | Propriétaire ou bibliothécaire |

Les routes protégées attendent l'en-tête `Authorization: Bearer <jeton>`.

## Installation et lancement

Prérequis : Docker Desktop (avec WSL 2), Node.js 22 ou plus, Postman et Git.

1. Ouvrir Docker Desktop.
2. Dans PowerShell, à la racine `libraryhub-lite`, créer le fichier de réglages s'il n'existe pas :

   ```powershell
   if (!(Test-Path .env)) { copy .env.example .env }
   ```

3. Compléter `.env` :

   | Variable | Valeur attendue |
   | --- | --- |
   | `POSTGRES_USER` | Nom de l'utilisateur de la base |
   | `POSTGRES_PASSWORD` | Mot de passe sans espaces ni `@ : / # ? % $` |
   | `JWT_SECRET` | Phrase secrète d'au moins 32 caractères |
   | `ADMIN_EMAIL` | Email du bibliothécaire |
   | `ADMIN_PASSWORD` | Mot de passe de 8 à 72 caractères |

4. Lancer l'application :

   ```powershell
   docker compose up --build -d --wait
   ```

5. Vérifier : ouvrir `http://localhost:3000/api/health`.

Pour arrêter : `docker compose down`. L'option `-v` efface aussi les données.

## Tests automatiques

Importer `postman/LibraryHub-Lite.postman_collection.json` dans Postman. Reporter le compte de `.env` dans les variables `adminEmail` et `adminPassword`, puis lancer la collection avec **Run**.

En ligne de commande :

```powershell
npx --yes newman@6 run postman/LibraryHub-Lite.postman_collection.json --env-var "adminEmail=VOTRE_EMAIL" --env-var "adminPassword=VOTRE_MOT_DE_PASSE"
```

Si les variables de la collection correspondent déjà à `.env`, les options `--env-var` sont inutiles.

## Devoir : le frontend

Les apprenants réalisent le dossier `frontend` avec quatre écrans : inscription et connexion, catalogue, mes emprunts, ajout d'un livre. L'adresse autorisée par défaut est `http://localhost:5173`.

## Limites

Projet pédagogique. Une mise en ligne réelle demanderait au minimum HTTPS, une limite des tentatives de connexion et des sauvegardes de la base.
