# sam

[English](README.md) · **Français** · [Español](README.es.md) · [Italiano](README.it.md) · [Deutsch](README.de.md)

Module NethServer 8 pour [ssh-access-manager](https://github.com/stephdl/ssh-access-manager), un outil d'audit et de gestion des accès SSH qui s'exécute dans un unique conteneur Linux Alpine.

## Ce qu'il fait

ssh-access-manager audite les accès SSH sur un parc de serveurs Linux sans exiger d'accès root pour les opérations courantes. Toutes les interactions avec les serveurs distants passent par un **utilisateur Unix non root** dédié (`audit-collector` par défaut), avec une délégation `sudo` minimale et explicite.

### Fonctionnement de l'accès aux serveurs distants

Un utilisateur Unix dédié (`audit-collector`) est créé sur chaque serveur distant lors du provisionnement. Cet utilisateur se connecte en SSH avec une paire de clés ED25519 générée dans le conteneur. Il reçoit des droits `sudo` **uniquement** pour les scripts suivants, et rien d'autre :

| Script | Rôle |
|---|---|
| `sam-collect` | Liste toutes les entrées `authorized_keys` de tous les utilisateurs Unix, pour les scans d'inventaire périodiques |
| `sam-revoke` | Retire une clé précise de `authorized_keys` à partir de son empreinte SHA256, par une réécriture atomique (`mktemp` + `mv`) |
| `sam-add` | Crée un utilisateur Unix si nécessaire, puis ajoute une clé publique à `authorized_keys` avec les bonnes permissions |
| `sam-lock-user` | Exécute `usermod -L -s /sbin/nologin <user>` : bloque l'accès SSH même avec une clé valide |
| `sam-unlock-user` | Exécute `usermod -U -s /bin/bash <user>` : rétablit l'accès normal |

Ces scripts sont embarqués dans l'image du conteneur et déployés sur chaque hôte par SFTP. Ils sont mis à jour automatiquement quand leur hachage SHA256 change (suivi dans le journal d'audit).

### Cycle de vie des clés et alertes

- **Inventaire** : au premier scan, toutes les clés existantes sont importées avec le statut `PENDING_REVIEW` et une alerte email CRITICAL est envoyée pour chaque clé inconnue.
- **Détection des clés faibles** : la conformité des clés est vérifiée selon les recommandations de l'ANSSI (BP-099). Les clés `ssh-ed25519` sont toujours conformes. Les clés `ssh-rsa` exigent ≥ 4096 bits. Les clés non conformes sont signalées par un badge ⚠️ dans l'interface.
- **Expiration** : on peut donner aux clés une date d'expiration ou une durée en heures. Deux emails d'avertissement sont envoyés avant l'expiration (configurables avec `expire_warn_days` et `expire_warn_days_2`). La révocation est automatique à l'expiration.
- **Détection d'anomalies** : si une clé disparaît de `authorized_keys` sans passer par le système, ou si une clé déjà révoquée réapparaît (par exemple avec `ssh-copy-id`), une alerte CRITICAL est envoyée immédiatement.

### Déploiement de clés

Depuis l'interface web (onglet Accès → Déployer une clé SSH), les administrateurs peuvent déployer une nouvelle clé publique sur n'importe quel serveur actif. Le formulaire recueille l'utilisateur Unix cible (créé s'il n'existe pas), la clé publique, le serveur cible, une expiration facultative et une justification obligatoire. La clé est ensuite ajoutée avec `sam-add` et suivie dans la base de données avec le statut `ACTIVE`.

