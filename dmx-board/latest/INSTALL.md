# Installer un serveur DmxBoard

Un serveur DmxBoard s'installe avec Docker : un fichier `docker-compose.yml`, un fichier `.env` à côté, puis `docker compose up -d`. Le serveur garde les collections des sociétés et sert DmxBoard dans le navigateur ; les applications de bureau (macOS, plus tard Windows et Linux) se téléchargent à part et se connectent à son adresse.

**Traefik est devant.** Il reçoit Internet, tient les certificats HTTPS et envoie chaque nom de domaine au bon projet. Il y en a un seul par serveur : DmxBoard s'y branche par le réseau `proxied`, comme les autres projets.

| Projet Docker | Dossier | Fichier | Rôle |
| --- | --- | --- | --- |
| `traefik` | `traefik/` | `traefik.yml` | Les ports 80 et 443, les certificats. À installer en premier, sauf si vous avez déjà un Traefik. |
| `dmx-board` | `dmx-board/` | `docker-compose.yml`, `.env` | DmxBoard. Aucun port publié. |

| Service de DmxBoard | Rôle |
| --- | --- |
| `postgres` | Prépare `./data` et les secrets manquants à son démarrage, puis PostgreSQL 19 : comptes, sociétés, collections. |
| `valkey` | Valkey (le remplaçant libre de Redis) : budgets de tentatives de connexion et signaux en direct. Rien n'y est écrit sur disque. |
| `backend` | Le serveur Rust : API, temps réel, fichiers joints. |
| `web` | Caddy : DmxBoard à `/`, ses pages de connexion, l'API à `/api`, les en-têtes de sécurité. Le seul que Traefik peut joindre. |
| `backup`, `restore` | Outils lancés à la demande (profil `outils`), jamais par `up`. |

Tout ce qui doit être gardé est dans `./data` (`DATA_PATH`), au nom de l'utilisateur choisi : `postgres`, `files` (fichiers joints), `secrets`, `caddy`, `backups`.

## Installation

Il faut un nom de domaine qui pointe vers le serveur, et son port 443 ouvert (80 en plus, pour que `http://` mène à `https://`).

```sh
files=https://raw.githubusercontent.com/thefrcrazy/dmx-apps/main/dmx-board/latest
mkdir -p traefik dmx-board

# 1. Traefik, une fois par serveur. À sauter si vous en avez déjà un.
curl -fsSL -o traefik/docker-compose.yml $files/traefik.yml
(cd traefik && docker compose up -d)

# 2. DmxBoard
cd dmx-board
curl -fsSLO $files/docker-compose.yml
curl -fsSL -o .env $files/env.example
```

Dans `.env`, une seule ligne est à remplir : `DMX_DOMAIN`, par exemple `board.example.com`. Puis :

```sh
docker compose up -d
docker compose exec backend setup-code
```

La seconde commande affiche un code pour créer le premier compte, neuf à chaque fois et valable une heure. Ouvrir l'adresse du serveur, puis « Créer le premier compte » : code, nom, e-mail, mot de passe ou clé d'accès. Ce compte administre le serveur ; à sa première connexion, un guide règle avec lui l'envoi d'e-mails, les accès, la place des fichiers et la première société. Le code ne s'affiche que par cette commande, jamais dans les journaux.

Le premier démarrage crée sans les afficher les mots de passe de PostgreSQL et de Valkey et la clé de chiffrement des authentificateurs, dans `data/secrets` (`0600`). Les démarrages suivants les gardent. Une clé perdue n'est jamais recréée : il faut restaurer la sauvegarde.

| Réglage du `.env` | Valeur |
| --- | --- |
| `DMX_DOMAIN` | Le nom de domaine, sans `https://`. **Le seul obligatoire.** |
| `IMAGE_TAG` | `latest`, la dernière version publiée. Pour rester sur une version, année.mois.itération : `26.12.3`, ou `26.12` pour la dernière de décembre 2026. La même version de l'application de bureau va avec. |
| `APP_UID`, `APP_GID` | L'utilisateur propriétaire de `./data` (commande `id` sur le serveur). Les services tournent sous cet utilisateur, jamais en root. |
| `TRAEFIK_NETWORK`, `TRAEFIK_ENTRYPOINT`, `TRAEFIK_CERT_RESOLVER` | Déjà justes avec le `traefik.yml` fourni. Avec le vôtre : son réseau partagé, son entrée HTTPS et le nom de son résolveur de certificats. |
| `DMX_FILES_MAX_BYTES`, `DMX_FILES_COMPANY_BYTES` | Taille d'un fichier joint (50 Mio au plus), et place de tous ceux d'une société au départ (20 Gio). Cette place se règle ensuite dans l'application, administration du serveur, « Place des fichiers » : pour toutes les sociétés, puis pour chacune. Un fichier supprimé compte encore 7 jours, le temps de pouvoir le reprendre ; ses octets sont ensuite effacés, sauf si une version gardée d'un document le contient. |

