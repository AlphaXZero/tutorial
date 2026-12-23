# Tuto : remplacer localhost par un nom (monsite.test) avec Apache

## 1. Le principe

| Élément | Rôle |
| --- | --- |
| **VirtualHost** | dit à Apache quel site afficher pour un nom donné |
| `/etc/hosts` | dit au PC à quelle adresse correspond ce nom |

## 2. Créer le site (Debian / Ubuntu)

**1. Installer Apache et créer le dossier**

```bash
sudo apt install apache2
sudo mkdir -p /var/www/monsite
sudo chown $USER: /var/www/monsite            # pour écrire dedans sans sudo
echo '<h1>Ça marche !</h1>' > /var/www/monsite/index.html
```

**2. Créer le VirtualHost**

Dans `/etc/apache2/sites-available/monsite.conf` (à ouvrir avec `sudo nano`) :

```apache
<VirtualHost *:80>
    ServerName monsite.test
    DocumentRoot /var/www/monsite

    <Directory /var/www/monsite>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/monsite_error.log
    CustomLog ${APACHE_LOG_DIR}/monsite_access.log combined
</VirtualHost>
```

**3. Activer le site**

```bash
sudo a2ensite monsite.conf
sudo a2enmod rewrite              # si le site a un .htaccess (Laravel, WordPress…)
sudo apache2ctl configtest        # doit afficher "Syntax OK"
sudo systemctl restart apache2
```

**4. Ajouter le nom dans le fichier hosts**

```bash
echo "127.0.0.1   monsite.test" | sudo tee -a /etc/hosts
```

**5. Tester**

```bash
curl http://monsite.test
```

Puis ouvrir http://monsite.test dans le navigateur.

## 3. Si Apache est dans une VM VirtualBox

Faire d'abord la partie 2 **dans la VM**. Pour ouvrir le site depuis le PC (l'hôte), tout dépend du réseau de la VM. Pour le connaître, taper `ip a` dans la VM :

| Adresse de la VM | Mode | Quoi faire |
| --- | --- | --- |
| `10.0.2.15` | NAT | une redirection de port, partie 3.1 |
| `192.168.x.x` | pont ou host-only | directement, partie 3.2 |

### 3.1 En NAT : rediriger un port

**1. Ajouter la redirection**, sur l'hôte, VM éteinte :

```bash
VBoxManage modifyvm "NomDeLaVM" --natpf1 "http,tcp,127.0.0.1,8081,,80"
VBoxManage modifyvm "NomDeLaVM" --natpf1 "ssh,tcp,127.0.0.1,2222,,22"      # pour se connecter en SSH
```

On peut aussi le faire dans VirtualBox : **Configuration**, **Réseau**, **Redirection de ports**.

Les ports sous 1024 sont réservés à root, donc on ne peut pas prendre 80. Le 8080 est souvent déjà utilisé (ici, par Dolibarr).

**2. Ajouter le nom sur l'hôte**

```bash
echo "127.0.0.1   monsite.test" | sudo tee -a /etc/hosts
```

**3. Ouvrir http://monsite.test:8081**, sans oublier `:8081`.

### 3.2 En pont ou host-only

La VM a sa propre adresse : pas besoin de redirection. Sur l'hôte, avec l'adresse de la VM :

```bash
echo "192.168.1.50   monsite.test" | sudo tee -a /etc/hosts
```

Puis ouvrir http://monsite.test. Si l'adresse de la VM change, corriger cette ligne.

**Un nom ne doit être qu'une seule fois dans `/etc/hosts`.**

### 3.3 Envoyer des fichiers dans la VM

Dans la VM, une seule fois : `sudo apt install openssh-server`. Puis sur l'hôte (en NAT) :

```bash
ssh -p 2222 user@127.0.0.1                                                    # se connecter
scp -P 2222 fichier.txt user@127.0.0.1:/home/user/                            # un fichier (-P majuscule)
rsync -avz -e "ssh -p 2222" monprojet/ user@127.0.0.1:/var/www/monsite/       # tout un dossier
```

## 4. Comment ça marche (VM en NAT)

```
 HÔTE (Ubuntu)                                    VM (Debian)
┌───────────────────────────────┐                ┌──────────────────────────┐
│ Navigateur                    │                │  Apache (port 80)        │
│  http://monsite.test:8081     │                │    │                     │
│        ▼                      │                │    ▼                     │
│ /etc/hosts                    │                │  VirtualHost             │
│  monsite.test → 127.0.0.1     │                │   ServerName monsite.test│
│        ▼                      │  redirection   │   DocumentRoot /var/www/…│
│ 127.0.0.1:8081 ───────────────┼──── NAT ──────►│  10.0.2.15:80            │
│                               │◄─── réponse ───┼────┘                     │
└───────────────────────────────┘                └──────────────────────────┘
```

1. Le PC lit `/etc/hosts` avant le DNS : `monsite.test` devient `127.0.0.1`.
2. VirtualBox écoute sur le port 8081 et envoie vers le port 80 de la VM.
3. Le navigateur a envoyé le nom demandé (`Host: monsite.test`). Apache le compare aux `ServerName` et choisit le bon dossier : plusieurs sites peuvent donc partager une seule adresse.

En production, un enregistrement DNS remplace `/etc/hosts`, et l'adresse publique du serveur remplace la redirection. La config Apache garde la même forme.

## 5. En cas de problème

| Symptôme | Cause probable |
| --- | --- |
| « Serveur introuvable » | le nom manque dans `/etc/hosts` |
| Un autre site s'affiche | site non activé, ou faute dans `ServerName` |
| 403 Forbidden | Apache n'a pas le droit de lire le dossier |
| 500 | erreur dans le code ou le `.htaccess`, ou `rewrite` pas activé |

## Commandes utiles

```bash
sudo tail -f /var/log/apache2/monsite_error.log      # lire les erreurs
sudo a2dissite monsite.conf                          # désactiver le site
sudo systemctl reload apache2                        # appliquer un changement
getent hosts monsite.test                            # voir vers quelle adresse va le nom
ss -ltn | grep 8081                                  # port libre si rien ne s'affiche
```
