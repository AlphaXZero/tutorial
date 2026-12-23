# Tuto : les bases de Docker

## 1. Le principe

Docker lance une application avec tout ce dont elle a besoin, isolée du reste du PC.

| Mot | C'est quoi ? |
| --- | --- |
| **Image** | le modèle, prêt à lancer (`postgres:17`, `odoo:19`) |
| **Conteneur** | une image en train de tourner. On peut le jeter et le recréer. |
| **Volume** | l'endroit où vivent les données. Il reste quand le conteneur est supprimé. |
| **Dockerfile** | la recette pour fabriquer sa propre image |
| **Compose** | un fichier `compose.yaml` qui lance plusieurs conteneurs ensemble (site + base de données) |

## 2. Installer

Le script officiel, pour un PC de développement :

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER      # pour ne plus écrire sudo devant docker
```

Fermer la session et se reconnecter, puis vérifier avec `docker run --rm hello-world`.

## 3. Exemple : une page Node et une base PostgreSQL

Dans un dossier vide, créer ces trois fichiers.

**1. Le site**, `server.js` :

```js
const http = require("node:http");

http
  .createServer((req, res) => res.end(`Base de données : ${process.env.DB_HOST}\n`))
  .listen(3000);
```

**2. La recette de son image**, `Dockerfile` :

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY server.js .
CMD ["node", "server.js"]
```

**3. Les deux conteneurs**, `compose.yaml` :

```yaml
services:
  web:
    build: .
    ports:
      - "127.0.0.1:3000:3000"      # port du PC : port du conteneur
    environment:
      DB_HOST: db                  # entre conteneurs, on utilise le nom du service
    depends_on:
      - db

  db:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: secret
    volumes:
      - db-data:/var/lib/postgresql/data

volumes:
  db-data:
```

**4. Lancer**, puis ouvrir http://localhost:3000 :

```bash
docker compose up -d --build
```

- `127.0.0.1:` devant le port : le site n'est visible que depuis ce PC. Sans lui, tout le réseau peut s'y connecter.
- `db-data:` est un volume géré par Docker. `./dossier:` serait un dossier du PC.
- Les vrais mots de passe vont dans un fichier `.env`, jamais dans Git.

## 4. En cas de problème

| Symptôme | Solution |
| --- | --- |
| `permission denied … docker.sock` | s'ajouter au groupe `docker` et se reconnecter |
| `port is already allocated` | un autre conteneur a ce port : changer le premier nombre dans `ports` |
| Le conteneur s'arrête tout de suite | lire `docker compose logs web` |
| Le changement de code ne se voit pas | ajouter `--build` |

Ports déjà utilisés sur ce PC : 80 (Apache), 3000 et 5432 (CasePrompt), 8069 (Odoo), 8080 (Dolibarr).

## Commandes utiles

Depuis le dossier du `compose.yaml` :

```bash
docker compose up -d             # démarrer
docker compose ps                # voir l'état
docker compose logs -f web       # lire les journaux
docker compose exec web sh       # entrer dans un conteneur
docker compose down              # arrêter (les données restent)
docker compose down -v           # tout effacer, données comprises
```

De n'importe où :

```bash
docker ps -a                     # tous les conteneurs, même arrêtés
docker volume ls                 # les volumes
docker system df                 # la place utilisée
docker image prune               # enlever les vieilles images sans nom
```

**Toujours regarder à quoi sert un volume avant de le supprimer : c'est là que sont les bases de données.**
