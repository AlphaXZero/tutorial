# Tuto : passer à fish

## 1. Installer et mettre par défaut

```bash
sudo apt install fish
chsh -s /usr/bin/fish     # demande le mot de passe
```

Fermer la session Ubuntu et se reconnecter, puis vérifier avec `echo $SHELL`.

Retour à bash : `chsh -s /bin/bash`

## 2. Les fichiers de config

Tout est dans `~/.config/fish/` :

| Fichier | Rôle |
| --- | --- |
| `config.fish` | les chemins (PATH), Node et les alias |
| `functions/fish_prompt.fish` | le prompt : chemin, branche Git, flèche (rouge après une erreur) |
| `functions/nvm.fish` | fait marcher `nvm`, qui est écrit pour bash |
| `functions/cu.fish` | aide-mémoire : `cu tar` |
| `functions/zed.fish` | `zed dossier` ouvre Zed et se place dans le dossier |

Appliquer un changement : `exec fish`

## 3. Le prompt court avec la flèche

Remplace `lenovo@lenovo-ThinkPad-T490s ~>` par `Bureau/Cultissime dev ❯`. La flèche est verte, ou rouge si la dernière commande a échoué.

Dans `~/.config/fish/functions/fish_prompt.fish` :

```fish
function fish_prompt --description 'Prompt court : chemin, branche Git, flèche'
    set -l last_status $status

    # Nom de la machine seulement en SSH, pour ne pas se tromper d'ordinateur
    if set -q SSH_TTY
        set_color yellow
        echo -n (prompt_hostname)' '
    end

    # Chemin depuis le dossier personnel : Bureau/Cultissime/learning
    # Au-delà de 3 dossiers, seulement les 3 derniers : …/learning/exercises/banque
    set -l where (prompt_pwd --dir-length 0 | string replace -r '^~/' '')
    set -l parts (string split -n / -- $where)
    if test (count $parts) -gt 3
        set where …/(string join / -- $parts[-3..-1])
    end
    set_color --bold cyan
    echo -n $where
    set_color normal

    # Branche Git, s'il y en a une
    set_color magenta
    echo -n (fish_git_prompt ' %s')

    # Flèche verte, rouge si la dernière commande a échoué
    if test $last_status -eq 0
        set_color green
    else
        set_color red
    end
    echo -n ' ❯ '
    set_color normal
end
```

- Changer la flèche : remplacer `❯` dans `echo -n ' ❯ '`.
- Voir plus de dossiers : changer les deux `3` (`-gt 3` et `-3..-1`).
- Retrouver le prompt d'origine : supprimer le fichier.

## 4. Ajouter un alias, une abréviation ou un chemin

Dans `config.fish` :

```fish
alias py python3
abbr -a gs git status
abbr -a cr cargo run
abbr -a cc cargo clippy
fish_add_path --global --path ~/mon/dossier/bin
```

Une abréviation est remplacée par la vraie commande quand on tape espace ou Entrée.

Pour une commande plus longue, créer une fonction. Exemple dans `~/.config/fish/functions/zed.fish` :

```fish
function zed --wraps zed --description 'Ouvre dans Zed et se place dans le dossier'
    command zed $argv
    or return

    # Chemins donnés, sans les options (-n, -a…)
    set -l paths (string match -v -- '-*' $argv)
    test (count $paths) -eq 1
    or return 0

    # fichier.rs:12:3 -> fichier.rs
    set -l target $paths[1]
    test -e "$target"
    or set target (string replace -r '(:\d+){1,2}$' '' -- $target)

    if test -d "$target"
        cd $target
    else if test -f "$target"
        cd (path dirname -- $target)
    end
    return 0
end
```

## 5. Ce qui change par rapport à bash

| bash | fish |
| --- | --- |
| `export NOM=valeur` | `set -gx NOM valeur` |
| `source .venv/bin/activate` | `source .venv/bin/activate.fish` |
| `source ~/.bashrc` | `exec fish` |

- `→` accepte la suggestion grise.
- Un script `.sh` se lance toujours avec `bash script.sh`.
- Si une commande copiée d'internet échoue : taper `bash`, la lancer, puis `exit`.
