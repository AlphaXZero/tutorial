# Tuto : les agents IA

## 1. Le principe

| Mot | C'est quoi ? |
| --- | --- |
| **Chat** | une IA qui répond à une question |
| **Agent** | une IA qui agit sur le PC : on lui donne un but, elle lit, écrit, lance des commandes et vérifie (Claude Code, Codex) |
| **Sous-agent** | un deuxième agent, lancé par le premier pour une tâche précise. Il a un regard neuf, mais consomme plus. |

## 2. Bien s'en servir

- **Donner un but vérifiable** : « les tests passent » plutôt que « améliore ça ».
- **Demander un plan d'abord** pour une grosse tâche.
- **Un sujet par discussion.** Ce qui doit durer va dans un fichier.
- **Avoir des tests et une CI** : ils montrent si l'agent a cassé quelque chose.
- **Faire relire le code dans une nouvelle discussion** : l'agent y est plus critique.

**Règle d'or : on ne fusionne que ce qu'on sait expliquer.** L'IA a l'air aussi sûre d'elle quand elle se trompe.

## 3. Les fichiers de Claude Code

| Fichier | Rôle | Chargé |
| --- | --- | --- |
| `CLAUDE.md` | les consignes du projet | à chaque discussion |
| `.claude/skills/nom/SKILL.md` | une procédure (début de séance, livraison) | quand elle sert |
| `.claude/agents/nom.md` | un sous-agent spécialisé (relecture) | quand il est appelé |
| `.claude/settings.json` | les permissions et les actions automatiques | toujours |

Dans `CLAUDE.md`, mettre comment il doit travailler, le style de code à suivre et les commandes pour lancer et tester le projet. Le garder **court** : plus il est long, moins il est bien suivi.

`AGENTS.md` joue le même rôle pour d'autres outils, comme Codex. Pour n'écrire les consignes qu'une fois, les mettre dedans, et écrire seulement ceci dans `CLAUDE.md` :

```
@AGENTS.md
```

## 4. Bloquer vraiment une action

Une consigne peut être oubliée, une permission non. Dans `.claude/settings.json` :

```json
{
  "permissions": {
    "ask": ["Edit(exercises/**)"]
  }
}
```

`ask` : il doit demander avant. `deny` : c'est interdit.

## 5. Garder la mémoire du projet

| Fichier | Contenu |
| --- | --- |
| `docs/status.md` | où en est le projet |
| `docs/tickets/` | les tâches à faire |
| `docs/journal/` | ce qui a été fait |
| `docs/decisions/` | les choix et les règles communes, avec leur raison |

Dire dans `CLAUDE.md` lesquels lire au début et mettre à jour à la fin.

## 6. Ajouter des outils : les serveurs MCP

Un serveur MCP donne des outils à l'agent : une base de données, GitHub, un navigateur. N'ajouter que des serveurs de confiance.

```bash
claude mcp add --transport http nom https://exemple.com/mcp     # serveur en ligne
claude mcp add nom -- commande argument                         # serveur sur le PC
claude mcp list                                                 # voir les serveurs
```
