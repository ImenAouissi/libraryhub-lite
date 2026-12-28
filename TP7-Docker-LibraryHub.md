# TP7 — Docker de zéro : Dockerfile, Docker Compose et inspection (LibraryHub Lite)

> Pour des débutants qui **n’ont jamais vu Docker**.
> À la fin, vous saurez **refaire les mêmes étapes pour n’importe quelle autre application**.

| Rubrique | Détail |
| -------- | ------ |
| Public | Débutants complets en Docker |
| Durée | Environ 4 h (deux séances possibles) |
| Système | Windows 11, PowerShell (terminal de VS Code) |
| Pré-requis | Le projet **LibraryHub Lite en microservices** (dossiers `services/`, `gateway/`, `docker-compose.yml`, voir le guide `GUIDE-Microservices-LibraryHub.md`), Docker Desktop, Postman |
| Résultat | Vous construisez une image, lancez 7 conteneurs avec une commande, lisez leurs états et leurs journaux, inspectez volumes, réseau et bases de données, et vous disposez d’une **recette réutilisable** |

---

## Lisez ceci d’abord (2 minutes)

**Le problème que Docker résout.** « Chez moi ça marche, chez toi non. » Une application a besoin d’une version précise de Node.js, d’une base PostgreSQL, de réglages… Docker **emballe l’application avec tout ce dont elle a besoin** dans une « boîte » qui fonctionne **de la même façon sur tous les ordinateurs**.

**Les trois idées à comprendre avant de commencer :**

| Idée | Analogie de cuisine | En Docker |
| ---- | ------------------- | --------- |
| La **recette** | La fiche de la recette | Le **Dockerfile** : la liste des étapes pour préparer l’application |
| Le **plat préparé** | Le plat surgelé, prêt à réchauffer | L’**image** : le résultat figé de la recette, qu’on ne modifie pas |
| Le **plat qui est servi** | Le plat réchauffé, qui existe pour de bon | Le **conteneur** : une image qui **tourne** |

On peut réchauffer le même plat plusieurs fois : une image donne autant de conteneurs qu’on veut.

**Notre fil conducteur.** Nous travaillons sur **LibraryHub Lite** (3 services, 3 bases de données, 1 passerelle). Le TP suit trois temps :

1. **À la main** : on lance un conteneur, puis une base et un service. Vous comprenez chaque commande.
2. **Avec Docker Compose** : on décrit tout dans un fichier, et une seule commande lance les 7 conteneurs. Vous comprenez **pourquoi** on utilise Compose.
3. **Pour une autre application** : une recette en 8 questions, valable pour n’importe quel projet.

### Le parcours

Cochez chaque étape terminée :

- [ ] **Étape 1** : les mots de Docker
- [ ] **Étape 2** : vérifier l’installation
- [ ] **Étape 3** : lancer son premier conteneur (nginx)
- [ ] **Étape 4** : entrer dans un conteneur, et comprendre qu’il est éphémère
- [ ] **Étape 5** : de quoi une application a besoin (la recette)
- [ ] **Étape 6** : écrire le `Dockerfile`, ligne par ligne
- [ ] **Étape 7** : construire l’image et lire le résultat
- [ ] **Étape 8** : lancer un service et sa base **à la main**
- [ ] **Étape 9** : lire `docker-compose.yml` ligne par ligne
- [ ] **Étape 10** : tout lancer avec Compose
- [ ] **Étape 11** : vérifier que tout fonctionne et lire les résultats
- [ ] **Étape 12** : les volumes (où sont les données ?)
- [ ] **Étape 13** : les bases de données (voir les tables et les lignes)
- [ ] **Étape 14** : le réseau (comment les conteneurs se parlent)
- [ ] **Étape 15** : les journaux et l’inspection (comprendre une panne)
- [ ] **Étape 16** : arrêter, redémarrer, reconstruire
- [ ] **Étape 17** : provoquer des pannes
- [ ] **Étape 18** : la recette pour une autre application
- [ ] **Étape 19** : exercices

### Comment lire chaque étape

| Bloc | Ce qu’il vous dit |
| ---- | ----------------- |
| **Objectif** | Ce que vous aurez réussi à la fin de l’étape |
| **Pourquoi maintenant ?** | Pourquoi cette étape arrive ici |
| **À faire** | Les commandes, dans l’ordre |
| **Comprendre** | Ce que chaque commande ou chaque ligne veut dire |
| **Lire le résultat** | À quoi ressemble l’affichage, et comment l’interpréter |
| **Vérifier** | Comment savoir que c’est réussi. **Ne continuez pas sinon** |

> **Les affichages ressemblent à ceux du TP, sans être identiques.** Les identifiants, les dates et les tailles changeront chez vous. Concentrez-vous sur la **forme** et sur les mots-clés (`Up`, `healthy`, `Exited`…).

### Deux conventions

- Toutes les commandes se tapent dans **PowerShell**, à la **racine du projet** (là où se trouve `docker-compose.yml`), sauf indication contraire.
- Dans les exemples, le dossier du projet s’appelle `libraryhub-lite`. **Docker en déduit le nom des conteneurs, des volumes et du réseau** (étape 10). Si votre dossier a un autre nom, remplacez-le partout.

---

## Phase 1 — Comprendre et vérifier

### Étape 1 — Les mots de Docker

> **En ce moment** (étape 1 sur 19) : nous apprenons le vocabulaire. Aucune commande.

**Objectif.** Savoir dire ce qu’est une image, un conteneur, un volume, un réseau et Compose.

**Pourquoi maintenant ?** Chaque commande suivante manipule un de ces objets. Si vous les connaissez, les messages d’erreur deviennent lisibles.

| Mot | Définition simple | Analogie |
| --- | ----------------- | -------- |
| **Image** | Un modèle figé : le système, l’application, ses dépendances | Le plat surgelé |
| **Conteneur** | Une image qui tourne. On peut l’arrêter, le redémarrer, le supprimer | Le plat réchauffé |
| **Dockerfile** | Le fichier qui décrit **comment fabriquer une image** | La recette |
| **Registre** (*Docker Hub*) | Un magasin d’images prêtes à l’emploi (`nginx`, `postgres`, `node`…) | Le supermarché |
| **Volume** | Un espace de stockage **qui survit** à la suppression du conteneur | Le tupperware qu’on garde |
| **Réseau** | Le câblage entre conteneurs : ils s’appellent par leur **nom** | Un téléphone interne dans un immeuble |
| **Port publié** | Une porte ouverte entre **votre ordinateur** et un conteneur | La porte d’entrée de l’immeuble |
| **Docker Compose** | Un fichier (`docker-compose.yml`) qui décrit **plusieurs** conteneurs, lancés ensemble | Le menu complet, plutôt que plat par plat |

```
Dockerfile ──(docker build)──► Image ──(docker run)──► Conteneur
 (la recette)                (le plat surgelé)        (le plat servi)
```

**Vérifier.** Répondez sans regarder :

1. Quelle est la différence entre une image et un conteneur ?
2. Si je supprime un conteneur, que devient mon image ?
3. À quoi sert un volume ?

### Étape 2 — Vérifier l’installation

> **En ce moment** (étape 2 sur 19) : nous vérifions que Docker fonctionne.

**Objectif.** Obtenir le message « Hello from Docker! ».

**Pourquoi maintenant ?** Presque tous les problèmes du TP viendraient d’un Docker mal démarré. Mieux vaut le vérifier tout de suite.

**À faire**

1. Ouvrez **Docker Desktop** et attendez que l’icône (en bas à gauche) devienne verte, avec le texte *Engine running*.
2. Dans PowerShell :

```powershell
docker --version
docker compose version
docker run --rm hello-world
```

**Comprendre**

| Commande | Ce qu’elle fait |
| -------- | --------------- |
| `docker --version` | Affiche la version de Docker |
| `docker compose version` | Affiche la version de Compose (écrit en **deux mots** : `docker compose`) |
| `docker run --rm hello-world` | Télécharge une toute petite image de test, la lance, puis supprime le conteneur (`--rm`) |

**Lire le résultat**

```
Docker version 27.x.x, build xxxxxxx
Docker Compose version v2.x.x

Hello from Docker!
This message shows that your installation appears to be working correctly.
```

La première fois, vous voyez aussi `Unable to find image 'hello-world:latest' locally` puis `Pulling from library/hello-world` : Docker télécharge l’image depuis le registre.

**Vérifier.** Le message `Hello from Docker!` s’affiche.

> **Si ça échoue** : l’erreur `cannot connect to the Docker daemon` ou `error during connect` signifie presque toujours que **Docker Desktop n’est pas démarré**. Lancez-le, attendez l’icône verte, recommencez.

---

## Phase 2 — Premiers conteneurs, à la main

### Étape 3 — Lancer son premier conteneur

> **En ce moment** (étape 3 sur 19) : nous lançons un serveur web nginx, sans rien installer.

**Objectif.** Démarrer un conteneur, l’ouvrir dans le navigateur, lire ses journaux, l’arrêter, le supprimer.

**Pourquoi maintenant ?** Vous apprenez les 6 commandes de base **sur un exemple simple** avant de les retrouver sur LibraryHub.

**À faire**

```powershell
# 1. Lancer le conteneur
docker run -d --name demo-web -p 8080:80 nginx:alpine

# 2. Voir les conteneurs qui tournent
docker ps

# 3. Ouvrir http://localhost:8080 dans le navigateur, puis lire le journal
docker logs demo-web

# 4. Arrêter, puis revoir la liste (il n'y est plus)
docker stop demo-web
docker ps

# 5. Voir TOUS les conteneurs, même arrêtés
docker ps -a

# 6. Le redémarrer, puis le supprimer pour de bon
docker start demo-web
docker rm -f demo-web
```

**Comprendre**

| Partie | Ce que ça veut dire |
| ------ | ------------------- |
| `docker run` | Crée un conteneur à partir d’une image **et** le démarre |
| `-d` | *Detached* : en arrière-plan (sinon le terminal reste bloqué) |
| `--name demo-web` | Donne un nom lisible au conteneur (sinon Docker en invente un, comme `eager_turing`) |
| `-p 8080:80` | **Publie un port** : `PORT_DE_VOTRE_ORDINATEUR:PORT_DU_CONTENEUR`. Ici, `localhost:8080` mène au port 80 du conteneur |
| `nginx:alpine` | L’image à utiliser, sous la forme `nom:étiquette`. `alpine` = une version très légère |
| `docker ps` | Liste les conteneurs **qui tournent** |
| `docker ps -a` | Liste **tous** les conteneurs (`-a` = *all*) |
| `docker logs` | Affiche ce que le programme a écrit sur sa sortie |
| `docker stop` / `start` | Arrête / relance un conteneur existant |
| `docker rm -f` | Supprime un conteneur (`-f` = même s’il tourne) |

**Lire le résultat**

`docker run` affiche une longue suite de caractères : c’est l’**identifiant** du conteneur. Pas d’erreur = succès.

`docker ps` :

```
CONTAINER ID   IMAGE          COMMAND                  CREATED         STATUS         PORTS                  NAMES
3f2a9c1d7b4e   nginx:alpine   "/docker-entrypoint.…"   5 seconds ago   Up 4 seconds   0.0.0.0:8080->80/tcp   demo-web
```

