# sam

[English](README.md) · [Français](README.fr.md) · [Español](README.es.md) · **Italiano** · [Deutsch](README.de.md)

Modulo NethServer 8 per [ssh-access-manager](https://github.com/stephdl/ssh-access-manager): uno strumento di audit e gestione degli accessi SSH, in esecuzione in un singolo container Linux Alpine.

## Cosa fa

ssh-access-manager esegue l'audit degli accessi SSH su un parco di server Linux senza richiedere l'accesso root per le operazioni quotidiane. Tutte le interazioni con i server remoti passano attraverso un **utente Unix non root** dedicato (`audit-collector` in modo predefinito), con una delega `sudo` minima ed esplicita.

### Come funziona l'accesso ai server remoti

Durante il provisioning viene creato un utente Unix dedicato (`audit-collector`) su ogni server remoto. Questo utente si connette tramite SSH usando una coppia di chiavi ED25519 generata all'interno del container. Gli vengono concessi i diritti `sudo` **solo** per i seguenti script, e nient'altro:

| Script | Scopo |
|---|---|
| `sam-collect` | Elenca tutte le voci di `authorized_keys` di tutti gli utenti Unix, usato per le scansioni periodiche di inventario |
| `sam-revoke` | Rimuove una chiave specifica da `authorized_keys` tramite l'impronta SHA256, con una riscrittura atomica (`mktemp` + `mv`) |
| `sam-add` | Crea un utente Unix se necessario, poi aggiunge una chiave pubblica ad `authorized_keys` con i permessi corretti |
| `sam-lock-user` | Esegue `usermod -L -s /sbin/nologin <user>`: blocca l'accesso SSH anche con una chiave valida |
| `sam-unlock-user` | Esegue `usermod -U -s /bin/bash <user>`: ripristina l'accesso normale |

Questi script sono incorporati nell'immagine del container, distribuiti su ogni host tramite SFTP e aggiornati automaticamente quando cambia il loro hash SHA256 (tracciato nel log di audit).

### Ciclo di vita delle chiavi e avvisi

- **Inventario**: alla prima scansione, tutte le chiavi esistenti vengono importate con stato `PENDING_REVIEW` e viene inviato un avviso email CRITICAL per ogni chiave sconosciuta.
- **Rilevamento delle chiavi deboli**: la conformità delle chiavi viene verificata rispetto alle raccomandazioni ANSSI (BP-099). Le chiavi `ssh-ed25519` sono sempre conformi; `ssh-rsa` richiede ≥ 4096 bit. Le chiavi non conformi sono segnalate con un badge ⚠️ nell'interfaccia.
- **Scadenza**: alle chiavi si può assegnare una data di scadenza o una durata in ore. Prima della scadenza vengono inviate due email di avviso (configurabili tramite `expire_warn_days` e `expire_warn_days_2`). Alla scadenza la revoca è automatica.
- **Rilevamento delle anomalie**: se una chiave scompare da `authorized_keys` senza passare dal sistema, o se una chiave già revocata ricompare (per esempio tramite `ssh-copy-id`), viene inviato immediatamente un avviso CRITICAL.

### Distribuzione delle chiavi

Dall'interfaccia web (scheda Accesso → Distribuire chiave SSH), gli amministratori possono distribuire una nuova chiave pubblica su qualsiasi server attivo. Il modulo raccoglie l'utente Unix di destinazione (creato se non esiste), la chiave pubblica, il server di destinazione, una scadenza facoltativa e una motivazione obbligatoria. La chiave viene poi aggiunta tramite `sam-add` e tracciata nel database con stato `ACTIVE`.

Per approfondire la progettazione tecnica, consultare il [DESIGN.md](https://github.com/stephdl/ssh-access-manager/blob/main/DESIGN.md) del progetto upstream.

**Stack**: Python 3.12 · Flask · PostgreSQL 18 · Nginx · Vue.js 3 · Supervisord · Alpine

## Installazione

Istanziare il modulo con:

```
add-module ghcr.io/stephdl/sam:latest 1
```

L'output del comando restituisce il nome dell'istanza:

```json
{"module_id": "sam1", "image_name": "sam", "image_url": "ghcr.io/stephdl/sam:latest"}
```

## Configurazione

Supponiamo che l'istanza si chiami `sam1`.

Lanciare `configure-module` con i seguenti parametri:

| Parametro | Tipo | Obbligatorio | Descrizione |
|---|---|---|---|
| `host` | string | sì | FQDN dell'applicazione, per esempio `sam.domain.org` |
| `lets_encrypt` | boolean | no | Richiede un certificato Let's Encrypt (predefinito: `false`) |
| `ssh_user` | string | no | Utente Unix creato sui server remoti per l'audit (predefinito: `audit-collector`) |

> Il reindirizzamento da HTTP a HTTPS è sempre abilitato e non può essere disabilitato: SAM è uno strumento di sicurezza e deve essere servito tramite HTTPS.

Esempio:

```
api-cli run configure-module --agent module/sam1 --data - <<EOF
{
  "host": "sam.domain.org",
  "lets_encrypt": true,
  "ssh_user": "audit-collector"
}
EOF
```

Il comando precedente:
- genera i segreti (`FLASK_SECRET_KEY`, `POSTGRES_PASSWORD`) alla prima esecuzione e li conserva in `secrets.env`
- avvia e configura l'istanza sam
- configura un virtual host Traefik per esporre l'applicazione

## Lettura della configurazione

```
api-cli run get-configuration --agent module/sam1
```

## Provisioning di un server remoto

> **Prerequisiti**: `sudo` deve essere installato e disponibile sul server remoto. Lo script di provisioning configura una delega `sudo` per `audit-collector`. Senza `sudo`, la configurazione fallisce e SAM non può raccogliere le chiavi SSH né eseguire alcuna azione su quel server.

Il provisioning di un server ha due fasi distinte:

1. **Preparazione dell'host**: creare l'utente Unix `audit-collector`, distribuire gli script di SAM e configurare la delega `sudo` sul server remoto.
2. **Registrazione nel database**: dichiarare il server in SAM perché possa essere scansionato.

Entrambe le fasi vengono eseguite in un unico passaggio, dall'interfaccia web o dallo script di supporto da CLI. SAM si connette una sola volta con un account amministrativo (root in modo predefinito), prepara l'host, genera una coppia di chiavi **dedicata a quel server** e lo registra.

### Panoramica

| Metodo | Autenticazione | Richiede la CLI di NS8? |
|---|---|---|
| [1. Interfaccia di SAM](#metodo-1-interfaccia-web-di-sam-il-più-semplice) | password di root nel modulo web | No |
| [2. `provision-server`](#metodo-2-cli-provision-server) | password di root richiesta nel terminale | Sì |

---

### Metodo 1: interfaccia web di SAM (il più semplice)

Aprire l'interfaccia web di SAM, andare in **Dashboard → + Aggiungi server** e compilare il nome host, l'indirizzo IP e le credenziali di root. SAM si connette come root, esegue lo script di provisioning e registra automaticamente il server.

**Quando usarlo**: per una configurazione rapida su una rete privata e fidata, dove è accettabile trasmettere la password di root tramite HTTPS.

> ⚠️ La password di root viene inviata attraverso il modulo web di SAM. Assicurarsi che HTTPS sia abilitato (`lets_encrypt: true` o un certificato valido).

---

### Metodo 2: CLI `provision-server`

Eseguire lo script di supporto dall'host NS8. La password viene richiesta nel terminale e passata alla procedura di provisioning. Non viene mai memorizzata.

```bash
runagent -m sam1
../bin/provision-server --hostname server-prod-01 --ip 192.168.1.100 --user root --env production --os rhel
```

Con una porta SSH non standard:

```bash
../bin/provision-server --hostname server-prod-01 --ip 192.168.1.100 --port 2222 --user root --env production --os rhel
```

Opzioni:

| Opzione | Predefinito | Descrizione |
|---|---|---|
| `--hostname` | - | Nome host del server (obbligatorio) |
| `--ip` | - | Indirizzo IP del server (obbligatorio) |
| `--user` | `root` | Utente SSH con cui connettersi |
| `--port` | `22` | Porta SSH sul server remoto |
| `--password` | - | Password SSH; richiesta se omessa |
| `--env` | `production` | Ambiente: `production`, `staging`, `lab` |
| `--os` | `other` | Famiglia del sistema operativo: `rhel`, `debian`, `ubuntu`, `alpine`, `other` |

**Quando usarlo**: per configurazioni con script o ripetibili, o quando si preferisce non digitare la password di root in un modulo web.

---

### Chiavi per server

SAM genera una coppia di chiavi ED25519 per ogni server registrato, memorizzata in `/data/keys/per-server/<server_id>.key`. La chiave pubblica di un server è visibile nell'interfaccia web nella sua pagina di dettaglio, e da lì può essere ruotata senza toccare gli altri server.


---

### Monitorare l'host NS8 stesso

> **Importante**: se si vuole che SAM monitori il nodo NS8 su cui è in esecuzione, dichiarare sempre la porta **22** per quel server, e **non** un'eventuale porta personalizzata configurata per l'accesso SSH esterno.

NS8 raccomanda di reindirizzare il traffico SSH esterno da una porta non standard (per esempio 2222) alla porta 22 con un port forward di firewalld. Vedere la [documentazione del firewall di NS8, reindirizzamento SSH](https://docs.nethserver.org/projects/ns8/en/latest/firewall.html#ssh-redirection). Questo reindirizzamento si applica solo al traffico in arrivo sulle **interfacce esterne**. Le connessioni che partono dallo stesso host (loopback o rete interna) aggirano completamente la regola: in locale `sshd` è sempre raggiungibile direttamente sulla porta **22**.

Se si dichiara la porta 2222 quando si aggiunge il nodo NS8 stesso a SAM, la connessione fallisce perché il port forward non si applica al traffico locale.

Esempio di provisioning dell'host NS8 stesso:

```bash
runagent -m sam1
../bin/provision-server --hostname ns8-node --ip 127.0.0.1 --port 22 --user root --env production --os rhel
```

Lo stesso vale quando si registra il server tramite l'interfaccia web: inserire **22** nel campo della porta, indipendentemente dalla porta esposta all'esterno.

## Panoramica del flusso di lavoro

1. **Eseguire il provisioning** di ogni server remoto (vedere sopra).
2. **Dichiarare** il server nell'interfaccia web (Dashboard → + Aggiungi server) o tramite l'API di NS8.
3. **Scansionare**: alla prima scansione, tutte le `authorized_keys` esistenti vengono importate con stato `PENDING_REVIEW` e viene inviato un avviso email CRITICAL per ogni chiave sconosciuta.
4. **Esaminare** le anomalie nell'interfaccia web (scheda Anomalie): validare le chiavi legittime o revocare quelle indesiderate.
5. Da quel momento, il modulo esegue automaticamente una scansione ogni `scan_interval_hours` ore e segnala qualsiasi modifica rilevata al di fuori del sistema.

## Concedere privilegi di amministratore a un utente distribuito

SAM può creare un utente Unix su un server remoto e inviargli una chiave SSH (tramite il modulo **Accesso → Distribuire chiave SSH**). Tuttavia, **SAM non concede alcun privilegio elevato** a quell'utente: crea un normale account senza privilegi. La concessione di sudo o di diritti amministrativi è un passaggio manuale intenzionale, che deve essere eseguito da un amministratore di sistema.

### Perché è un passaggio manuale?

La concessione automatica di privilegi equivalenti a `root` aggirerebbe il principio del privilegio minimo che SAM è progettato per far rispettare. La decisione di dare a un utente i diritti di amministratore su un server deve restare sotto un controllo umano esplicito.

### Opzione 1: accesso sudo completo (sconsigliato per la maggior parte degli utenti)

Connettersi al server di destinazione come root o con un account sudo esistente, poi aggiungere l'utente al gruppo privilegiato:

```bash
# Debian / Ubuntu
usermod -aG sudo alice

# RHEL / Rocky / CentOS / AlmaLinux
usermod -aG wheel alice
```

L'utente può quindi eseguire qualsiasi comando con `sudo`. Equivale a una delega root senza restrizioni: usarla solo per amministratori fidati.

### Opzione 2: delega sudoers granulare (consigliata)

Per un approccio più controllato, creare un file sudoers dedicato che conceda solo i comandi di cui l'utente ha realmente bisogno:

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

> **Validare sempre con `visudo -c`** prima di chiudere la sessione. Un errore di sintassi in un file sudoers può bloccare tutti gli accessi sudo sul server.

> **`NOPASSWD`, quando usarlo**: se si omette `NOPASSWD` (come sopra), ad `alice` viene chiesta **la propria password** ogni volta che esegue `sudo`. È il comportamento corretto per un account umano. `NOPASSWD` è riservato agli **account di servizio non interattivi** come `audit-collector`, dove uno script deve essere eseguito senza presidio e senza un terminale in cui inserire la password.

### Opzione 3: delegare l'accesso alle regole sudoers di un altro amministratore

Se l'utente di destinazione deve solo eseguire gli stessi comandi di un ruolo esistente, si può includere un frammento sudoers condiviso:

```bash
cat > /etc/sudoers.d/ops-team <<'EOF'
# Shared rules for the ops team (password required)
%ops ALL= /usr/bin/systemctl restart *
%ops ALL= /usr/bin/journalctl *
EOF

# Add the user to the ops group
usermod -aG ops alice
```

### Riepilogo

| Cosa fa SAM automaticamente | Cosa richiede un intervento manuale |
|---|---|
| Crea l'utente Unix sul server remoto | Aggiungere l'utente al gruppo `sudo` o `wheel` |
| Invia la chiave pubblica SSH in `authorized_keys` | Creare un file di delega sudoers |
| Traccia il ciclo di vita della chiave (scadenza, revoca) | Decidere quali comandi l'utente può eseguire come root |
| Blocca e sblocca l'account Unix | Rimuovere l'utente dai gruppi privilegiati |

## Credenziali predefinite

Dopo il primo `configure-module`, l'interfaccia web è accessibile con le seguenti credenziali predefinite:

| Nome utente | Password |
|---|---|
| `admin` | `admin` |

> **Cambiare la password immediatamente** dopo il primo accesso. Le credenziali predefinite `admin`/`admin` sono note a tutti e non devono restare attive su nessuna istanza di produzione. Usare l'interfaccia web (**Admins → Password**) o lo script `reset-password` descritto sotto.

### Reimpostare la password di un amministratore SAM dalla CLI

Funziona per qualsiasi account amministratore di SAM (accesso all'interfaccia web), indipendentemente dal ruolo. Non ha alcun effetto sugli account Linux dei server remoti. Entrare prima nell'ambiente del modulo:

```bash
runagent -m sam1
```

Poi usare lo script `reset-password`:

```bash
../bin/reset-password --username admin --password NewStr0ng#Pass!
```

| Opzione | Descrizione |
|---|---|
| `--username` | Nome utente da reimpostare (obbligatorio) |
| `--password` | Nuova password (obbligatoria) |

> Criteri per la password: almeno 8 caratteri, una lettera maiuscola, una cifra, un carattere speciale. Funziona anche se l'account è disabilitato. L'operazione viene registrata nel log di audit (`PASSWORD_RESET`).

## Ruoli e permessi

Per gli amministratori di SAM sono disponibili tre ruoli:

| Ruolo | Diritti |
|---|---|
| `sysadmin` | Accesso completo: gestione di amministratori, server, chiavi SSH, accessi e configurazione di sistema |
| `operator` | Azioni SSH: validare, revocare, distribuire chiavi, bloccare/sbloccare account Unix, avviare scansioni |
| `viewer` | Sola lettura: consultazione di tutte le viste senza alcuna azione di scrittura |

I ruoli sono applicati **lato server** (Flask restituisce 403 per le richieste non autorizzate) e **lato client** (pulsanti e moduli sono nascosti in base al ruolo).

Un `sysadmin` non può modificare il proprio ruolo. Quando si crea un account è obbligatorio un indirizzo email.

### Permessi per categoria

| Categoria | sysadmin | operator | viewer |
|---|---|---|---|
| Lettura (GET, tutte le risorse) | ✓ | ✓ | ✓ |
| Azioni SSH (validare/revocare chiavi, scansioni, distribuzione, blocco/sblocco) | ✓ | ✓ | ✗ |
| Amministrazione di sistema (server, amministratori, configurazione) | ✓ | ✗ | ✗ |
| Cambiare la propria password | ✓ | ✓ | ✓ |

### Gestire gli amministratori tramite CLI

Entrare prima nell'ambiente del modulo:

```bash
runagent -m sam1
```

Poi usare `manage.py` attraverso il container:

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

## Ciclo di vita delle chiavi

Dopo la prima scansione, tutte le chiavi trovate sono in stato `PENDING_REVIEW`. Su ogni chiave sono disponibili le seguenti azioni dall'interfaccia web (vista di dettaglio del server) o dalla CLI:

| Azione | Interfaccia web | Effetto |
|---|---|---|
| **Valida** | Scheda Anomalie | Contrassegna la chiave come `ACTIVE`: chiave legittima |
| **Revoca** | Dettaglio del server | Rimuove immediatamente la chiave da `authorized_keys` sul server remoto: motivo obbligatorio |
| **Assegna** | Dettaglio del server | Associa la chiave a un amministratore (mostrato nella colonna Proprietario) |
| **Scadenza** | Dettaglio del server | Imposta una data e ora o una durata in ore: la chiave viene revocata automaticamente alla scadenza |
| **Illimitato** | Dettaglio del server | Elimina la scadenza (visibile solo se `expires_at` è impostato) |

Prima della scadenza vengono inviate due email di avviso: a `expire_warn_days` giorni (predefinito: 7) e a `expire_warn_days_2` giorni (predefinito: 2). Entrambe le soglie sono configurabili senza riavvio da **Impostazioni → Scansione & avvisi di scadenza**.

La conformità delle chiavi viene verificata rispetto alle raccomandazioni ANSSI: `ssh-ed25519` è sempre conforme; `ssh-rsa` richiede ≥ 4096 bit. Le chiavi non conformi sono segnalate con un badge ⚠️: passare il mouse sopra per vedere il motivo.

### Azioni sulle chiavi tramite CLI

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

## Bloccare e sbloccare un account Unix

La revoca di una chiave la rimuove da `authorized_keys`, ma lascia l'account Unix attivo sul server. Se l'utente ha ancora un'altra chiave valida, può continuare a connettersi. Per bloccare **tutti** gli accessi SSH di un determinato utente:

**Tramite l'interfaccia web**: scheda Accesso → sezione **Bloccare / Sbloccare account Unix**.

| Azione | Comando remoto | Effetto |
|---|---|---|
| **Bloccare** | `usermod -L -s /sbin/nologin <user>` | Disabilita la password e blocca la shell: connessione SSH impossibile anche con una chiave valida |
| **Sbloccare** | `usermod -U -s /bin/bash <user>` | Ripristina l'account: connessione SSH di nuovo possibile con una chiave valida |

**Tramite CLI**:

```bash
podman exec sam-server python3 /app/app/manage.py access lock-user \
  --user alice --server server-prod-01

podman exec sam-server python3 /app/app/manage.py access unlock-user \
  --user alice --server server-prod-01
```

## Rilevamento delle revoche fuori banda

Se una scansione rileva che una chiave `ACTIVE` è scomparsa da `authorized_keys` senza alcuna azione registrata nel sistema (per esempio una modifica diretta da `root`, un account compromesso o una cancellazione manuale):

1. La chiave passa allo stato `REVOKED` con `revoked_automatically = true` e `revoked_by = NULL`
2. Nel log di audit viene creata una voce `ANOMALY_DETECTED`
3. Viene inviato immediatamente un **avviso email CRITICAL**
4. La chiave compare in **Anomalie → Revoche fuori sistema**

Allo stesso modo, se una chiave già revocata o scaduta **ricompare** su un server (per esempio tramite `ssh-copy-id` dopo la revoca), viene rilevata alla scansione successiva e genera anch'essa un avviso CRITICAL.

Azione consigliata: indagare sull'origine della cancellazione o della ricomparsa (accesso root diretto? account compromesso?).

## Protezione dagli attacchi brute force

SAM include una protezione integrata contro i tentativi di accesso ripetuti. Dopo N accessi falliti consecutivi dallo stesso indirizzo IP, quell'IP viene temporaneamente bannato.

- **Limite di tentativi**: configurabile tramite `login_max_attempts` (predefinito: 10)
- **Durata del ban**: configurabile tramite `login_ban_seconds` (predefinito: 300 secondi)
- **Risposta HTTP**: `429 Too Many Requests` durante il ban
- **Nessun riavvio necessario**: le modifiche hanno effetto immediato da **Impostazioni → Sicurezza** (richiede il ruolo `sysadmin`)

### Integrazione con fail2ban / CrowdSec

Ogni tentativo di accesso fallito e ogni ban vengono registrati su stdout in un formato strutturato:

```
[LOGIN_FAILED] ip=1.2.3.4 username=admin
[LOGIN_BANNED] ip=1.2.3.4 username=admin ban_seconds=300
```

Questi log sono visibili con `podman logs sam-server` e possono essere letti da fail2ban o CrowdSec per applicare ban a livello di firewall. Esempio di filtro fail2ban:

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

## Riferimento CLI (NS8)

Tutti i comandi `manage.py` devono essere eseguiti all'interno del container del modulo. Entrare prima nell'ambiente del modulo con `runagent -m sam1`, poi usare `podman exec sam-server`:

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

## Rilevamento delle impostazioni dello smarthost

> **Prerequisito**: per inviare gli avvisi email, SAM si affida interamente allo smarthost centralizzato di NethServer 8. **Se sull'istanza NS8 non è configurato alcuno smarthost, SAM non invia alcuna email** (avvisi PENDING_REVIEW, notifiche di anomalie, avvisi di scadenza). Configurare prima lo smarthost nel pannello di amministrazione di NS8, in **Impostazioni → Notifiche email**, prima di aspettarsi la consegna di email da SAM.

Le impostazioni degli avvisi email (`SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`) non fanno parte dell'input di `configure-module`. Vengono rilevate automaticamente dalla [configurazione dello smarthost](https://nethserver.github.io/ns8-core/core/smarthost/) centralizzato di NethServer 8 a ogni avvio del servizio, tramite `bin/discover-smarthost`.

Se la configurazione dello smarthost cambia mentre il modulo è in esecuzione, il gestore di eventi `events/smarthost-changed/10reload_services` riavvia automaticamente il servizio.

Il mittente è `no-reply@<domain>`, dove il dominio è il nome host senza la sua prima etichetta. Gli avvisi vengono inviati agli amministratori che hanno l'opzione **Avvisi** attiva, nella pagina **Admins** di SAM.

## Disinstallazione

```
remove-module --no-preserve sam1
```

## Test

Il runner si trova in `ns8-github-actions`, condiviso da tutti i moduli. Installarlo una volta:

    curl -o /tmp/run-ns8-tests https://raw.githubusercontent.com/NethServer/ns8-github-actions/v1/scripts/test-module.sh
    install -m 0755 -Z /tmp/run-ns8-tests ~/.local/bin

Poi, da questa directory:

    run-ns8-tests <NODE_ADDR> ghcr.io/stephdl/sam:latest

Aggiungere `RUN_UI_TESTS=true` per eseguire anche i casi con tag `ui`, che catturano le
pagine del modulo in cluster-admin nella directory `tests/outputs/browser/screenshot/`.

I test sono realizzati con [Robot Framework](https://robotframework.org/)

## Traduzioni

L'interfaccia è tradotta in inglese, francese, italiano, tedesco, spagnolo, portoghese e basco, in
`ui/public/i18n/<lang>/translation.json`. Questo README è tradotto in francese, spagnolo,
italiano e tedesco, in `README.<lang>.md`.
