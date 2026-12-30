# Uptime Kuma (monitoring and alerts)

[Version française plus bas](#version-française)

Watches your sites and services (ping, HTTP, port) and sends an alert (Telegram, email...) when one goes down.

## Details

- Recommended memory: about 150 MB
- Ports: 127.0.0.1:3001 (host network, local only)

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

The port listens on 127.0.0.1 only, so it is closed to your network. From your computer, open an SSH tunnel (`ssh -L 3001:127.0.0.1:3001 user@server`, then http://localhost:3001) or publish the service through Caddy (HTTPS).

On the first visit, the page asks you to create the admin account: do it right away.

## Security

Turn on two-factor authentication in the settings. Do not mount /var/run/docker.sock unless you need it.

Texts written with the help of an AI and proofread; files checked automatically on every change.

---

## Version française

### Uptime Kuma (surveillance et alertes)

Surveille vos sites et services (ping, HTTP, port) et envoie une alerte (Telegram, e-mail...) en cas de panne.

### Informations

- Mémoire conseillée : environ 150 Mo
- Ports : 127.0.0.1:3001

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

Le port n'écoute que sur 127.0.0.1 : il est fermé au réseau. Depuis votre ordinateur, ouvrez un tunnel SSH (`ssh -L 3001:127.0.0.1:3001 utilisateur@serveur`, puis http://localhost:3001) ou publiez le service par Caddy (HTTPS).

À la première visite, la page demande de créer le compte administrateur : faites-le tout de suite.

### Sécurité

Activez la double authentification dans les paramètres. Ne montez pas /var/run/docker.sock sans raison.

Textes rédigés avec l'aide d'une IA et relus, fichiers contrôlés automatiquement à chaque modification.
