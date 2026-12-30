# AdGuard Home (home DNS and ad blocking)

[Version française plus bas](#version-française)

DNS server for your home: blocks ads and trackers for every device that uses it.

## Details

- Recommended memory: 100 to 200 MB
- Ports: DNS 53 on the server IP; setup wizard 127.0.0.1:3000; interface 127.0.0.1:3080

## Start

Docker and the compose plugin must be installed. From this folder:

```bash
cp .env.exemple .env
nano .env
docker compose config -q
docker compose up -d
```

`docker compose config -q` prints nothing when the file is valid. `.env` is never published (see `.gitignore`).
The comments inside the files are in French; the variable names are explained in `.env.exemple`.

## First login

The port listens on 127.0.0.1 only, so it is closed to your network. From your computer, open an SSH tunnel (`ssh -L 3000:127.0.0.1:3000 user@server`, then http://localhost:3000) or publish the service through Caddy (HTTPS).

Open port 3000 (setup wizard), keep the suggested values (interface on port 80, DNS on port 53) and create the account. After that, the interface is on port 3080 of the server.

## Security

NEVER forward port 53 to the Internet on your router (open DNS resolvers are used in attacks). It stays reachable from your local network only.

Texts written with the help of an AI and proofread; files checked automatically on every change.

---

## Version française

### AdGuard Home (DNS familial et blocage de publicités)

Serveur DNS de la maison : bloque publicités et traqueurs pour tous les appareils qui l'utilisent.

### Informations

- Mémoire conseillée : 100 à 200 Mo
- Ports : DNS 53 sur l'IP du serveur ; assistant 127.0.0.1:3000 ; interface 127.0.0.1:3080

### Démarrer

Docker et le plugin compose doivent être installés. Depuis ce dossier :

```bash
cp .env.exemple .env
nano .env
docker compose config -q
docker compose up -d
```

`docker compose config -q` n'affiche rien quand le fichier est correct. Le fichier `.env` n'est jamais publié (voir `.gitignore`).

### Première connexion

Le port n'écoute que sur 127.0.0.1 : il est fermé au réseau. Depuis votre ordinateur, ouvrez un tunnel SSH (`ssh -L 3000:127.0.0.1:3000 utilisateur@serveur`, puis http://localhost:3000) ou publiez le service par Caddy (HTTPS).

Ouvrez le port 3000 (assistant), laissez les valeurs proposées (interface sur le port 80, DNS sur le port 53), créez le compte ; ensuite l'interface est sur le port 3080 du serveur.

### Sécurité

N'ouvrez JAMAIS le port 53 vers Internet sur votre box (un DNS ouvert sert aux attaques). Il reste accessible au réseau local seulement.

Textes rédigés avec l'aide d'une IA et relus, fichiers contrôlés automatiquement à chaque modification.
