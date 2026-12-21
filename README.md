# BLACKLIST-SSH

Liste d'adresses IP bannies après des tentatives de connexion SSH suspectes, alimentée automatiquement par un VPS protégé par [Fail2ban](https://github.com/fail2ban/fail2ban).

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `blacklist.txt` | Une adresse IP par ligne, triée, sans doublon |
| `README.md` | Cette documentation |

## Fonctionnement

1. Fail2ban surveille le port SSH du serveur (jail `sshd`) et bannit temporairement les IP qui échouent trop souvent à se connecter.
2. Un script (`blacklist-push.sh`) s'exécute chaque minute et repère les nouvelles IP bannies.
3. Dès qu'il y a **au moins 5 nouvelles IP**, il les ajoute à `blacklist.txt`, crée un commit puis fait un `git push` vers ce dépôt.
4. Une IP déjà présente dans la liste n'est jamais ajoutée deux fois.

L'authentification avec GitHub se fait par une clé de déploiement (Deploy key) limitée à ce dépôt, avec droit d'écriture.

## Utiliser la liste

### Avec Fail2ban (bannissement permanent)

Dans `/etc/fail2ban/jail.local`, ajoute une jail dont le bannissement ne se termine jamais :

```ini
[sshd-permanent]
enabled  = true
filter   = sshd
backend  = polling
logpath  = /dev/null
port     = ssh
bantime  = -1
```

Redémarre Fail2ban, puis charge la liste :

```bash
sudo systemctl restart fail2ban
curl -fsSL https://raw.githubusercontent.com/psydrmic/BLACKLIST-SSH/main/blacklist.txt \
  | sudo xargs -n1 fail2ban-client set sshd-permanent banip
```

Si le dépôt est privé, clone-le plutôt avec `git` et utilise `xargs -a blacklist.txt`.

Pour vérifier :

```bash
sudo fail2ban-client status sshd-permanent
```

Pour débannir une IP :

```bash
sudo fail2ban-client set sshd-permanent unbanip 1.2.3.4
```

### Avec UFW

```bash
while read -r ip; do sudo ufw deny from "$ip" to any port 22; done < blacklist.txt
```

Remplace `22` par ton port SSH si tu l'as changé.

## Avertissements

- Une adresse IP peut changer de propriétaire, ou être partagée entre plusieurs abonnés (réseaux cellulaires, par exemple). Relis la liste avant de l'appliquer, surtout si tu te connais toi-même depuis une IP dynamique.
- Ces IP sont bloquées uniquement pour SSH, pas pour les autres services du serveur.
- Cette liste est fournie telle quelle, sans garantie. Les IP y sont ajoutées automatiquement et ne sont pas vérifiées une à une.

## Mise en place sur un serveur

1. Installer Fail2ban et activer la jail `sshd`.
2. Créer une clé SSH dédiée et l'ajouter dans **Settings → Deploy keys** de ce dépôt, avec **Allow write access**.
3. Cloner le dépôt dans `/opt/BLACKLIST-SSH`.
4. Installer le script `blacklist-push.sh` dans `/usr/local/bin/` (`chmod 700`).
5. Planifier son exécution chaque minute avec `/etc/cron.d/blacklist-ssh` :

```
* * * * * root /usr/local/bin/blacklist-push.sh >> /var/log/blacklist-push.log 2>&1
```