| Colonne | À lire ainsi |
| ------- | ------------ |
| `STATUS` | `Up 4 seconds` : il tourne. `Exited (0) 3 seconds ago` : arrêté proprement |
| `PORTS` | `0.0.0.0:8080->80/tcp` : le port 8080 de **votre ordinateur** mène au port 80 du conteneur |
| `NAMES` | Le nom que vous avez choisi |

`docker logs demo-web` : après avoir ouvert la page, une ligne comme `"GET / HTTP/1.1" 200` apparaît : le serveur a répondu `200` (succès).

**Vérifier.** La page **« Welcome to nginx! »** s’affiche sur `http://localhost:8080`, et après `docker rm -f demo-web`, la commande `docker ps -a` ne le liste plus.

### Étape 4 — Entrer dans un conteneur, et comprendre qu’il est éphémère

> **En ce moment** (étape 4 sur 19) : nous regardons à l’intérieur d’un conteneur, puis nous prouvons qu’il « oublie » tout.

**Objectif.** Utiliser `docker exec`, et comprendre **pourquoi les volumes existent**.

**Pourquoi maintenant ?** C’est l’idée la plus importante de Docker : **un conteneur supprimé perd ses données**. Les bases de données ont donc besoin d’un volume (étape 12).

**À faire**

```powershell
# 1. Relancer le conteneur
docker run -d --name demo-web -p 8080:80 nginx:alpine

# 2. Entrer dedans (shell interactif)
docker exec -it demo-web sh
```

Le terminal affiche maintenant `/ #` : **vous êtes dans le conteneur**. Tapez :

```sh
ls /usr/share/nginx/html
whoami
exit
```

Puis l’expérience de l’oubli :

```powershell
# 3. Écrire un fichier dans le conteneur, et le relire
docker exec demo-web sh -c "echo bonjour > /tmp/note.txt"
docker exec demo-web cat /tmp/note.txt

# 4. Supprimer le conteneur, en recréer un identique, relire le fichier
docker rm -f demo-web
docker run -d --name demo-web -p 8080:80 nginx:alpine
docker exec demo-web cat /tmp/note.txt

# 5. Nettoyer
docker rm -f demo-web
```

**Comprendre**

| Partie | Ce que ça veut dire |
| ------ | ------------------- |
| `docker exec` | Exécute une commande **dans un conteneur déjà lancé** |
| `-it` | `-i` (interactif) + `-t` (terminal) : pour taper des commandes à la main |
| `sh` | Le programme lancé : un shell. Alpine n’a pas `bash`, mais `sh` |
| `exit` | Sort du conteneur (le conteneur **continue** de tourner) |

**Lire le résultat**

- Étape 3 : `bonjour` s’affiche.
- Étape 4 : l’erreur `cat: can't open '/tmp/note.txt': No such file or directory`. Le **nouveau** conteneur est reparti de l’image, sans votre fichier.

**Vérifier.** Vous obtenez bien l’erreur `No such file or directory`.

> **À retenir.** L’**image** ne change jamais. Ce qu’on écrit dans un **conteneur** disparaît avec lui. Pour garder des données (une base !), on utilise un **volume**.

---

## Phase 3 — Le Dockerfile

### Étape 5 — De quoi une application a-t-elle besoin ? (la recette)

> **En ce moment** (étape 5 sur 19) : nous posons les 8 questions qui permettent de préparer un `Dockerfile` pour **n’importe quelle** application. Aucune commande.

**Objectif.** Répondre à 8 questions pour le `auth-service`.

**Pourquoi maintenant ?** Un `Dockerfile` n’est pas de la magie : c’est la **réponse écrite à 8 questions**. Si vous savez les poser, vous pourrez le refaire pour une application Python, Java ou PHP.

| N° | Question | Réponse pour le `auth-service` | Instruction Docker correspondante |
| -- | -------- | ------------------------------ | --------------------------------- |
| 1 | Quelle technologie fait tourner l’application ? | Node.js 22 | `FROM` |
| 2 | Dans quel dossier travaille-t-on ? | `/app` | `WORKDIR` |
| 3 | Quelles dépendances installer ? | Celles de `package.json` et `package-lock.json` | `COPY` puis `RUN` |
| 4 | Quel code copier ? | Le dossier `src` | `COPY` |
| 5 | Qui exécute le programme ? | Un utilisateur normal, pas l’administrateur | `USER` |
| 6 | Sur quel port écoute-t-elle, et quels réglages reçoit-elle ? | Port donné par `PORT` ; réglages par variables (`DATABASE_URL`…) | `EXPOSE`, `ENV` |
| 7 | Quelle commande la démarre ? | `node src/server.js` | `CMD` |
| 8 | Quelles données doivent survivre, et de quoi dépend-elle ? | Aucune donnée dans le service ; il dépend de sa base | Volumes et Compose (étapes 9 à 12) |

**Vérifier.** Pouvez-vous réciter les 8 questions ? Gardez ce tableau : c’est la **recette** de l’étape 18.

### Étape 6 — Écrire le Dockerfile, ligne par ligne

> **En ce moment** (étape 6 sur 19) : nous écrivons le `Dockerfile` du `auth-service`.

**Objectif.** Écrire un `Dockerfile` qui répond aux questions 1 à 7, en comprenant chaque ligne.

**Pourquoi maintenant ?** Le `Dockerfile` est la **première chose** à écrire pour une nouvelle application : sans lui, pas d’image.

**À faire**

Le projet contient déjà un `Dockerfile`. Pour apprendre, **on le met de côté** et on le réécrit :

```powershell
Rename-Item services\auth-service\Dockerfile Dockerfile.old
code services\auth-service\Dockerfile
```

Dans VS Code, écrivez (ou collez) ceci, **en lisant chaque ligne** :

```dockerfile
# Q1. Point de départ : une petite image Linux (alpine) qui contient déjà Node 22
FROM node:22-alpine

# Q2. Dossier de travail dans l'image : toutes les commandes suivantes s'y exécutent
WORKDIR /app

# Mode "production" (certaines bibliothèques s'optimisent)
ENV NODE_ENV=production

# Q3. On copie D'ABORD seulement la liste des dépendances...
COPY package.json package-lock.json ./

# ...et on les installe. "npm ci" suit exactement package-lock.json ;
# --omit=dev ignore les outils de développement.
RUN npm ci --omit=dev

# Q4. ENSUITE on copie notre code (qui change souvent)
COPY src ./src

# Q5. Le programme tourne avec un utilisateur normal, pas en administrateur
USER node

# Q6. Documente le port utilisé par l'application
EXPOSE 3000

# Q7. Commande lancée au démarrage du conteneur
CMD ["node", "src/server.js"]
```

Puis créez `services/auth-service/.dockerignore` s’il n’existe pas :

```text
# Les dépendances sont réinstallées dans l'image (npm ci), inutile de les envoyer
node_modules
# Fichier de journal inutile
npm-debug.log
# Contient des secrets : ne jamais l'embarquer dans une image
.env
```

**Comprendre : ligne par ligne**

| Ligne | Ce qu’elle fait | Pourquoi |
| ----- | --------------- | -------- |
| `FROM node:22-alpine` | Part d’une image existante : Linux léger + Node 22 | On ne reconstruit jamais un système : on **hérite** de celui d’un autre. `alpine` = petite taille (environ 150 Mo contre plus de 1 Go) |
| `WORKDIR /app` | Crée le dossier `/app` et s’y place | Évite de mélanger l’application avec les fichiers système |
| `ENV NODE_ENV=production` | Définit une variable d’environnement dans l’image | Certaines bibliothèques sont plus rapides en mode production |
| `COPY package.json package-lock.json ./` | Copie **ces deux fichiers** de votre ordinateur vers `/app` | Voir l’encadré « le cache » ci-dessous |
| `RUN npm ci --omit=dev` | Exécute une commande **pendant la construction** de l’image | `npm ci` installe **exactement** les versions du `package-lock.json` (reproductible). `--omit=dev` laisse de côté les outils de développement |
| `COPY src ./src` | Copie le code de l’application | **Seul `src` est copié** : ni `.env` (secrets), ni `db/init.sql` (monté par Compose) |
| `USER node` | Les commandes suivantes et le programme tournent en tant que `node` | Principe de sécurité : un programme compromis n’a pas les droits d’administrateur |
| `EXPOSE 3000` | **Documente** un port | **N’ouvre aucun port.** C’est une simple note. Le vrai port vient de la variable `PORT` |
| `CMD ["node", "src/server.js"]` | Commande lancée au démarrage du **conteneur** | Écrite sous forme de liste (`[...]`) : c’est la forme recommandée |

> **Le cache : pourquoi copier `package.json` avant `src` ?**
> Docker construit l’image **couche par couche** et garde en mémoire chaque couche déjà construite. Si les fichiers d’une ligne n’ont pas changé, Docker **réutilise** la couche au lieu de la refaire.
> Vous modifiez votre code des dizaines de fois par jour, mais vos dépendances rarement. En copiant d’abord `package.json`, l’étape longue (`npm ci`) est réutilisée tant que les dépendances ne changent pas. Seule la ligne `COPY src` est refaite : la reconstruction prend 2 secondes au lieu de 30.

> **`RUN` ou `CMD` ?** `RUN` s’exécute **une fois, à la fabrication de l’image** (installer). `CMD` s’exécute **à chaque démarrage du conteneur** (lancer le programme).

**Vérifier.** Comparez avec l’ancien fichier. Si la commande n’affiche **rien**, vous avez écrit exactement le même :

```powershell
Compare-Object (Get-Content services\auth-service\Dockerfile) (Get-Content services\auth-service\Dockerfile.old)
```

Si elle affiche des différences, les lignes marquées `<=` et `=>` indiquent où. (Seuls les commentaires peuvent différer sans conséquence.) Puis supprimez l’ancien : `Remove-Item services\auth-service\Dockerfile.old`.

### Étape 7 — Construire l’image et lire le résultat

> **En ce moment** (étape 7 sur 19) : nous transformons la recette en image.

**Objectif.** Construire l’image `auth-service:1.0`, lire l’affichage, voir le cache à l’œuvre.

**Pourquoi maintenant ?** Une image n’existe qu’une fois construite. Savoir lire l’affichage vous permet de repérer **quelle ligne** du `Dockerfile` pose problème.

**À faire**

```powershell
# 1. Construire l'image
docker build -t auth-service:1.0 ./services/auth-service

# 2. Voir les images de votre ordinateur
docker images

# 3. Regarder ce que contient l'image (sans lancer l'application)
docker run --rm auth-service:1.0 node --version
docker run --rm auth-service:1.0 ls /app
docker run --rm auth-service:1.0 whoami

# 4. Premier lancement, qui doit ÉCHOUER (il manque la configuration)
docker run --rm auth-service:1.0
echo $LASTEXITCODE
```

**Comprendre**

| Partie | Ce que ça veut dire |
| ------ | ------------------- |
| `docker build` | Fabrique une image à partir d’un `Dockerfile` |
| `-t auth-service:1.0` | *Tag* : le nom et la version qu’on donne à l’image |
| `./services/auth-service` | Le **contexte** : le dossier envoyé à Docker. Les `COPY` y cherchent leurs fichiers, et le `Dockerfile` doit s’y trouver |
| `docker run --rm image commande` | Lance l’image, mais **à la place de `CMD`**, exécute la commande donnée. `--rm` supprime le conteneur ensuite |
| `$LASTEXITCODE` | Le code de sortie du dernier programme : `0` = succès, autre chose = erreur |