## Avec un Traefik déjà installé

Ne pas prendre `traefik.yml`. Trois valeurs du `.env` suffisent :

- `TRAEFIK_NETWORK` : le réseau Docker que votre Traefik partage avec les autres projets ;
- `TRAEFIK_ENTRYPOINT` : le nom de son entrée HTTPS ;
- `TRAEFIK_CERT_RESOLVER` : le nom de son résolveur (`--certificatesresolvers.<nom>…`).

Sur son entrée HTTPS, allonger le temps de lecture (`--entrypoints.websecure.transport.respondingtimeouts.readtimeout=15m`) : une minute par défaut, ce qui coupe l'envoi d'un gros fichier sur une connexion lente.

## Sur un NAS (UGREEN, Synology…)

Le système du NAS occupe souvent les ports 80 et 443. Dans le dossier `traefik`, un fichier `.env` :

```sh
TRAEFIK_HTTP_PORT=8080
TRAEFIK_HTTPS_PORT=8443
```

Sur la box : port **443** en TCP vers l'adresse du NAS, port **8443**. Dehors, il faut que ce soit 443 : le certificat en dépend. `APP_UID` et `APP_GID` sont ceux de l'utilisateur qui possède le dossier partagé ; placer `DATA_PATH` sur un volume sauvegardé. Tout hôte Docker x86-64 ou ARM64 avec 2 Go de mémoire libres convient.

### Sans fichier `.env`

L'interface Docker d'un NAS ne demande souvent qu'un texte à coller. Tous les réglages ont une valeur par défaut, sauf l'adresse : écrite dans `docker-compose.yml`, elle suffit. Sur un ordinateur, dans le dossier où il est téléchargé :

```sh
sed -e 's/${DMX_DOMAIN[^}]*}/board.example.com/g' \
    -e 's/${TRAEFIK_CERT_RESOLVER[^}]*}/leresolver/g' docker-compose.yml > dmx-board.yml
```

Coller `dmx-board.yml` dans un nouveau projet nommé `dmx-board`. Le code du premier compte s'obtient dans le terminal du conteneur `dmx-board-backend`, avec la commande `setup-code` : un code neuf à chaque fois, valable une heure.

## Derrière Cloudflare

- **Nuage gris (DNS seul)** : rien à changer.
- **Nuage orange (proxifié)** : dans le `.env`, `DMX_TRUSTED_PROXIES=private,cloudflare`. Chaque visiteur garde ainsi ses propres limites de tentatives de connexion, même si Traefik ne connaît pas Cloudflare (à partir de la version 26.12.1). Let's Encrypt ne peut plus vérifier le domaine par le port 443 : le mode « Full » de Cloudflare accepte le certificat provisoire de Traefik ; « Full (strict) » demande un résolveur Traefik par DNS (`dnschallenge`).
- **Sans ouvrir de port** : `compose.tunnel.yml`.

Ne pas placer Cloudflare Access devant `/api` (les applications de bureau ne savent pas répondre à son défi), et désactiver Rocket Loader et la minification pour ce nom d'hôte (la politique de sécurité refuse les scripts réécrits).

## DmxBoard dans le navigateur

