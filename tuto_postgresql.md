# Tuto : utiliser PostgreSQL

Pour installer la base, voir `docker/docker_postgresql.md`.

## 1. Le principe

| Mot | C'est quoi ? |
| --- | --- |
| **Base** | un ensemble de tables, en général une par projet |
| **Table** | un tableau : des colonnes (nom, âge) et des lignes (une par joueur) |
| **Clé primaire** | le numéro unique de chaque ligne, en général `id` |
| **Clé étrangère** | une colonne qui contient l'`id` d'une ligne d'une autre table |
| **SQL** | le langage pour parler à la base |

## 2. Entrer dans la base

```bash
docker compose exec db psql -U admin -d demo
```

On est alors dans `psql`. **Chaque commande SQL se termine par `;`** : sans lui, `psql` attend la suite.

## 3. Exemple : des joueurs et leurs scores

**1. Créer les tables**

```sql
CREATE TABLE players (
    id         INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,   -- numéroté tout seul
    name       TEXT NOT NULL UNIQUE,                               -- obligatoire, sans doublon
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()                  -- la date du moment
);

CREATE TABLE scores (
    id        INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    player_id INTEGER NOT NULL REFERENCES players(id) ON DELETE CASCADE,
    points    INTEGER NOT NULL CHECK (points >= 0)
);
```

- `REFERENCES players(id)` : on ne peut pas ajouter un score à un joueur qui n'existe pas.
- `ON DELETE CASCADE` : si on supprime un joueur, ses scores partent avec lui.

**2. Ajouter des lignes**

```sql
INSERT INTO players (name) VALUES ('Léa'), ('Tom'), ('Zoé');
INSERT INTO scores (player_id, points) VALUES (1, 50), (1, 80), (2, 30);
```

**3. Lire**

```sql
SELECT * FROM players;                                       -- tout
SELECT name FROM players WHERE name = 'Léa';                 -- avec une condition
SELECT * FROM scores ORDER BY points DESC LIMIT 2;           -- les 2 meilleurs scores
```

Le texte s'écrit entre guillemets simples : `'Léa'`.

**4. Modifier et supprimer**

```sql
UPDATE scores SET points = 35 WHERE id = 3;
DELETE FROM players WHERE name = 'Zoé';
```

**Règle d'or : jamais de `UPDATE` ni de `DELETE` sans `WHERE`.** Sinon, toute la table est touchée. Pour être sûr, faire d'abord un `SELECT` avec le même `WHERE`.

## 4. Relier deux tables

`JOIN` met côte à côte les lignes qui vont ensemble :

```sql
SELECT players.name, scores.points
FROM scores
JOIN players ON players.id = scores.player_id;
```

`GROUP BY` fait un calcul par groupe, ici le total de chaque joueur :

```sql
SELECT players.name, COUNT(scores.id) AS games, COALESCE(SUM(scores.points), 0) AS total
FROM players
LEFT JOIN scores ON scores.player_id = players.id
GROUP BY players.id
ORDER BY total DESC;
```

`LEFT JOIN` garde aussi les joueurs sans score. `COALESCE` met 0 à la place du vide.

## 5. Changer une table

```sql
ALTER TABLE players ADD COLUMN email TEXT;             -- ajouter une colonne
ALTER TABLE players RENAME COLUMN email TO mail;       -- la renommer
ALTER TABLE players DROP COLUMN mail;                  -- la supprimer, avec ses données
```

Dans un projet, c'est souvent un outil comme Prisma qui le fait (voir `tuto_nest_vue.md`).

## 6. Essayer sans risque

Entre `BEGIN` et `COMMIT`, rien n'est définitif :

```sql
BEGIN;
DELETE FROM scores;
ROLLBACK;                 -- annuler, ou COMMIT pour garder
```

## 7. Les types courants

| Type | Pour |
| --- | --- |
| `INTEGER` | un nombre entier |
| `NUMERIC(10, 2)` | un prix, exact au centime |
| `TEXT` | du texte |
| `BOOLEAN` | vrai ou faux |
| `TIMESTAMPTZ` | une date et une heure, avec le fuseau horaire |
| `JSONB` | des données JSON |

## 8. En cas de problème

| Symptôme | Cause probable |
| --- | --- |
| Rien ne se passe après Entrée | il manque le `;` |
| `column "léa" does not exist` | guillemets doubles au lieu de simples autour d'un texte |
| `relation "players" does not exist` | mauvaise base, ou table créée avec une majuscule : écrire `"Players"` |
| `duplicate key value` | cette valeur existe déjà dans une colonne `UNIQUE` |
| `violates foreign key constraint` | la ligne liée n'existe pas dans l'autre table |

## Commandes utiles

Dans `psql` :

```
\l                 les bases
\dt                les tables
\d players         les colonnes d'une table
\x                 afficher les lignes en hauteur, pratique si elles sont larges
\i fichier.sql     lancer un fichier SQL (il doit être dans le conteneur)
\q                 sortir
```

Depuis le terminal :

```bash
docker compose exec -T db psql -U admin -d demo < fichier.sql       # lancer un fichier SQL du PC
```
