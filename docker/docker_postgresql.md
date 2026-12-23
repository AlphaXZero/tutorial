# Tuto : installer PostgreSQL avec Docker

Avec Docker, pas besoin d'installer PostgreSQL sur le PC. Chaque projet peut avoir sa propre base, dans la version qu'il veut.

## 1. Installer Docker

Voir la partie 2 de `docker_bases.md`.

## 2. Créer le projet

```bash
mkdir -p ~/Projets/postgresql && cd ~/Projets/postgresql
nano compose.yaml
```

Dans `compose.yaml` :

```yaml
services:
  db:
    image: postgres:18
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: admin
      POSTGRES_DB: demo
    ports:
      - "127.0.0.1:5433:5432"      # port du PC : port du conteneur
    volumes:
      - db-data:/var/lib/postgresql
    restart: unless-stopped

volumes:
  db-data:
```

- `127.0.0.1:` : la base n'est accessible que depuis ce PC.
- `5433` : le port habituel est 5432, mais il est souvent déjà pris par une autre base.
- `db-data:` : le volume où sont les données. Avec PostgreSQL 17 ou moins, écrire `/var/lib/postgresql/data`.

**Le mot de passe `admin` convient pour s'entraîner.** Pour un vrai projet, en choisir un solide et le mettre dans un fichier `.env`, jamais dans Git.

## 3. Lancer la base

```bash
docker compose up -d
docker compose logs db       # doit finir par "database system is ready to accept connections"
```

## 4. Se connecter

| Depuis | Comment |
| --- | --- |
| le terminal | `docker compose exec db psql -U admin -d demo` |
| une application sur le PC | `postgresql://admin:admin@localhost:5433/demo` |
| un autre conteneur du même `compose.yaml` | `postgresql://admin:admin@db:5432/demo` |

L'adresse se lit `postgresql://utilisateur:motdepasse@machine:port/base`.

Pour la suite, voir `../tuto_postgresql.md`.

## 5. Sauvegarder et restaurer

```bash
docker compose exec -T db pg_dump -U admin --clean --if-exists demo > sauvegarde.sql      # sauvegarder
docker compose exec -T db psql -U admin -d demo < sauvegarde.sql                          # restaurer
```

La restauration remplace les tables existantes par celles de la sauvegarde.

## 6. En cas de problème

| Symptôme | Solution |
| --- | --- |
| `port is already allocated` | changer `5433` dans `ports` |
| `password authentication failed` | le mot de passe ne sert qu'à la **première** création de la base : le changer ensuite dans `compose.yaml` n'a pas d'effet |
| La base refuse de démarrer après un changement de version (17 vers 18) | revenir à l'ancienne version, sauvegarder, puis restaurer dans une base neuve |

## Commandes utiles

Depuis `~/Projets/postgresql` :

```bash
docker compose ps                # voir l'état
docker compose logs -f db        # lire les journaux
docker compose stop              # arrêter
docker compose start             # relancer
docker compose down              # supprimer le conteneur (les données restent)
docker compose down -v           # tout effacer, données comprises
```