**Lire le résultat**

L’affichage de `docker build` ressemble à :

```
[+] Building 28.4s (10/10) FINISHED
 => [1/5] FROM docker.io/library/node:22-alpine
 => [2/5] WORKDIR /app
 => [3/5] COPY package.json package-lock.json ./
 => [4/5] RUN npm ci --omit=dev
 => [5/5] COPY src ./src
 => exporting to image
 => => naming to docker.io/library/auth-service:1.0
```

- Chaque ligne `[n/5]` correspond à une instruction du `Dockerfile` : **vous pouvez suivre où il en est**.
- `FINISHED` sans `ERROR` = succès. En cas d’erreur, la ligne en échec est affichée avec un message : c’est **cette** instruction qu’il faut corriger.
- Les instructions `ENV`, `USER`, `EXPOSE` et `CMD` ne produisent pas de ligne numérotée : elles ne font que décrire l’image.

`docker images` :

```
REPOSITORY     TAG    IMAGE ID       CREATED          SIZE
auth-service   1.0    a1b2c3d4e5f6   30 seconds ago   165MB
```

Les trois petites commandes montrent **le contenu de l’image** :

| Commande | Résultat attendu | Ce que ça prouve |
| -------- | ---------------- | ---------------- |
| `node --version` | `v22.x.x` | La bonne version de Node est dans l’image |
| `ls /app` | `node_modules  package-lock.json  package.json  src` | Il y a le code, mais **pas** de `.env` ni de dossier `db` |
| `whoami` | `node` | Le programme ne tourne pas en administrateur |

Le lancement sans configuration affiche, puis `1` :

```
Démarrage impossible : Variable manquante : DATABASE_URL
1
```

C’est **normal** : le programme refuse de démarrer sans ses réglages. Une application dans Docker reçoit sa configuration **de l’extérieur**, par des **variables d’environnement** (étape 8).

**Expérience : le cache.** Relancez la même construction **trois fois**, en changeant à chaque fois quelque chose :

| Essai | Ce que vous faites avant `docker build` | Ce que vous observez |
| ----- | --------------------------------------- | -------------------- |
| 1 | Rien | Toutes les étapes affichent `CACHED` : quelques secondes |
| 2 | Ajoutez une ligne vide à la fin d’un fichier de `src` | Les étapes 1 à 4 sont `CACHED`, **seule l’étape `COPY src` est refaite** |
| 3 | Ajoutez un espace à la fin d’une ligne de `package.json` | À partir de `COPY package.json…`, tout est refait, y compris `npm ci` : plus long |

Remettez ensuite les fichiers dans leur état d’origine.

**Vérifier.** L’image `auth-service:1.0` apparaît dans `docker images`, `whoami` répond `node`, et vous avez observé `CACHED`.

---

## Phase 4 — Un service et sa base, à la main

### Étape 8 — Lancer un service et sa base de données à la main

> **En ce moment** (étape 8 sur 19) : nous lançons **à la main** ce que Docker Compose fera tout seul. Vous comprenez ainsi ce qu’il automatise.

**Objectif.** Démarrer une base PostgreSQL et le `auth-service`, les faire se parler, et vérifier qu’ils fonctionnent.

**Pourquoi maintenant ?** Compose (étape 9) n’invente rien : il exécute ces mêmes commandes. Si vous les avez tapées une fois, chaque ligne du fichier Compose aura un sens.

**À faire**

```powershell
# 1. Un réseau privé : les conteneurs pourront s'appeler par leur NOM
docker network create demo-net

# 2. Un volume : l'espace où PostgreSQL gardera ses données
docker volume create demo-data

# 3. La base de données
docker run -d --name demo-db --network demo-net -e POSTGRES_USER=library -e POSTGRES_PASSWORD=ChangezMoi123 -e POSTGRES_DB=auth_db -v demo-data:/var/lib/postgresql/data -v "${PWD}/services/auth-service/db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro" postgres:16-alpine

# 4. Attendre quelques secondes, puis lire son journal
docker logs demo-db

# 5. Le service, branché sur la base
docker run -d --name demo-auth --network demo-net -p 3001:3001 -e PORT=3001 -e DATABASE_URL=postgres://library:ChangezMoi123@demo-db:5432/auth_db -e JWT_SECRET=une_phrase_secrete_de_plus_de_32_caracteres_ok -e ADMIN_EMAIL=admin@library.local -e ADMIN_PASSWORD=Admin1234! auth-service:1.0

# 6. Vérifier
docker ps
docker logs demo-auth
curl.exe http://localhost:3001/api/health
docker exec demo-db psql -U library -d auth_db -c "SELECT id, email, role FROM users;"
```

**Comprendre**

| Partie | Ce que ça veut dire |
| ------ | ------------------- |
| `docker network create demo-net` | Crée un réseau. Sur un même réseau, **chaque conteneur est joignable par son nom** (`demo-db`) |
| `docker volume create demo-data` | Crée un volume **nommé** |
| `--network demo-net` | Branche le conteneur sur ce réseau |
| `-e CLE=valeur` | *Environment* : passe une **variable d’environnement** au conteneur. C’est ainsi qu’on configure une application |
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | Réglages **de l’image postgres** : au premier démarrage, elle crée cet utilisateur et cette base |
| `-v demo-data:/var/lib/postgresql/data` | Monte le volume `demo-data` dans le conteneur, **à l’endroit où PostgreSQL écrit ses fichiers**. Ainsi les données survivent à la suppression du conteneur |
| `-v "${PWD}/...init.sql:/docker-entrypoint-initdb.d/init.sql:ro"` | Monte **un fichier de votre ordinateur** (*bind mount*). L’image postgres exécute tout fichier de ce dossier **au premier démarrage**. `:ro` = lecture seule |
| `DATABASE_URL=postgres://library:...@demo-db:5432/auth_db` | L’adresse de la base : `utilisateur:motdepasse@NOM_DU_CONTENEUR:port/base`. Remarquez `demo-db` : c’est **le nom du conteneur**, pas `localhost` |
| `-p 3001:3001` | Publie le port : votre navigateur pourra joindre le service |

> **Pourquoi `demo-db` et pas `localhost` ?** À l’intérieur d’un conteneur, `localhost` désigne **ce conteneur lui-même**. Pour joindre un autre conteneur, on utilise son **nom**.

**Lire le résultat**

- `docker logs demo-db` se termine par `database system is ready to accept connections` : la base est prête. (Si vous ne l’avez pas encore, attendez 5 secondes et recommencez.)
- `docker logs demo-auth` affiche `API sur le port 3001` : le service a démarré **et** a réussi à parler à la base (il a créé le compte bibliothécaire).
- `curl.exe ...` affiche `{"status":"ok"}`.
- La requête SQL affiche le compte créé au démarrage :

```
 id |        email        |   role
----+---------------------+-----------
  1 | admin@library.local | librarian
(1 row)
```

**Expérience : lire une erreur.** Lancez un deuxième service avec un **mauvais mot de passe** :

```powershell
docker run -d --name demo-auth2 --network demo-net -p 3002:3001 -e PORT=3001 -e DATABASE_URL=postgres://library:MAUVAIS@demo-db:5432/auth_db -e JWT_SECRET=une_phrase_secrete_de_plus_de_32_caracteres_ok -e ADMIN_EMAIL=admin@library.local -e ADMIN_PASSWORD=Admin1234! auth-service:1.0
docker ps -a
docker logs demo-auth2
```

`docker ps -a` montre `Exited (1)` : le conteneur s’est arrêté tout de suite. Le journal contient un message avec `password authentication failed` : **le journal dit pourquoi**. Réflexe à retenir : **conteneur arrêté ? `docker logs`.**

**Nettoyer**

```powershell
docker rm -f demo-auth demo-auth2 demo-db
docker network rm demo-net
docker volume rm demo-data
```

**Vérifier.** Le `curl.exe` a répondu `{"status":"ok"}` et la requête SQL a affiché le compte `admin@library.local`.

> **Bilan.** Pour **un seul** service et **une seule** base : 4 commandes longues, avec 14 réglages à ne pas oublier. LibraryHub en compte 7. C’est exactement ce que **Docker Compose** va nous éviter.

---

## Phase 5 — Docker Compose

### Étape 9 — Lire `docker-compose.yml`, ligne par ligne

> **En ce moment** (étape 9 sur 19) : nous lisons le fichier qui remplace toutes les commandes de l’étape 8.

**Objectif.** Savoir expliquer chaque ligne d’un fichier Compose, et la rattacher à la commande `docker run` qu’elle remplace.

**Pourquoi maintenant ?** Vous venez de taper les commandes à la main : vous allez **reconnaître** chaque réglage. C’est la meilleure façon de comprendre Compose, et de pouvoir en écrire un pour un autre projet.

**La correspondance à connaître**

| À la main (`docker run` / `docker build`) | Dans Compose |
| ----------------------------------------- | ------------ |
| `docker build -t ... ./services/auth-service` | `build: ./services/auth-service` |
| L’image (`postgres:16-alpine`) | `image: postgres:16-alpine` |
| `--name demo-db` | Le **nom du service** (`auth-db`) |
| `-e CLE=valeur` | `environment:` |
| `-v volume:/chemin` | `volumes:` |
| `-p 3000:80` | `ports:` |
| `--network demo-net` | **Automatique** : Compose crée un réseau commun |
| (rien) | `healthcheck:` et `depends_on:` : l’ordre de démarrage et la santé |

**À faire.** Ouvrez `docker-compose.yml` dans VS Code et lisez les blocs ci-dessous **avec le fichier sous les yeux**.

#### Le squelette

```yaml
services:        # la liste des conteneurs
  auth-db: ...
  auth-service: ...
  gateway: ...

volumes:         # la liste des volumes nommés
  auth_data:
```

> **YAML : une règle à respecter.** L’indentation se fait avec **des espaces** (jamais de tabulations), et **2 espaces par niveau**. Un décalage change le sens du fichier, ou le rend invalide.

#### Un bloc base de données : `auth-db`

```yaml
  auth-db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: auth_db
    volumes:
      - auth_data:/var/lib/postgresql/data
      - ./services/auth-service/db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U $${POSTGRES_USER} -d auth_db"]
      interval: 5s
      timeout: 5s
      retries: 10
```

