# Caddy (reverse proxy, automatic HTTPS)

[Version française plus bas](#version-française)

Reverse proxy: gives your other services a name (kuma.example.com) and HTTPS, with automatic certificates.

## Details

- Recommended memory: about 50 MB
- Ports: 80 and 443 (host network)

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

No web interface: edit the Caddyfile, then run `docker compose exec -w /etc/caddy caddy caddy reload`. The Caddyfile also holds commented-out blocks for services that are not in this repository: leave them commented.

## Security

Forward only ports 80 and 443 on your router. Each domain name must point to your public IP address before you enable its block.

Texts written with the help of an AI and proofread; files checked automatically on every change.

---

## Version française

### Caddy (reverse proxy, HTTPS automatique)

Reverse proxy : donne un nom (kuma.example.com) et le HTTPS à vos autres services, avec certificats automatiques.

### Informations

- Mémoire conseillée : environ 50 Mo
- Ports : 80 et 443 (réseau de la machine)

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

Pas d'interface web : modifiez le Caddyfile, puis lancez docker compose exec -w /etc/caddy caddy caddy reload.

### Sécurité

N'ouvrez sur la box que les ports 80 et 443. Chaque nom de domaine doit pointer vers votre adresse IP publique avant d'activer le bloc.

Textes rédigés avec l'aide d'une IA et relus, fichiers contrôlés automatiquement à chaque modification.