Pour approfondir la conception technique, consultez le fichier [DESIGN.md](https://github.com/stephdl/ssh-access-manager/blob/main/DESIGN.md) du projet amont.

**Pile technique** : Python 3.12 · Flask · PostgreSQL 18 · Nginx · Vue.js 3 · Supervisord · Alpine

## Installation

Instanciez le module avec :

```
add-module ghcr.io/stephdl/sam:latest 1
```

La sortie de la commande renvoie le nom de l'instance :

```json
{"module_id": "sam1", "image_name": "sam", "image_url": "ghcr.io/stephdl/sam:latest"}
```

## Configuration

Supposons que l'instance s'appelle `sam1`.

Lancez `configure-module` avec les paramètres suivants :

| Paramètre | Type | Obligatoire | Description |
|---|---|---|---|
| `host` | string | oui | FQDN de l'application, par exemple `sam.domain.org` |
| `lets_encrypt` | boolean | non | Demander un certificat Let's Encrypt (par défaut : `false`) |
| `ssh_user` | string | non | Utilisateur Unix créé sur les serveurs distants pour l'audit (par défaut : `audit-collector`) |

> La redirection de HTTP vers HTTPS est toujours activée et ne peut pas être désactivée. SAM est un outil de sécurité et doit être servi en HTTPS.

Exemple :

```
api-cli run configure-module --agent module/sam1 --data - <<EOF
{
  "host": "sam.domain.org",
  "lets_encrypt": true,
  "ssh_user": "audit-collector"
}
EOF
```

La commande ci-dessus :
- génère les secrets (`FLASK_SECRET_KEY`, `POSTGRES_PASSWORD`) à la première exécution et les conserve dans `secrets.env`
- démarre et configure l'instance sam
- configure un hôte virtuel Traefik pour exposer l'application

## Obtenir la configuration

```
api-cli run get-configuration --agent module/sam1
```

## Provisionner un serveur distant

> **Prérequis** : `sudo` doit être installé et disponible sur le serveur distant. Le script de provisionnement configure une délégation `sudo` pour `audit-collector`. Sans `sudo`, l'installation échoue et SAM ne peut ni collecter les clés SSH ni effectuer la moindre action sur ce serveur.

Le provisionnement d'un serveur comporte deux phases distinctes :

1. **Préparation de l'hôte** : créer l'utilisateur Unix `audit-collector`, déployer les scripts SAM et configurer la délégation `sudo` sur le serveur distant.
2. **Enregistrement en base de données** : déclarer le serveur dans SAM pour qu'il puisse être scanné.

Les deux phases s'exécutent en une seule étape, depuis l'interface web ou avec l'utilitaire en ligne de commande. SAM se connecte une seule fois avec un compte d'administration (root par défaut), prépare l'hôte, génère une paire de clés **dédiée à ce serveur** et l'enregistre.

### Vue d'ensemble

| Méthode | Authentification | CLI NS8 requise ? |
|---|---|---|
| [1. Interface SAM](#méthode-1-interface-web-de-sam-la-plus-simple) | mot de passe root dans le formulaire web | Non |
| [2. `provision-server`](#méthode-2-la-commande-provision-server) | mot de passe root demandé dans le terminal | Oui |

---

### Méthode 1 : interface web de SAM (la plus simple)

Ouvrez l'interface web de SAM, allez dans **Dashboard → + Ajouter un serveur**, puis saisissez le nom d'hôte, l'adresse IP et les identifiants root. SAM se connecte en root, exécute le script de provisionnement et enregistre automatiquement le serveur.

**Quand l'utiliser** : mise en place rapide sur un réseau privé de confiance, où la transmission du mot de passe root en HTTPS est acceptable.

> ⚠️ Le mot de passe root est envoyé par le formulaire web de SAM. Vérifiez que HTTPS est activé (`lets_encrypt: true` ou un certificat valide).

---

### Méthode 2 : la commande `provision-server`

Exécutez le script utilitaire depuis l'hôte NS8. Le mot de passe est demandé dans votre terminal et transmis à la routine de provisionnement. Il n'est jamais stocké.

```bash
runagent -m sam1
../bin/provision-server --hostname server-prod-01 --ip 192.168.1.100 --user root --env production --os rhel
```

Avec un port SSH non standard :

```bash
../bin/provision-server --hostname server-prod-01 --ip 192.168.1.100 --port 2222 --user root --env production --os rhel
```

Options :

| Option | Valeur par défaut | Description |
|---|---|---|
| `--hostname` | - | Nom d'hôte du serveur (obligatoire) |
| `--ip` | - | Adresse IP du serveur (obligatoire) |
| `--user` | `root` | Utilisateur SSH avec lequel se connecter |
| `--port` | `22` | Port SSH du serveur distant |
| `--password` | - | Mot de passe SSH, demandé s'il est omis |
| `--env` | `production` | Environnement : `production`, `staging`, `lab` |
| `--os` | `other` | Famille de système : `rhel`, `debian`, `ubuntu`, `alpine`, `other` |

**Quand l'utiliser** : installations scriptées ou reproductibles, ou quand vous préférez ne pas saisir le mot de passe root dans un formulaire web.

---

### Clés par serveur

SAM génère une paire de clés ED25519 par serveur enregistré, stockée dans `/data/keys/per-server/<server_id>.key`. La clé publique d'un serveur est visible sur sa page de détail dans l'interface web. Sa rotation peut être lancée depuis cette page sans toucher aux autres serveurs.


---

### Surveiller l'hôte NS8 lui-même

> **Important** : si vous voulez que SAM surveille le nœud NS8 sur lequel il s'exécute, déclarez toujours le port **22** pour ce serveur, et **non** un port personnalisé configuré pour l'accès SSH externe.

NS8 recommande de rediriger le trafic SSH externe d'un port non standard (par exemple 2222) vers le port 22 avec une redirection de port firewalld. Voir la [documentation du pare-feu NS8, redirection SSH](https://docs.nethserver.org/projects/ns8/en/latest/firewall.html#ssh-redirection). Cette redirection ne s'applique qu'au trafic arrivant sur les **interfaces externes**. Les connexions venant du même hôte (boucle locale ou réseau interne) contournent entièrement la règle : en local, `sshd` est toujours joignable directement sur le port **22**.

Si vous déclarez le port 2222 en ajoutant le nœud NS8 lui-même à SAM, la connexion échoue, car la redirection ne s'applique pas au trafic local.

Exemple de provisionnement de l'hôte NS8 lui-même :

```bash
runagent -m sam1
../bin/provision-server --hostname ns8-node --ip 127.0.0.1 --port 22 --user root --env production --os rhel
```

Il en va de même pour l'enregistrement du serveur par l'interface web : saisissez **22** dans le champ du port, quel que soit le port exposé à l'extérieur.

## Déroulement général

1. **Provisionnez** chaque serveur distant (voir ci-dessus).
2. **Déclarez** le serveur dans l'interface web (Dashboard → + Ajouter un serveur) ou avec l'API NS8.
3. **Scannez** : au premier scan, toutes les entrées `authorized_keys` existantes sont importées avec le statut `PENDING_REVIEW` et une alerte email CRITICAL est envoyée pour chaque clé inconnue.
4. **Examinez** les anomalies dans l'interface web (onglet Anomalies) : validez les clés légitimes ou révoquez les clés indésirables.
5. À partir de là, le module scanne automatiquement toutes les `scan_interval_hours` heures et alerte sur tout changement détecté en dehors du système.

## Accorder des privilèges d'administration à un utilisateur déployé

SAM peut créer un utilisateur Unix sur un serveur distant et y pousser une clé SSH (avec le formulaire **Accès → Déployer une clé SSH**). Cependant, **SAM n'accorde aucun privilège élevé** à cet utilisateur : il crée un compte normal sans privilèges. L'attribution de droits sudo ou d'administration est une étape manuelle volontaire, qui doit être effectuée par un administrateur système.

### Pourquoi est-ce manuel ?

Accorder automatiquement des privilèges équivalents à `root` contournerait le principe du moindre privilège que SAM est conçu pour faire respecter. La décision de donner à un utilisateur des droits d'administration sur un serveur doit rester sous contrôle humain explicite.

### Option 1 : accès sudo complet (déconseillé pour la plupart des utilisateurs)

Connectez-vous au serveur cible en root ou avec un compte sudo existant, puis ajoutez l'utilisateur au groupe privilégié :

```bash
# Debian / Ubuntu
usermod -aG sudo alice

# RHEL / Rocky / CentOS / AlmaLinux
usermod -aG wheel alice
```

L'utilisateur peut alors exécuter n'importe quelle commande avec `sudo`. Cela équivaut à une délégation root sans restriction. Réservez-la aux administrateurs de confiance.

### Option 2 : délégation sudoers fine (recommandée)

Pour une approche mieux contrôlée, créez un fichier sudoers dédié qui n'accorde que les commandes dont l'utilisateur a réellement besoin :

```bash
# Connect to the target server, then:
cat > /etc/sudoers.d/alice <<'EOF'
# Allow alice to restart specific services only (password required)
alice ALL= /usr/bin/systemctl restart nginx
alice ALL= /usr/bin/systemctl restart myapp

# Allow alice to read logs (password required)
alice ALL= /usr/bin/journalctl -u nginx *
EOF

chmod 440 /etc/sudoers.d/alice

# Validate the file before logging out
visudo -c -f /etc/sudoers.d/alice
```

> **Validez toujours avec `visudo -c`** avant de fermer votre session. Une erreur de syntaxe dans un fichier sudoers peut bloquer tout accès sudo sur le serveur.

> **`NOPASSWD`, quand l'utiliser** : si `NOPASSWD` est omis (comme ci-dessus), `alice` doit saisir **son propre mot de passe** à chaque fois qu'elle exécute `sudo`. C'est le comportement correct pour un compte humain. `NOPASSWD` est réservé aux **comptes de service non interactifs** comme `audit-collector`, où un script doit s'exécuter sans surveillance, sans terminal pour saisir un mot de passe.

### Option 3 : déléguer les règles sudoers d'un autre administrateur

Si l'utilisateur cible a seulement besoin d'exécuter les mêmes commandes qu'un rôle existant, vous pouvez utiliser un extrait sudoers partagé :

```bash
cat > /etc/sudoers.d/ops-team <<'EOF'
# Shared rules for the ops team (password required)
%ops ALL= /usr/bin/systemctl restart *
%ops ALL= /usr/bin/journalctl *
EOF

# Add the user to the ops group
usermod -aG ops alice
```

### Récapitulatif

| Ce que SAM fait automatiquement | Ce qui exige une action manuelle |
|---|---|
| Crée l'utilisateur Unix sur le serveur distant | Ajouter l'utilisateur au groupe `sudo` ou `wheel` |
| Pousse la clé publique SSH dans `authorized_keys` | Créer un fichier de délégation sudoers |
| Suit le cycle de vie de la clé (expiration, révocation) | Décider quelles commandes l'utilisateur peut exécuter en root |
| Verrouille ou déverrouille le compte Unix | Retirer l'utilisateur des groupes privilégiés |

## Identifiants par défaut

Après le premier `configure-module`, l'interface web est accessible avec les identifiants par défaut suivants :

| Nom d'utilisateur | Mot de passe |
|---|---|
| `admin` | `admin` |

> **Changez le mot de passe immédiatement** après la première connexion. Les identifiants par défaut `admin`/`admin` sont bien connus et ne doivent rester en place sur aucune instance de production. Utilisez l'interface web (**Admins → Mot de passe**) ou le script `reset-password` ci-dessous.

### Réinitialiser le mot de passe d'un administrateur SAM en ligne de commande

Cela fonctionne pour tout compte administrateur SAM (connexion à l'interface web), quel que soit son rôle. Cela n'a aucun effet sur les comptes Linux des serveurs distants. Entrez d'abord dans l'environnement du module :

```bash
runagent -m sam1
```

Utilisez ensuite le script `reset-password` :

```bash
../bin/reset-password --username admin --password NewStr0ng#Pass!
```

| Option | Description |
|---|---|
| `--username` | Nom d'utilisateur à réinitialiser (obligatoire) |
| `--password` | Nouveau mot de passe (obligatoire) |

> Politique de mot de passe : au moins 8 caractères, une majuscule, un chiffre et un caractère spécial. La commande fonctionne même si le compte est désactivé. L'opération est enregistrée dans le journal d'audit (`PASSWORD_RESET`).

## Rôles et permissions

Trois rôles sont disponibles pour les administrateurs SAM :

| Rôle | Droits |
|---|---|
| `sysadmin` | Accès complet : gestion des administrateurs, des serveurs, des clés SSH, des accès et de la configuration du système |
| `operator` | Actions SSH : valider, révoquer et déployer des clés, verrouiller ou déverrouiller des comptes Unix, lancer des scans |
| `viewer` | Lecture seule : consulter toutes les vues sans aucune action d'écriture |

Les rôles sont appliqués **côté serveur** (Flask renvoie 403 pour les requêtes non autorisées) et **côté client** (les boutons et les formulaires sont masqués selon le rôle).

Un `sysadmin` ne peut pas modifier son propre rôle. Une adresse email est obligatoire à la création d'un compte.

### Permissions par catégorie

| Catégorie | sysadmin | operator | viewer |
|---|---|---|---|
| Lecture (GET, toutes les ressources) | ✓ | ✓ | ✓ |
| Actions SSH (validation/révocation des clés, scans, déploiement, verrouillage/déverrouillage) | ✓ | ✓ | ✗ |
| Administration du système (serveurs, administrateurs, configuration) | ✓ | ✗ | ✗ |
| Changer son propre mot de passe | ✓ | ✓ | ✓ |

### Gérer les administrateurs en ligne de commande

Entrez d'abord dans l'environnement du module :

```bash
runagent -m sam1
```

Utilisez ensuite `manage.py` à travers le conteneur :

```bash
# List all administrators
podman exec sam-server python3 /app/app/manage.py admin list

# Create a new administrator (default role: operator)
podman exec sam-server python3 /app/app/manage.py admin add \
  --username alice --email alice@example.com --password SECRET --role operator

# Promote to sysadmin
podman exec sam-server python3 /app/app/manage.py admin update alice --role sysadmin

# Demote to viewer
podman exec sam-server python3 /app/app/manage.py admin update alice --role viewer

# Disable / re-enable an account
podman exec sam-server python3 /app/app/manage.py admin disable alice
podman exec sam-server python3 /app/app/manage.py admin enable alice
```

## Cycle de vie des clés

Après le premier scan, toutes les clés découvertes ont le statut `PENDING_REVIEW`. Les actions suivantes sont disponibles sur chaque clé depuis l'interface web (vue de détail du serveur) ou en ligne de commande :

| Action | Interface web | Effet |
|---|---|---|
| **Valider** | Onglet Anomalies | Marque la clé comme `ACTIVE` : clé légitime |
| **Révoquer** | Détail du serveur | Retire immédiatement la clé de `authorized_keys` sur le serveur distant. Un motif est obligatoire |
| **Assigner** | Détail du serveur | Associe la clé à un administrateur (affiché dans la colonne Propriétaire) |
| **Expiration** | Détail du serveur | Définit une date et une heure ou une durée en heures. La clé est automatiquement révoquée à l'expiration |
| **Illimité** | Détail du serveur | Supprime l'expiration (visible uniquement si `expires_at` est défini) |

Deux emails d'avertissement sont envoyés avant l'expiration : à `expire_warn_days` jours (par défaut : 7) et à `expire_warn_days_2` jours (par défaut : 2). Les deux seuils sont configurables sans redémarrage depuis **Paramètres → Scan & alertes expiration**.

La conformité des clés est vérifiée selon les recommandations de l'ANSSI : `ssh-ed25519` est toujours conforme. `ssh-rsa` exige ≥ 4096 bits. Les clés non conformes sont signalées par un badge ⚠️. Survolez-le pour voir la raison.

### Actions sur les clés en ligne de commande

```bash
# List keys pending review
podman exec sam-server python3 /app/app/manage.py keys list --status PENDING_REVIEW

# Validate a key
podman exec sam-server python3 /app/app/manage.py keys validate SHA256:...

# Revoke a key with a reason
podman exec sam-server python3 /app/app/manage.py keys revoke SHA256:... --reason "Orphan key"

# Assign a key to an owner
podman exec sam-server python3 /app/app/manage.py keys assign SHA256:... --owner "Alice Martin"

# Set expiry (duration or date)
podman exec sam-server python3 /app/app/manage.py keys set-expiry SHA256:... --hours 24
podman exec sam-server python3 /app/app/manage.py keys set-expiry SHA256:... --date "2026-12-31 23:59"

# Remove expiry
podman exec sam-server python3 /app/app/manage.py keys remove-expiry SHA256:...
```

## Verrouiller et déverrouiller un compte Unix

La révocation d'une clé la retire de `authorized_keys` mais laisse le compte Unix actif sur le serveur. Si l'utilisateur possède une autre clé valide, il peut toujours se connecter. Pour bloquer **tout** accès SSH d'un utilisateur donné :

**Par l'interface web** : onglet Accès → section **Verrouiller / Déverrouiller un compte Unix**.

| Action | Commande distante | Effet |
|---|---|---|
| **Verrouiller** | `usermod -L -s /sbin/nologin <user>` | Désactive le mot de passe et bloque le shell. Aucune connexion SSH possible, même avec une clé valide |
| **Déverrouiller** | `usermod -U -s /bin/bash <user>` | Rétablit le compte. La connexion SSH est de nouveau possible avec une clé valide |

**En ligne de commande** :

```bash
podman exec sam-server python3 /app/app/manage.py access lock-user \
  --user alice --server server-prod-01

podman exec sam-server python3 /app/app/manage.py access unlock-user \
  --user alice --server server-prod-01
```

## Détection des révocations hors système

Un scan peut détecter qu'une clé `ACTIVE` a disparu de `authorized_keys` sans qu'aucune action soit enregistrée dans le système (par exemple une modification directe par `root`, un compte compromis ou une suppression manuelle). Dans ce cas :

1. La clé passe au statut `REVOKED` avec `revoked_automatically = true` et `revoked_by = NULL`
2. Une entrée `ANOMALY_DETECTED` est créée dans le journal d'audit
3. Une **alerte email CRITICAL** est envoyée immédiatement
4. La clé apparaît dans **Anomalies → Révocations hors système**

De même, si une clé déjà révoquée ou expirée **réapparaît** sur un serveur (par exemple avec `ssh-copy-id` après la révocation), elle est détectée au scan suivant et déclenche aussi une alerte CRITICAL.

Action recommandée : recherchez l'origine de la suppression ou de la réapparition (accès root direct ? compte compromis ?).

## Protection contre la force brute

SAM intègre une protection contre les tentatives de connexion répétées. Après N échecs de connexion consécutifs depuis la même adresse IP, cette IP est temporairement bannie.

- **Limite de tentatives** : configurable avec `login_max_attempts` (par défaut : 10)
- **Durée du bannissement** : configurable avec `login_ban_seconds` (par défaut : 300 secondes)
- **Réponse HTTP** : `429 Too Many Requests` pendant le bannissement
- **Aucun redémarrage nécessaire** : les changements prennent effet immédiatement depuis **Paramètres → Sécurité** (rôle `sysadmin` requis)

### Intégration avec fail2ban / CrowdSec

Chaque échec de connexion et chaque bannissement sont journalisés sur stdout dans un format structuré :

```
[LOGIN_FAILED] ip=1.2.3.4 username=admin
[LOGIN_BANNED] ip=1.2.3.4 username=admin ban_seconds=300
```

Ces journaux sont visibles avec `podman logs sam-server` et peuvent être exploités par fail2ban ou CrowdSec pour appliquer des bannissements au niveau du pare-feu. Exemple de filtre fail2ban :

```ini
# /etc/fail2ban/filter.d/sam.conf
[Definition]
failregex = \[LOGIN_FAILED\] ip=<HOST>
```

```ini
# /etc/fail2ban/jail.d/sam.conf
[sam]
enabled  = true
filter   = sam
backend  = systemd
journalmatch = CONTAINER_NAME=sam-server
maxretry = 5
bantime  = 3600
```

## Référence de la ligne de commande (NS8)

Toutes les commandes `manage.py` doivent être exécutées dans le conteneur du module. Entrez d'abord dans l'environnement du module avec `runagent -m sam1`, puis utilisez `podman exec sam-server` :

```bash
# Shortcut alias (optional, for the current shell session)
EXEC="podman exec sam-server python3 /app/app/manage.py"

# Servers
$EXEC servers list
$EXEC servers add --hostname HOST --ip IP --env production --os rhel
$EXEC servers scan
$EXEC servers scan --server HOST
$EXEC servers disable HOST
$EXEC servers enable HOST
$EXEC servers show HOST

# Keys
$EXEC keys list --status PENDING_REVIEW
$EXEC keys show SHA256:...
$EXEC keys search QUERY
$EXEC keys validate SHA256:...
$EXEC keys revoke SHA256:... --reason "Reason"
$EXEC keys assign SHA256:... --owner "Alice Martin"
$EXEC keys set-expiry SHA256:... --hours 24
$EXEC keys set-expiry SHA256:... --date "2026-12-31 23:59"
$EXEC keys remove-expiry SHA256:...

# Access
$EXEC access list
$EXEC access lock-user --user USER --server HOST
$EXEC access unlock-user --user USER --server HOST

# Administrators
$EXEC admin list
$EXEC admin add --username USER --email EMAIL --password PASSWORD [--role ROLE]
# ROLE: sysadmin | operator (default) | viewer
$EXEC admin update USERNAME [--email EMAIL] [--role ROLE]
$EXEC admin disable USERNAME
$EXEC admin enable USERNAME
$EXEC admin delete USERNAME
$EXEC admin reset-password USERNAME --password NEW_PASSWORD

# Audit
$EXEC audit list --action ANOMALY_DETECTED --since 2025-01-01
$EXEC audit list --server HOST

# System
$EXEC system status
$EXEC system report
```

## Découverte des réglages du smarthost

> **Prérequis** : SAM s'appuie entièrement sur le smarthost centralisé de NethServer 8 pour envoyer les alertes par email. **Si aucun smarthost n'est configuré sur votre instance NS8, SAM n'envoie aucun email** (alertes PENDING_REVIEW, notifications d'anomalies, avertissements d'expiration). Configurez d'abord le smarthost dans le panneau d'administration NS8, sous **Settings → Email notifications** (Paramètres → Notifications email), avant d'attendre la réception d'emails de SAM.

Les réglages des alertes email (`SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`) ne font pas partie des paramètres d'entrée de `configure-module`. Ils sont découverts automatiquement depuis la [configuration smarthost](https://nethserver.github.io/ns8-core/core/smarthost/) centralisée de NethServer 8, à chaque démarrage du service, par `bin/discover-smarthost`.

Si la configuration du smarthost change pendant que le module fonctionne, le gestionnaire d'événements `events/smarthost-changed/10reload_services` redémarre automatiquement le service.

L'expéditeur est `no-reply@<domain>`, où le domaine est le nom d'hôte sans sa première partie. Les alertes sont envoyées aux administrateurs dont l'option **Alertes** est activée, sur la page **Admins** de SAM.

## Désinstallation

```
remove-module --no-preserve sam1
```

## Tests

Le lanceur de tests se trouve dans `ns8-github-actions`, partagé par tous les modules. Installez-le une fois :

    curl -o /tmp/run-ns8-tests https://raw.githubusercontent.com/NethServer/ns8-github-actions/v1/scripts/test-module.sh
    install -m 0755 -Z /tmp/run-ns8-tests ~/.local/bin

Puis, depuis ce répertoire :

    run-ns8-tests <NODE_ADDR> ghcr.io/stephdl/sam:latest

Ajoutez `RUN_UI_TESTS=true` pour exécuter aussi les cas marqués `ui`, qui enregistrent des
captures d'écran des pages du module dans cluster-admin sous `tests/outputs/browser/screenshot/`.

Les tests sont réalisés avec [Robot Framework](https://robotframework.org/)

## Traductions

L'interface est traduite en anglais, français, italien, allemand, espagnol, portugais et basque,
dans `ui/public/i18n/<lang>/translation.json`. Ce README est traduit en français, espagnol,
italien et allemand, dans `README.<lang>.md`.
