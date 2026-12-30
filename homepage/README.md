# Homepage (start page for your services)

[Version française plus bas](#version-française)

Customisable start page: links to all your services, machine resources, bookmarks.

## Details

- Recommended memory: about 100 MB
- Ports: 127.0.0.1:3003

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

The port listens on 127.0.0.1 only, so it is closed to your network. From your computer, open an SSH tunnel (`ssh -L 3003:127.0.0.1:3003 user@server`, then http://localhost:3003) or publish the service through Caddy (HTTPS).

No account: edit the files in config/ (mostly services.yaml); the page updates by itself.

## Security

Put your addresses in HOTES_AUTORISES in .env (it fills HOMEPAGE_ALLOWED_HOSTS), otherwise the page refuses access. Do not mount /var/run/docker.sock unless you need it, and keep API keys out of files you publish.

Texts written with the help of an AI and proofread; files checked automatically on every change.

---

## Version française

### Homepage (page d'accueil de vos services)

Page d'accueil personnalisable : liens vers tous vos services, ressources de la machine, favoris.

### Informations

- Mémoire conseillée : environ 100 Mo
- Ports : 127.0.0.1:3003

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

Le port n'écoute que sur 127.0.0.1 : il est fermé au réseau. Depuis votre ordinateur, ouvrez un tunnel SSH (`ssh -L 3003:127.0.0.1:3003 utilisateur@serveur`, puis http://localhost:3003) ou publiez le service par Caddy (HTTPS).

Pas de compte : modifiez les fichiers du dossier config/ (services.yaml surtout), l'affichage se met à jour tout seul.

### Sécurité

Renseignez HOTES_AUTORISES dans .env (variable HOMEPAGE_ALLOWED_HOSTS) avec vos adresses (sinon la page refuse l'accès). Ne montez pas /var/run/docker.sock sans raison et ne mettez pas de clés d'API dans des fichiers que vous publiez.

Textes rédigés avec l'aide d'une IA et relus, fichiers contrôlés automatiquement à chaque modification.