`https://board.example.com/` ouvre la même application que celle du bureau, compilée pour le navigateur, après la page de connexion. Elle demande HTTPS (ou `localhost`) et un navigateur récent. Un administrateur peut la fermer (« Accepter la version web » dans l'administration du serveur) : seules les applications installées se connectent alors.

## Mise à jour

```sh
docker compose run --rm backup
docker compose up -d
```

`up` demande chaque fois la dernière version publiée et l'installe. Sur un NAS, redéployer le projet fait la même chose. Le `docker-compose.yml` et le `.env` ne changent pas d'une version à l'autre ; quand il le faut, les notes de version le disent.

- Une installation d'avant garde un conteneur `init` arrêté, qui ne sert plus : `docker compose up -d --remove-orphans` le retire une fois pour toutes, ou le supprimer dans l'interface du NAS.
- L'interface Docker d'un NAS peut signaler une nouvelle version : elle compare l'image en place à celle de `latest`. Sur un NAS UGREEN, activer la détection des mises à jour d'images dans la page « Gestion » de l'application Docker. Une étiquette fixe comme `26.12.3` ne signale jamais rien.
- Rien ne se met à jour sans cette commande : un redémarrage du serveur garde la version en place.
- Si les images ne peuvent pas être téléchargées, la commande s'arrête et le serveur en marche continue.
- La base se met à jour seule au démarrage, et ne revient pas en arrière : d'où la sauvegarde.
- PostgreSQL et Valkey suivent les correctifs de leur version majeure avec `docker compose pull`, avant `up`.
- Pour rester sur une version : `IMAGE_TAG=26.12.3` dans `.env`.

## Sauvegarde et restauration

```sh
docker compose run --rm backup
```

Écrit `data/backups/dmx-board-AAAA-MM-JJ-HHMMSS.tar.gz` : la base (`pg_dump`), les fichiers joints et les secrets. L'archive contient la clé de chiffrement : la garder chiffrée et hors de ce serveur. Avec `compose.s3.yml`, les fichiers sont dans le bucket et se sauvegardent à part.

Restaurer, sur cette installation ou sur une installation neuve du même `IMAGE_TAG` :

```sh
docker compose stop backend web
docker compose run --rm restore dmx-board-AAAA-MM-JJ-HHMMSS
docker compose up -d
```

La restauration remplace la base, les fichiers joints et la clé de chiffrement par ceux de l'archive ; les mots de passe de PostgreSQL et de Valkey de l'installation restent ceux-ci.

## Autres montages

Le montage proposé est Traefik. Le reste se règle dans ces fichiers, à ajouter ou à modifier :

| Fichier | Usage |
| --- | --- |
| `compose.direct.yml` | Sans Traefik : Caddy reçoit lui-même les visiteurs et obtient le certificat (ports 80 et 443 libres). |
| `compose.tunnel.yml` | Cloudflare Tunnel : aucun port ouvert. Jeton dans `data/secrets/cloudflared_token`. |
| `compose.s3.yml` | Fichiers joints dans un stockage S3 (MinIO, R2, B2, AWS). Identifiant et clé dans `data/secrets/s3_access_key` et `s3_secret_key`. |

Pour ne pas les répéter à chaque commande : `COMPOSE_FILE=docker-compose.yml:compose.s3.yml` dans `.env`.

## Sécurité

- DmxBoard ne publie aucun port. Traefik ne joint que Caddy ; PostgreSQL et Valkey sont sur un réseau interne, sans accès à Internet.
- Traefik ne touche pas au socket de Docker : un filtre (`socket-proxy`) ne lui laisse lire que la liste des conteneurs.
- Aucun service de DmxBoard ne tourne en root. `postgres` démarre ainsi le temps de préparer `./data`, sans accès à Internet, puis devient `APP_UID:APP_GID` et abandonne tous ses droits : il ne lit alors plus que sa base et les secrets. Aucune capacité gardée, `no-new-privileges` ; `backend` et `web` ont un système de fichiers en lecture seule.
- Les cookies de session sont `HttpOnly` et, en HTTPS, `__Host-` ; les modifications exigent l'origine exacte (`https://DMX_DOMAIN`) et un jeton CSRF.
- Traefik remplace l'adresse annoncée par un visiteur (`X-Forwarded-For`) par la vraie : un visiteur ne peut pas en changer à chaque essai de mot de passe. Caddy ne croit que le réseau privé, et le backend que Caddy.
- Valkey exige son mot de passe et refuse les commandes d'administration (`CONFIG`, `KEYS`, `FLUSHALL`, `DEBUG`, `MODULE`…) ; le rôle PostgreSQL de l'application n'est ni superutilisateur ni créateur de rôles ou de bases.

