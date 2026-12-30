# sam

[English](README.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · **Deutsch**

NethServer-8-Modul für [ssh-access-manager](https://github.com/stephdl/ssh-access-manager): ein Werkzeug zur Prüfung und Verwaltung von SSH-Zugriffen, das in einem einzigen Alpine-Linux-Container läuft.

## Funktionsweise

ssh-access-manager prüft die SSH-Zugriffe auf einer Flotte von Linux-Servern, ohne für den täglichen Betrieb Root-Zugriff zu benötigen. Alle Interaktionen mit den entfernten Servern laufen über einen eigenen **Unix-Benutzer ohne Root-Rechte** (standardmäßig `audit-collector`) mit einer minimalen und expliziten `sudo`-Delegation.

### So funktioniert der Zugriff auf entfernte Server

Bei der Bereitstellung wird auf jedem entfernten Server ein eigener Unix-Benutzer (`audit-collector`) angelegt. Dieser Benutzer verbindet sich per SSH mit einem ED25519-Schlüsselpaar, das im Container erzeugt wird. Er erhält `sudo`-Rechte **nur** für die folgenden Skripte, für nichts anderes:

| Skript | Zweck |
|---|---|
| `sam-collect` | Listet alle `authorized_keys`-Einträge aller Unix-Benutzer auf, für die regelmäßigen Bestandsscans |
| `sam-revoke` | Entfernt einen bestimmten Schlüssel anhand seines SHA256-Fingerabdrucks aus `authorized_keys`, mit einem atomaren Neuschreiben (`mktemp` + `mv`) |
| `sam-add` | Legt bei Bedarf einen Unix-Benutzer an und fügt dann einen öffentlichen Schlüssel mit den richtigen Berechtigungen zu `authorized_keys` hinzu |
| `sam-lock-user` | Führt `usermod -L -s /sbin/nologin <user>` aus: blockiert den SSH-Zugriff auch mit einem gültigen Schlüssel |
| `sam-unlock-user` | Führt `usermod -U -s /bin/bash <user>` aus: stellt den normalen Zugriff wieder her |

Diese Skripte sind im Container-Image enthalten, werden per SFTP auf jeden Host verteilt und automatisch aktualisiert, wenn sich ihr SHA256-Hash ändert (im Audit-Protokoll nachverfolgt).

### Lebenszyklus der Schlüssel und Warnungen

- **Bestandsaufnahme**: Beim ersten Scan werden alle vorhandenen Schlüssel mit dem Status `PENDING_REVIEW` importiert, und für jeden unbekannten Schlüssel wird eine CRITICAL-Warnung per E-Mail gesendet.
- **Erkennung schwacher Schlüssel**: Die Konformität der Schlüssel wird anhand der ANSSI-Empfehlungen (BP-099) geprüft. `ssh-ed25519`-Schlüssel sind immer konform, `ssh-rsa` erfordert ≥ 4096 Bit. Nicht konforme Schlüssel werden in der Oberfläche mit einem ⚠️-Badge markiert.
- **Ablauf**: Schlüssel können ein Ablaufdatum oder eine Dauer in Stunden erhalten. Vor dem Ablauf werden zwei Warn-E-Mails gesendet (konfigurierbar über `expire_warn_days` und `expire_warn_days_2`). Beim Ablauf erfolgt der Widerruf automatisch.
- **Anomalieerkennung**: Verschwindet ein Schlüssel aus `authorized_keys`, ohne dass dies über das System geschah, oder taucht ein zuvor widerrufener Schlüssel wieder auf (z. B. über `ssh-copy-id`), wird sofort eine CRITICAL-Warnung gesendet.

### Schlüssel bereitstellen

In der Weboberfläche (Tab "Zugriff" → SSH-Schlüssel bereitstellen) können Administratoren einen neuen öffentlichen Schlüssel auf jedem aktiven Server bereitstellen. Das Formular erfasst den Ziel-Unix-Benutzer (wird angelegt, falls er nicht existiert), den öffentlichen Schlüssel, den Zielserver, einen optionalen Ablauf und eine verpflichtende Begründung. Der Schlüssel wird dann über `sam-add` hinzugefügt und in der Datenbank mit dem Status `ACTIVE` geführt.

Näheres zum technischen Aufbau steht in der [DESIGN.md](https://github.com/stephdl/ssh-access-manager/blob/main/DESIGN.md) des Upstream-Projekts.

**Stack**: Python 3.12 · Flask · PostgreSQL 18 · Nginx · Vue.js 3 · Supervisord · Alpine

## Installation

Instanziieren Sie das Modul mit:

```
add-module ghcr.io/stephdl/sam:latest 1
```

Die Ausgabe des Befehls liefert den Instanznamen:

```json
{"module_id": "sam1", "image_name": "sam", "image_url": "ghcr.io/stephdl/sam:latest"}
```

## Konfiguration

Angenommen, die Instanz heißt `sam1`.

Starten Sie `configure-module` mit den folgenden Parametern:

| Parameter | Typ | Erforderlich | Beschreibung |
|---|---|---|---|
| `host` | string | ja | FQDN der Anwendung, z. B. `sam.domain.org` |
| `lets_encrypt` | boolean | nein | Ein Let's-Encrypt-Zertifikat anfordern (Standard: `false`) |
| `ssh_user` | string | nein | Unix-Benutzer, der für das Audit auf den entfernten Servern angelegt wird (Standard: `audit-collector`) |

> Die Umleitung von HTTP auf HTTPS ist immer aktiv und kann nicht deaktiviert werden: SAM ist ein Sicherheitswerkzeug und muss über HTTPS bereitgestellt werden.

Beispiel:

```
api-cli run configure-module --agent module/sam1 --data - <<EOF
{
  "host": "sam.domain.org",
  "lets_encrypt": true,
  "ssh_user": "audit-collector"
}
EOF
```

Der obige Befehl:
- erzeugt beim ersten Lauf die Geheimnisse (`FLASK_SECRET_KEY`, `POSTGRES_PASSWORD`) und speichert sie dauerhaft in `secrets.env`
- startet und konfiguriert die sam-Instanz
- konfiguriert einen virtuellen Host in Traefik, um die Anwendung erreichbar zu machen

## Konfiguration abrufen

```
api-cli run get-configuration --agent module/sam1
```

## Einen entfernten Server bereitstellen

> **Voraussetzungen**: `sudo` muss auf dem entfernten Server installiert und verfügbar sein. Das Bereitstellungsskript richtet eine `sudo`-Delegation für `audit-collector` ein. Ohne `sudo` schlägt die Einrichtung fehl, und SAM kann weder SSH-Schlüssel erfassen noch irgendeine Aktion auf diesem Server ausführen.

Die Bereitstellung eines Servers hat zwei getrennte Phasen:

1. **Vorbereitung des Hosts**: den Unix-Benutzer `audit-collector` anlegen, die SAM-Skripte verteilen und die `sudo`-Delegation auf dem entfernten Server einrichten.
2. **Registrierung in der Datenbank**: den Server in SAM deklarieren, damit er gescannt werden kann.

Beide Phasen laufen in einem einzigen Schritt ab, entweder über die Weboberfläche oder über das CLI-Hilfsskript. SAM verbindet sich einmalig mit einem administrativen Konto (standardmäßig root), bereitet den Host vor, erzeugt ein **diesem Server vorbehaltenes** Schlüsselpaar und registriert ihn.

### Überblick

| Methode | Authentifizierung | NS8-CLI erforderlich? |
|---|---|---|
| [1. SAM-Oberfläche](#methode-1-sam-weboberfläche-am-einfachsten) | Root-Passwort im Webformular | Nein |
| [2. `provision-server`](#methode-2-provision-server-über-die-cli) | Root-Passwort wird im Terminal abgefragt | Ja |

---

### Methode 1: SAM-Weboberfläche (am einfachsten)

Öffnen Sie die SAM-Weboberfläche, gehen Sie zu **Dashboard → + Server hinzufügen** und geben Sie Hostname, IP-Adresse und Root-Zugangsdaten ein. SAM verbindet sich als root, führt das Bereitstellungsskript aus und registriert den Server automatisch.

**Wann verwenden**: für eine schnelle Einrichtung in einem vertrauenswürdigen, privaten Netzwerk, in dem die Übertragung des Root-Passworts über HTTPS akzeptabel ist.

> ⚠️ Das Root-Passwort wird über das SAM-Webformular gesendet. Stellen Sie sicher, dass HTTPS aktiviert ist (`lets_encrypt: true` oder ein gültiges Zertifikat).

---

### Methode 2: `provision-server` über die CLI

Führen Sie das Hilfsskript auf dem NS8-Host aus. Das Passwort wird in Ihrem Terminal abgefragt und an die Bereitstellungsroutine übergeben. Es wird niemals gespeichert.

```bash
runagent -m sam1
../bin/provision-server --hostname server-prod-01 --ip 192.168.1.100 --user root --env production --os rhel
```

Mit einem vom Standard abweichenden SSH-Port:

```bash
../bin/provision-server --hostname server-prod-01 --ip 192.168.1.100 --port 2222 --user root --env production --os rhel
```

Optionen:

| Option | Standard | Beschreibung |
|---|---|---|
| `--hostname` | - | Hostname des Servers (erforderlich) |
| `--ip` | - | IP-Adresse des Servers (erforderlich) |
| `--user` | `root` | SSH-Benutzer für die Verbindung |
| `--port` | `22` | SSH-Port auf dem entfernten Server |
| `--password` | - | SSH-Passwort, wird abgefragt, wenn es fehlt |
| `--env` | `production` | Umgebung: `production`, `staging`, `lab` |
| `--os` | `other` | Betriebssystemfamilie: `rhel`, `debian`, `ubuntu`, `alpine`, `other` |

**Wann verwenden**: für skriptgesteuerte oder wiederholbare Einrichtungen, oder wenn Sie das Root-Passwort lieber nicht in ein Webformular eingeben.

---

### Schlüssel pro Server

SAM erzeugt für jeden registrierten Server ein eigenes ED25519-Schlüsselpaar, gespeichert in `/data/keys/per-server/<server_id>.key`. Der öffentliche Schlüssel eines Servers ist in der Weboberfläche auf dessen Detailseite sichtbar und kann dort rotiert werden, ohne die anderen Server zu berühren.


---

### Den NS8-Host selbst überwachen

> **Wichtig**: Wenn SAM den NS8-Knoten überwachen soll, auf dem es läuft, geben Sie für diesen Server immer den Port **22** an und **nicht** einen abweichenden Port, der für den externen SSH-Zugriff konfiguriert ist.

NS8 empfiehlt, externen SSH-Verkehr von einem vom Standard abweichenden Port (z. B. 2222) mit einer firewalld-Portweiterleitung auf Port 22 umzuleiten, siehe [NS8-Firewall-Dokumentation, SSH-Umleitung](https://docs.nethserver.org/projects/ns8/en/latest/firewall.html#ssh-redirection) (auf Englisch). Diese Umleitung gilt nur für Verkehr, der auf **externen Schnittstellen** eintrifft. Verbindungen vom selben Host (Loopback oder internes Netzwerk) umgehen die Regel vollständig: `sshd` ist lokal immer direkt auf Port **22** erreichbar.

Wenn Sie beim Hinzufügen des NS8-Knotens selbst zu SAM den Port 2222 angeben, schlägt die Verbindung fehl, weil die Weiterleitung nicht für lokalen Verkehr gilt.

Beispiel für die Bereitstellung des NS8-Hosts selbst:

```bash
runagent -m sam1
../bin/provision-server --hostname ns8-node --ip 127.0.0.1 --port 22 --user root --env production --os rhel
```

Dasselbe gilt, wenn Sie den Server über die Weboberfläche registrieren: Tragen Sie **22** in das Port-Feld ein, unabhängig davon, welcher Port nach außen freigegeben ist.

## Ablauf im Überblick

1. **Stellen** Sie jeden entfernten Server bereit (siehe oben).
2. **Deklarieren** Sie den Server in der Weboberfläche (Dashboard → + Server hinzufügen) oder über die NS8-API.
3. **Scannen**: Beim ersten Scan werden alle vorhandenen `authorized_keys` mit dem Status `PENDING_REVIEW` importiert, und für jeden unbekannten Schlüssel wird eine CRITICAL-Warnung per E-Mail gesendet.
4. **Prüfen** Sie die Anomalien in der Weboberfläche (Tab "Anomalien"): Validieren Sie legitime Schlüssel oder widerrufen Sie unerwünschte.
5. Von da an scannt das Modul automatisch alle `scan_interval_hours` Stunden und warnt bei jeder Änderung, die außerhalb des Systems erkannt wird.

## Einem bereitgestellten Benutzer Administratorrechte geben

SAM kann auf einem entfernten Server einen Unix-Benutzer anlegen und ihm einen SSH-Schlüssel übertragen (über das Formular **Zugriff → SSH-Schlüssel bereitstellen**). **SAM gewährt diesem Benutzer jedoch keine erhöhten Rechte**: Es legt ein normales Konto ohne Privilegien an. Das Erteilen von sudo- oder Administratorrechten ist ein bewusster manueller Schritt, den ein Systemadministrator durchführen muss.

### Warum erfolgt das manuell?

Die automatische Vergabe von Rechten, die `root` gleichkommen, würde das Prinzip der geringsten Rechte umgehen, das SAM durchsetzen soll. Die Entscheidung, einem Benutzer Administratorrechte auf einem Server zu geben, muss unter ausdrücklicher menschlicher Kontrolle bleiben.

### Option 1: Voller sudo-Zugriff (für die meisten Benutzer nicht empfohlen)

Verbinden Sie sich als root oder mit einem vorhandenen sudo-Konto mit dem Zielserver und fügen Sie den Benutzer dann der privilegierten Gruppe hinzu:

```bash
# Debian / Ubuntu
usermod -aG sudo alice

# RHEL / Rocky / CentOS / AlmaLinux
usermod -aG wheel alice
```

Der Benutzer kann dann jeden Befehl mit `sudo` ausführen. Das entspricht einer uneingeschränkten Root-Delegation: Verwenden Sie dies nur für vertrauenswürdige Administratoren.

### Option 2: Fein abgestufte sudoers-Delegation (empfohlen)

Für einen stärker kontrollierten Ansatz legen Sie eine eigene sudoers-Datei an, die nur die Befehle erlaubt, die der Benutzer wirklich braucht:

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

> **Prüfen Sie immer mit `visudo -c`**, bevor Sie Ihre Sitzung schließen. Ein Syntaxfehler in einer sudoers-Datei kann jeglichen sudo-Zugriff auf dem Server sperren.

> **`NOPASSWD`, wann man es verwendet**: Ohne `NOPASSWD` (wie oben) wird `alice` bei jeder Ausführung von `sudo` nach **ihrem eigenen Passwort** gefragt. Das ist das richtige Verhalten für das Konto einer Person. `NOPASSWD` ist **nicht interaktiven Dienstkonten** wie `audit-collector` vorbehalten, bei denen ein Skript unbeaufsichtigt und ohne Terminal zur Passworteingabe laufen muss.

### Option 3: Die sudoers-Regeln eines anderen Administrators mitnutzen

Wenn der Zielbenutzer nur dieselben Befehle wie eine bestehende Rolle ausführen muss, können Sie ein gemeinsames sudoers-Snippet einbinden:

```bash
cat > /etc/sudoers.d/ops-team <<'EOF'
# Shared rules for the ops team (password required)
%ops ALL= /usr/bin/systemctl restart *
%ops ALL= /usr/bin/journalctl *
EOF

# Add the user to the ops group
usermod -aG ops alice
```

### Zusammenfassung

| Was SAM automatisch erledigt | Was manuell erfolgen muss |
|---|---|
| Legt den Unix-Benutzer auf dem entfernten Server an | Den Benutzer zur Gruppe `sudo` oder `wheel` hinzufügen |
| Überträgt den öffentlichen SSH-Schlüssel nach `authorized_keys` | Eine sudoers-Delegationsdatei anlegen |
| Verfolgt den Lebenszyklus der Schlüssel (Ablauf, Widerruf) | Entscheiden, welche Befehle der Benutzer als root ausführen darf |
| Sperrt und entsperrt das Unix-Konto | Den Benutzer aus privilegierten Gruppen entfernen |

## Standard-Zugangsdaten

Nach dem ersten `configure-module` ist die Weboberfläche mit den folgenden Standard-Zugangsdaten erreichbar:

| Benutzername | Passwort |
|---|---|
| `admin` | `admin` |

> **Ändern Sie das Passwort sofort** nach der ersten Anmeldung. Die Standard-Zugangsdaten `admin`/`admin` sind allgemein bekannt und dürfen auf keiner Produktivinstanz bestehen bleiben. Verwenden Sie die Weboberfläche (**Admins → Passwort**) oder das unten beschriebene Skript `reset-password`.

### Das Passwort eines SAM-Administrators über die CLI zurücksetzen

Funktioniert für jedes SAM-Administratorkonto (Anmeldung an der Weboberfläche), unabhängig von seiner Rolle. Auf die Linux-Konten auf entfernten Servern hat dies keine Auswirkung. Wechseln Sie zuerst in die Modulumgebung:

```bash
runagent -m sam1
```

Verwenden Sie dann das Skript `reset-password`:

```bash
../bin/reset-password --username admin --password NewStr0ng#Pass!
```

| Option | Beschreibung |
|---|---|
| `--username` | Zurückzusetzender Benutzername (erforderlich) |
| `--password` | Neues Passwort (erforderlich) |

> Passwortrichtlinie: mindestens 8 Zeichen, ein Großbuchstabe, eine Ziffer, ein Sonderzeichen. Funktioniert auch, wenn das Konto deaktiviert ist. Der Vorgang wird im Audit-Protokoll erfasst (`PASSWORD_RESET`).

## Rollen und Berechtigungen

Für SAM-Administratoren stehen drei Rollen zur Verfügung:

| Rolle | Rechte |
|---|---|
| `sysadmin` | Voller Zugriff: Administratoren, Server, SSH-Schlüssel, Zugriffe und Systemkonfiguration verwalten |
| `operator` | SSH-Aktionen: Schlüssel validieren, widerrufen und bereitstellen, Unix-Konten sperren/entsperren, Scans auslösen |
| `viewer` | Nur Lesen: alle Ansichten durchsehen, ohne jede Schreibaktion |

Die Rollen werden **serverseitig** (Flask antwortet bei nicht autorisierten Anfragen mit 403) und **clientseitig** (Schaltflächen und Formulare werden je nach Rolle ausgeblendet) durchgesetzt.

Ein `sysadmin` kann seine eigene Rolle nicht ändern. Beim Anlegen eines Kontos ist eine E-Mail-Adresse erforderlich.

### Berechtigungen nach Kategorie

| Kategorie | sysadmin | operator | viewer |
|---|---|---|---|
| Lesen (GET, alle Ressourcen) | ✓ | ✓ | ✓ |
| SSH-Aktionen (Schlüssel validieren/widerrufen, Scans, Bereitstellen, Sperren/Entsperren) | ✓ | ✓ | ✗ |
| Systemadministration (Server, Administratoren, Konfiguration) | ✓ | ✗ | ✗ |
| Eigenes Passwort ändern | ✓ | ✓ | ✓ |

### Administratoren über die CLI verwalten

Wechseln Sie zuerst in die Modulumgebung:

```bash
runagent -m sam1
```

Verwenden Sie dann `manage.py` über den Container:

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

## Lebenszyklus der Schlüssel

Nach dem ersten Scan haben alle gefundenen Schlüssel den Status `PENDING_REVIEW`. Die folgenden Aktionen stehen für jeden Schlüssel in der Weboberfläche (Detailansicht des Servers) oder über die CLI zur Verfügung:

| Aktion | Weboberfläche | Wirkung |
|---|---|---|
| **Validieren** | Tab "Anomalien" | Markiert den Schlüssel als `ACTIVE`, also als legitimen Schlüssel |
| **Widerrufen** | Serverdetails | Entfernt den Schlüssel sofort aus `authorized_keys` auf dem entfernten Server, eine Begründung ist erforderlich |
| **Zuweisen** | Serverdetails | Ordnet den Schlüssel einem Administrator zu (in der Spalte "Eigentümer" angezeigt) |
| **Ablauf** | Serverdetails | Legt Datum/Uhrzeit oder eine Dauer in Stunden fest, beim Ablauf wird der Schlüssel automatisch widerrufen |
| **Unbegrenzt** | Serverdetails | Löscht den Ablauf (nur sichtbar, wenn `expires_at` gesetzt ist) |

Vor dem Ablauf werden zwei Warn-E-Mails gesendet: `expire_warn_days` Tage (Standard: 7) und `expire_warn_days_2` Tage (Standard: 2) vorher. Beide Schwellenwerte sind ohne Neustart unter **Einstellungen → Scan & Ablaufwarnungen** konfigurierbar.

Die Konformität der Schlüssel wird anhand der ANSSI-Empfehlungen geprüft: `ssh-ed25519` ist immer konform, `ssh-rsa` erfordert ≥ 4096 Bit. Nicht konforme Schlüssel werden mit einem ⚠️-Badge markiert. Fahren Sie mit der Maus darüber, um den Grund zu sehen.

### Aktionen für Schlüssel über die CLI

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

## Ein Unix-Konto sperren und entsperren

Der Widerruf eines Schlüssels entfernt ihn aus `authorized_keys`, lässt das Unix-Konto auf dem Server aber aktiv. Hat der Benutzer noch einen anderen gültigen Schlüssel, kann er sich weiterhin verbinden. So blockieren Sie **jeden** SSH-Zugriff eines bestimmten Benutzers:

**Über die Weboberfläche**: Tab "Zugriff" → Abschnitt **Unix-Konto sperren / entsperren**.

| Aktion | Befehl auf dem entfernten Server | Wirkung |
|---|---|---|
| **Sperren** | `usermod -L -s /sbin/nologin <user>` | Deaktiviert das Passwort und blockiert die Shell: Eine SSH-Verbindung ist selbst mit einem gültigen Schlüssel unmöglich |
| **Entsperren** | `usermod -U -s /bin/bash <user>` | Stellt das Konto wieder her: Eine SSH-Verbindung ist mit einem gültigen Schlüssel wieder möglich |

**Über die CLI**:

```bash
podman exec sam-server python3 /app/app/manage.py access lock-user \
  --user alice --server server-prod-01

podman exec sam-server python3 /app/app/manage.py access unlock-user \
  --user alice --server server-prod-01
```

## Erkennung systemfremder Widerrufe

Stellt ein Scan fest, dass ein Schlüssel mit dem Status `ACTIVE` aus `authorized_keys` verschwunden ist, ohne dass im System eine Aktion erfasst wurde (z. B. eine direkte Bearbeitung durch `root`, ein kompromittiertes Konto oder eine manuelle Löschung):

1. Der Schlüssel erhält den Status `REVOKED` mit `revoked_automatically = true` und `revoked_by = NULL`
2. Im Audit-Protokoll wird ein Eintrag `ANOMALY_DETECTED` angelegt
3. Sofort wird eine **CRITICAL-Warnung per E-Mail** gesendet
4. Der Schlüssel erscheint unter **Anomalien → Systemfremde Widerrufe**

Ebenso gilt: Taucht ein zuvor widerrufener oder abgelaufener Schlüssel auf einem Server **wieder auf** (z. B. über `ssh-copy-id` nach dem Widerruf), wird er beim nächsten Scan erkannt und löst ebenfalls eine CRITICAL-Warnung aus.

Empfohlene Maßnahme: Untersuchen Sie die Ursache der Löschung oder des Wiederauftauchens (direkter Root-Zugriff? kompromittiertes Konto?).

## Schutz vor Brute-Force-Angriffen

SAM enthält einen integrierten Schutz gegen wiederholte Anmeldeversuche. Nach N aufeinanderfolgenden fehlgeschlagenen Anmeldungen von derselben IP-Adresse wird diese IP vorübergehend gesperrt.

- **Maximale Anzahl der Versuche**: konfigurierbar über `login_max_attempts` (Standard: 10)
- **Dauer der Sperre**: konfigurierbar über `login_ban_seconds` (Standard: 300 Sekunden)
- **HTTP-Antwort**: `429 Too Many Requests` während der Sperre
- **Kein Neustart nötig**: Änderungen unter **Einstellungen → Sicherheit** wirken sofort (erfordert die Rolle `sysadmin`)

### Anbindung an fail2ban / CrowdSec

Jeder fehlgeschlagene Anmeldeversuch und jede Sperre werden in einem strukturierten Format auf stdout protokolliert:

```
[LOGIN_FAILED] ip=1.2.3.4 username=admin
[LOGIN_BANNED] ip=1.2.3.4 username=admin ban_seconds=300
```

Diese Protokolle sind über `podman logs sam-server` sichtbar und können von fail2ban oder CrowdSec ausgewertet werden, um Sperren auf Firewall-Ebene anzuwenden. Beispiel für einen fail2ban-Filter:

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

## CLI-Referenz (NS8)

Alle `manage.py`-Befehle müssen innerhalb des Modul-Containers ausgeführt werden. Wechseln Sie zuerst mit `runagent -m sam1` in die Modulumgebung und verwenden Sie dann `podman exec sam-server`:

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

## Erkennung der Smarthost-Einstellungen

> **Voraussetzung**: SAM verlässt sich für den Versand von E-Mail-Warnungen vollständig auf den zentralen Smarthost von NethServer 8. **Ist auf Ihrer NS8-Instanz kein Smarthost konfiguriert, sendet SAM keine E-Mails** (PENDING_REVIEW-Warnungen, Anomaliemeldungen, Ablaufwarnungen). Konfigurieren Sie zuerst den Smarthost in der NS8-Verwaltungsoberfläche unter **Einstellungen → E-Mail Benachrichtigungen**, bevor Sie E-Mails von SAM erwarten.

Die Einstellungen für E-Mail-Warnungen (`SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`) gehören nicht zu den Eingaben von `configure-module`. Sie werden bei jedem Start des Dienstes über `bin/discover-smarthost` automatisch aus der zentralen [Smarthost-Konfiguration](https://nethserver.github.io/ns8-core/core/smarthost/) (auf Englisch) von NethServer 8 ermittelt.

Ändert sich die Smarthost-Konfiguration, während das Modul läuft, startet der Event-Handler `events/smarthost-changed/10reload_services` den Dienst automatisch neu.

Der Absender ist `no-reply@<domain>`. Die Domäne ist der Hostname ohne seinen ersten Teil. Die Warnungen gehen an die Administratoren, bei denen die Option **Benachrichtigungen** auf der Seite **Admins** von SAM eingeschaltet ist.

## Deinstallation

```
remove-module --no-preserve sam1
```

## Tests

Der Runner liegt in `ns8-github-actions` und wird von allen Modulen gemeinsam genutzt. Installieren Sie ihn einmalig:

    curl -o /tmp/run-ns8-tests https://raw.githubusercontent.com/NethServer/ns8-github-actions/v1/scripts/test-module.sh
    install -m 0755 -Z /tmp/run-ns8-tests ~/.local/bin

Führen Sie dann in diesem Verzeichnis aus:

    run-ns8-tests <NODE_ADDR> ghcr.io/stephdl/sam:latest

Fügen Sie `RUN_UI_TESTS=true` hinzu, um auch die mit `ui` markierten Testfälle auszuführen. Diese
erfassen die Modulseiten von cluster-admin in `tests/outputs/browser/screenshot/`.

Die Tests sind mit dem [Robot Framework](https://robotframework.org/) erstellt.

## Übersetzungen

Die Oberfläche ist in Englisch, Französisch, Italienisch, Deutsch, Spanisch, Portugiesisch und
Baskisch übersetzt, in `ui/public/i18n/<lang>/translation.json`. Dieses README ist ins
Französische, Spanische, Italienische und Deutsche übersetzt, in `README.<lang>.md`.
