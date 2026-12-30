# sam

[English](README.md) · [Français](README.fr.md) · **Español** · [Italiano](README.it.md) · [Deutsch](README.de.md)

Módulo de NethServer 8 para [ssh-access-manager](https://github.com/stephdl/ssh-access-manager), una herramienta de auditoría y gestión de accesos SSH que se ejecuta en un único contenedor Alpine Linux.

## Qué hace

ssh-access-manager audita los accesos SSH de un parque de servidores Linux sin necesitar acceso root para las operaciones diarias. Todas las interacciones con los servidores remotos pasan por un **usuario Unix sin privilegios de root** dedicado (`audit-collector` de forma predeterminada) con una delegación `sudo` mínima y explícita.

### Cómo funciona el acceso a los servidores remotos

Durante el aprovisionamiento se crea un usuario Unix dedicado (`audit-collector`) en cada servidor remoto. Este usuario se conecta por SSH con un par de claves ED25519 generado dentro del contenedor, y recibe derechos `sudo` **solo** para los scripts siguientes, nada más:

| Script | Finalidad |
|---|---|
| `sam-collect` | Lista todas las entradas de `authorized_keys` de todos los usuarios Unix. Se usa para los escaneos periódicos de inventario |
| `sam-revoke` | Elimina una clave concreta de `authorized_keys` por su huella SHA256, mediante una reescritura atómica (`mktemp` + `mv`) |
| `sam-add` | Crea un usuario Unix si es necesario y después añade una clave pública a `authorized_keys` con los permisos correctos |
| `sam-lock-user` | Ejecuta `usermod -L -s /sbin/nologin <user>`, que bloquea el acceso SSH incluso con una clave válida |
| `sam-unlock-user` | Ejecuta `usermod -U -s /bin/bash <user>`, que restablece el acceso normal |

Estos scripts están incluidos en la imagen del contenedor, se despliegan en cada host por SFTP y se actualizan automáticamente cuando cambia su hash SHA256 (registrado en el registro de auditoría).

### Ciclo de vida de las claves y alertas

- **Inventario**: en el primer escaneo, todas las claves existentes se importan con el estado `PENDING_REVIEW` y se envía una alerta CRITICAL por correo por cada clave desconocida.
- **Detección de claves débiles**: la conformidad de las claves se comprueba según las recomendaciones de ANSSI (BP-099). Las claves `ssh-ed25519` siempre son conformes; `ssh-rsa` requiere ≥ 4096 bits. Las claves no conformes se marcan con una insignia ⚠️ en la interfaz.
- **Expiración**: se puede asignar a las claves una fecha de expiración o una duración en horas. Se envían dos correos de advertencia antes de la expiración (configurables mediante `expire_warn_days` y `expire_warn_days_2`). La revocación es automática al expirar.
- **Detección de anomalías**: si una clave desaparece de `authorized_keys` sin pasar por el sistema, o si reaparece una clave revocada anteriormente (por ejemplo, mediante `ssh-copy-id`), se envía inmediatamente una alerta CRITICAL.

### Despliegue de claves

Desde la interfaz web (pestaña Acceso → Desplegar clave SSH), los administradores pueden desplegar una nueva clave pública en cualquier servidor activo. El formulario recoge el usuario Unix de destino (se crea si no existe), la clave pública, el servidor de destino, una expiración opcional y una justificación obligatoria. Después la clave se añade mediante `sam-add` y se registra en la base de datos con el estado `ACTIVE`.

Para conocer en detalle el diseño técnico, consulte el [DESIGN.md](https://github.com/stephdl/ssh-access-manager/blob/main/DESIGN.md) del proyecto original.

**Tecnologías**: Python 3.12 · Flask · PostgreSQL 18 · Nginx · Vue.js 3 · Supervisord · Alpine

## Instalación

Cree una instancia del módulo con:

```
add-module ghcr.io/stephdl/sam:latest 1
```

La salida del comando devuelve el nombre de la instancia:

```json
{"module_id": "sam1", "image_name": "sam", "image_url": "ghcr.io/stephdl/sam:latest"}
```

## Configuración

Supongamos que la instancia se llama `sam1`.

Ejecute `configure-module` con los parámetros siguientes:

| Parámetro | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `host` | string | sí | FQDN de la aplicación, por ejemplo `sam.domain.org` |
| `lets_encrypt` | boolean | no | Solicitar un certificado Let's Encrypt (predeterminado: `false`) |
| `ssh_user` | string | no | Usuario Unix creado en los servidores remotos para la auditoría (predeterminado: `audit-collector`) |

> La redirección de HTTP a HTTPS está siempre activada y no se puede desactivar: SAM es una herramienta de seguridad y debe servirse por HTTPS.

Ejemplo:

```
api-cli run configure-module --agent module/sam1 --data - <<EOF
{
  "host": "sam.domain.org",
  "lets_encrypt": true,
  "ssh_user": "audit-collector"
}
EOF
```

El comando anterior:
- genera los secretos (`FLASK_SECRET_KEY`, `POSTGRES_PASSWORD`) en la primera ejecución y los conserva en `secrets.env`
- inicia y configura la instancia de sam
- configura un host virtual de Traefik para publicar la aplicación

## Obtener la configuración

```
api-cli run get-configuration --agent module/sam1
```

## Aprovisionar un servidor remoto

> **Requisitos previos**: `sudo` debe estar instalado y disponible en el servidor remoto. El script de aprovisionamiento configura una delegación `sudo` para `audit-collector`. Sin `sudo`, la instalación fallará y SAM no podrá recopilar las claves SSH ni realizar ninguna acción en ese servidor.

El aprovisionamiento de un servidor tiene dos fases distintas:

1. **Preparación del host**: crear el usuario Unix `audit-collector`, desplegar los scripts de SAM y configurar la delegación `sudo` en el servidor remoto.
2. **Registro en la base de datos**: declarar el servidor en SAM para que se pueda escanear.

Las dos fases se ejecutan en un solo paso, desde la interfaz web o con la herramienta de línea de comandos. SAM se conecta una sola vez con una cuenta administrativa (root de forma predeterminada), prepara el host, genera un par de claves **dedicado a ese servidor** y lo registra.

### Resumen

| Método | Autenticación | ¿Requiere la CLI de NS8? |
|---|---|---|
| [1. Interfaz de SAM](#método-1-interfaz-web-de-sam-el-más-sencillo) | contraseña root en el formulario web | No |
| [2. `provision-server`](#método-2-la-cli-provision-server) | contraseña root solicitada en el terminal | Sí |

---

### Método 1: interfaz web de SAM (el más sencillo)

Abra la interfaz web de SAM, vaya a **Panel → + Añadir servidor** e introduzca el nombre de host, la dirección IP y las credenciales root. SAM se conecta como root, ejecuta el script de aprovisionamiento y registra el servidor automáticamente.

**Cuándo usarlo**: instalación rápida en una red privada de confianza donde es aceptable transmitir la contraseña root por HTTPS.

> ⚠️ La contraseña root se envía a través del formulario web de SAM. Asegúrese de que HTTPS está activado (`lets_encrypt: true` o un certificado válido).

---

### Método 2: la CLI `provision-server`

Ejecute el script auxiliar desde el host NS8. La contraseña se solicita en el terminal y se pasa al procedimiento de aprovisionamiento; nunca se almacena.

```bash
runagent -m sam1
../bin/provision-server --hostname server-prod-01 --ip 192.168.1.100 --user root --env production --os rhel
```

Con un puerto SSH no estándar:

```bash
../bin/provision-server --hostname server-prod-01 --ip 192.168.1.100 --port 2222 --user root --env production --os rhel
```

Opciones:

| Opción | Valor predeterminado | Descripción |
|---|---|---|
| `--hostname` | - | Nombre de host del servidor (obligatorio) |
| `--ip` | - | Dirección IP del servidor (obligatoria) |
| `--user` | `root` | Usuario SSH con el que conectarse |
| `--port` | `22` | Puerto SSH del servidor remoto |
| `--password` | - | Contraseña SSH; se solicita si se omite |
| `--env` | `production` | Entorno: `production`, `staging`, `lab` |
| `--os` | `other` | Familia de sistema operativo: `rhel`, `debian`, `ubuntu`, `alpine`, `other` |

**Cuándo usarlo**: instalaciones automatizadas o repetibles, o cuando prefiere no escribir la contraseña root en un formulario web.

---

### Claves por servidor

SAM genera un par de claves ED25519 por cada servidor registrado, almacenado en `/data/keys/per-server/<server_id>.key`. La clave pública de un servidor se puede ver en su página de detalle de la interfaz web, y se puede renovar desde allí sin afectar a los demás servidores.


---

### Monitorizar el propio host NS8

> **Importante**: si quiere que SAM monitorice el nodo NS8 en el que se ejecuta, declare siempre el puerto **22** para ese servidor y **no** un puerto personalizado configurado para el acceso SSH externo.

NS8 recomienda redirigir el tráfico SSH externo desde un puerto no estándar (por ejemplo, 2222) al puerto 22 con una redirección de puertos de firewalld. Consulte la [documentación del cortafuegos de NS8, redirección SSH](https://docs.nethserver.org/projects/ns8/en/latest/firewall.html#ssh-redirection). Esta redirección solo se aplica al tráfico que llega por las **interfaces externas**. Las conexiones originadas en el mismo host (loopback o red interna) omiten la regla por completo: `sshd` siempre es accesible localmente de forma directa en el puerto **22**.

Si declara el puerto 2222 al añadir el propio nodo NS8 a SAM, la conexión fallará porque la redirección no se aplica al tráfico local.

Ejemplo: aprovisionar el propio host NS8.

```bash
runagent -m sam1
../bin/provision-server --hostname ns8-node --ip 127.0.0.1 --port 22 --user root --env production --os rhel
```

Lo mismo ocurre al registrar el servidor desde la interfaz web: introduzca **22** en el campo del puerto, sea cual sea el puerto expuesto al exterior.

## Resumen del flujo de trabajo

1. **Aprovisione** cada servidor remoto (véase más arriba).
2. **Declare** el servidor en la interfaz web (Panel → + Añadir servidor) o mediante la API de NS8.
3. **Escanee**: en el primer escaneo, todas las entradas `authorized_keys` existentes se importan con el estado `PENDING_REVIEW` y se envía una alerta CRITICAL por correo por cada clave desconocida.
4. **Revise** las anomalías en la interfaz web (pestaña Anomalías): valide las claves legítimas o revoque las no deseadas.
5. A partir de ese momento, el módulo escanea automáticamente cada `scan_interval_hours` horas y avisa de cualquier cambio detectado fuera del sistema.

## Conceder privilegios de administrador a un usuario desplegado

SAM puede crear un usuario Unix en un servidor remoto y enviarle una clave SSH (mediante el formulario **Acceso → Desplegar clave SSH**). Sin embargo, **SAM no concede ningún privilegio elevado** a ese usuario: crea una cuenta normal sin privilegios. Conceder derechos sudo o administrativos es un paso manual deliberado que debe realizar un administrador del sistema.

### ¿Por qué es manual?

Conceder automáticamente privilegios equivalentes a `root` eludiría el principio de mínimo privilegio que SAM está diseñado para aplicar. La decisión de dar a un usuario derechos de administrador en un servidor debe permanecer bajo control humano explícito.

### Opción 1: acceso sudo completo (no recomendado para la mayoría de los usuarios)

Conéctese al servidor de destino como root o con una cuenta sudo existente y añada el usuario al grupo privilegiado:

```bash
# Debian / Ubuntu
usermod -aG sudo alice

# RHEL / Rocky / CentOS / AlmaLinux
usermod -aG wheel alice
```

El usuario podrá entonces ejecutar cualquier comando con `sudo`. Esto equivale a una delegación root sin restricciones: úselo solo para administradores de confianza.

### Opción 2: delegación sudoers detallada (recomendada)

Para un enfoque más controlado, cree un archivo sudoers dedicado que conceda solo los comandos que el usuario necesita realmente:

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

> **Valide siempre con `visudo -c`** antes de cerrar la sesión. Un error de sintaxis en un archivo sudoers puede bloquear todo el acceso sudo al servidor.

> **`NOPASSWD`, cuándo usarlo**: si se omite `NOPASSWD` (como arriba), se pedirá a `alice` **su propia contraseña** cada vez que ejecute `sudo`. Este es el comportamiento correcto para una cuenta de una persona. `NOPASSWD` se reserva para **cuentas de servicio no interactivas** como `audit-collector`, donde un script debe ejecutarse de forma desatendida sin un terminal para introducir una contraseña.

### Opción 3: delegar el acceso a las reglas sudoers de otro administrador

Si el usuario de destino solo necesita ejecutar los mismos comandos que un rol existente, puede incluir un fragmento sudoers compartido:

```bash
cat > /etc/sudoers.d/ops-team <<'EOF'
# Shared rules for the ops team (password required)
%ops ALL= /usr/bin/systemctl restart *
%ops ALL= /usr/bin/journalctl *
EOF

# Add the user to the ops group
usermod -aG ops alice
```

### Resumen

| Lo que SAM hace automáticamente | Lo que requiere una acción manual |
|---|---|
| Crea el usuario Unix en el servidor remoto | Añadir el usuario al grupo `sudo` o `wheel` |
| Envía la clave pública SSH a `authorized_keys` | Crear un archivo de delegación sudoers |
| Sigue el ciclo de vida de la clave (expiración, revocación) | Decidir qué comandos puede ejecutar el usuario como root |
| Bloquea/desbloquea la cuenta Unix | Quitar el usuario de los grupos privilegiados |

## Credenciales predeterminadas

Después del primer `configure-module`, se puede acceder a la interfaz web con las credenciales predeterminadas siguientes:

| Nombre de usuario | Contraseña |
|---|---|
| `admin` | `admin` |

> **Cambie la contraseña inmediatamente** después del primer inicio de sesión. Las credenciales predeterminadas `admin`/`admin` son de sobra conocidas y no deben mantenerse en ninguna instancia de producción. Use la interfaz web (**Admins → Contraseña**) o el script `reset-password` que se describe a continuación.

### Restablecer la contraseña de un administrador de SAM desde la CLI

Funciona para cualquier cuenta de administrador de SAM (inicio de sesión en la interfaz web), sea cual sea su rol. No afecta a las cuentas Linux de los servidores remotos. Primero entre en el entorno del módulo:

```bash
runagent -m sam1
```

Después use el script `reset-password`:

```bash
../bin/reset-password --username admin --password NewStr0ng#Pass!
```

| Opción | Descripción |
|---|---|
| `--username` | Nombre del usuario que se va a restablecer (obligatorio) |
| `--password` | Nueva contraseña (obligatoria) |

> Política de contraseñas: al menos 8 caracteres, una letra mayúscula, un dígito y un carácter especial. Funciona incluso si la cuenta está desactivada. La operación queda anotada en el registro de auditoría (`PASSWORD_RESET`).

## Roles y permisos

Hay tres roles disponibles para los administradores de SAM:

| Rol | Derechos |
|---|---|
| `sysadmin` | Acceso completo: gestionar administradores, servidores, claves SSH, accesos y configuración del sistema |
| `operator` | Acciones SSH: validar, revocar y desplegar claves, bloquear/desbloquear cuentas Unix, lanzar escaneos |
| `viewer` | Solo lectura: consultar todas las vistas sin ninguna acción de escritura |

Los roles se aplican **en el servidor** (Flask devuelve 403 a las solicitudes no autorizadas) y **en el cliente** (los botones y formularios se ocultan según el rol).

Un `sysadmin` no puede modificar su propio rol. Se requiere una dirección de correo al crear una cuenta.

### Permisos por categoría

| Categoría | sysadmin | operator | viewer |
|---|---|---|---|
| Lectura (GET, todos los recursos) | ✓ | ✓ | ✓ |
| Acciones SSH (validar/revocar claves, escaneos, despliegue, bloqueo/desbloqueo) | ✓ | ✓ | ✗ |
| Administración del sistema (servidores, administradores, configuración) | ✓ | ✗ | ✗ |
| Cambiar la contraseña propia | ✓ | ✓ | ✓ |

### Gestionar administradores desde la CLI

Primero entre en el entorno del módulo:

```bash
runagent -m sam1
```

Después use `manage.py` a través del contenedor:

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

## Ciclo de vida de las claves

Después del primer escaneo, todas las claves descubiertas están en el estado `PENDING_REVIEW`. Las acciones siguientes están disponibles para cada clave desde la interfaz web (vista de detalle del servidor) o la CLI:

| Acción | Interfaz web | Efecto |
|---|---|---|
| **Validar** | Pestaña Anomalías | Marca la clave como `ACTIVE` (clave legítima) |
| **Revocar** | Detalle del servidor | Elimina inmediatamente la clave de `authorized_keys` en el servidor remoto. Se requiere un motivo |
| **Asignar** | Detalle del servidor | Asocia la clave a un administrador (se muestra en la columna Propietario) |
| **Expiración** | Detalle del servidor | Define una fecha y hora o una duración en horas. La clave se revoca automáticamente al expirar |
| **Ilimitado** | Detalle del servidor | Borra la expiración (solo visible si `expires_at` está definido) |

Se envían dos correos de advertencia antes de la expiración: a los `expire_warn_days` días (predeterminado: 7) y a los `expire_warn_days_2` días (predeterminado: 2). Ambos umbrales se pueden configurar sin reiniciar desde **Ajustes → Escaneo & alertas de expiración**.

La conformidad de las claves se comprueba según las recomendaciones de ANSSI: `ssh-ed25519` siempre es conforme; `ssh-rsa` requiere ≥ 4096 bits. Las claves no conformes se marcan con una insignia ⚠️. Pase el ratón por encima para ver el motivo.

### Acciones sobre claves desde la CLI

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

## Bloquear y desbloquear una cuenta Unix

Revocar una clave la elimina de `authorized_keys`, pero deja activa la cuenta Unix en el servidor. Si el usuario todavía tiene otra clave válida, puede seguir conectándose. Para bloquear **todo** el acceso SSH de un usuario determinado:

**Desde la interfaz web**: pestaña Acceso → sección **Bloquear / Desbloquear cuenta Unix**.

| Acción | Comando remoto | Efecto |
|---|---|---|
| **Bloquear** | `usermod -L -s /sbin/nologin <user>` | Desactiva la contraseña y bloquea el shell. La conexión SSH es imposible incluso con una clave válida |
| **Desbloquear** | `usermod -U -s /bin/bash <user>` | Restablece la cuenta. La conexión SSH vuelve a ser posible con una clave válida |

**Desde la CLI**:

```bash
podman exec sam-server python3 /app/app/manage.py access lock-user \
  --user alice --server server-prod-01

podman exec sam-server python3 /app/app/manage.py access unlock-user \
  --user alice --server server-prod-01
```

## Detección de revocaciones fuera del sistema

Si un escaneo detecta que una clave `ACTIVE` ha desaparecido de `authorized_keys` sin ninguna acción anotada en el sistema (por ejemplo, una edición directa por `root`, una cuenta comprometida o un borrado manual):

1. La clave pasa al estado `REVOKED` con `revoked_automatically = true` y `revoked_by = NULL`
2. Se crea una entrada `ANOMALY_DETECTED` en el registro de auditoría
3. Se envía inmediatamente una **alerta CRITICAL por correo**
4. La clave aparece en **Anomalías → Revocaciones fuera del sistema**

Del mismo modo, si una clave revocada o expirada anteriormente **reaparece** en un servidor (por ejemplo, mediante `ssh-copy-id` después de la revocación), se detecta en el siguiente escaneo y también genera una alerta CRITICAL.

Acción recomendada: investigue el origen de la eliminación o de la reaparición (¿acceso root directo? ¿cuenta comprometida?).

## Protección contra la fuerza bruta

SAM incluye una protección integrada contra los intentos repetidos de inicio de sesión. Después de N inicios de sesión fallidos consecutivos desde la misma dirección IP, esa IP queda bloqueada temporalmente.

- **Límite de intentos**: configurable mediante `login_max_attempts` (predeterminado: 10)
- **Duración del bloqueo**: configurable mediante `login_ban_seconds` (predeterminado: 300 segundos)
- **Respuesta HTTP**: `429 Too Many Requests` durante el bloqueo
- **Sin necesidad de reiniciar**: los cambios se aplican inmediatamente desde **Ajustes → Seguridad** (requiere el rol `sysadmin`)

### Integración con fail2ban / CrowdSec

Cada intento de inicio de sesión fallido y cada bloqueo se registran en stdout con un formato estructurado:

```
[LOGIN_FAILED] ip=1.2.3.4 username=admin
[LOGIN_BANNED] ip=1.2.3.4 username=admin ban_seconds=300
```

Estos registros se pueden ver con `podman logs sam-server`, y fail2ban o CrowdSec pueden usarlos para aplicar bloqueos en el cortafuegos. Ejemplo de filtro de fail2ban:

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

## Referencia de la CLI (NS8)

Todos los comandos `manage.py` deben ejecutarse dentro del contenedor del módulo. Primero entre en el entorno del módulo con `runagent -m sam1` y después use `podman exec sam-server`:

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

## Detección de la configuración del smarthost

> **Requisito previo**: SAM depende por completo del smarthost centralizado de NethServer 8 para enviar las alertas por correo. **Si no hay ningún smarthost configurado en su instancia de NS8, SAM no enviará ningún correo** (alertas PENDING_REVIEW, notificaciones de anomalías, advertencias de expiración). Configure primero el smarthost en el panel de administración de NS8, en **Configuración → Notificaciones de correo electrónico**, antes de esperar que SAM envíe correos.

Los ajustes de las alertas por correo (`SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`) no forman parte de la entrada de `configure-module`. Se detectan automáticamente a partir de la [configuración del smarthost](https://nethserver.github.io/ns8-core/core/smarthost/) centralizado de NethServer 8 cada vez que el servicio se inicia mediante `bin/discover-smarthost`.

Si la configuración del smarthost cambia mientras el módulo está en ejecución, el gestor de eventos `events/smarthost-changed/10reload_services` reinicia el servicio automáticamente.

El remitente es `no-reply@<domain>`, donde el dominio es el nombre de host sin su primera etiqueta. Las alertas se envían a los administradores que tienen activada la opción **Alertas**, en la página **Admins** de SAM.

## Desinstalación

```
remove-module --no-preserve sam1
```

## Pruebas

El ejecutor está en `ns8-github-actions`, compartido por todos los módulos. Instálelo una vez:

    curl -o /tmp/run-ns8-tests https://raw.githubusercontent.com/NethServer/ns8-github-actions/v1/scripts/test-module.sh
    install -m 0755 -Z /tmp/run-ns8-tests ~/.local/bin

Después, desde este directorio:

    run-ns8-tests <NODE_ADDR> ghcr.io/stephdl/sam:latest

Añada `RUN_UI_TESTS=true` para ejecutar también los casos con la etiqueta `ui`, que capturan las
páginas del módulo en cluster-admin en `tests/outputs/browser/screenshot/`.

Las pruebas están hechas con [Robot Framework](https://robotframework.org/)

## Traducciones

La interfaz está traducida al inglés, francés, italiano, alemán, español, portugués y euskera, en
`ui/public/i18n/<lang>/translation.json`. Este README está traducido al francés, español,
italiano y alemán, en `README.<lang>.md`.