| Ligne | Ce qu’elle veut dire |
| ----- | -------------------- |
| `auth-db:` | **Le nom du service.** C’est aussi le **nom réseau** : les autres conteneurs l’appellent `auth-db` |
| `image: postgres:16-alpine` | Utilise l’image officielle de PostgreSQL (téléchargée depuis le registre). **Pas de `build`** : on ne fabrique rien |
| `environment:` | Les variables d’environnement du conteneur (les `-e` de l’étape 8) |
| `POSTGRES_USER: ${POSTGRES_USER}` | `${...}` = « prends la valeur dans le fichier **`.env`** ». Le mot de passe n’est donc écrit **nulle part** dans `docker-compose.yml` |
| `POSTGRES_DB: auth_db` | Nom de la base créée au premier démarrage. **Une base par service** : `auth_db`, `book_db`, `loan_db` |
| `volumes:` | Les « disques » branchés dans le conteneur |
| `- auth_data:/var/lib/postgresql/data` | **Volume nommé** `auth_data`, monté là où PostgreSQL range ses fichiers : les données survivent aux suppressions de conteneur |
| `- ./services/.../init.sql:/docker-entrypoint-initdb.d/init.sql:ro` | **Fichier de votre ordinateur** monté dans le conteneur. PostgreSQL l’exécute **au tout premier démarrage** pour créer les tables. `:ro` = lecture seule |
| `healthcheck:` | Une commande que Docker rejoue régulièrement pour savoir si le conteneur est **vraiment prêt** |
| `test: [... pg_isready ...]` | `pg_isready` répond « oui » quand PostgreSQL accepte les connexions. Le `$$` (deux dollars) transmet un **vrai** `$` : sans cela, Compose chercherait lui-même la variable |
| `interval: 5s` | On teste toutes les 5 secondes |
| `timeout: 5s` | Au bout de 5 secondes sans réponse, ce test est un échec |
| `retries: 10` | Après 10 échecs de suite, le conteneur est déclaré `unhealthy` |

> **Démarré n’est pas prêt.** Un conteneur peut être `Up` alors que PostgreSQL n’a pas fini de s’initialiser. Le **healthcheck** permet d’attendre qu’il soit réellement prêt.

#### Un bloc service : `auth-service`

```yaml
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
```

| Ligne | Ce qu’elle veut dire |
| ----- | -------------------- |
| `build: ./services/auth-service` | **Fabrique l’image** avec le `Dockerfile` de ce dossier (le `docker build` de l’étape 7) |
| `PORT: 3001` | Le port sur lequel l’application écoute **dans** le conteneur |
| `DATABASE_URL: postgres://...@auth-db:5432/auth_db` | L’adresse de la base. Le serveur s’appelle **`auth-db`** : le nom du service, pas `localhost` |
| `JWT_SECRET: ${JWT_SECRET}` | Un secret pris dans `.env` |
| `CORS_ORIGIN` | L’adresse du frontend autorisée à appeler l’API |
| `depends_on: auth-db: condition: service_healthy` | « **Ne démarre pas avant que `auth-db` soit `healthy`.** » Sans cela, le service essaierait de se connecter à une base pas prête et planterait |
| `healthcheck` | Docker appelle `/api/health` du service : s’il répond, le service est `healthy` |

> **Pas de `ports:` ici.** Le service n’est donc **pas joignable depuis votre ordinateur** : seuls les autres conteneurs du réseau le joignent. C’est voulu : un seul point d’entrée, la passerelle.

#### Le bloc passerelle : `gateway`

```yaml
  gateway:
    image: nginx:alpine
    ports:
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
```

| Ligne | Ce qu’elle veut dire |
| ----- | -------------------- |
| `image: nginx:alpine` | Image officielle de nginx, **sans modification** |
| `ports: - "3000:80"` | **Le seul port publié** : `http://localhost:3000` mène au port 80 de nginx. Les guillemets évitent une mauvaise lecture du YAML |
| `volumes: - ./gateway/nginx.conf:...:ro` | Remplace la configuration de nginx par la nôtre, **sans reconstruire d’image** |
| `depends_on: ...` | La passerelle démarre **en dernier**, quand les trois services sont prêts |

#### Les autres blocs

`book-db` et `loan-db` sont **la copie** de `auth-db` (autre nom, autre base, autre volume, autre `init.sql`). `book-service` et `loan-service` sont des copies de `auth-service`, avec deux différences : pas de variables `ADMIN_*`, et `loan-service` possède `BOOK_SERVICE_URL: http://book-service:3002` (l’adresse du service des livres) et dépend **aussi** de `book-service`.

#### Le réseau : on ne l’écrit pas

Il n’y a **aucun** bloc `networks:` : Compose crée **automatiquement** un réseau pour le projet et y branche tous les conteneurs. C’est pour cela que `auth-db`, `book-service`… fonctionnent comme des noms d’ordinateurs.

**Exercice de lecture** (à compléter, puis à justifier en une phrase) :

| Question | Votre réponse |
| -------- | ------------- |
| Quel service est le **seul** à publier un port ? | |
| Comment `loan-service` trouve-t-il `book-service` ? | |
| Quelle ligne garantit que la base est prête avant le service ? | |
| Où le mot de passe de la base est-il écrit ? | |
| Quel fichier crée les tables de `loan_db` ? | |
| Combien y a-t-il de volumes nommés ? | |

**Vérifier.** Cette commande ne doit afficher **aucune erreur** (elle vérifie la syntaxe et les variables, sans rien démarrer) :

```powershell
docker compose config --quiet
```

### Étape 10 — Tout lancer avec Compose

> **En ce moment** (étape 10 sur 19) : nous démarrons les 7 conteneurs avec **une seule commande**.

**Objectif.** Créer `.env`, lancer le projet, lire l’état de chaque conteneur.

**Pourquoi maintenant ?** C’est le moment de récolter le bénéfice : 4 commandes longues par service à l’étape 8, **une** commande ici.

**À faire**

1. Créez le fichier `.env` à partir du modèle, puis ouvrez-le :

```powershell
Copy-Item .env.example .env
code .env
```

2. Remplissez-le (sans espaces, sans guillemets, sans caractères `@ : / # ? %` dans les mots de passe) :

```text
POSTGRES_USER=library
POSTGRES_PASSWORD=ChangezMoi123
JWT_SECRET=une_phrase_secrete_de_plus_de_32_caracteres_ok
ADMIN_EMAIL=admin@library.local
ADMIN_PASSWORD=Admin1234!
```

3. Lancez :

```powershell
docker compose config --quiet
docker compose up --build -d --wait
docker compose ps
```

**Comprendre**

| Commande / option | Ce que ça veut dire |
| ----------------- | ------------------- |
| `docker compose up` | Crée **et** démarre tout ce que décrit le fichier |
| `--build` | Reconstruit les images (`build:`) avant de démarrer |
| `-d` | En arrière-plan |
| `--wait` | **Attend** que tous les conteneurs ayant un `healthcheck` soient `healthy`, avant de rendre la main |
| `docker compose ps` | Liste **les conteneurs de ce projet** (alors que `docker ps` liste tous ceux de l’ordinateur) |

> **Le nom du projet.** Compose prend **le nom du dossier** comme nom de projet (ici `libraryhub-lite`). Les conteneurs s’appellent `<projet>-<service>-<numéro>` (`libraryhub-lite-auth-db-1`), les volumes `<projet>_<volume>` (`libraryhub-lite_auth_data`) et le réseau `<projet>_default`. Deux projets dans deux dossiers ne se mélangent donc pas.

> **Ne montrez jamais le résultat de `docker compose config` sur une capture**, ni votre `.env` : ils affichent vos mots de passe. Et `.env` ne doit **jamais** être envoyé sur GitHub (il est dans `.gitignore`).

**Lire le résultat**

La **première fois**, comptez plusieurs minutes : Docker télécharge `postgres`, `node` et `nginx`, puis installe les dépendances (`npm ci`) trois fois. Les fois suivantes, tout est en cache et prend quelques secondes.

`docker compose up` se termine par une liste de ce type :

```
 ✔ Network libraryhub-lite_default        Created
 ✔ Volume "libraryhub-lite_auth_data"     Created
 ✔ Container libraryhub-lite-auth-db-1    Healthy
 ✔ Container libraryhub-lite-book-db-1    Healthy
 ✔ Container libraryhub-lite-loan-db-1    Healthy
 ✔ Container libraryhub-lite-auth-service-1  Healthy
 ✔ Container libraryhub-lite-book-service-1  Healthy
 ✔ Container libraryhub-lite-loan-service-1  Healthy
 ✔ Container libraryhub-lite-gateway-1    Started
```

`docker compose ps` :

```
NAME                          SERVICE        STATUS                    PORTS
libraryhub-lite-auth-db-1     auth-db        Up 40 seconds (healthy)   5432/tcp
libraryhub-lite-auth-service-1 auth-service  Up 25 seconds (healthy)
libraryhub-lite-book-db-1     book-db        Up 40 seconds (healthy)   5432/tcp
libraryhub-lite-book-service-1 book-service  Up 25 seconds (healthy)
libraryhub-lite-loan-db-1     loan-db        Up 40 seconds (healthy)   5432/tcp
libraryhub-lite-loan-service-1 loan-service  Up 15 seconds (healthy)
libraryhub-lite-gateway-1     gateway        Up 10 seconds             0.0.0.0:3000->80/tcp
```

**Comment lire la colonne `STATUS` :**

| Ce que vous voyez | Signification | Que faire ? |
| ----------------- | ------------- | ----------- |
| `Up 40 seconds (healthy)` | Il tourne **et** le test de santé réussit | Rien : tout va bien |
| `Up 5 seconds (health: starting)` | Il tourne, le test n’a pas encore réussi | Attendre quelques secondes |
| `Up 2 minutes (unhealthy)` | Il tourne, mais le test de santé échoue | `docker compose logs <service>` |
| `Exited (1) 3 seconds ago` | Il s’est arrêté sur une **erreur** | `docker compose logs <service>` |
| `Exited (0)` | Il s’est arrêté **normalement** | Normal si vous l’avez arrêté |
| `Restarting` | Il plante en boucle | `docker compose logs <service>` |

Dans la colonne `PORTS`, seule la passerelle affiche `0.0.0.0:3000->80/tcp` : c’est la **seule** porte ouverte. Les bases affichent `5432/tcp` (port connu **à l’intérieur** du réseau, non publié).

**Vérifier.** Sept conteneurs, tous `Up`, et `(healthy)` sauf la passerelle (qui n’a pas de healthcheck).

### Étape 11 — Vérifier que tout fonctionne

> **En ce moment** (étape 11 sur 19) : nous testons l’application de **quatre façons**, de l’extérieur vers l’intérieur.

**Objectif.** Prouver que l’application répond, et savoir lire une réponse HTTP.

**Pourquoi maintenant ?** « Les conteneurs sont `Up` » ne prouve pas que l’application **marche**. Il faut l’appeler.

**À faire**

```powershell
# 1. La passerelle répond-elle ?
curl.exe http://localhost:3000/api/health

# 2. Le catalogue (vide au début) : réponse + en-têtes HTTP
curl.exe -i http://localhost:3000/api/books

# 3. Chaque service est-il en bonne santé, VU DE L'INTÉRIEUR ?
foreach ($s in "auth-service:3001","book-service:3002","loan-service:3003") {
  $nom, $port = $s.Split(":")
  docker compose exec $nom node -e "fetch('http://localhost:$port/api/health').then(r => r.text()).then(console.log)"
}

# 4. Les services ne sont PAS joignables directement depuis votre ordinateur
curl.exe -m 3 http://localhost:3002/api/health

# 5. La route interne n'est pas exposée par la passerelle
curl.exe -i -X PATCH http://localhost:3000/internal/books/1/stock
```

Puis dans Postman : lancez la collection **LibraryHub Lite** (`baseUrl` = `http://localhost:3000/api`) avec **Run**.

