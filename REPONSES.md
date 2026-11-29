# TP2 — Réponses aux questions

**Module :** DevOps 2 (ECUE733)
**Auteur :** Abdelkader Hamdi
**Dépôt :** fork de `devops2-tp2`

Les réponses ci-dessous s'appuient sur les fichiers de ce dépôt et sur des tests réellement exécutés
sur la stack (`docker compose version` → `v5.0.1`, Docker `29.1.5`, Windows + Docker Desktop).
Les captures demandées dans les livrables sont dans le dossier [`captures/`](captures/) :

- [`captures/01-frontend.png`](captures/01-frontend.png) — le front Next.js affichant les articles ;
- [`captures/02-pgadmin-articles.png`](captures/02-pgadmin-articles.png) — pgAdmin sur la table `articles`.

---

## Q1 — Variables attendues par Strapi et valeur de `DATABASE_HOST`

`backend/config/database.js` sélectionne d'abord le client avec `DATABASE_CLIENT` (`sqlite` par défaut,
ici `postgres`). Pour le client `postgres`, il lit :

| Variable | Rôle | Valeur utilisée ici |
|---|---|---|
| `DATABASE_CLIENT` | type de base | `postgres` |
| `DATABASE_HOST` | hôte du serveur | `postgres` |
| `DATABASE_PORT` | port | `5432` |
| `DATABASE_NAME` | nom de la base | `strapi` (= `POSTGRES_DB`) |
| `DATABASE_USERNAME` | utilisateur | `strapi` (= `POSTGRES_USER`) |
| `DATABASE_PASSWORD` | mot de passe | `strapi-tp2-pg` (= `POSTGRES_PASSWORD`) |

S'y ajoutent des variables optionnelles : `DATABASE_URL` (`connectionString`), `DATABASE_SSL` (et
`DATABASE_SSL_KEY`, `_CERT`, `_CA`, `_CAPATH`, `_CIPHER`, `_REJECT_UNAUTHORIZED`), `DATABASE_SCHEMA`
(`public` par défaut), `DATABASE_POOL_MIN` / `DATABASE_POOL_MAX` et `DATABASE_CONNECTION_TIMEOUT`.

Toutes ces valeurs sont fournies à Strapi par le bloc `environment:` du service `strapi` dans
`docker-compose.yml`, qui les reprend du `.env` racine.

**Pourquoi `DATABASE_HOST=postgres` et pas `localhost` ?** Chaque conteneur a son propre espace de
noms réseau : dans le conteneur `strapi`, `localhost` / `127.0.0.1` désigne le conteneur Strapi
lui-même, où rien n'écoute sur `5432` (d'où `ECONNREFUSED`). Compose fournit un DNS interne qui
résout le **nom du service** `postgres` vers l'adresse du conteneur de base de données sur le réseau
`backend`. C'est donc `postgres` qu'il faut écrire.

---

## Q2 — Rôle de `backend/.env.example` et pourquoi `.env` ne doit jamais être commité

`backend/.env.example` est un **modèle** : il liste les variables dont Strapi a besoin
(`HOST`, `PORT`, `APP_KEYS`, `API_TOKEN_SALT`, `ADMIN_JWT_SECRET`, `TRANSFER_TOKEN_SALT`,
`JWT_SECRET`, `ENCRYPTION_KEY`) avec des valeurs factices (`tobemodified`). Il est commité pour que
n'importe qui sache quoi configurer : on le copie en `.env` puis on remplit les vraies valeurs.

Le vrai `.env` ne doit jamais être commité pour trois raisons :

