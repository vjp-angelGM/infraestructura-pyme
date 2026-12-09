# Estrategia de copias de seguridad

> **Ubicación en el repositorio:** `docs/04-instalacion/backups.md`
> **Responsable del documento:** Documentalista de operaciones
> **Estado:** Versión 1.0
> **Documentos relacionados:** [Diseño](../02-diseno.md) · [Base de datos](base-de-datos.md) · [SSH y firewall](ssh-firewall.md) · [Monitorización](monitorizacion.md) · [Operación](../05-operacion.md) · [Recuperación ante desastres](../06-recuperacion.md)

---

## Índice

1. [Objetivo y alcance](#1-objetivo-y-alcance)
2. [Requisitos y objetivos de recuperación](#2-requisitos-y-objetivos-de-recuperación)
3. [Estrategia general](#3-estrategia-general)
4. [Arquitectura de la solución](#4-arquitectura-de-la-solución)
5. [Preparación del entorno](#5-preparación-del-entorno)
6. [Script de copia de seguridad](#6-script-de-copia-de-seguridad)
7. [Automatización con cron](#7-automatización-con-cron)
8. [Política de rotación y retención](#8-política-de-rotación-y-retención)
9. [Sincronización remota con rsync](#9-sincronización-remota-con-rsync)
10. [Verificación de las copias](#10-verificación-de-las-copias)
11. [Procedimiento de restauración](#11-procedimiento-de-restauración)
12. [Integración con la monitorización](#12-integración-con-la-monitorización)
13. [Seguridad de las copias](#13-seguridad-de-las-copias)
14. [Calendario de pruebas](#14-calendario-de-pruebas)
15. [Resolución de problemas](#15-resolución-de-problemas)
16. [Checklist de implantación](#16-checklist-de-implantación)
17. [Historial de cambios](#17-historial-de-cambios)

---

## 1. Objetivo y alcance

Este documento define y describe **cómo se realizan, almacenan, rotan, verifican y restauran** las copias de seguridad de la infraestructura LAMP de la PYME.

### 1.1 Qué se copia

| Elemento | Ruta / origen | Método | Criticidad |
|---|---|---|---|
| Base de datos de la web | `web_pyme` (MySQL/MariaDB) | `mysqldump` | Alta |
| Base de datos de gestión interna | `gestion_interna` (MySQL/MariaDB) | `mysqldump` | Crítica |
| Ficheros de la web | `/var/www/` | `tar` + gzip | Alta |
| Configuración de Apache | `/etc/apache2/` | `tar` + gzip | Media |
| Configuración de PHP | `/etc/php/` | `tar` + gzip | Media |
| Configuración de MySQL/MariaDB | `/etc/mysql/` | `tar` + gzip | Media |
| Configuración de SSH y UFW | `/etc/ssh/`, `/etc/ufw/` | `tar` + gzip | Media |
| Scripts propios y tareas programadas | `/opt/backup-pyme/`, `/etc/cron.d/` | `tar` + gzip | Media |

### 1.2 Qué NO se copia

- El sistema operativo completo (se reinstala siguiendo esta documentación).
- Paquetes instalados (se reinstalan con `apt`).
- Ficheros temporales, cachés y logs rotados.

> **Nota:** La reconstrucción del servidor desde cero está descrita en [06-recuperacion.md](../06-recuperacion.md). Las copias de este documento aportan los **datos y la configuración** necesarios para esa reconstrucción.

---

## 2. Requisitos y objetivos de recuperación

Valores acordados con el cliente tras el [análisis de requisitos](../01-analisis.md):

| Concepto | Definición | Objetivo |
|---|---|---|
| **RPO** (Recovery Point Objective) | Máxima pérdida de datos aceptable | **24 horas** |
| **RTO** (Recovery Time Objective) | Tiempo máximo para restablecer el servicio | **4 horas** |
| **Frecuencia de copia** | Copia completa automática | **Diaria a las 02:30** |
| **Ubicación** | Copia local + copia en servidor remoto | **2 ubicaciones** |
| **Verificación** | Comprobación de integridad automática | **Tras cada copia** |
| **Prueba de restauración** | Restauración real en entorno de pruebas | **Mensual** |

---

## 3. Estrategia general

Se aplica una versión adaptada a la PYME de la **regla 3-2-1**:

| Regla | Aplicación en este proyecto |
|---|---|
| **3** copias de los datos | Datos en producción + copia local + copia remota |
| **2** soportes distintos | Disco del servidor y disco del servidor de backups remoto |
| **1** copia fuera del servidor | Sincronización con `rsync` sobre SSH a un servidor externo |

### 3.1 Resumen del ciclo

1. **Volcado** de las bases de datos con `mysqldump` (una por base de datos).
2. **Empaquetado** de ficheros web y configuración con `tar`.
3. **Cálculo de checksum** SHA-256 de cada fichero generado.
4. **Verificación de integridad** (`gzip -t`) de cada fichero.
5. **Rotación** de copias locales (diaria, semanal, mensual).
6. **Sincronización** con el servidor remoto mediante `rsync`.
7. **Registro** del resultado en log y en fichero de estado para la monitorización.

---

## 4. Arquitectura de la solución

```mermaid
flowchart LR
    subgraph SRV["Servidor LAMP (producción)"]
        DB[(MySQL / MariaDB<br/>web_pyme<br/>gestion_interna)]
        WEB[/var/www/<br/>+ /etc/*/]
        SCRIPT[backup-pyme.sh<br/>cron 02:30]
        LOCAL[(/srv/backups<br/>daily / weekly / monthly)]
        DB --> SCRIPT
        WEB --> SCRIPT
        SCRIPT --> LOCAL
    end

    subgraph REMOTE["Servidor de backups remoto"]
        RDIR[(/srv/backups-pyme)]
    end

    LOCAL -- "rsync sobre SSH (clave dedicada)" --> RDIR
    SCRIPT -- "estado + log" --> MON[Monitorización<br/>Netdata / check]
```

### 4.1 Estructura de directorios en el servidor

```text
/srv/backups/
├── daily/        # Últimos 7 días
├── weekly/       # Últimas 4 semanas (domingos)
├── monthly/      # Últimos 6 meses (día 1)
└── tmp/          # Área de trabajo temporal

/opt/backup-pyme/
├── backup-pyme.sh          # Script principal
├── backup.conf             # Variables de configuración
└── check-backup.sh         # Comprobación para monitorización

/var/log/backup-pyme/
└── backup.log              # Log de ejecuciones

/var/lib/backup-pyme/
└── last_status             # Estado de la última ejecución (para monitorización)
```

### 4.2 Convención de nombres

Cada ejecución crea un directorio con la marca de tiempo y, dentro, los ficheros siguientes:

```text
<tipo>_<nombre>_<AAAA-MM-DD>_<HHMM>.<extensión>
```

Ejemplo de una copia completa:

```text
/srv/backups/daily/2026-01-15_0230/
├── db_web_pyme_2026-01-15_0230.sql.gz
├── db_gestion_interna_2026-01-15_0230.sql.gz
├── files_www_2026-01-15_0230.tar.gz
├── files_config_2026-01-15_0230.tar.gz
└── SHA256SUMS
```

---

## 5. Preparación del entorno

### 5.1 Paquetes necesarios

```bash
sudo apt update
sudo apt install -y rsync gzip tar coreutils util-linux mailutils
```

### 5.2 Creación de directorios y permisos

```bash
sudo mkdir -p /srv/backups/{daily,weekly,monthly,tmp}
sudo mkdir -p /opt/backup-pyme
sudo mkdir -p /var/log/backup-pyme
sudo mkdir -p /var/lib/backup-pyme

# Solo root puede leer las copias (contienen datos sensibles)
sudo chown -R root:root /srv/backups /opt/backup-pyme /var/log/backup-pyme /var/lib/backup-pyme
sudo chmod 700 /srv/backups /srv/backups/* /opt/backup-pyme
sudo chmod 750 /var/log/backup-pyme /var/lib/backup-pyme
```

### 5.3 Usuario de base de datos dedicado a backups

No se utiliza el usuario `root` de MySQL para las copias. Se crea un usuario con los **mínimos privilegios necesarios**:

```sql
-- Ejecutar como root de MySQL/MariaDB
CREATE USER 'backup'@'localhost' IDENTIFIED BY 'CAMBIAR_POR_CONTRASEÑA_ROBUSTA';

GRANT SELECT, SHOW VIEW, TRIGGER, EVENT, LOCK TABLES
  ON web_pyme.* TO 'backup'@'localhost';

GRANT SELECT, SHOW VIEW, TRIGGER, EVENT, LOCK TABLES
  ON gestion_interna.* TO 'backup'@'localhost';

-- Solo MySQL 8.0.20 o superior (necesario para volcar rutinas almacenadas)
GRANT SHOW_ROUTINE ON *.* TO 'backup'@'localhost';

FLUSH PRIVILEGES;
```

> **Nota:** En MariaDB el privilegio `SHOW_ROUTINE` no existe; las rutinas se vuelcan con los permisos de lectura sobre `mysql.proc`. Si se usa MariaDB, omitir esa línea y comprobar que el volcado de rutinas funciona.

### 5.4 Credenciales fuera del script

La contraseña **nunca** se escribe en el script ni en la línea de comandos (sería visible con `ps`). Se guarda en un fichero de opciones accesible solo por root:

```bash
sudo tee /root/.my-backup.cnf > /dev/null << 'CNF'
[client]
user=backup
password=CAMBIAR_POR_CONTRASEÑA_ROBUSTA
host=localhost
CNF

sudo chmod 600 /root/.my-backup.cnf
sudo chown root:root /root/.my-backup.cnf
```

Comprobación:

```bash
sudo mysql --defaults-extra-file=/root/.my-backup.cnf -e "SHOW DATABASES;"
```

### 5.5 Fichero de configuración del backup

Archivo `/opt/backup-pyme/backup.conf`:

```bash
# ============================================================
# Configuración de backups - Infraestructura LAMP PYME
# ============================================================

# --- Rutas locales ---
BACKUP_ROOT="/srv/backups"
LOG_FILE="/var/log/backup-pyme/backup.log"
STATUS_FILE="/var/lib/backup-pyme/last_status"
LOCK_FILE="/var/lock/backup-pyme.lock"

# --- Base de datos ---
MYSQL_DEFAULTS="/root/.my-backup.cnf"
DATABASES=("web_pyme" "gestion_interna")

# --- Directorios a respaldar ---
WWW_DIRS=("/var/www")
CONFIG_DIRS=("/etc/apache2" "/etc/php" "/etc/mysql" "/etc/ssh" "/etc/ufw" "/opt/backup-pyme" "/etc/cron.d")

# --- Retención (en días) ---
KEEP_DAILY=7          # 7 días
KEEP_WEEKLY=28        # 4 semanas
KEEP_MONTHLY=180      # 6 meses

# --- Destino remoto ---
REMOTE_ENABLED="yes"
REMOTE_USER="backupuser"
REMOTE_HOST="backups.cliente.example"
REMOTE_PORT="22"
REMOTE_PATH="/srv/backups-pyme"
REMOTE_KEY="/root/.ssh/id_ed25519_backup"

# --- Alertas ---
ALERT_EMAIL="sistemas@cliente.example"
```

```bash
sudo chmod 600 /opt/backup-pyme/backup.conf
```

> **Importante:** Ajustar `REMOTE_HOST`, `REMOTE_USER` y `ALERT_EMAIL` a los valores reales del cliente.

---

## 6. Script de copia de seguridad

Archivo `/opt/backup-pyme/backup-pyme.sh`:

```bash
#!/usr/bin/env bash
# ============================================================
# backup-pyme.sh
# Copia de seguridad de bases de datos y ficheros (LAMP PYME)
# Ejecución: root (cron)
# ============================================================

set -Eeuo pipefail
umask 077

CONF="/opt/backup-pyme/backup.conf"
# shellcheck source=/dev/null
source "$CONF"

TIMESTAMP="$(date +%F_%H%M)"
DAY_OF_WEEK="$(date +%u)"     # 1=lunes ... 7=domingo
DAY_OF_MONTH="$(date +%d)"
START_EPOCH="$(date +%s)"
DEST="${BACKUP_ROOT}/daily/${TIMESTAMP}"
ERRORS=0

# ---------- Funciones auxiliares ----------
log() {
    echo "$(date '+%F %T') [$1] $2" | tee -a "$LOG_FILE"
}

write_status() {
    # $1 = OK | FAIL, $2 = mensaje
    local duration=$(( $(date +%s) - START_EPOCH ))
    {
        echo "status=$1"
        echo "timestamp=$(date +%s)"
        echo "date=\"$(date '+%F %T')\""
        echo "duration_seconds=${duration}"
        echo "message=\"$2\""
    } > "$STATUS_FILE"
}

notify_failure() {
    log "ERROR" "$1"
    write_status "FAIL" "$1"
    if command -v mail >/dev/null 2>&1; then
        echo "$1" | mail -s "[BACKUP FALLIDO] $(hostname) $(date +%F)" "$ALERT_EMAIL" || true
    fi
}

on_error() {
    notify_failure "El script terminó con error en la línea $1"
    exit 1
}
trap 'on_error $LINENO' ERR

# ---------- Control de ejecución concurrente ----------
exec 9>"$LOCK_FILE"
if ! flock -n 9; then
    log "WARN" "Ya hay una copia en ejecución. Se cancela."
    exit 1
fi

log "INFO" "===== INICIO DE COPIA ${TIMESTAMP} ====="
mkdir -p "$DEST"

# ---------- 1. Copia de bases de datos ----------
for DB in "${DATABASES[@]}"; do
    OUT="${DEST}/db_${DB}_${TIMESTAMP}.sql.gz"
    log "INFO" "Volcando base de datos: ${DB}"

    mysqldump --defaults-extra-file="$MYSQL_DEFAULTS" \
        --single-transaction \
        --quick \
        --routines \
        --triggers \
        --events \
        --no-tablespaces \
        --default-character-set=utf8mb4 \
        --databases "$DB" \
        | gzip -9 > "$OUT"

    log "INFO" "Generado: $(basename "$OUT") ($(du -h "$OUT" | cut -f1))"
done

# ---------- 2. Copia de ficheros web ----------
# tar devuelve 1 si algún fichero cambió durante la lectura (no es crítico)
OUT_WWW="${DEST}/files_www_${TIMESTAMP}.tar.gz"
log "INFO" "Empaquetando ficheros web: ${WWW_DIRS[*]}"
RC=0
tar --warning=no-file-changed -czf "$OUT_WWW" "${WWW_DIRS[@]}" 2>>"$LOG_FILE" || RC=$?
if [[ "$RC" -gt 1 ]]; then
    log "ERROR" "Fallo al empaquetar ficheros web (código ${RC})"
    ERRORS=$((ERRORS+1))
fi
log "INFO" "Generado: $(basename "$OUT_WWW") ($(du -h "$OUT_WWW" | cut -f1))"

# ---------- 3. Copia de configuración ----------
OUT_CFG="${DEST}/files_config_${TIMESTAMP}.tar.gz"
log "INFO" "Empaquetando configuración: ${CONFIG_DIRS[*]}"
RC=0
tar --warning=no-file-changed -czf "$OUT_CFG" "${CONFIG_DIRS[@]}" 2>>"$LOG_FILE" || RC=$?
if [[ "$RC" -gt 1 ]]; then
    log "ERROR" "Fallo al empaquetar configuración (código ${RC})"
    ERRORS=$((ERRORS+1))
fi
log "INFO" "Generado: $(basename "$OUT_CFG") ($(du -h "$OUT_CFG" | cut -f1))"

# ---------- 4. Checksums y verificación de integridad ----------
log "INFO" "Calculando checksums y verificando integridad"
(
    cd "$DEST"
    sha256sum ./*.gz > SHA256SUMS
    for f in ./*.gz; do
        gzip -t "$f"
    done
    sha256sum -c SHA256SUMS >/dev/null
)
log "INFO" "Integridad verificada correctamente"

# ---------- 5. Copias semanal y mensual (hardlinks, sin duplicar espacio) ----------
if [[ "$DAY_OF_WEEK" -eq 7 ]]; then
    log "INFO" "Domingo: creando copia semanal"
    cp -al "$DEST" "${BACKUP_ROOT}/weekly/${TIMESTAMP}"
fi
if [[ "$DAY_OF_MONTH" == "01" ]]; then
    log "INFO" "Día 1: creando copia mensual"
    cp -al "$DEST" "${BACKUP_ROOT}/monthly/${TIMESTAMP}"
fi

# ---------- 6. Rotación ----------
log "INFO" "Aplicando política de rotación"
find "${BACKUP_ROOT}/daily"   -mindepth 1 -maxdepth 1 -type d -mtime +"$KEEP_DAILY"   -exec rm -rf {} +
find "${BACKUP_ROOT}/weekly"  -mindepth 1 -maxdepth 1 -type d -mtime +"$KEEP_WEEKLY"  -exec rm -rf {} +
find "${BACKUP_ROOT}/monthly" -mindepth 1 -maxdepth 1 -type d -mtime +"$KEEP_MONTHLY" -exec rm -rf {} +

# ---------- 7. Sincronización remota ----------
if [[ "$REMOTE_ENABLED" == "yes" ]]; then
    log "INFO" "Sincronizando con ${REMOTE_HOST}:${REMOTE_PATH}"
    rsync -a --delete --partial --human-readable --stats \
        -e "ssh -i ${REMOTE_KEY} -p ${REMOTE_PORT} -o BatchMode=yes -o StrictHostKeyChecking=yes" \
        --exclude 'tmp/' \
        "${BACKUP_ROOT}/" \
        "${REMOTE_USER}@${REMOTE_HOST}:${REMOTE_PATH}/" >> "$LOG_FILE" 2>&1
    log "INFO" "Sincronización remota completada"
fi

# ---------- 8. Resultado ----------
if [[ "$ERRORS" -gt 0 ]]; then
    notify_failure "Copia finalizada con ${ERRORS} error(es). Revisar ${LOG_FILE}"
    exit 1
fi

DURATION=$(( $(date +%s) - START_EPOCH ))
write_status "OK" "Copia ${TIMESTAMP} completada en ${DURATION}s"
log "INFO" "===== FIN DE COPIA (OK, ${DURATION}s) ====="
```

Permisos del script:

```bash
sudo chmod 700 /opt/backup-pyme/backup-pyme.sh
sudo chown root:root /opt/backup-pyme/backup-pyme.sh
```

Prueba manual (antes de programarlo):

```bash
sudo /opt/backup-pyme/backup-pyme.sh
sudo tail -n 30 /var/log/backup-pyme/backup.log
ls -lh /srv/backups/daily/
```

### 6.1 Decisiones técnicas relevantes

| Opción | Motivo |
|---|---|
| `--single-transaction` | Copia consistente de tablas InnoDB **sin bloquear** la web ni la aplicación interna. |
| `--routines --triggers --events` | Se incluyen procedimientos, disparadores y eventos; sin ellos la restauración sería incompleta. |
| `--no-tablespaces` | Evita requerir el privilegio global `PROCESS` para el usuario de backup. |
| `--databases` | Incluye `CREATE DATABASE` y `USE` en el volcado, facilitando la restauración. |
| `umask 077` | Todo fichero generado es legible solo por root. |
| `flock` | Evita que dos copias se ejecuten a la vez si una tarda más de lo previsto. |
| `cp -al` (hardlinks) | Las copias semanal y mensual no consumen espacio adicional mientras la diaria correspondiente exista. |
| `StrictHostKeyChecking=yes` | Protege contra suplantación del servidor remoto (la clave de host debe registrarse antes). |

---

## 7. Automatización con cron

Se usa un fichero en `/etc/cron.d/` (así queda incluido también en la copia de configuración).

Archivo `/etc/cron.d/backup-pyme`:

```cron
# Copia de seguridad diaria - Infraestructura LAMP PYME
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
MAILTO=sistemas@cliente.example

# m  h  dom mon dow user  command
30   2  *   *   *   root  /opt/backup-pyme/backup-pyme.sh >/dev/null 2>&1
```

```bash
sudo chmod 644 /etc/cron.d/backup-pyme
sudo systemctl status cron
```

### 7.1 Planificación de tareas nocturnas

| Hora | Tarea | Observaciones |
|---|---|---|
| 02:30 | Copia de seguridad (`backup-pyme.sh`) | Franja de menor actividad de la empresa |
| 03:00 (aprox.) | Fin previsto de la copia | Duración estimada: 10-30 min según volumen |
| 06:25 | Rotación de logs del sistema (`cron.daily`) | Gestionada por `logrotate` |

### 7.2 Rotación del log de backups

Archivo `/etc/logrotate.d/backup-pyme`:

```text
/var/log/backup-pyme/backup.log {
    weekly
    rotate 12
    compress
    delaycompress
    missingok
    notifempty
    create 0640 root root
}
```

---

## 8. Política de rotación y retención

### 8.1 Esquema

| Nivel | Frecuencia | Cuándo se crea | Retención | Copias retenidas |
|---|---|---|---|---|
| **Diaria** | Todos los días | 02:30 | 7 días | 7 |
| **Semanal** | Una vez por semana | Domingos | 28 días | 4 |
| **Mensual** | Una vez al mes | Día 1 | 180 días | 6 |

### 8.2 Ventana de recuperación resultante

```text
Hoy ◄──────── 7 días ────────► ◄──── 4 semanas ────► ◄──────── 6 meses ────────►
      [ diarias: 1 por día ]    [ semanales: 4 ]       [ mensuales: 6 ]
```

Con este esquema se puede recuperar el estado de cualquiera de los últimos 7 días, de las últimas 4 semanas y de los últimos 6 meses.

### 8.3 Estimación del espacio necesario

Fórmula orientativa (peor caso, sin contar el ahorro por hardlinks):

```text
Espacio ≈ tamaño_copia × (7 diarias + 4 semanales + 6 mensuales) × 1,2 (margen)
```

| Tamaño de una copia completa | Espacio local recomendado |
|---|---|
| 500 MB | ≈ 10 GB |
| 2 GB | ≈ 41 GB |
| 5 GB | ≈ 102 GB |

> **Nota:** Las copias semanal y mensual comparten espacio con la diaria correspondiente mientras esta existe, por lo que el consumo real suele ser inferior.

---

## 9. Sincronización remota con rsync

### 9.1 Servidor remoto: usuario y directorio

En el **servidor de backups** (remoto):

```bash
sudo adduser --disabled-password --gecos "Backups PYME" backupuser
sudo mkdir -p /srv/backups-pyme
sudo chown backupuser:backupuser /srv/backups-pyme
sudo chmod 700 /srv/backups-pyme
```

### 9.2 Clave SSH dedicada (en el servidor LAMP)

Se genera una clave **exclusiva** para backups, sin passphrase (necesario para la ejecución desatendida):

```bash
sudo ssh-keygen -t ed25519 -f /root/.ssh/id_ed25519_backup -N "" -C "backup-pyme@$(hostname)"
sudo chmod 600 /root/.ssh/id_ed25519_backup
```

Copiar la clave pública al servidor remoto:

```bash
sudo ssh-copy-id -i /root/.ssh/id_ed25519_backup.pub -p 22 backupuser@backups.cliente.example
```

Registrar la clave de host del servidor remoto (para que funcione `StrictHostKeyChecking=yes`):

```bash
sudo ssh-keyscan -p 22 -H backups.cliente.example | sudo tee -a /root/.ssh/known_hosts
```

> **Importante:** Verificar la huella del servidor remoto por un canal alternativo antes de aceptarla.

### 9.3 Restringir la clave en el servidor remoto

Para limitar el daño si la clave del servidor LAMP fuese comprometida, en `~backupuser/.ssh/authorized_keys` del servidor remoto se antepone una restricción al contenido de la clave:

```text
restrict,from="IP_PUBLICA_DEL_SERVIDOR_LAMP" ssh-ed25519 AAAA... backup-pyme@servidor-lamp
```

| Opción | Efecto |
|---|---|
| `restrict` | Deshabilita *port forwarding*, agente, X11 y TTY. |
| `from="IP"` | La clave solo es válida desde la IP del servidor LAMP. |

> Un refuerzo adicional es usar `command="rrsync /srv/backups-pyme"` para que la clave solo pueda ejecutar `rsync` dentro de ese directorio.

### 9.4 Reglas de firewall

| Servidor | Regla UFW | Motivo |
|---|---|---|
| LAMP (saliente) | Permitido por defecto | Conexión SSH hacia el servidor remoto |
| Remoto (entrante) | `ufw allow from IP_LAMP to any port 22 proto tcp` | Solo acepta SSH desde el servidor LAMP |

Detalle completo de reglas en [ssh-firewall.md](ssh-firewall.md).

### 9.5 Prueba de conexión

```bash
sudo ssh -i /root/.ssh/id_ed25519_backup -o BatchMode=yes backupuser@backups.cliente.example "echo conexión OK"
```

### 9.6 Prueba de rsync en seco

```bash
sudo rsync -avn --delete -e "ssh -i /root/.ssh/id_ed25519_backup" \
  /srv/backups/ backupuser@backups.cliente.example:/srv/backups-pyme/
```

La opción `-n` (*dry-run*) muestra qué se transferiría **sin hacerlo**.

> **Precaución con `--delete`:** elimina en el destino lo que ya no exista en el origen. Es lo deseado para reflejar la rotación, pero implica que un borrado accidental local se propagaría al remoto en la siguiente ejecución. Por ello se recomienda que el servidor remoto aplique además su **propia retención** (por ejemplo, instantáneas del sistema de ficheros o una copia mensual adicional no sincronizada).

---

## 10. Verificación de las copias

Una copia que no se puede restaurar **no es una copia**. Se establecen tres niveles de verificación:

| Nivel | Qué comprueba | Cuándo | Cómo |
|---|---|---|---|
| **1. Integridad del fichero** | Que el `.gz` no está corrupto | Cada copia (automático) | `gzip -t` y `sha256sum -c` en el script |
| **2. Contenido del volcado** | Que el SQL contiene datos reales | Semanal (manual) | Revisión de cabecera, tablas y final del volcado |
| **3. Restauración real** | Que se puede reconstruir el servicio | Mensual (manual) | Restauración en entorno de pruebas |

### 10.1 Comprobaciones manuales rápidas

Verificar checksums de una copia concreta:

```bash
cd /srv/backups/daily/2026-01-15_0230
sha256sum -c SHA256SUMS
```

Ver las primeras líneas de un volcado:

```bash
zcat db_gestion_interna_2026-01-15_0230.sql.gz | head -n 30
```

Comprobar que el volcado está completo (debe terminar con `Dump completed`):

```bash
zcat db_gestion_interna_2026-01-15_0230.sql.gz | tail -n 3
```

Listar el contenido de un paquete sin extraerlo:

```bash
tar -tzf files_www_2026-01-15_0230.tar.gz | head -n 20
```

Contar tablas incluidas en el volcado:

```bash
zcat db_web_pyme_2026-01-15_0230.sql.gz | grep -c "^CREATE TABLE"
```

### 10.2 Verificar que la copia remota coincide con la local

```bash
sudo rsync -rcn --delete --itemize-changes -e "ssh -i /root/.ssh/id_ed25519_backup" \
  /srv/backups/ backupuser@backups.cliente.example:/srv/backups-pyme/
```

Si no muestra ninguna línea, ambas ubicaciones están sincronizadas (`-c` compara por checksum).

---

## 11. Procedimiento de restauración

> Este apartado cubre los **comandos de restauración**. El procedimiento completo de respuesta ante una caída (decisiones, comunicación, orden de actuaciones) está en [06-recuperacion.md](../06-recuperacion.md).

### 11.1 Localizar la copia a restaurar

```bash
ls -lh /srv/backups/daily/
ls -lh /srv/backups/weekly/
ls -lh /srv/backups/monthly/
```

Si el servidor local se ha perdido, traer la copia desde el servidor remoto:

```bash
mkdir -p /srv/backups/restore
rsync -avP -e "ssh -i /root/.ssh/id_ed25519_backup" \
  backupuser@backups.cliente.example:/srv/backups-pyme/daily/2026-01-15_0230/ \
  /srv/backups/restore/
```

Antes de restaurar, **verificar siempre la integridad**:

```bash
cd /srv/backups/restore
sha256sum -c SHA256SUMS
```

### 11.2 Restaurar una base de datos completa

Los volcados incluyen `CREATE DATABASE`, por lo que basta con:

```bash
zcat /srv/backups/daily/2026-01-15_0230/db_gestion_interna_2026-01-15_0230.sql.gz \
  | sudo mysql
```

Con comprobación posterior:

```bash
sudo mysql -e "USE gestion_interna; SHOW TABLES;"
```

> **Aviso:** Esta operación **sobrescribe** las tablas existentes con el mismo nombre. Si la base de datos actual contiene datos que se quieran conservar, hacer antes un volcado de seguridad:
>
> ```bash
> sudo mysqldump --defaults-extra-file=/root/.my-backup.cnf --single-transaction \
>   --databases gestion_interna | gzip > /srv/backups/tmp/pre-restore_gestion_interna_$(date +%F_%H%M).sql.gz
> ```

### 11.3 Restaurar en una base de datos con otro nombre (pruebas)

Para no tocar producción, se restaura en una base de datos temporal:

```bash
# 1. Cambiar el nombre de la base de datos durante la importación
zcat db_web_pyme_2026-01-15_0230.sql.gz \
  | sed 's/`web_pyme`/`web_pyme_test`/g' \
  | sudo mysql

# 2. Comprobar
sudo mysql -e "USE web_pyme_test; SHOW TABLES;"

# 3. Eliminar al terminar
sudo mysql -e "DROP DATABASE web_pyme_test;"
```

### 11.4 Restaurar ficheros web

Restaurar todo `/var/www` (las rutas se guardan relativas a `/`):

```bash
sudo systemctl stop apache2
sudo tar -xzf files_www_2026-01-15_0230.tar.gz -C /
sudo chown -R www-data:www-data /var/www
sudo systemctl start apache2
```

Restaurar **un único fichero o carpeta**:

```bash
# Ver la ruta exacta dentro del paquete
tar -tzf files_www_2026-01-15_0230.tar.gz | grep "index.php"

# Extraer solo ese elemento a una carpeta temporal
mkdir -p /srv/backups/tmp/extract
tar -xzf files_www_2026-01-15_0230.tar.gz -C /srv/backups/tmp/extract var/www/html/index.php
```

### 11.5 Restaurar configuración

```bash
# Extraer a carpeta temporal para revisar antes de sobrescribir
mkdir -p /srv/backups/tmp/config
sudo tar -xzf files_config_2026-01-15_0230.tar.gz -C /srv/backups/tmp/config

# Comparar con la configuración actual
sudo diff -r /srv/backups/tmp/config/etc/apache2 /etc/apache2

# Si procede, restaurar y validar la sintaxis antes de recargar
sudo cp -a /srv/backups/tmp/config/etc/apache2/. /etc/apache2/
sudo apache2ctl configtest && sudo systemctl reload apache2
```

### 11.6 Orden recomendado en una restauración completa

| Paso | Acción | Documento de referencia |
|---|---|---|
| 1 | Reinstalar el sistema base (Ubuntu Server 22.04) | [06-recuperacion.md](../06-recuperacion.md) |
| 2 | Configurar red, SSH y UFW | [ssh-firewall.md](ssh-firewall.md) |
| 3 | Instalar Apache, PHP y MySQL/MariaDB | [servidor-web.md](servidor-web.md), [base-de-datos.md](base-de-datos.md) |
| 4 | Recuperar copias desde el servidor remoto | Apartado 11.1 |
| 5 | Verificar checksums | Apartado 11.1 |
| 6 | Restaurar configuración | Apartado 11.5 |
| 7 | Restaurar bases de datos | Apartado 11.2 |
| 8 | Restaurar ficheros web | Apartado 11.4 |
| 9 | Validar funcionamiento (web y gestión interna) | [05-operacion.md](../05-operacion.md) |
| 10 | Reconfigurar backups y monitorización | Este documento y [monitorizacion.md](monitorizacion.md) |

---

## 12. Integración con la monitorización

El script escribe el resultado de cada ejecución en `/var/lib/backup-pyme/last_status`:

```text
status=OK
timestamp=1768444245
date="2026-01-15 02:50:45"
duration_seconds=1245
message="Copia 2026-01-15_0230 completada en 1245s"
```

### 12.1 Script de comprobación (compatible con Nagios/Icinga y reutilizable como check personalizado)

Archivo `/opt/backup-pyme/check-backup.sh`:

```bash
#!/usr/bin/env bash
# Códigos de salida: 0=OK, 1=WARNING, 2=CRITICAL
STATUS_FILE="/var/lib/backup-pyme/last_status"
MAX_AGE_WARN=$((26*3600))   # 26 horas
MAX_AGE_CRIT=$((50*3600))   # 50 horas (se ha perdido al menos una copia)

if [[ ! -r "$STATUS_FILE" ]]; then
    echo "CRITICAL - No existe fichero de estado de backups"
    exit 2
fi

# shellcheck source=/dev/null
source "$STATUS_FILE"
AGE=$(( $(date +%s) - timestamp ))

if [[ "$status" != "OK" ]]; then
    echo "CRITICAL - Última copia fallida: ${message}"
    exit 2
elif (( AGE > MAX_AGE_CRIT )); then
    echo "CRITICAL - Última copia correcta hace $((AGE/3600)) h"
    exit 2
elif (( AGE > MAX_AGE_WARN )); then
    echo "WARNING - Última copia correcta hace $((AGE/3600)) h"
    exit 1
fi

echo "OK - Última copia correcta hace $((AGE/3600)) h (${duration_seconds}s)"
exit 0
```

```bash
sudo chmod 750 /opt/backup-pyme/check-backup.sh
sudo /opt/backup-pyme/check-backup.sh
```

### 12.2 Alertas definidas

| Condición | Severidad | Acción |
|---|---|---|
| `status=FAIL` | Crítica | Correo inmediato; revisar log y repetir copia |
| Última copia correcta > 26 h | Aviso | Comprobar que cron está activo |
| Última copia correcta > 50 h | Crítica | Se ha perdido al menos una copia; actuar el mismo día |
| Espacio libre en `/srv/backups` < 20 % | Aviso | Revisar retención o ampliar disco |
| Espacio libre en `/srv/backups` < 10 % | Crítica | Riesgo de fallo de la próxima copia |

Control de espacio:

```bash
df -h /srv/backups
```

La configuración de estos avisos en la herramienta de monitorización se detalla en [monitorizacion.md](monitorizacion.md).

---

## 13. Seguridad de las copias

| Medida | Descripción |
|---|---|
| **Mínimo privilegio** | Usuario MySQL `backup` solo con permisos de lectura sobre las dos bases de datos. |
| **Credenciales protegidas** | Contraseña en `/root/.my-backup.cnf` con permisos `600`; nunca en el script ni en la línea de comandos. |
| **Permisos restrictivos** | `umask 077` y directorios `700`: solo root accede a las copias. |
| **Transporte cifrado** | `rsync` sobre SSH con clave `ed25519`. |
| **Clave dedicada y restringida** | Clave exclusiva para backups, limitada por IP y sin TTY en el servidor remoto. |
| **Verificación del servidor** | `StrictHostKeyChecking=yes` con la clave de host registrada previamente. |
| **Integridad** | Checksums SHA-256 generados y comprobados en cada copia. |
| **Datos personales (RGPD)** | Las copias contienen datos personales: aplicar los mismos controles de acceso que en producción y respetar los plazos de conservación pactados. |

### 13.1 Cifrado en reposo (recomendado)

Si el servidor remoto no es de confianza plena o las copias salen de las instalaciones del cliente, se recomienda cifrar los ficheros antes de enviarlos. Ejemplo con `gpg` (clave pública del cliente; la privada se guarda **fuera** del servidor):

```bash
gpg --encrypt --recipient sistemas@cliente.example \
    --output db_gestion_interna_2026-01-15_0230.sql.gz.gpg \
    db_gestion_interna_2026-01-15_0230.sql.gz
```

Descifrado:

```bash
gpg --decrypt db_gestion_interna_2026-01-15_0230.sql.gz.gpg > db_gestion_interna_2026-01-15_0230.sql.gz
```

> **Advertencia:** Si se pierde la clave privada GPG, las copias cifradas son **irrecuperables**. La clave privada debe custodiarse por separado y documentarse en el plan de recuperación.

---

## 14. Calendario de pruebas

| Frecuencia | Prueba | Responsable | Registro |
|---|---|---|---|
| Diaria (automática) | Integridad `gzip -t` + checksum | Script | `backup.log` |
| Diaria | Revisar alerta de monitorización | Administrador de guardia | Herramienta de monitorización |
| Semanal | Revisión manual del volcado y del log | Documentalista de operaciones | Tabla 14.1 |
| Mensual | **Restauración completa en entorno de pruebas** | Equipo de sistemas | Tabla 14.1 |
| Semestral | Simulacro de recuperación total ante desastre | Equipo de sistemas + cliente | [06-recuperacion.md](../06-recuperacion.md) |

### 14.1 Registro de pruebas de restauración

| Fecha | Copia restaurada | Resultado | Tiempo empleado | Responsable | Observaciones |
|---|---|---|---|---|---|
| AAAA-MM-DD | daily/AAAA-MM-DD_0230 | ✅ / ❌ | XX min | Nombre | |
| | | | | | |

---

## 15. Resolución de problemas

| Síntoma | Causa probable | Solución |
|---|---|---|
| `Access denied for user 'backup'` | Contraseña incorrecta o falta de privilegios | Revisar `/root/.my-backup.cnf` y los `GRANT` del apartado 5.3 |
| `you need (at least one of) the PROCESS privilege(s)` | Falta `--no-tablespaces` | Añadir la opción al `mysqldump` |
| `Couldn't execute 'SHOW FUNCTION STATUS'` | Falta `SHOW_ROUTINE` (MySQL 8.0.20+) | `GRANT SHOW_ROUTINE ON *.* TO 'backup'@'localhost';` |
| `Ya hay una copia en ejecución` | Copia anterior sin terminar | Comprobar con `ps aux \| grep backup-pyme`; si no hay proceso activo, repetir (el bloqueo `flock` se libera solo al terminar el proceso) |
| `tar: Removing leading '/' from member names` | Mensaje informativo | No es un error; las rutas se guardan relativas |
| `tar: file changed as we read it` | Fichero modificado durante la copia | Aviso no crítico (código 1); el script lo tolera |
| `Permission denied (publickey)` en rsync | Clave pública no instalada o restringida por `from=` | Revisar `authorized_keys` en el remoto y la IP de origen |
| `Host key verification failed` | Clave de host no registrada o cambiada | Verificar la huella y volver a registrar con `ssh-keyscan` |
| `No space left on device` | Disco local o remoto lleno | Revisar `df -h`, ajustar retención o ampliar disco |
| Cron no ejecuta el script | Fichero con permisos incorrectos o sin salto de línea final | `chmod 644 /etc/cron.d/backup-pyme`; revisar `grep CRON /var/log/syslog` |
| El volcado no termina con `Dump completed` | Interrupción durante el volcado | Repetir la copia manualmente y revisar el log |

Comandos útiles de diagnóstico:

```bash
sudo tail -n 100 /var/log/backup-pyme/backup.log
sudo grep CRON /var/log/syslog | tail -n 20
sudo cat /var/lib/backup-pyme/last_status
df -h /srv/backups
du -sh /srv/backups/*
```

---

## 16. Checklist de implantación

- [ ] Directorios creados con permisos correctos (apartado 5.2)
- [ ] Usuario `backup` creado en MySQL/MariaDB con privilegios mínimos (5.3)
- [ ] Fichero `/root/.my-backup.cnf` creado con permisos `600` (5.4)
- [ ] Fichero `backup.conf` adaptado al cliente (5.5)
- [ ] Script `backup-pyme.sh` instalado con permisos `700` (6)
- [ ] Primera ejecución manual correcta (6)
- [ ] Tarea de cron instalada en `/etc/cron.d/backup-pyme` (7)
- [ ] `logrotate` configurado para el log de backups (7.2)
- [ ] Servidor remoto preparado y clave SSH dedicada instalada (9)
- [ ] Clave restringida con `restrict` y `from=` en el remoto (9.3)
- [ ] Clave de host del remoto registrada en `known_hosts` (9.2)
- [ ] Sincronización remota probada (9.5 y 9.6)
- [ ] Script `check-backup.sh` instalado y conectado a la monitorización (12)
- [ ] **Primera restauración de prueba realizada y registrada** (14.1)
- [ ] Cliente informado de la política de retención y de dónde se almacenan los datos

---

## 17. Historial de cambios

| Versión | Fecha | Autor | Descripción |
|---|---|---|---|
| 0.1 | AAAA-MM-DD | Nombre | Primera versión: estrategia, script y cron |
| 1.0 | AAAA-MM-DD | Nombre | Versión completa: rsync remoto, verificación, restauración, monitorización y seguridad |

> Las entradas del proyecto también se reflejan en [CHANGELOG.md](../../CHANGELOG.md).