**Lire le résultat**

| Commande | Résultat attendu | Ce que ça prouve |
| -------- | ---------------- | ---------------- |
| 1 | `{"status":"ok"}` | La passerelle nginx répond |
| 2 | `HTTP/1.1 200 OK`, puis `[]` | Passerelle → `book-service` → `book_db` : toute la chaîne fonctionne |
| 3 | `{"status":"ok"}` trois fois | Chaque service est vivant |
| 4 | `curl: (7) Failed to connect...` | **C’est le résultat voulu** : le service n’est joignable que depuis le réseau Docker |
| 5 | `HTTP/1.1 404 Not Found` et `Route introuvable` | La passerelle ne laisse pas passer les routes internes |
| Postman | Tous les tests verts | L’application fonctionne comme le monolithe |

**Lire une réponse HTTP (commande 2) :**

```
HTTP/1.1 200 OK                      <- le code : 200 = succès
Content-Type: application/json       <- le format de la réponse
...
[]                                   <- le contenu : la liste des livres (vide)
```

| Code | Sens | Exemple ici |
| ---- | ---- | ----------- |
| `200` / `201` | Succès / créé | Lecture du catalogue / création d’un livre |
| `401` | Non identifié | Jeton manquant |
| `403` | Interdit | Un adhérent veut ajouter un livre |
| `404` | Introuvable | Route ou livre inexistant |
| `409` | Conflit | Plus d’exemplaire, ou déjà emprunté |
| `503` | Service indisponible | Le `book-service` est arrêté |

**Vérifier.** Les 5 commandes donnent le résultat attendu et la collection Postman est entièrement verte.

---

## Phase 6 — Inspecter ce qui tourne

### Étape 12 — Les volumes : où sont les données ?

> **En ce moment** (étape 12 sur 19) : nous regardons les volumes et prouvons qu’ils protègent les données.

**Objectif.** Lister et inspecter les volumes, puis comprendre la différence entre `docker compose down` et `docker compose down -v`.

**Pourquoi maintenant ?** C’est l’erreur n°1 des débutants : **perdre ses données** en supprimant un volume sans le savoir.

**À faire : afficher les volumes**

```powershell
# 1. Tous les volumes de l'ordinateur (ou seulement ceux du projet)
docker volume ls
docker volume ls --filter name=libraryhub

# 2. Les détails d'un volume (remplacez par un nom de VOTRE liste)
docker volume inspect libraryhub-lite_book_data

# 3. Ce qu'il y a DANS le volume, vu depuis le conteneur
docker compose exec book-db ls /var/lib/postgresql/data

# 4. L'espace disque utilisé par Docker
docker system df
```

**Lire le résultat**

`docker volume ls` :

```
DRIVER    VOLUME NAME
local     libraryhub-lite_auth_data
local     libraryhub-lite_book_data
local     libraryhub-lite_loan_data
```

`docker volume inspect` :

```json
[
  {
    "CreatedAt": "2026-12-21T09:12:41Z",
    "Driver": "local",
    "Labels": { "com.docker.compose.project": "libraryhub-lite", "com.docker.compose.volume": "book_data" },
    "Mountpoint": "/var/lib/docker/volumes/libraryhub-lite_book_data/_data",
    "Name": "libraryhub-lite_book_data"
  }
]
```

| Champ | Ce qu’il dit |
| ----- | ------------ |
| `Name` | Le nom du volume : `<projet>_<nom dans le fichier>` |
| `Labels` | Compose y note à quel projet il appartient |
| `Mountpoint` | Où il se trouve **dans la machine virtuelle de Docker** (pas dans un dossier Windows que l’on peut ouvrir) |

La commande 3 affiche les fichiers internes de PostgreSQL (`base`, `global`, `pg_wal`, `PG_VERSION`…) : **ce sont vos données**, stockées dans le volume.

`docker system df` donne un tableau `TYPE / TOTAL / ACTIVE / SIZE / RECLAIMABLE` : la place prise par les images, les conteneurs et les volumes.

**À savoir : deux sortes de montages**

| | Volume nommé | Bind mount |
| --- | ------------ | ---------- |
| Exemple dans le projet | `auth_data:/var/lib/postgresql/data` | `./gateway/nginx.conf:/etc/nginx/conf.d/default.conf:ro` |
| Où sont les données ? | Gérées par Docker | Un fichier **de votre ordinateur** |
| À quoi ça sert ? | Données qui doivent **survivre** (bases) | Fournir un fichier de configuration ou du code |
| Se reconnaît à | Un **nom** avant les `:` | Un **chemin** (`./...`) avant les `:` |

**À faire : l’expérience qui prouve les volumes**

1. Lancez la collection Postman (elle crée des livres et des emprunts), puis comptez les livres :

```powershell
docker compose exec book-db psql -U library -d book_db -c "SELECT id, title, available_copies FROM books;"
```

2. **Arrêtez et supprimez les conteneurs, sans toucher aux volumes** :

```powershell
docker compose down
docker volume ls --filter name=libraryhub
docker compose up -d --wait
docker compose exec book-db psql -U library -d book_db -c "SELECT id, title, available_copies FROM books;"
```

3. **Supprimez aussi les volumes** :

```powershell
docker compose down -v
docker volume ls --filter name=libraryhub
docker compose up -d --wait
docker compose exec book-db psql -U library -d book_db -c "SELECT id, title, available_copies FROM books;"
```

**Lire le résultat**

| Étape | Les volumes (`docker volume ls`) | Les livres |
| ----- | -------------------------------- | ---------- |
| Après `down` | **Toujours là** | Identiques à avant (`up` les retrouve) |
| Après `down -v` | **Disparus** | `(0 rows)` : tout est perdu |

| Commande | Supprime les conteneurs | Supprime le réseau | Supprime les volumes (**les données**) |
| -------- | ----------------------- | ------------------ | -------------------------------------- |
| `docker compose stop` | Non (il les arrête seulement) | Non | Non |
| `docker compose down` | **Oui** | **Oui** | Non |
| `docker compose down -v` | **Oui** | **Oui** | **Oui** |

> **`-v` efface les données.** À n’utiliser que pour repartir de zéro.

> **Pourquoi `init.sql` ne se rejoue pas ?** PostgreSQL ne lit `docker-entrypoint-initdb.d` que **si le dossier de données est vide**. Si vous modifiez `init.sql` alors que le volume existe déjà, **rien ne se passe**. Pour rejouer l’initialisation : `docker compose down -v`, puis `docker compose up -d --wait`.

**Vérifier.** Vous avez vu les livres **survivre** à `down` et **disparaître** avec `down -v`.

### Étape 13 — Les bases de données : voir les tables et les lignes

> **En ce moment** (étape 13 sur 19) : nous entrons dans les trois bases pour lire leur contenu.

**Objectif.** Utiliser `psql` dans un conteneur, lister les tables, lire des lignes, et prouver que chaque service a **sa propre** base.

**Pourquoi maintenant ?** Quand un test échoue, la question est souvent : « Qu’y a-t-il vraiment **dans la base** ? » Autant savoir y répondre.

**À faire**

```powershell
# Relancez la collection Postman pour avoir des données, puis :

# 1. Se connecter à la base auth_db (session interactive)
docker compose exec auth-db psql -U library -d auth_db
```

Le terminal affiche `auth_db=#` : vous êtes dans PostgreSQL. Tapez :

```sql
\l
\dt
\d users
SELECT id, email, role FROM users;
\q
```

Puis, sans session interactive (`-c` exécute une seule commande) :

```powershell
# 2. Les livres
docker compose exec book-db psql -U library -d book_db -c "SELECT id, title, total_copies, available_copies FROM books;"

# 3. Les emprunts
docker compose exec loan-db psql -U library -d loan_db -c "SELECT id, book_id, book_title, user_id, status FROM loans;"

# 4. Les tables de chaque base
docker compose exec auth-db psql -U library -d auth_db -c "\dt"
docker compose exec book-db psql -U library -d book_db -c "\dt"
docker compose exec loan-db psql -U library -d loan_db -c "\dt"

# 5. Une table qui n'existe PAS dans cette base
docker compose exec loan-db psql -U library -d loan_db -c "SELECT * FROM books;"

# 6. La structure d'une table, avec ses contraintes et ses index
docker compose exec loan-db psql -U library -d loan_db -c "\d loans"
```

**Comprendre**

| Partie | Ce que ça veut dire |
| ------ | ------------------- |
| `docker compose exec auth-db ...` | Exécute une commande **dans** le conteneur de ce service |
| `psql -U library -d auth_db` | Le client PostgreSQL : `-U` = utilisateur, `-d` = base |
| `-c "..."` | Exécute **une** commande SQL puis sort |
| `\l`, `\dt`, `\d table`, `\q` | Commandes **de psql** (pas du SQL) : lister les bases, lister les tables, décrire une table, quitter |

> **Remplacez `library`** par la valeur de `POSTGRES_USER` de votre `.env` si vous l’avez changée.

**Lire le résultat**

`\dt` pour chaque base :

| Base | Tables | Ce que ça prouve |
| ---- | ------ | ---------------- |
| `auth_db` | `users` | Seulement les comptes |
| `book_db` | `books` | Seulement les livres |
| `loan_db` | `loans` | Seulement les emprunts |

La commande 5 se termine par une erreur :

```
ERROR:  relation "books" does not exist
```

**C’est le résultat attendu** : la base des emprunts ne contient pas de table `books`. C’est exactement ce que signifie « une base par service ».

`\d loans` montre les colonnes, puis à la fin les **index** : repérez `"one_active_loan" UNIQUE, btree (user_id, book_id) WHERE status::text = 'en_cours'::text`. C’est la protection de la règle R2 (un seul emprunt en cours par adhérent et par livre), **écrite dans la base**.

**Bonus : sauvegarder une base**

```powershell
docker compose exec book-db pg_dump -U library -f /tmp/book_backup.sql book_db
docker compose cp book-db:/tmp/book_backup.sql ./book_backup.sql
Get-Content .\book_backup.sql -TotalCount 15
```

La première commande crée une sauvegarde **dans** le conteneur, la deuxième la copie sur votre ordinateur. Le fichier contient les commandes SQL qui recréent la base. (N’envoyez pas ce fichier sur GitHub.)

**Vérifier.** Vous avez lu les lignes des trois bases, vu `ERROR: relation "books" does not exist` dans `loan_db`, et repéré l’index `one_active_loan`.

---

### Étape 14 — Le réseau : comment les conteneurs se parlent

> **En ce moment** (étape 14 sur 19) : nous regardons le réseau que Compose a créé pour nous.

**Objectif.** Comprendre pourquoi `book-service` est joignable par son **nom**, et pourquoi `localhost` ne fonctionne pas entre conteneurs.

**Pourquoi maintenant ?** « Connection refused » et « host not found » sont les deux erreurs les plus fréquentes entre conteneurs. Elles se comprennent en 5 minutes quand on a vu le réseau.

**À faire**