1. **Fuite de secrets** : il contient les clés de signature et les mots de passe. Un dépôt public
   (c'est le cas ici) rendrait ces secrets lisibles par tous, et l'historique Git les garderait même
   après suppression du fichier.
2. **Spécificité de l'environnement** : chaque machine / chaque environnement (dev, prod) a ses
   propres valeurs ; le code doit être identique partout, la configuration variable.
3. C'est exactement ce que fait le `.gitignore` (`.env` y figure) ; seuls les `.example` sont versionnés.

> Remarque pour ce TP : Compose lit le `.env` **de la racine** et injecte les variables dans les
> conteneurs via `environment:`. Le `.env` de `backend/` n'est pas utilisé dans l'image (il est même
> exclu par `backend/.dockerignore`).

---

## Q3 — `docker compose down` vs `docker compose down -v`

**Test effectué** (3 articles publiés = 6 lignes en base) :

| Commande | Conteneurs | Réseaux | Volumes nommés | Données après `up -d` |
|---|---|---|---|---|
| `docker compose down` | supprimés | supprimés | **conservés** | **6 lignes** — les articles sont toujours là |
| `docker compose down -v` | supprimés | supprimés | **supprimés** (`pgdata`, `pgadmin-data`, `strapi-uploads`) | **0 ligne** — base réinitialisée |

`down` arrête et supprime les conteneurs et les réseaux, mais laisse les volumes nommés : les
données PostgreSQL persistent. `down -v` supprime en plus les volumes déclarés dans le fichier
(`-v` = *volumes*) : `pgdata` disparaît, donc PostgreSQL recrée une base vide au démarrage suivant —
et le compte administrateur Strapi, stocké en base, disparaît aussi. Ni l'un ni l'autre ne supprime
les images (c'est `--rmi`).

---

## Q4 — Pourquoi `$${POSTGRES_USER}` avec deux `$` ?

Avant d'envoyer le fichier à Docker, Compose **interpole** les `$VAR` / `${VAR}` en lisant `.env` et
l'environnement du shell. `$$` est la séquence d'échappement : Compose la transforme en un `$`
littéral.

Le `healthcheck` est exécuté **dans le conteneur** avec `CMD-SHELL` (`/bin/sh -c "..."`). On veut donc
que la commande arrive dans le conteneur sous la forme :

```sh
pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}
```

et que ce soit le **shell du conteneur** qui l'étende, à partir des variables d'environnement du
conteneur (celles du bloc `environment:` / `POSTGRES_*` que l'image `postgres` utilise aussi).

Avec un seul `$`, Compose remplacerait la valeur **côté hôte** au moment de lire le YAML : le test
dépendrait du `.env` de la machine et non de la configuration réelle du conteneur (et Compose
afficherait un avertissement « variable non définie » si elle manque).

---

## Q5 — `servers.json` : `"Host": "postgres"`, `:ro` et `${PGADMIN_PORT:-5050}`

- **`"Host": "postgres"`** : pgAdmin tourne dans un conteneur, sur le réseau `backend`, et doit
  joindre PostgreSQL par son **nom de service** (résolu par le DNS interne de Compose). `localhost`
  désignerait le conteneur pgAdmin lui-même. C'est le même raisonnement que pour Strapi (Q1).
- **`:ro`** : montage en **lecture seule** (`./pgadmin/servers.json:/pgadmin4/servers.json:ro`).
  Le conteneur peut lire le fichier mais pas le modifier ni le supprimer : la configuration de
  l'hôte est protégée, et une compromission de pgAdmin ne peut pas altérer ce fichier.
- **`${PGADMIN_PORT:-5050}`** : syntaxe « valeur par défaut ». Si `PGADMIN_PORT` est définie et non
  vide dans `.env`, on l'utilise ; sinon on prend `5050`. Ici `.env` définit `PGADMIN_PORT=5050`, mais
  la stack démarre même si la variable est absente.

---

## Q6 — Pourquoi `COPY package*.json` + `npm ci` **avant** le reste

Docker construit l'image **couche par couche** et réutilise une couche dont la clé n'a pas changé.
La couche `RUN npm ci` ne dépend que de `package.json` + `package-lock.json` : elle n'est donc
invalidée que si les dépendances changent. Le code source est copié **après**, dans une couche
distincte.

**Test effectué** : modification d'un fichier de `backend/config/` puis `docker compose build strapi` :

```
#9  [build 4/6] RUN npm ci            CACHED      <- dépendances réutilisées
#10 [build 5/6] COPY . .              0.1s        <- rejouée
#11 [build 6/6] RUN npm run build     25.3s       <- rejouée
```

Seules les étapes `COPY . .` et `npm run build` sont rejouées. Sans cet ordre (si on copiait tout le
code avant `npm ci`), chaque modification d'une ligne de code invaliderait la couche et
réinstallerait toutes les dépendances — sur ce projet `npm ci` a pris **218 s** lors du premier build.

---

## Q7 — À quoi servent `USER node` et `--chown=node:node` ?

- L'image officielle `node:22-alpine` contient un utilisateur non privilégié `node` (uid 1000).
  **`USER node`** fait tourner le processus applicatif avec cet utilisateur au lieu de `root`
  (principe du moindre privilège) : si l'application est compromise, l'attaquant n'est pas root dans
  le conteneur, ne peut pas écrire dans les répertoires système ni installer de paquets, et une
  éventuelle évasion vers l'hôte est plus difficile.
- **`--chown=node:node`** attribue les fichiers copiés à `node:node`. Sans cela ils appartiendraient à
  `root` et le processus, qui tourne désormais en `node`, ne pourrait pas écrire là où il en a besoin
  (par exemple `public/uploads` pour les médias Strapi) ni lire correctement certains fichiers
  applicatifs.

---

## Q8 — `depends_on: condition: service_healthy`

Cette condition demande à Compose d'attendre que le **healthcheck** du service dépendant passe au
statut `healthy` avant de démarrer le service courant (et non simplement que son conteneur soit
« started »).

Sans elle, l'ordre de démarrage n'est plus garanti : PostgreSQL met plusieurs secondes à initialiser
son répertoire de données, et Strapi démarrerait avant que le port 5432 accepte les connexions →
erreurs `ECONNREFUSED` / `getaddrinfo` et boucle de redémarrage (`restart: unless-stopped`).
De même, pgAdmin serait lancé avant que la base soit prête.

À noter : `depends_on` ne gère que le **démarrage**. Il ne protège pas d'une base qui tomberait plus
tard ; c'est au pilote de base (pool de connexions Strapi) de gérer les reconnexions.

---

## Q9 — Combien de lignes pour un article publié ?

Le type de contenu a `"options": { "draftAndPublish": true }`. Strapi 5 conserve **deux versions** :
un brouillon et une version publiée. Un article publié occupe donc **2 lignes** dans la table
`articles`, avec le même `document_id` mais un `published_at` différent (NULL pour le brouillon).

**Vérifié en base** :

```
 id |       document_id        | published
----+--------------------------+-----------
  7 | bcuxko771v75p8a2mgp0367b | f
  8 | bcuxko771v75p8a2mgp0367b | t
  9 | ol39wlh8qjohp3565ugd2vc9 | f
 10 | ol39wlh8qjohp3565ugd2vc9 | t
 11 | qrvpn2th1rskq71dojzq2z0h | f
 12 | qrvpn2th1rskq71dojzq2z0h | t
(6 rows)
```

3 articles publiés → 6 lignes. La capture `captures/02-pgadmin-articles.png` montre ce résultat dans
pgAdmin (`SELECT * FROM public.articles ORDER BY id ASC` → *Total rows: 6*).

---

## Q10 — Pourquoi `STRAPI_URL=http://localhost:1337` ne marcherait pas dans le conteneur

`frontend/app/page.tsx` appelle Strapi **côté serveur** (dans le conteneur `frontend`). Or
`localhost` / `127.0.0.1` désigne **le conteneur frontend lui-même** : rien n'écoute sur `1337` dans
ce conteneur, donc `fetch` échoue (`ECONNREFUSED`, la page affiche « Impossible de joindre Strapi »).

Il faut utiliser le nom du service sur le réseau commun `frontend` : `STRAPI_URL=http://strapi:1337`,
résolu par le DNS interne de Compose.

Deuxième point du code fourni : `await connection()` force le rendu à la requête, donc `STRAPI_URL`
est lue **à l'exécution** et non au build. La même image peut ainsi tourner en local, en CI ou en
production avec des URL différentes, sans reconstruction.

---

## Q11 — Étapes du Dockerfile, contenu de l'image finale, et sans `standalone`

Le `frontend/Dockerfile` a **3 étapes `FROM`** (build multi-stage) :

1. **`deps`** : `node:22-alpine`, `npm ci` → uniquement les `node_modules` ;
2. **`builder`** : récupère `node_modules`, copie les sources, `npm run build` → produit `.next/` ;
3. **`runner`** : `node:22-alpine` « propre » dans lequel on ne copie que `public/`,
   `.next/standalone` et `.next/static`, puis `USER node` et `CMD ["node", "server.js"]`.

**Ce qui se retrouve dans l'image finale** : uniquement le serveur Node (`server.js` généré par la
sortie *standalone*), les `node_modules` réellement utilisés (tracés par Next.js, pas le
`node_modules` complet), les fichiers statiques `.next/static` et `public/`. Il n'y a **ni code
source, ni devDependencies, ni outillage de build** : l'étape `builder` n'est utilisée que pour
produire les artefacts, elle ne finit pas dans l'image.

**Taille mesurée** : `docker images tp2/frontend` → **334 MB** (contre **1,21 GB** pour l'image Strapi,
qui embarque son panneau d'administration). L'image de base `node:22-alpine` pèse déjà une bonne
centaine de Mo ; le gain du *standalone* vient du fait qu'on ne recopie pas tout le `node_modules`
de l'étape `builder`, seulement les fichiers réellement nécessaires au serveur.

**Sans `output: "standalone"`** : Next.js ne génère pas de dossier `.next/standalone`, donc l'étape
`runner` échoue sur `COPY --from=builder /app/.next/standalone ./`. Test effectué, erreur exacte :

```
#12 [runner 5/7] COPY --from=builder --chown=node:node /app/.next/standalone ./
failed to solve: failed to compute cache key:
  "/app/.next/standalone": not found
```

La configuration a ensuite été rétablie : `output: "standalone"` est bien présent dans
`frontend/next.config.ts`.

---

## Q12 — Pourquoi Strapi dans les deux réseaux, et intérêt de ne publier aucun port pour PostgreSQL

**Pourquoi `strapi` est dans `backend` *et* `frontend`** : c'est le seul service qui doit parler aux
deux zones. Il doit joindre PostgreSQL (`backend`) et être joignable par le front (`frontend`). Il
joue donc le rôle de **passerelle contrôlée** entre les deux réseaux : le front n'a aucune route vers
la base, tout passe par l'API.

**Vérifié** (isolation réelle) :

```console
$ docker compose exec frontend sh -c 'nc -zv -w2 postgres 5432'
nc: bad address 'postgres'                 # le nom n'est pas résolu : réseaux séparés
$ docker compose exec frontend sh -c 'wget -qO- http://strapi:1337/_health && echo OK'
OK
$ docker compose exec pgadmin sh -c 'nc -zv -w2 postgres 5432'
postgres (172.x.x.x:5432) open              # pgAdmin est bien sur backend
```

**Intérêt de ne pas publier de port pour `postgres`** : sans `ports:`, la base n'écoute que sur le
réseau Docker interne — elle est injoignable depuis l'hôte, le réseau local ou Internet. Aucun port
5432 exposé = pas de surface d'attaque directe (PostgreSQL est une cible classique : bruteforce,
exploits), pas de conflit avec un PostgreSQL déjà installé sur la machine, et seuls les conteneurs
du réseau `backend` peuvent s'y connecter. L'accès d'administration passe par pgAdmin, qui lui est
exposé volontairement.

---

## Q13 — Deux autres mesures pour durcir la stack en production

1. **Faire tourner les conteneurs en non-root avec un système de fichiers en lecture seule et sans
   élévation de privilèges** : `user: node` (déjà fait), `read_only: true` avec des `tmpfs` pour les
   répertoires temporaires, `security_opt: ["no-new-privileges:true"]`, `cap_drop: [ALL]`. Si
   l'application est compromise, l'attaquant ne peut ni écrire dans l'image ni gagner de privilèges.
2. **Ne pas stocker les secrets dans un `.env` en clair** : utiliser **Docker secrets** (ou un
   gestionnaire de secrets type Vault / SOPS / secrets du fournisseur cloud), avec des secrets
   différents par environnement et une rotation régulière — le `.env` du TP est acceptable en
   développement local, pas en production.

Autres mesures possibles : mettre un reverse proxy TLS (Traefik/Nginx) devant les services et
restreindre `/admin` de Strapi et pgAdmin à un VPN ou à des IP internes ; épingler les images par
digest et les scanner (Trivy) ; ajouter des limites de ressources (`cpus`, `mem_limit`, `pids_limit`)
et une rotation des logs ; déclarer le réseau `backend` en `internal: true`.

---

## Q14 — `restart: unless-stopped`

`restart: unless-stopped` demande à Docker de **redémarrer automatiquement** le conteneur lorsque son
processus principal **s'arrête anormalement** (crash, code de sortie non nul, `OOM kill`, `kill` du
processus par lui-même) **et** au démarrage du démon Docker / de la machine — **sauf** si le conteneur
a été arrêté explicitement par un opérateur.

**Pourquoi `strapi` ne redémarre pas après `docker compose stop strapi`** : `stop` (comme `kill`)
est une **action volontaire** de l'administrateur. Docker marque le conteneur comme « arrêté
manuellement » et n'applique alors plus la politique de redémarrage — sinon on ne pourrait plus
arrêter un service sans le voir revenir en boucle. **Test effectué** : après `docker compose stop
strapi`, plus de 20 s plus tard, le conteneur reste `Exited` (absent de `docker compose ps`) et le
front affiche « Impossible de joindre Strapi ». `docker compose start strapi` le relance.

Docker le redémarre donc automatiquement quand **le processus meurt tout seul** (crash de
l'application, erreur fatale, OOM) ou **après un redémarrage du démon Docker** (démarrage de la
machine), tant que l'arrêt n'a pas été demandé explicitement.

**Test effectué** avec un conteneur de démonstration `--restart=unless-stopped` :

```console
$ docker run -d --name crash-test --restart=unless-stopped alpine sh -c 'sleep 4; exit 1'
$ docker inspect --format 'status={{.State.Status}} restartCount={{.RestartCount}}' crash-test
status=running restartCount=4        # crash -> redémarré automatiquement, 4 fois
$ docker stop crash-test
$ docker inspect --format 'status={{.State.Status}} restartCount={{.RestartCount}}' crash-test
status=exited restartCount=4         # arrêt volontaire -> pas de redémarrage
```

Différence avec `restart: always` : `unless-stopped` ne relance **pas** un conteneur qui était arrêté
manuellement avant un redémarrage du démon, alors que `always` le relancerait.

---

## Vérifications finales effectuées

```console
$ cp .env.example .env
$ docker compose config -q                       # OK (aucune erreur, aucune variable manquante)
$ docker compose up -d --build                   # les 4 services démarrent
$ docker compose ps
frontend   Up            0.0.0.0:3000->3000/tcp
pgadmin    Up            0.0.0.0:5050->80/tcp
postgres   Up (healthy)
strapi     Up (healthy)  0.0.0.0:1337->1337/tcp

$ curl -s -o /dev/null -w '%{http_code}\n' http://localhost:1337/api/articles    # 200
$ curl -s -o /dev/null -w '%{http_code}\n' http://localhost:3000                 # 200
$ curl -s -o /dev/null -w '%{http_code}\n' http://localhost:1337/_health         # 204
$ docker images tp2/frontend tp2/strapi
tp2/frontend:latest   334MB
tp2/strapi:latest     1.21GB
```

> Les articles de démonstration et le compte administrateur Strapi ont été créés dans le volume
> `pgdata`, qui n'est **pas** versionné : un clone du dépôt démarre donc avec une base vide, comme
> prévu par l'énoncé (création du compte admin et des articles en partie 4.3). Les captures montrent
> l'état après cette étape.
