# Tuto : installer Dolibarr avec Docker

Dolibarr tourne avec son image officielle et une base MariaDB.

## 1. Installer Docker

Voir la partie 2 de `docker_bases.md`.

## 2. Créer le projet

```bash
mkdir -p ~/Projets/dolibarr && cd ~/Projets/dolibarr
mkdir custom
nano compose.yaml
```

Dans `compose.yaml` :

```yaml
services:
  mariadb:
    image: mariadb:11.4
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: dolidb
      MYSQL_USER: dolidbuser
      MYSQL_PASSWORD: dolidbpass
    volumes:
      - dolibarr-db-data:/var/lib/mysql
    restart: unless-stopped

  web:
    image: dolibarr/dolibarr:latest
    depends_on:
      - mariadb
    ports:
      - "8080:80"
    environment:
      DOLI_DB_HOST: mariadb
      DOLI_DB_NAME: dolidb
      DOLI_DB_USER: dolidbuser
      DOLI_DB_PASSWORD: dolidbpass
      DOLI_URL_ROOT: "http://localhost:8080"
      DOLI_ADMIN_LOGIN: admin
      DOLI_ADMIN_PASSWORD: admin
      DOLI_COMPANY_NAME: "MaSociete"
      DOLI_INIT_DEMO: 0
    volumes:
      - dolibarr-documents:/var/www/documents
      - ./custom:/var/www/html/custom
    restart: unless-stopped

volumes:
  dolibarr-db-data:
  dolibarr-documents:
```

## 3. Lancer Dolibarr

```bash
docker compose up -d
docker compose logs -f web      # suivre l'installation, Ctrl+C pour quitter
```

Attendre la fin de l'installation automatique.

## 4. Se connecter

Ouvrir http://localhost:8080, avec `admin` comme identifiant et comme mot de passe.

**Changer le mot de passe dès la première connexion** : Accueil, Utilisateurs & Groupes, admin, Modifier.

## 5. Options

| Variable | Effet |
| --- | --- |
| `DOLI_INIT_DEMO: 1` | Charge des données de démo (au premier démarrage uniquement) |
| `DOLI_CRON: 1` | Active les tâches planifiées |
| `PHP_INI_UPLOAD_MAX_FILESIZE: 20M` | Augmente la taille max des fichiers envoyés |

À ajouter sous `environment`. `DOLI_INIT_DEMO` et les identifiants ne servent qu'au **premier** démarrage. Pour repartir de zéro, en effaçant toutes les données : `docker compose down -v`, puis `docker compose up -d`.

## Commandes utiles

Depuis `~/Projets/dolibarr` :

```bash
docker compose logs -f web                             # lire les journaux
docker compose restart                                 # redémarrer
docker compose down                                    # arrêter (les données restent)
docker compose pull && docker compose up -d            # mettre à jour les images
docker compose exec mariadb mariadb -u dolidbuser -pdolidbpass dolidb      # ouvrir la base
```

Le dossier `custom/` sert à ajouter des modules externes.