```powershell
# 1. Les réseaux de l'ordinateur
docker network ls

# 2. Le détail du réseau de notre projet (repérez la section "Containers")
docker network inspect libraryhub-lite_default

# 3. Depuis loan-service, joindre book-service PAR SON NOM
docker compose exec loan-service node -e "fetch('http://book-service:3002/api/health').then(r => r.text()).then(console.log)"

# 4. Que devient l'adresse du nom ?
docker compose exec loan-service nslookup book-service

# 5. Depuis loan-service, essayer localhost (ça doit ÉCHOUER)
docker compose exec loan-service node -e "fetch('http://localhost:3002/api/health').then(r => r.text()).then(console.log).catch(e => console.log('ECHEC :', e.cause.code))"
```

**Lire le résultat**

`docker network ls` :

```
NETWORK ID     NAME                      DRIVER    SCOPE
a1b2c3d4e5f6   libraryhub-lite_default   bridge    local
```

`docker network inspect` : dans la section `"Containers"`, vous retrouvez **les 7 conteneurs**, chacun avec une adresse `IPv4Address` (par exemple `172.18.0.4/16`). Ils sont tous sur **le même réseau**.

| Commande | Résultat attendu | Ce que ça veut dire |
| -------- | ---------------- | ------------------- |
| 3 | `{"status":"ok"}` | Le nom `book-service` est **traduit en adresse IP** par Docker : c’est un petit annuaire (DNS) intégré |
| 4 | `Name: book-service` et `Address: 172.18.0.x` | L’adresse IP derrière le nom |
| 5 | `ECHEC : ECONNREFUSED` | Dans `loan-service`, `localhost` désigne **`loan-service` lui-même**, où rien n’écoute sur le port 3002 |

```
Votre ordinateur                      Réseau Docker : libraryhub-lite_default
   │                                  ┌────────────────────────────────────────────┐
   │  localhost:3000                  │  gateway ──► auth-service ──► auth-db      │
   └──────────────────────────────────┼─►         ──► book-service ──► book-db     │
        (seul port publié)            │            ──► loan-service ──► loan-db    │
                                      │                    └──► book-service       │
                                      └────────────────────────────────────────────┘
```

> **Deux règles à retenir.**
> 1. **Entre conteneurs** : on utilise le **nom du service** (`auth-db`, `book-service`), jamais `localhost`.
> 2. **De votre ordinateur vers un conteneur** : on passe par un **port publié** (`ports:`). Sans `ports:`, le conteneur est injoignable de l’extérieur.

**Vérifier.** La commande 3 réussit et la commande 5 affiche `ECHEC : ECONNREFUSED`.

### Étape 15 — Les journaux et l’inspection : comprendre une panne

> **En ce moment** (étape 15 sur 19) : nous apprenons à **diagnostiquer**.

**Objectif.** Lire les journaux, inspecter l’état d’un conteneur, et suivre une méthode de dépannage.

**Pourquoi maintenant ?** Dans la vie réelle, vous passerez plus de temps à **comprendre pourquoi ça ne marche pas** qu’à lancer des commandes. Cette étape est votre boîte à outils.

**À faire**

```powershell
# --- Les journaux ---
docker compose logs                                 # tous les services mélangés
docker compose logs auth-service                    # un seul service
docker compose logs --tail 20 loan-service          # les 20 dernières lignes
docker compose logs -t gateway                      # avec l'heure de chaque ligne
docker compose logs --since 5m book-service         # les 5 dernières minutes
docker compose logs -f loan-service                 # en direct (Ctrl + C pour quitter)

# --- L'état d'un conteneur ---
docker inspect libraryhub-lite-auth-service-1 --format "{{.State.Status}} (code {{.State.ExitCode}})"
docker inspect libraryhub-lite-auth-service-1 --format "{{json .State.Health}}"

# --- À l'intérieur ---
docker compose exec auth-service env | Select-String "PORT|NODE_ENV"
docker compose exec auth-service ls /app
docker compose exec auth-service whoami
docker compose top

# --- Les ressources consommées ---
docker stats --no-stream
```

**Lire le résultat**

**Les journaux** : chaque ligne commence par le nom du service, puis `|`, puis le message :

```
auth-service-1  | API sur le port 3001
book-service-1  | book-service sur le port 3002
loan-service-1  | loan-service sur le port 3003
```

| Option | Ce qu’elle fait |
| ------ | --------------- |
| `--tail 20` | Seulement les 20 dernières lignes (évite d’être noyé) |
| `-f` | *Follow* : affiche les nouvelles lignes en direct. **Ctrl + C** quitte sans arrêter le conteneur |
| `-t` | Ajoute l’heure |
| `--since 5m` | Seulement les 5 dernières minutes |

> **Astuce.** Faites `docker compose logs -f loan-service` dans un terminal, puis lancez une requête Postman dans un autre : vous **voyez** le service travailler.

**`docker inspect --format "{{json .State.Health}}"`** affiche l’historique du test de santé :

```json
{"Status":"healthy","FailingStreak":0,"Log":[{"ExitCode":0,"Output":"..."}]}
```

| Champ | Sens |
| ----- | ---- |
| `Status` | `starting`, `healthy` ou `unhealthy` |
| `FailingStreak` | Nombre d’échecs **consécutifs** du test (0 = tout va bien) |
| `Log` | Les derniers tests réalisés, avec leur code de sortie |

**`docker compose exec auth-service whoami`** répond `node` ; `ls /app` ne montre **pas** de `.env` ni de `db` : ils ne sont pas dans l’image (voir étape 6).

> **Attention.** `docker compose exec ... env` affiche **tous** les secrets (`JWT_SECRET`, `DATABASE_URL` avec le mot de passe). Ne partagez jamais cet affichage.

**`docker stats --no-stream`** donne un tableau :

```
NAME                           CPU %   MEM USAGE / LIMIT    MEM %   NET I/O
libraryhub-lite-auth-service-1  0.02%   38MiB / 7.6GiB      0.49%   1.2kB / 800B
```

Repérez un conteneur qui consomme beaucoup de mémoire ou de processeur.

**Les codes de sortie** (`Exited (N)`) :

| Code | Signification |
| ---- | ------------- |
| `0` | Arrêt normal |
| `1` | Le programme a rencontré une **erreur** : lisez ses journaux |
| `125` | Docker n’a pas pu lancer le conteneur (mauvaise option) |
| `126` / `127` | Commande non exécutable / introuvable (souvent une faute dans `CMD`) |
| `137` | Conteneur **tué** (manque de mémoire, ou `docker kill`) |
| `143` | Arrêt demandé proprement (`docker stop`) |

#### La méthode en 5 questions

Un service ne marche pas ? Posez-vous **dans cet ordre** :

| N° | Question | Commande |
| -- | -------- | -------- |
| 1 | Dans quel **état** est-il ? | `docker compose ps -a` |
| 2 | Que **dit son journal** ? (et celui du service dont il dépend) | `docker compose logs --tail 50 <service>` |
| 3 | A-t-il les bonnes **variables** ? | `docker compose exec <service> env` |
| 4 | Peut-il **joindre** ce dont il dépend ? | `docker compose exec <service> node -e "fetch('http://<autre>:<port>/api/health')..."` |
| 5 | Les **données** sont-elles correctes ? | `docker compose exec <base> psql -U library -d <base> -c "..."` |

**Vérifier.** Vous avez lu les journaux d’un service **en direct** pendant qu’une requête Postman l’appelait, et vous savez dire ce que signifie `Exited (1)`.

---

## Phase 7 — Arrêter, redémarrer, reconstruire, casser

### Étape 16 — Arrêter, redémarrer, reconstruire

> **En ce moment** (étape 16 sur 19) : nous apprenons le cycle de vie d’un projet.

**Objectif.** Savoir quelle commande utiliser selon ce que vous venez de modifier.

**Pourquoi maintenant ?** Vous allez modifier du code, un fichier de configuration, un secret. Chaque cas demande une commande différente. Se tromper = croire que votre modification n’est pas prise en compte.

| Je veux… | Commande |
| -------- | -------- |
| Voir l’état | `docker compose ps` |
| **Arrêter** sans rien supprimer | `docker compose stop` (ou `docker compose stop book-service`) |
| **Relancer** ce qui est arrêté | `docker compose start` |
| **Redémarrer** un service | `docker compose restart auth-service` |
| Tout **supprimer** (conteneurs, réseau), **garder** les données | `docker compose down` |
| Repartir **de zéro**, données comprises | `docker compose down -v` |
| J’ai **modifié le code** d’un service | `docker compose up -d --build auth-service` |
| J’ai modifié **`docker-compose.yml`** ou **`.env`** | `docker compose up -d` (Compose recrée les conteneurs dont la configuration a changé) |
| J’ai modifié **`nginx.conf`** (monté, non copié dans une image) | `docker compose restart gateway` |
| Tout reconstruire **sans cache** | `docker compose build --no-cache` |
| Supprimer les images inutilisées | `docker image prune` |

> **Dangereux.** `docker system prune -a --volumes` supprime **tout** ce qui n’est pas utilisé, **données comprises**. Ne l’utilisez pas tant que vous n’êtes pas sûr de ce que vous faites.

**À faire : modifier le code et le voir prendre effet**

1. Dans `services/auth-service/src/server.js`, changez le texte du message `API sur le port` en `API auth sur le port` (un mot de plus).
2. Reconstruisez **uniquement ce service** :

```powershell
docker compose up -d --build auth-service
docker compose logs --tail 5 auth-service
docker compose ps
```

3. Remettez le texte d’origine, puis refaites la commande.

**Lire le résultat**

- Pendant la construction, les premières étapes affichent `CACHED` : **seule** l’étape `COPY src` est refaite (étape 7).
- Seul `auth-service` est recréé (`Recreated`) ; les autres affichent `Running`.
- Le journal affiche le **nouveau** texte.

> **Piège classique.** Vous modifiez le code, relancez `docker compose up -d` **sans `--build`**, et rien ne change : Docker réutilise l’**ancienne image**. Un changement de code se prend en compte **à la reconstruction** de l’image.

**Vérifier.** Le journal affiche votre nouveau message, et seul `auth-service` a été recréé.

### Étape 17 — Provoquer des pannes

> **En ce moment** (étape 17 sur 19) : nous cassons volontairement l’application pour observer et **lire** les symptômes.

**Objectif.** Associer chaque panne à ce qu’on voit dans `docker compose ps`, dans les journaux et dans les réponses de l’API.

**Pourquoi maintenant ?** Vous savez lancer, vérifier et inspecter : il reste à **reconnaître** les pannes. Un service qui tombe n’a pas le même effet qu’une base qui tombe, ni qu’un mauvais secret.

**À faire.** Pour chaque expérience : provoquez, observez, notez, **puis remettez en état**.

#### Expérience 1 — Le `book-service` s’arrête

```powershell
docker compose stop book-service
docker compose ps -a
curl.exe -i http://localhost:3000/api/books
docker compose logs --tail 5 gateway
```

Dans Postman, essayez : la connexion (`POST /auth/login`), la liste de vos emprunts (`GET /loans`) et un nouvel emprunt (`POST /loans`).

Puis remettez en état :

```powershell
docker compose start book-service
```

#### Expérience 2 — La base `auth-db` s’arrête

```powershell
docker compose stop auth-db
docker compose ps
```

Essayez dans Postman la **connexion**, puis `GET /books`. Remettez en état : `docker compose start auth-db`.

#### Expérience 3 — Un secret trop court

