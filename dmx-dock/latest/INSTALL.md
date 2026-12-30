# Installer DMX Dock

DMX Dock s'installe avec Docker : un fichier `docker-compose.yml`, un fichier `.env` à côté, puis `docker compose up -d`. Deux conteneurs tournent ensuite :

| Conteneur | Rôle |
| --- | --- |
| `dmx-dock-interface` | L'interface : les pages, les comptes et les droits. Elle ne voit jamais Docker. |
| `dmx-dock-agent` | Le seul qui parle à Docker et qui lit vos fichiers compose. Il n'ouvre aucun port. |

Tout ce qui doit être gardé est dans `./data`, au nom du compte que vous choisissez. Vos projets restent où ils sont : DMX Dock les lit sur place.

> **Qui entre dans DMX Dock tient toute la machine**, comme avec tout outil qui pilote Docker. Protégez votre compte avec une clé d'accès, et ne donnez le droit d'écrire les fichiers qu'à des personnes de confiance.

## Ce qu'il faut

- Une machine **Linux 64 bits (AMD64)** avec Docker et Docker Compose, installés depuis les paquets de Docker.
- Un nom de domaine qui pointe vers elle, par exemple `dock.exemple.fr`.
- **Traefik** devant, pour le HTTPS : un réseau Docker `proxied`, une entrée `websecure`, un résolveur de certificats `leresolver`. Avec d'autres noms, adaptez-les dans `docker-compose.yml`.

Pas encore de Traefik ? Celui de DMX Board convient tel quel, un seul par machine :

```sh
mkdir -p traefik && cd traefik
curl -fsSL -o docker-compose.yml https://raw.githubusercontent.com/thefrcrazy/dmx-apps/main/dmx-board/latest/traefik.yml
docker compose up -d
cd ..
```

## Installation

```sh
files=https://raw.githubusercontent.com/thefrcrazy/dmx-apps/main/dmx-dock/latest
mkdir -p dmx-dock && cd dmx-dock
curl -fsSL -o docker-compose.yml $files/docker-compose.yml
curl -fsSL -o .env $files/env.example
```

Dans `.env` :

| Réglage | Valeur |
| --- | --- |
| `HOST_DOCK` | L'adresse du site, sans `https://`. **Obligatoire.** Les clés d'accès (Face ID, Touch ID) sont liées à elle : choisissez-la une fois pour toutes. |
| `SERVER_NAME` | Le nom de la machine, affiché dans le menu. Il se change aussi dans les pages. |
| `PROXY` | Le nom du conteneur ou du service Traefik sur le réseau `proxied`. C'est le seul que le site écoute. |
| `APP_UID`, `APP_GID` | À qui appartient `./data` : les numéros que donne la commande `id`. |

Puis :

```sh
docker compose up -d
docker logs dmx-dock-interface
```

La seconde commande affiche le code qui crée le premier compte. Ouvrez l'adresse du site : code, nom, e-mail, puis Face ID, Touch ID, une clé d'accès ou un mot de passe. Ce compte est l'administrateur.

Plus moyen d'entrer ? Cette commande donne un lien pour choisir une nouvelle clé d'accès ou un nouveau mot de passe :

```sh
docker exec dmx-dock-interface /dmx-dock link votre-adresse@exemple.fr
```

## Où sont vos projets

DMX Dock lit les fichiers compose rangés dans `/home` et `/root`. Les vôtres sont ailleurs, dans `/opt` ou `/srv` ? Ajoutez une ligne aux volumes de l'agent, dans `docker-compose.yml`, avec le même chemin des deux côtés :

```yaml
      - /srv:/srv
```

Si Docker ne vient pas des paquets de Docker, son dossier d'extensions peut être ailleurs que `/usr/libexec/docker/cli-plugins`. `docker info` donne le chemin du programme, à la ligne « Path » sous `compose` : écrivez son dossier à gauche de `:/tools:ro`, dans `docker-compose.yml`.

## Une autre machine

« Toutes les machines », puis « Ajouter » : DMX Dock donne un `docker-compose.yml` et un `.env` à poser là-bas. C'est l'autre machine qui appelle, il n'y a aucun port à ouvrir chez elle.

## Mettre à jour

Depuis la page « Mises à jour » de DMX Dock, en un clic. Ou dans son dossier :

```sh
docker compose pull && docker compose up -d --remove-orphans
```

Seuls ses deux conteneurs redémarrent, jamais les vôtres. L'agent finit d'abord ce qu'il est en train de faire.

`main` suit la dernière version publiée. Pour rester sur une version, remplacez `main` par son numéro, `26.12.11`, dans `docker-compose.yml`, pour les deux conteneurs.
