# Installer DMX Play

DMX Play s'installe avec Docker : un fichier `docker-compose.yml`, un fichier `.env` à côté, puis `docker compose up -d`. Deux conteneurs tournent ensuite :

| Conteneur | Rôle |
| --- | --- |
| `dmx-play-interface` | L'interface : les pages, les comptes et les droits. Il ne lance aucun jeu. |
| `dmx-play-engine` | Le moteur : il installe et fait tourner tous les jeux, chacun enfermé dans son dossier. Il n'a pas accès à Docker. |

Tout ce qui doit être gardé est dans `./data`, au nom du compte que vous choisissez.

## Ce qu'il faut

- Une machine **Linux 64 bits (AMD64)** avec Docker. Comptez 1 à 2 Go de mémoire pour un petit serveur Minecraft, beaucoup plus pour ARK ou Palworld.
- Un nom de domaine qui pointe vers elle, par exemple `play.exemple.fr`.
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
files=https://raw.githubusercontent.com/thefrcrazy/dmx-apps/main/dmx-play/latest
mkdir -p dmx-play/data/empty && cd dmx-play
curl -fsSL -o docker-compose.yml $files/docker-compose.yml
curl -fsSL -o .env $files/env.example
```

Créer `data` soi-même le garde à son nom : Docker le ferait au nom de root.

Dans `.env` :

| Réglage | Valeur |
| --- | --- |
| `HOST_PLAY` | L'adresse du site, sans `https://`. **Obligatoire.** Les clés d'accès (Face ID, Touch ID) sont liées à elle : choisissez-la une fois pour toutes. |
| `MACHINE_NAME` | Le nom de la machine, affiché dans le menu. |
| `PROXY` | Le nom du conteneur ou du service Traefik sur le réseau `proxied`. C'est le seul que le site écoute. |
| `APP_UID`, `APP_GID` | À qui appartient `./data` : les numéros que donne la commande `id`. Jamais root. |
| `GAMES_MEMORY` | La mémoire que tous les jeux réunis ne dépassent jamais. Sans la ligne : pas de limite. |
| `PORTS` | Les seuls ports que les jeux peuvent prendre. Facultatif, voir plus bas. |
| `IMPORTS` | Un dossier de la machine où prendre des serveurs déjà installés. Facultatif. |
| `LEGACY` | Le dossier d'un ancien DmxServerManager, à reprendre. Facultatif. |

Puis :

```sh
docker compose up -d
docker logs dmx-play-interface
```

La seconde commande affiche le code qui crée le premier compte. Ouvrez l'adresse du site : code, nom, e-mail, puis Face ID, Touch ID, une clé d'accès ou un mot de passe. Ce compte est l'administrateur.

Plus moyen d'entrer ? Cette commande donne un lien pour choisir une nouvelle clé d'accès ou un nouveau mot de passe :

```sh
docker exec dmx-play-interface /dmx-play link votre-adresse@exemple.fr
```

## Les ports des jeux

Par défaut, ils s'ouvrent directement sur la machine : un nouveau serveur prend le premier port libre. Autorisez-les dans le pare-feu de la machine, et sur votre box.

Pour garder DMX Play dans une plage à lui, sur une machine partagée par exemple, réservez-la une fois pour toutes. Créer un serveur ne relance alors jamais rien.

1. Dans `.env` : `PORTS=25600-25649/tcp, 5520-5530/udp`
2. Dans `docker-compose.yml`, au moteur, remplacez `network_mode: host` par la même liste :

```yaml
    ports:
      - "25600-25649:25600-25649/tcp"
      - "5520-5530:5520-5530/udp"
```

3. `docker compose up -d`. Agrandir la plage plus tard relance le moteur, donc les jeux.

## Venir de DmxServerManager

DMX Play remplace DmxServerManager. Il recopie ses serveurs, leurs sauvegardes et ses comptes ; l'ancienne installation est lue seulement, jamais modifiée.

1. Dans `.env`, `LEGACY=` suivi du dossier de l'ancienne application, celui qui contient `data` et `config`. `APP_UID` doit être le compte à qui il appartient.
2. `docker compose up -d`, puis dans DMX Play : tableau de bord, « Reprendre l'ancienne application ».
3. Arrêtez les serveurs à reprendre dans l'ancienne application, le temps de la copie.
4. Une fois la copie faite, arrêtez l'ancienne application avant de démarrer les jeux dans DMX Play : elles se disputeraient les mêmes ports. Gardez-la tant que vous n'avez pas tout vérifié.

## Mettre à jour

```sh
docker compose pull && docker compose up -d
```

Quand seules les pages ont changé, aucun jeu ne s'arrête. Quand le moteur change, chaque jeu enregistre son monde, s'arrête, puis redémarre.

Pour ne mettre à jour que les pages :

```sh
docker compose pull dmx-play-interface && docker compose up -d --no-deps dmx-play-interface
```

`main` suit la dernière version publiée. Pour rester sur une version, remplacez `main` par son numéro, `26.12.16`, dans `docker-compose.yml`, pour les deux images.

### Passer de l'image `dmx-play` à `dmx-play-interface`

Votre `docker-compose.yml` contient une ligne `engine:` ? Cette partie est pour vous.

L'image `dmx-play` n'existe plus : l'interface est maintenant `dmx-play-interface`. Votre installation continue de tourner, mais elle ne reçoit plus les nouvelles versions tant que son `docker-compose.yml` garde les anciens noms. Une seule fois, dans le dossier de DMX Play :

```sh
sed -i -e 's/^  dmx-play:/  dmx-play-interface:/; s/^  engine:/  dmx-play-engine:/' \
  -e 's/dmx-play-web/dmx-play-interface/; s/container_name: dmx-play$/container_name: dmx-play-interface/' \
  -e 's#thefrcrazy/dmx-play:#thefrcrazy/dmx-play-interface:#; /^#/s/ dmx-play\( \|$\)/ dmx-play-interface\1/g' docker-compose.yml
grep -q ' CONTAINER:' docker-compose.yml || sed -i 's/^\( *\)ORIGIN: .*/&\n\1CONTAINER: dmx-play-interface/' docker-compose.yml
docker compose pull && docker compose down --remove-orphans && docker compose up -d
```

Les jeux enregistrent leur monde, s'arrêtent (jusqu'à 3 minutes), puis redémarrent. Gardez bien `--remove-orphans` : sans lui, les anciens conteneurs restent et Docker refuse les nouveaux noms. Vos serveurs, vos comptes et vos réglages restent dans `./data`.