Dans `.env`, remplacez la valeur de `JWT_SECRET` par `abc`. Puis :

```powershell
docker compose up -d --wait
docker compose ps -a
docker compose logs --tail 5 auth-service
```

Remettez la bonne valeur dans `.env` et relancez `docker compose up -d --wait`.

**Lire le résultat : complétez le tableau**

| Expérience | Ce que montre `docker compose ps` | Ce que répond l’API | Ce que dit le journal |
| ---------- | --------------------------------- | ------------------- | --------------------- |
| 1. `book-service` arrêté | `book-service` absent ou `Exited` | Catalogue : **503** `Service indisponible` (réponse de la passerelle) ; connexion : **200** ; mes emprunts : **200** ; nouvel emprunt : **503** `Le service des livres est indisponible` | Le journal de `gateway` signale une erreur de connexion vers `book-service` |
| 2. `auth-db` arrêtée | | | |
| 3. `JWT_SECRET` trop court | `auth-service` : `Exited (1)` | `docker compose up --wait` échoue (« dependency failed… ») | `Démarrage impossible : JWT_SECRET : 32 caractères minimum` |

**Questions de réflexion**

1. Dans l’expérience 1, pourquoi la connexion et la liste des emprunts **continuent-elles de marcher** ? (Pensez au titre du livre copié dans `loans`.)
2. Dans l’expérience 2, `auth-service` est-il toujours marqué `healthy` ? Pourquoi ? (Que teste exactement son `healthcheck` ?) Que faudrait-il changer pour que le test détecte la panne de la base ?
3. Dans l’expérience 3, quelle ligne de `docker-compose.yml` empêche la passerelle de démarrer ?
4. Si `book-service` redémarre mais que la passerelle répond toujours 503, que faites-vous ? (`docker compose restart gateway` : nginx a gardé l’ancienne adresse IP du service.)

**Vérifier.** Le tableau est complété, et l’application est **revenue à la normale** (collection Postman entièrement verte).

---

## Phase 8 — Refaire la même chose pour une autre application

### Étape 18 — La recette pour n’importe quelle application

> **En ce moment** (étape 18 sur 19) : nous transformons ce que vous avez fait en **méthode réutilisable**.

**Objectif.** Pouvoir « dockeriser » une application que vous n’avez jamais vue, en suivant la même démarche.

**Pourquoi maintenant ?** LibraryHub n’est qu’un exemple. Le but de ce TP est que vous sachiez refaire **les mêmes étapes** sur votre prochain projet.

#### La méthode en 7 étapes

| N° | Étape | Ce que vous faites |
| -- | ----- | ------------------ |
| 1 | **Lancer l’application sans Docker** | Si elle ne marche pas chez vous, elle ne marchera pas dans Docker. Notez la **commande de démarrage** et les **variables** dont elle a besoin |
| 2 | **Répondre aux 8 questions** | Technologie, dossier, dépendances, code, utilisateur, port et réglages, commande, données (étape 5) |
| 3 | **Écrire le `Dockerfile` et le `.dockerignore`** | Puis `docker build -t monapp:1.0 .` |
| 4 | **Lancer l’image seule** | `docker run`, lire les journaux, corriger |
| 5 | **Lister ses dépendances** | Base de données ? Cache ? Autre service ? Chacune devient un **service** dans Compose |
| 6 | **Écrire `docker-compose.yml`** | Un bloc par service, `healthcheck` et `depends_on` pour l’ordre, `volumes` pour les données, `ports` **uniquement** pour l’entrée |
| 7 | **Tester** | `docker compose up --build -d --wait`, `ps`, `logs`, appels HTTP, base de données |

#### Les 8 questions, pour les technologies courantes

| Question | Node.js | Python (Flask) | PHP | Java (Spring Boot) |
| -------- | ------- | -------------- | --- | ------------------ |
| 1. Technologie (`FROM`) | `node:22-alpine` | `python:3.12-slim` | `php:8.3-apache` | `maven:3.9-eclipse-temurin-21` puis `eclipse-temurin:21-jre` |
| 3. Dépendances | `npm ci` | `pip install -r requirements.txt` | (incluses dans le code) | `mvn package` |
| 4. Code | `COPY src ./src` | `COPY . .` | `COPY . /var/www/html/` | `COPY src ./src` |
| 6. Port | à votre choix (`PORT`) | 5000 | 80 | 8080 |
| 7. Démarrage (`CMD`) | `node src/server.js` | `python app.py` | (Apache, automatique) | `java -jar app.jar` |

**Python (Flask)**

