# Monitorización de la infraestructura

## 1. Objetivo

El objetivo de este documento es definir la estrategia de monitorización de la infraestructura tecnológica de la PYME. Se propone utilizar **Netdata** como herramienta de supervisión para obtener información sobre el estado y el rendimiento del servidor.

La monitorización permitirá detectar incidencias, observar el consumo de recursos y comprobar la disponibilidad de los principales servicios. Esta documentación describe la solución propuesta y los procedimientos previstos para su futura implementación; no implica que la herramienta esté instalada ni que exista un entorno de producción operativo.

## 2. Alcance

La monitorización contempla los siguientes elementos:

- **Sistema operativo:** estado general del servidor Ubuntu Server 22.04.
- **CPU:** porcentaje de utilización y carga del sistema.
- **Memoria RAM:** memoria utilizada, disponible y consumo de procesos.
- **Almacenamiento:** espacio disponible y utilización de los sistemas de archivos.
- **Red:** tráfico de entrada y salida y actividad de las interfaces.
- **Servidor web:** disponibilidad del servicio Apache.
- **Base de datos:** estado del servicio MySQL/MariaDB.
- **Balanceador de carga:** estado del servicio HAProxy, si se incorpora a la infraestructura.
- **Copias de seguridad:** comprobación de la ejecución de los procesos y de la existencia de los archivos generados.

El alcance definitivo dependerá de los componentes que se implementen en el servidor.

## 3. Herramienta seleccionada: Netdata

Netdata es una herramienta de monitorización que permite consultar métricas del sistema y de los servicios mediante un panel web.

### 3.1. Características principales

- Visualización de métricas en tiempo real.
- Supervisión del uso de CPU, RAM y almacenamiento.
- Monitorización del tráfico de red.
- Recopilación de métricas de servicios compatibles.
- Panel web accesible desde un navegador.
- Sistema de alertas configurable.
- Consulta del comportamiento del servidor para facilitar el diagnóstico de incidencias.

### 3.2. Justificación de la elección

Se propone Netdata por su facilidad de despliegue, su interfaz gráfica y la cantidad de métricas que permite consultar sin necesidad de desarrollar una plataforma de monitorización propia.

Su utilización facilitará las tareas de administración y permitirá disponer de una visión general del estado del servidor.

## 4. Requisitos previos

Antes de realizar la instalación se deberán comprobar los siguientes requisitos:

| Requisito | Descripción |
|---|---|
| Sistema operativo | Ubuntu Server 22.04 |
| Permisos | Usuario con privilegios `sudo` |
| Conectividad | Acceso a los repositorios necesarios para instalar los paquetes |
| Red | Dirección IP del servidor conocida y accesible desde la red de administración |
| Firewall | Posibilidad de configurar las reglas necesarias en UFW |
| Recursos | Recursos suficientes para ejecutar el agente sin perjudicar los servicios principales |

También se recomienda actualizar los paquetes del sistema antes de comenzar:

```bash
sudo apt update
sudo apt upgrade -y
```

## 5. Instalación de Netdata

La instalación propuesta se realizará mediante los repositorios de paquetes de Ubuntu.

### 5.1. Instalar el paquete

```bash
sudo apt install netdata -y
```

Una vez finalizada la instalación, se comprobará el estado del servicio:

```bash
sudo systemctl status netdata
```

Si el servicio no está iniciado, se podrá iniciar y habilitar para que arranque automáticamente con el sistema:

```bash
sudo systemctl enable --now netdata
```

### 5.2. Comprobar el puerto de escucha

Por defecto, la interfaz web de Netdata utiliza el puerto TCP `19999`.

Para comprobar si existe un proceso escuchando en dicho puerto:

```bash
sudo ss -tulnp | grep 19999
```

La disponibilidad del panel dependerá de que el servicio esté iniciado, de su configuración de escucha y de las reglas del firewall.

### 5.3. Acceder al panel web

Desde un equipo autorizado de la red de administración, se podrá acceder mediante el navegador:

```text
http://IP_DEL_SERVIDOR:19999
```

Se deberá sustituir `IP_DEL_SERVIDOR` por la dirección IP correspondiente.

> **Importante:** el puerto de monitorización no debe exponerse directamente a Internet. El acceso al panel debe limitarse a los equipos o redes autorizados.

## 6. Configuración de seguridad y firewall

El acceso al panel de Netdata debe estar restringido. Se propone permitir el puerto TCP `19999` únicamente desde la red de administración.

Ejemplo para una red de administración `192.168.1.0/24`:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 19999 proto tcp
```

Comprobar las reglas activas:

```bash
sudo ufw status numbered
```

La dirección de red del ejemplo deberá sustituirse por la que se defina en el diseño de la infraestructura.

No se recomienda habilitar una regla general como:

```bash
sudo ufw allow 19999/tcp
```

Esta regla permitiría el acceso desde cualquier origen que pudiera alcanzar el servidor y no responde al criterio de acceso restringido.

Además, se deberán revisar los mecanismos de autenticación y protección del panel de acuerdo con la configuración de Netdata y la política de seguridad de la empresa. Si el acceso se realiza desde otra red, deberá utilizarse un canal seguro, como una VPN o un túnel SSH.

## 7. Métricas que se deben supervisar

Se establece la siguiente propuesta de indicadores:

| Elemento | Métrica | Finalidad |
|---|---|---|
| CPU | Porcentaje de utilización y carga | Detectar sobrecarga del procesador |
| Memoria | RAM utilizada y disponible | Identificar consumo elevado de memoria |
| Almacenamiento | Espacio utilizado y libre | Prevenir la falta de espacio |
| Red | Tráfico de entrada y salida | Detectar anomalías o saturación |
| Apache | Estado del servicio y disponibilidad HTTP | Comprobar el funcionamiento web |
| MySQL/MariaDB | Estado del servicio | Detectar interrupciones de la base de datos |
| HAProxy | Estado del servicio y disponibilidad de los servidores de destino | Comprobar el balanceador, si está desplegado |
| Backups | Última ejecución y existencia de archivos | Detectar fallos en las copias de seguridad |

### 7.1. Comprobación de servicios

Además de las métricas que proporcione Netdata, se podrán utilizar comandos de administración para comprobar el estado de los servicios.

Apache:

```bash
sudo systemctl status apache2
```

MySQL:

```bash
sudo systemctl status mysql
```

MariaDB:

```bash
sudo systemctl status mariadb
```

HAProxy, si está instalado:

```bash
sudo systemctl status haproxy
```

No todos los servicios tienen que estar presentes simultáneamente. Se comprobarán únicamente los que formen parte del despliegue definitivo.

## 8. Alertas y umbrales de referencia

Se propone configurar alertas para detectar situaciones que puedan afectar a la disponibilidad o al rendimiento de la infraestructura.

Los siguientes valores son **umbrales iniciales orientativos**, no límites universales. Deberán ajustarse tras observar el comportamiento normal del servidor.

| Indicador | Nivel de advertencia | Nivel crítico |
|---|---|---|
| Uso de CPU | Superior al 80 % durante varios minutos | Superior al 95 % durante varios minutos |
| Uso de RAM | Superior al 80 % | Superior al 95 % |
| Espacio en disco | Superior al 80 % | Superior al 90 % |
| Disponibilidad de Apache | Servicio detenido o sin respuesta | Interrupción persistente del servicio |
| Disponibilidad de MySQL/MariaDB | Servicio detenido | Interrupción persistente de la base de datos |
| Copias de seguridad | Ejecución fuera del horario previsto | Copia fallida o inexistente |

Las alertas deberán evitar notificaciones excesivas. Por ello, los umbrales de recursos deberán mantenerse durante un intervalo determinado antes de generar una incidencia.

### 8.1. Gestión de incidencias

Cuando se detecte una alerta, el procedimiento será:

1. Identificar el indicador que ha generado la alerta.
2. Consultar las métricas y determinar cuándo comenzó el problema.
3. Revisar los registros del sistema y del servicio afectado.
4. Identificar la causa probable.
5. Aplicar una medida correctiva autorizada.
6. Comprobar que el servicio vuelve a funcionar correctamente.
7. Registrar la incidencia y las acciones realizadas.

## 9. Verificación y pruebas

Una vez instalada y configurada la herramienta, se realizarán las siguientes comprobaciones:

| Prueba | Procedimiento | Resultado esperado |
|---|---|---|
| Servicio Netdata | `systemctl status netdata` | Servicio activo |
| Puerto | `ss -tulnp \| grep 19999` | Puerto escuchando según la configuración |
| Acceso web | Abrir `http://IP_DEL_SERVIDOR:19999` desde un equipo autorizado | Panel accesible |
| Acceso restringido | Intentar acceder desde un origen no autorizado | Conexión bloqueada |
| Métricas del sistema | Consultar CPU, RAM, disco y red | Datos disponibles |
| Servicios | Consultar el estado de Apache y la base de datos | Estado identificable |
| Alertas | Provocar una condición de prueba controlada | Alerta generada, si está configurada |

