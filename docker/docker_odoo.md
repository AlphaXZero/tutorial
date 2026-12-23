# Tuto : installer Odoo 19 avec Docker

Le paquet officiel d'Odoo 19 ne supporte qu'Ubuntu 24.04. Sur 26.04, on passe par Docker, qui contient déjà tout.

## 1. Installer Docker

Voir la partie 2 de `docker_bases.md`.

## 2. Créer le projet

```bash
mkdir -p ~/Projets/odoo && cd ~/Projets/odoo
mkdir addons
nano compose.yaml
```

Dans `compose.yaml` :

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: postgres
      POSTGRES_USER: odoo
      POSTGRES_PASSWORD: odoo
    volumes:
      - odoo-db-data:/var/lib/postgresql/data
    restart: unless-stopped

  web:
    image: odoo:19
    depends_on:
      - db
    ports:
      - "8069:8069"
    environment:
      HOST: db
      USER: odoo
      PASSWORD: odoo
    volumes:
      - odoo-web-data:/var/lib/odoo
      - ./addons:/mnt/extra-addons
    restart: unless-stopped

volumes:
  odoo-db-data:
  odoo-web-data:
```

## 3. Lancer Odoo

```bash
docker compose up -d
```

Puis ouvrir http://localhost:8069.

## Commandes utiles

Depuis `~/Projets/odoo` :

```bash
docker compose logs -f web                             # lire les journaux
docker compose restart                                 # redémarrer
docker compose down                                    # arrêter (les données restent)
docker compose pull && docker compose up -d            # mettre à jour l'image
docker compose down -v                                 # tout effacer, données comprises
```
