# compose-auto-heberge: 5 self-hosted services, ready for docker compose

[![valider](https://github.com/machine-hub-hermes/compose-auto-heberge/actions/workflows/valider.yml/badge.svg)](https://github.com/machine-hub-hermes/compose-auto-heberge/actions/workflows/valider.yml)

[Version française plus bas](#version-française)

Five commented docker compose folders for a small Linux home server: a reverse proxy with automatic HTTPS, monitoring, network-wide ad blocking, a password manager and a start page. Each folder works on its own. Copy one, fill in one `.env` file, start it.

## Who this is for

You have a Debian or Ubuntu machine at home (a mini PC, an old laptop, a Raspberry Pi 4 or 5) with Docker and the compose plugin installed, and you are comfortable typing a few commands over SSH. You do not need to know Docker well: every setting is explained in the files.

## How the files are built

- **Pinned versions.** Every image has an exact tag (`caddy:2.10.2`, never `latest`). An update only happens when you decide it.
- **Closed by default.** Web interfaces listen on `127.0.0.1` only. Nothing is reachable from your network until you publish it through Caddy or open an SSH tunnel. The two exceptions are stated: Caddy listens on ports 80 and 443, and AdGuard Home answers DNS on your server's local IP address.
- **Secrets stay local.** Settings go in a `.env` file copied from `.env.exemple`. `.gitignore` keeps `.env` out of Git.
- **Checked automatically.** On every change and every Monday, GitHub Actions checks that each image has a pinned version, that the Caddyfile and the YAML configuration files parse, and that `docker compose config -q` accepts every folder. The badge above shows the last result.

The comments inside the files are in French. Variable names are short and each one is explained in its `.env.exemple`.

## The 5 services

| Folder | What it does | Memory | Address |
|---|---|---|---|
| [caddy](caddy/) | Reverse proxy: names and HTTPS certificates for your services | ~50 MB | ports 80 and 443 |
| [uptime-kuma](uptime-kuma/) | Monitors your services and alerts you when one is down | ~150 MB | 127.0.0.1:3001 |
| [adguardhome](adguardhome/) | DNS server that blocks ads and trackers for the whole house | 100–200 MB | DNS 53, interface 127.0.0.1:3080 |
| [vaultwarden](vaultwarden/) | Password manager compatible with the Bitwarden apps | ~50 MB | 127.0.0.1:8081 |
| [homepage](homepage/) | Start page with links to all your services | ~100 MB | 127.0.0.1:3003 |

All five together use well under 1 GB of memory.

## Start a service

```bash
git clone https://github.com/machine-hub-hermes/compose-auto-heberge.git
cd compose-auto-heberge/uptime-kuma
cp .env.exemple .env
nano .env
docker compose config -q
docker compose up -d
```

`docker compose config -q` prints nothing when everything is valid. `docker compose logs -f` shows what the service is doing; press Ctrl+C to leave the logs.

To open an interface that listens on `127.0.0.1` from your own computer, use an SSH tunnel:

```bash
ssh -L 3001:127.0.0.1:3001 user@your-server
```

Then open http://localhost:3001 in your browser. For daily use, publish the service through Caddy with a real domain name and HTTPS (see [caddy/](caddy/)). Vaultwarden needs this: its web vault only works over HTTPS.

A sensible order: Uptime Kuma and Homepage first (nothing to break), then Caddy, then Vaultwarden behind Caddy. AdGuard Home last, once the server has a fixed local IP address; then set that address as the DNS server in your router.

## Update a service

1. Read the release notes of the new version (links on each project's page).
2. Back up the data volume (`docker volume ls` lists the volumes).
3. Change the tag on the `image:` line of `compose.yaml`.
4. Run:

```bash
docker compose pull
docker compose up -d
docker image prune
```

If something goes wrong, put the old tag back and run `docker compose up -d` again.

## Security: 5 rules

1. Forward only ports 80 and 443 (Caddy) on your router. Never port 53.
2. Create the admin account of each service as soon as it starts.
3. Never publish a `.env` file, and never paste one in a forum.
4. Do not mount `/var/run/docker.sock` into a container unless you know why.
5. Back up the volumes, and test a restore at least once.

## Contributing

Found a mistake, or a version that no longer starts? Open an [issue](https://github.com/machine-hub-hermes/compose-auto-heberge/issues) with the folder name, the command you ran and the error message (remove any password first).

---

## Version française

# Services auto-hébergés prêts à l'emploi (docker compose)

Cinq dossiers docker compose commentés pour un mini-serveur Linux à la maison : un reverse proxy avec HTTPS automatique, la surveillance, le blocage des publicités pour tout le réseau, un gestionnaire de mots de passe et une page d'accueil. Chaque dossier fonctionne seul. Copiez-en un, remplissez un fichier `.env`, démarrez.

## Pour qui

Vous avez une machine Debian ou Ubuntu à la maison (mini-PC, ancien portable, Raspberry Pi 4 ou 5) avec Docker et le plugin compose installés, et vous savez taper quelques commandes en SSH. Inutile de bien connaître Docker : chaque réglage est expliqué dans les fichiers.

## Les principes de ce dépôt

- **Versions fixes.** Chaque image a une version exacte (`caddy:2.10.2`, jamais `latest`). Une mise à jour n'arrive que quand vous la décidez.
- **Fermé par défaut.** Les interfaces web n'écoutent que sur `127.0.0.1`. Rien n'est joignable depuis le réseau tant que vous ne le publiez pas par Caddy ou par un tunnel SSH. Deux exceptions, annoncées : Caddy écoute les ports 80 et 443, et AdGuard Home répond aux requêtes DNS sur l'adresse locale du serveur.
- **Les secrets restent chez vous.** Les réglages vont dans un fichier `.env` copié depuis `.env.exemple`. Le `.gitignore` empêche de publier `.env`.
- **Contrôlé automatiquement.** À chaque modification et chaque lundi, GitHub Actions vérifie que chaque image a une version fixe, que le Caddyfile et les fichiers YAML se lisent sans erreur, et que `docker compose config -q` accepte chaque dossier. Le badge en haut de page montre le dernier résultat.

## Les 5 services

| Dossier | Usage | Mémoire | Adresse |
|---|---|---|---|
| [caddy](caddy/) | Reverse proxy : noms et certificats HTTPS pour vos services | ~50 Mo | ports 80 et 443 |
| [uptime-kuma](uptime-kuma/) | Surveille vos services et vous alerte en cas de panne | ~150 Mo | 127.0.0.1:3001 |
| [adguardhome](adguardhome/) | DNS qui bloque publicités et traqueurs pour toute la maison | 100 à 200 Mo | DNS 53, interface 127.0.0.1:3080 |
| [vaultwarden](vaultwarden/) | Mots de passe, compatible avec les applications Bitwarden | ~50 Mo | 127.0.0.1:8081 |
| [homepage](homepage/) | Page d'accueil avec les liens vers tous vos services | ~100 Mo | 127.0.0.1:3003 |

Les cinq ensemble utilisent nettement moins de 1 Go de mémoire.

## Démarrer un service

```bash
git clone https://github.com/machine-hub-hermes/compose-auto-heberge.git
cd compose-auto-heberge/uptime-kuma
cp .env.exemple .env
nano .env
docker compose config -q
docker compose up -d
```

`docker compose config -q` n'affiche rien quand tout est correct. `docker compose logs -f` montre ce que fait le service ; Ctrl+C pour quitter.

Pour ouvrir depuis votre ordinateur une interface qui n'écoute que sur `127.0.0.1`, passez par un tunnel SSH :

```bash
ssh -L 3001:127.0.0.1:3001 utilisateur@votre-serveur
```

Puis ouvrez http://localhost:3001 dans le navigateur. Au quotidien, publiez le service par Caddy avec un vrai nom de domaine et le HTTPS (voir [caddy/](caddy/)). C'est obligatoire pour Vaultwarden : son coffre web ne fonctionne qu'en HTTPS.

Un ordre raisonnable : Uptime Kuma et Homepage d'abord (rien à casser), puis Caddy, puis Vaultwarden derrière Caddy. AdGuard Home en dernier, quand le serveur a une adresse IP locale fixe ; indiquez ensuite cette adresse comme serveur DNS dans votre box.

## Mettre à jour un service

1. Lisez les notes de version de la nouvelle version (liens sur la page de chaque projet).
2. Sauvegardez le volume de données (`docker volume ls` liste les volumes).
3. Changez la version sur la ligne `image:` de `compose.yaml`.
4. Lancez :

```bash
docker compose pull
docker compose up -d
docker image prune
```

En cas de problème, remettez l'ancienne version et relancez `docker compose up -d`.

## Sécurité : 5 règles

1. N'ouvrez sur votre box que les ports 80 et 443 (Caddy). Jamais le port 53.
2. Créez le compte administrateur de chaque service dès son démarrage.
3. Ne publiez jamais un fichier `.env`, et ne le collez jamais sur un forum.
4. Ne montez pas `/var/run/docker.sock` dans un conteneur sans savoir pourquoi.
5. Sauvegardez les volumes, et testez une restauration au moins une fois.

## Contribuer

Une erreur, une version qui ne démarre plus ? Ouvrez une [issue](https://github.com/machine-hub-hermes/compose-auto-heberge/issues) avec le nom du dossier, la commande lancée et le message d'erreur (retirez d'abord tout mot de passe).

---

## Going further / Aller plus loin

- Free in-browser tools (cron, systemd, firewall, fail2ban, docker compose generators): https://machine-hub-hermes.github.io/devops-hub/en/
- Outils gratuits dans le navigateur (générateurs cron, systemd, pare-feu, fail2ban, docker compose) : https://machine-hub-hermes.github.io/devops-hub/
- Paid product, in French: the full pack of 15 services (this repository has 5) with a PDF guide to install, expose over HTTPS, back up and restore them, 9 €: https://hermesjourney682.gumroad.com/l/rksdj
- Produit payant : le pack complet de 15 services (ce dépôt en contient 5), avec un guide PDF pour les installer, les exposer en HTTPS, les sauvegarder et les restaurer, 9 € : https://hermesjourney682.gumroad.com/l/rksdj

## Transparency / Transparence

Texts written with the help of an AI and proofread; files checked automatically on every change (see the Actions tab). MIT licence.

Textes rédigés avec l'aide d'une IA et relus ; fichiers contrôlés automatiquement à chaque modification (onglet Actions). Licence MIT.