Las pruebas que puedan afectar a la disponibilidad de los servicios deberán realizarse en un entorno controlado y con autorización.

## 10. Registros y diagnóstico

Para consultar los registros del servicio Netdata se podrá utilizar:

```bash
sudo journalctl -u netdata
```

Para consultar los mensajes más recientes:

```bash
sudo journalctl -u netdata -n 50
```

Para seguir los registros en tiempo real:

```bash
sudo journalctl -u netdata -f
```

Si el panel no está disponible, se recomienda comprobar, en este orden:

1. Que el servicio Netdata esté iniciado.
2. Que el puerto `19999` esté escuchando.
3. Que UFW permita el acceso desde la red autorizada.
4. Que la dirección IP utilizada sea correcta.
5. Que la configuración de escucha de Netdata permita conexiones desde el equipo de administración.
6. Que no exista otro problema de conectividad entre ambos equipos.

## 11. Mantenimiento de la monitorización

Para garantizar la utilidad de la herramienta, se establecen las siguientes tareas:

| Frecuencia | Tarea |
|---|---|
| Diaria | Revisar alertas y disponibilidad de los servicios principales. |
| Semanal | Comprobar tendencias de consumo de CPU, RAM y almacenamiento. |
| Mensual | Revisar umbrales, reglas de acceso y configuración de alertas. |
| Cuando sea necesario | Actualizar Netdata y revisar incidencias detectadas. |

Las actualizaciones deberán planificarse para evitar interrupciones innecesarias de los servicios empresariales.

## 12. Relación con las copias de seguridad

La monitorización también deberá contemplar el sistema de copias de seguridad definido en el documento [Backups](backups.md).

Se propone supervisar:

- La fecha y hora de la última copia realizada.
- El resultado de la ejecución del proceso.
- La existencia y el tamaño de los archivos generados.
- El espacio disponible en el destino de las copias.
- La correcta rotación y conservación de las copias.

La existencia de un archivo de copia de seguridad no garantiza que pueda recuperarse correctamente. Por ello, será necesario realizar pruebas periódicas de restauración conforme al procedimiento definido en el plan de recuperación.

## 13. Conclusión

La incorporación de Netdata permitirá disponer de una herramienta centralizada para consultar el estado y el rendimiento del servidor.

La supervisión de recursos, servicios y procesos de copia de seguridad facilitará la detección temprana de incidencias y ayudará a reducir los tiempos de diagnóstico y resolución.

Esta propuesta forma parte del diseño documental de la infraestructura de la PYME y deberá validarse durante su futura implementación.

---

**Documento:** Monitorización de la infraestructura  
**Proyecto:** Infraestructura TI para una PYME  
**Sistema de referencia:** Ubuntu Server 22.04  
**Herramienta propuesta:** Netdata  
**Estado:** Propuesta técnica pendiente de implementación