```dockerfile
FROM python:3.12-slim
WORKDIR /app
# Les dépendances d'abord (cache)
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

**PHP**

```dockerfile
FROM php:8.3-apache
COPY . /var/www/html/
EXPOSE 80
```

**Java (Spring Boot), en deux étapes** : la première construit, la seconde ne garde que le résultat (image finale plus légère) :

```dockerfile
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /build
COPY pom.xml .
RUN mvn -q dependency:go-offline
COPY src ./src
RUN mvn -q package -DskipTests

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /build/target/*.jar app.jar
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

#### Un Compose type : une application et sa base

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: monapp
    volumes:
      - db_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U $${POSTGRES_USER} -d monapp"]
      interval: 5s
      timeout: 5s
      retries: 10

  app:
    build: ./app
    environment:
      DATABASE_URL: postgres://${DB_USER}:${DB_PASSWORD}@db:5432/monapp
    ports:
      - "8080:5000"
    depends_on:
      db:
        condition: service_healthy

volumes:
  db_data:
```

Pour l’adapter : **changez les noms, l’image de la base** (MySQL : `mysql:8`, MongoDB : `mongo:7`) **et le chemin du volume** (MySQL : `/var/lib/mysql`, MongoDB : `/data/db`).

#### La liste de contrôle avant de dire « c’est fini »

| ✔ | Point à vérifier | Pourquoi |
| -- | ---------------- | -------- |
| ☐ | Un `.dockerignore` existe (`node_modules`, `.env`, `.git`) | Image plus petite, aucun secret embarqué |
| ☐ | **Aucun mot de passe** dans le `Dockerfile` ni dans `docker-compose.yml` | Tout passe par `.env` (jamais envoyé sur GitHub) |
| ☐ | L’application **écoute sur `0.0.0.0`**, pas sur `localhost` | Dans un conteneur, `localhost` n’est joignable que de l’intérieur. (Flask : `app.run(host="0.0.0.0")`) |
| ☐ | La configuration vient de **variables d’environnement** | Même image pour tous les environnements |
| ☐ | Les adresses entre services utilisent **le nom du service** | `localhost` ne marche pas entre conteneurs |
| ☐ | Chaque base a un **volume nommé** | Sinon les données disparaissent avec le conteneur |
| ☐ | Chaque service important a un **`healthcheck`**, et `depends_on` attend `service_healthy` | Démarrer n’est pas être prêt |
| ☐ | Seul le **point d’entrée** publie un port | Moins de portes ouvertes |
| ☐ | Les images ont une **version précise** (`postgres:16-alpine`, pas `latest`) | Résultat identique demain |
| ☐ | Le programme ne tourne pas en administrateur (`USER`) | Sécurité |

**Vérifier.** Vous pouvez expliquer à un camarade, **sans notes**, les 7 étapes de la méthode.

### Étape 19 — Exercices

> **En ce moment** (étape 19 sur 19) : à vous de jouer, sans correction pas à pas.

#### Exercice 1 : une application minuscule, de zéro (30 min)

Dockerisez cette application de **trois lignes**, en suivant la méthode de l’étape 18.

`hello/app.js` :

```js
const http = require('http');
http.createServer((req, res) => res.end('Bonjour depuis Docker\n')).listen(3000);
```

1. Écrivez `hello/Dockerfile` (aide : 4 questions suffisent : technologie, dossier, code, commande).
2. Construisez : `docker build -t hello:1.0 ./hello`
3. Lancez : `docker run -d --name hello -p 3000:3000 hello:1.0` puis `curl.exe http://localhost:3000`
4. Écrivez un `docker-compose.yml` qui lance la même application, puis `docker compose up -d --build`.

<details>
<summary>Solution (à ouvrir après avoir essayé)</summary>

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY app.js .
EXPOSE 3000
CMD ["node", "app.js"]
```

```yaml
services:
  hello:
    build: .
    ports:
      - "3000:3000"
```

</details>

#### Exercice 2 : voir les bases dans le navigateur avec Adminer (20 min)

**Adminer** est une interface web pour consulter une base de données. Ajoutez ce bloc sous `services:` de `docker-compose.yml` :

```yaml
  adminer:
    image: adminer
    ports:
      - "8081:8080"
    depends_on:
      - auth-db
```

Puis `docker compose up -d adminer`, et ouvrez `http://localhost:8081`. Connectez-vous avec : **Système** `PostgreSQL`, **Serveur** `auth-db`, **Utilisateur** et **Mot de passe** de votre `.env`, **Base de données** `auth_db`.

Questions : pourquoi le serveur s’appelle-t-il `auth-db` et pas `localhost` ? Quelle ligne rend Adminer accessible depuis votre navigateur ? Comment consulter aussi `book_db` ? Supprimez ensuite le bloc : **cet outil ne doit jamais être exposé en production**.

#### Exercice 3 : le frontend React (45 min)

Ajoutez un service `frontend` qui construit l’application React (Vite) puis la sert avec nginx. Utilisez un `Dockerfile` **en deux étapes** : la première construit, la seconde ne garde que les fichiers finaux.

<details>
<summary>Solution (à ouvrir après avoir essayé)</summary>

`frontend/Dockerfile` :

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
```

À ajouter dans `docker-compose.yml` :

```yaml
  frontend:
    build: ./frontend
    ports:
      - "5173:80"
    depends_on:
      - gateway
```

Le frontend appelle l’API sur `http://localhost:3000/api` **depuis le navigateur** : c’est pourquoi l’adresse reste `localhost`, et non `gateway`.

</details>

#### Exercice 4 : redémarrage automatique (bonus)

Ajoutez `restart: on-failure` au bloc `loan-service`. Arrêtez brutalement le conteneur avec `docker kill <nom du conteneur>`, puis observez `docker compose ps` pendant quelques secondes. Quelle est la différence avec le comportement **sans** cette ligne ?

---

## Problèmes fréquents

| Symptôme | Cause probable | Solution |
| -------- | -------------- | -------- |
| `error during connect` / `cannot connect to the Docker daemon` | Docker Desktop n’est pas démarré | Lancez Docker Desktop, attendez l’icône verte |
| `docker: command not found` / `docker n'est pas reconnu` | Docker non installé, ou terminal ouvert avant l’installation | Installez Docker Desktop, **fermez et rouvrez** le terminal |
| `port is already allocated` | Un autre programme utilise déjà ce port (ancien conteneur, autre projet) | `docker ps` puis `docker rm -f <nom>`, ou changez le port à gauche des `:` |
| `no configuration file provided: not found` | Vous n’êtes pas dans le dossier du `docker-compose.yml` | `cd` vers la racine du projet |
| `variable is not set` / valeur vide | `.env` absent ou incomplet | `Copy-Item .env.example .env`, puis remplissez toutes les lignes |
| `yaml: ... mapping values are not allowed` | Mauvaise indentation | Des **espaces**, **2 par niveau**, jamais de tabulation |
| Service `Exited (1)` juste après le démarrage | Erreur du programme (variable manquante, base injoignable…) | `docker compose logs <service>`, la dernière ligne dit pourquoi |
| `password authentication failed` | Le mot de passe de `DATABASE_URL` diffère de celui de la base, ou le volume date d’un ancien mot de passe | Vérifiez `.env` ; si le volume est ancien : `docker compose down -v` |
| `relation "..." does not exist` | `init.sql` ne s’est pas exécuté (volume déjà existant) | `docker compose down -v`, puis `docker compose up -d --wait` |
| `ECONNREFUSED` / `ENOTFOUND` entre deux conteneurs | `localhost` utilisé à la place du nom du service, ou service pas encore prêt | Utilisez le **nom du service** ; ajoutez `depends_on` avec `service_healthy` |
| Ma modification de code n’a aucun effet | Image non reconstruite | `docker compose up -d --build <service>` |
| Ma modification de `nginx.conf` n’a aucun effet | Le fichier est monté, nginx ne l’a pas relu | `docker compose restart gateway` |
| `COPY failed: file not found` | Le fichier n’est pas dans le **contexte** de build, ou il est dans `.dockerignore` | Vérifiez le chemin du `build:` et le `.dockerignore` |
| `npm ci` échoue (`package-lock.json` absent ou différent) | Le `package-lock.json` n’est pas à jour | Lancez `npm install` dans le dossier du service, puis reconstruisez |
| Le build est très lent à chaque fois | `COPY . .` placé **avant** l’installation des dépendances | Copiez d’abord `package.json`, installez, **puis** copiez le code (étape 6) |
| 503 qui persiste après le redémarrage d’un service | nginx a gardé l’ancienne adresse du service | `docker compose restart gateway` |
| Disque plein | Images et volumes accumulés | `docker system df`, puis `docker image prune` |
| Lent sous Windows | Mémoire insuffisante pour Docker Desktop | *Settings > Resources* : au moins 4 Go ; fermez les applications inutiles |

---

## Aide-mémoire

### Images et conteneurs

| Je veux… | Commande |
| -------- | -------- |
| Fabriquer une image | `docker build -t nom:1.0 ./dossier` |
| Voir les images | `docker images` |
| Lancer un conteneur | `docker run -d --name nom -p 8080:80 image` |
| Voir ceux qui tournent / tous | `docker ps` / `docker ps -a` |
| Journal d’un conteneur | `docker logs nom` (`-f` en direct) |
| Entrer dedans | `docker exec -it nom sh` |
| Arrêter / relancer / supprimer | `docker stop nom` / `docker start nom` / `docker rm -f nom` |
| Supprimer une image | `docker rmi nom:1.0` |

### Docker Compose (à lancer à la racine du projet)

| Je veux… | Commande |
| -------- | -------- |
| Vérifier le fichier | `docker compose config --quiet` |
| Tout démarrer (et attendre) | `docker compose up --build -d --wait` |
| Voir l’état | `docker compose ps` (`-a` : aussi les arrêtés) |
| Journaux | `docker compose logs --tail 50 <service>` (`-f` en direct) |
| Entrer dans un service | `docker compose exec <service> sh` |
| Arrêter / relancer | `docker compose stop` / `docker compose start` |
| Redémarrer un service | `docker compose restart <service>` |
| Reconstruire un service | `docker compose up -d --build <service>` |
| Tout supprimer, **données gardées** | `docker compose down` |
| Tout supprimer, **données effacées** | `docker compose down -v` |

### Volumes, réseau, bases de données

| Je veux… | Commande |
| -------- | -------- |
| Lister les volumes | `docker volume ls` |
| Détails d’un volume | `docker volume inspect <nom>` |
| Lister les réseaux | `docker network ls` |
| Détails d’un réseau | `docker network inspect <projet>_default` |
| Espace disque utilisé | `docker system df` |
| Ressources consommées | `docker stats --no-stream` |
| Entrer dans une base | `docker compose exec <base> psql -U library -d <nom_base>` |
| Lister les tables | `\dt` (dans `psql`) |
| Décrire une table | `\d nom_table` |
| Quitter `psql` | `\q` |
| Sauvegarder une base | `pg_dump -f /tmp/save.sql <base>` puis `docker compose cp <service>:/tmp/save.sql .` |

### Lire l’état d’un conteneur

| `STATUS` | Sens |
| -------- | ---- |
| `Up ... (healthy)` | Tout va bien |
| `Up ... (health: starting)` | Démarrage en cours |
| `Up ... (unhealthy)` | Il tourne, mais ne répond pas correctement |
| `Exited (0)` | Arrêté normalement |
| `Exited (1)` | Arrêté sur une erreur : `docker compose logs <service>` |
| `Exited (137)` | Tué (mémoire, `docker kill`) |

### Les instructions du Dockerfile

| Instruction | Rôle |
| ----------- | ---- |
| `FROM` | Image de départ |
| `WORKDIR` | Dossier de travail |
| `COPY` | Copie des fichiers dans l’image |
| `RUN` | Commande exécutée **à la fabrication** de l’image |
| `ENV` | Variable d’environnement par défaut |
| `USER` | Utilisateur qui exécute le programme |
| `EXPOSE` | Documente un port (n’en ouvre aucun) |
| `CMD` | Commande lancée **au démarrage** du conteneur |

### Les clés d’un `docker-compose.yml`

| Clé | Rôle |
| --- | ---- |
| `image` | Utilise une image existante |
| `build` | Fabrique une image avec un `Dockerfile` |
| `environment` | Variables d’environnement |
| `ports` | Publie un port : `HÔTE:CONTENEUR` |
| `volumes` | Montages : volume nommé ou fichier de l’ordinateur |
| `depends_on` | Ordre de démarrage (`condition: service_healthy`) |
| `healthcheck` | Test pour savoir si le service est prêt |
| `restart` | Redémarrage automatique |

---

## Questions de compréhension (individuel)

Écrivez la lettre de la bonne réponse.

| N° | Question et propositions | Réponse |
| -- | ------------------------ | ------- |
| 1 | Qu’est-ce qu’une image Docker ? a) Un conteneur qui tourne b) Un modèle figé qui sert à créer des conteneurs c) Un fichier de sauvegarde d) Une base de données | |
| 2 | À quoi sert le `Dockerfile` ? a) À lancer plusieurs conteneurs b) À décrire comment fabriquer une image c) À sauvegarder les données d) À ouvrir un port | |
| 3 | Pourquoi copie-t-on `package.json` **avant** le code (`COPY src`) ? a) C’est obligatoire b) Pour réutiliser le cache et ne pas réinstaller les dépendances à chaque modification du code c) Pour cacher les secrets d) Pour réduire les mots de passe | |
| 4 | Quelle est la différence entre `RUN` et `CMD` ? a) Aucune b) `RUN` s’exécute à la fabrication de l’image, `CMD` au démarrage du conteneur c) `CMD` s’exécute à la fabrication, `RUN` au démarrage d) `RUN` ouvre un port | |
| 5 | Que fait `EXPOSE 3000` ? a) Il ouvre le port 3000 sur votre ordinateur b) Il documente un port, sans rien ouvrir c) Il bloque le port 3000 d) Il démarre le service | |
| 6 | Que signifie `-p 8080:80` ? a) Le port 80 de votre ordinateur mène au port 8080 du conteneur b) Le port 8080 de votre ordinateur mène au port 80 du conteneur c) Deux conteneurs partagent leurs ports d) Le conteneur utilise 8080 Mo | |
| 7 | Que devient un fichier écrit **dans** un conteneur quand on le supprime ? a) Il est conservé b) Il est copié sur votre ordinateur c) Il est perdu, sauf s’il est dans un volume d) Il est envoyé sur GitHub | |
| 8 | Quelle commande supprime les conteneurs **et les données** ? a) `docker compose stop` b) `docker compose down` c) `docker compose down -v` d) `docker compose restart` | |
| 9 | Dans `DATABASE_URL`, pourquoi écrit-on `auth-db` et non `localhost` ? a) C’est une habitude b) Dans un conteneur, `localhost` désigne ce conteneur lui-même ; l’autre s’appelle par le nom de son service c) `localhost` est interdit par PostgreSQL d) `auth-db` est plus rapide | |
| 10 | Que garantit `depends_on` avec `condition: service_healthy` ? a) Que le service dépendant est supprimé b) Qu’il ne démarre qu’après que l’autre service a réussi son test de santé c) Qu’il utilise le même volume d) Qu’il partage ses variables | |
| 11 | Un service est `Exited (1)`. Quelle est la première chose à faire ? a) Supprimer l’image b) Relancer plusieurs fois c) Lire `docker compose logs <service>` d) Redémarrer l’ordinateur | |
| 12 | Vous modifiez le code d’un service, puis tapez `docker compose up -d` : rien ne change. Pourquoi ? a) Docker est cassé b) L’image n’a pas été reconstruite : il faut `--build` c) Le code est ignoré par nature d) Il faut supprimer `.env` | |

---

## Travail à rendre

Un document `NOM_Prenom_TP7` (Word ou PDF) avec :

1. La **réponse aux 8 questions** de l’étape 5 pour le `auth-service`, et une capture de `docker build` terminé (`FINISHED`) avec les lignes `CACHED` de l’expérience de l’étape 7.
2. Une capture de `docker images`, et le résultat des trois commandes `node --version`, `ls /app`, `whoami`.
3. L’**exercice de lecture** de l’étape 9 complété.
4. Une capture de `docker compose ps` (7 conteneurs, `healthy`), et de la collection Postman entièrement verte. **Sans afficher vos secrets.**
5. Pour les volumes : le tableau de l’étape 12 (avant/après `down` et `down -v`).
6. Pour les bases : la capture de `\dt` pour les trois bases, de l’erreur `relation "books" does not exist`, et de `\d loans`.
7. Le tableau des pannes de l’étape 17 complété, avec les réponses aux 4 questions.
8. L’**exercice 1** (application `hello`) : le `Dockerfile`, le `docker-compose.yml` et une capture du résultat.
9. Les réponses au QCM.

**Barème indicatif (20 points)**

| Critère | Points |
| ------- | ------ |
| Dockerfile compris et expliqué (étapes 5 à 7) | 4 |
| Lancement manuel et lecture des erreurs (étape 8) | 2 |
| `docker-compose.yml` expliqué ligne par ligne (étape 9) | 3 |
| Vérifications, volumes, bases, réseau (étapes 11 à 14) | 4 |
| Pannes et diagnostic (étapes 15 à 17) | 3 |
| Exercice 1 réussi (méthode appliquée à une autre application) | 3 |
| QCM | 1 |
| **Total** | **20** |

---

## Pour la suite

Docker Compose lance vos conteneurs **sur une seule machine**. Au prochain TP, **Kubernetes** (avec Minikube) reprend exactement les mêmes idées, à plus grande échelle : l’**image** que vous avez construite devient la brique de base, un **Deployment** remplace le bloc de service, un **Service** remplace le nom réseau, et les **volumes** et les **variables** gardent le même rôle. Ce que vous avez appris ici n’est pas perdu : c’est la base de la suite.
