# Vaultwarden (password manager)

[Version française plus bas](#version-française)

Stores your passwords and works with the Bitwarden apps and browser extensions.

## Details

- Recommended memory: about 50 MB
- Ports: 127.0.0.1:8081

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

The web vault requires HTTPS, so publish it through Caddy first (vault.your-domain). Create your account from the home page, then set SIGNUPS_ALLOWED to false and run `docker compose up -d` again.

## Security

The admin panel is disabled (no ADMIN_TOKEN). Back up the vaultwarden_data volume and test the restore.

Texts written with the help of an AI and proofread; files checked automatically on every change.

---

## Version française

### Vaultwarden (gestionnaire de mots de passe)

Gère vos mots de passe, avec les applications et extensions de navigateur Bitwarden.

### Informations

- Mémoire conseillée : environ 50 Mo
- Ports : 127.0.0.1:8081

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

Créez votre compte depuis la page d'accueil (en HTTPS), puis passez SIGNUPS_ALLOWED à false et relancez avec docker compose up -d.

### Sécurité

Le panneau d'administration est désactivé (pas de ADMIN_TOKEN). Sauvegardez le volume vaultwarden_data et testez la restauration.

Textes rédigés avec l'aide d'une IA et relus, fichiers contrôlés automatiquement à chaque modification.
