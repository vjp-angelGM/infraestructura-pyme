
# 🏗️ 02. Diseño de la infraestructura

## 📑 Índice

1. [Introducción](#1-introducción)
2. [Arquitectura general](#2-arquitectura-general)
3. [Tecnologías seleccionadas](#3-tecnologías-seleccionadas)
4. [Diseño del servidor web](#4-diseño-del-servidor-web)
5. [Diseño de las bases de datos](#5-diseño-de-las-bases-de-datos)
6. [Diseño de HAProxy](#6-diseño-de-haproxy)
7. [Acceso remoto y seguridad](#7-acceso-remoto-y-seguridad)
8. [Monitorización](#8-monitorización)
9. [Copias de seguridad](#9-copias-de-seguridad)
10. [Comunicaciones y puertos](#10-comunicaciones-y-puertos)
11. [Diagrama de funcionamiento](#11-diagrama-de-funcionamiento)
12. [Escalabilidad](#12-escalabilidad)
13. [Conclusión](#13-conclusión)
14. [Referencias oficiales](#14-referencias-oficiales)

---

## 1. Introducción

En este documento se describe el diseño técnico de la infraestructura que se propone para la empresa.

La arquitectura estará basada en un entorno **LAMP**, compuesto por Linux, Apache, MySQL o MariaDB y PHP. Además, se incorporarán herramientas para distribuir las conexiones, administrar los servidores, monitorizar los recursos y realizar copias de seguridad.

El diseño busca que los diferentes componentes estén organizados y que las comunicaciones entre ellos se realicen de forma controlada.

## 2. Arquitectura general

La infraestructura se organizará en diferentes componentes:

- 🌐 **HAProxy:** recibirá las conexiones web y las dirigirá al servidor Apache.
- 🖥️ **Apache:** atenderá las peticiones web.
- ⚙️ **PHP:** permitirá ejecutar la lógica de las aplicaciones.
- 🗄️ **MySQL/MariaDB:** almacenará la información de las aplicaciones.
- 🔐 **SSH:** permitirá la administración remota.
- 🛡️ **UFW:** controlará las conexiones de red.
- 📊 **Netdata:** permitirá supervisar el estado de los servidores.
- 💾 **mysqldump y rsync:** se utilizarán para planificar las copias de seguridad.

### 2.1. Diagrama general de la infraestructura

```mermaid
flowchart TD
    A[🌐 Usuarios de Internet] --> B[HAProxy]
    B --> C[🖥️ Servidor Linux]
    C --> D[Apache]
    D --> E[PHP]
    E --> F[(Base de datos web)]
    E --> G[(Base de datos gestión interna)]

    H[👨‍💻 Administrador] --> I[SSH]
    I --> C

    J[🛡️ UFW Firewall] -. Controla conexiones .-> C

    K[📊 Netdata] -. Monitorización .-> C
    L[💾 Backups] -. Copias de seguridad .-> F
    L -. Copias de seguridad .-> G
```

## 3. Tecnologías seleccionadas

Para construir la infraestructura se utilizarán las siguientes tecnologías:

| Tecnología | Función | Página oficial |
|---|---|---|
| **Ubuntu Server** | Sistema operativo de los servidores. | [Web oficial](https://ubuntu.com/server) |
| **Apache HTTP Server** | Servidor web. | [Web oficial](https://httpd.apache.org/) |
| **PHP** | Lenguaje para ejecutar aplicaciones web. | [Web oficial](https://www.php.net/) |
| **MySQL** | Sistema gestor de bases de datos. | [Web oficial](https://www.mysql.com/) |
| **MariaDB** | Alternativa compatible con MySQL. | [Web oficial](https://mariadb.org/) |
| **HAProxy** | Distribución de conexiones web. | [Web oficial](https://www.haproxy.org/) |
| **OpenSSH** | Acceso remoto seguro. | [Web oficial](https://www.openssh.com/) |
| **UFW** | Configuración del firewall. | [Proyecto oficial](https://launchpad.net/ufw) |
| **Certbot** | Automatización de certificados TLS. | [Web oficial](https://certbot.eff.org/) |
| **Let's Encrypt** | Autoridad de certificación gratuita. | [Web oficial](https://letsencrypt.org/) |
| **Netdata** | Monitorización de servidores. | [Web oficial](https://www.netdata.cloud/) |
| **rsync** | Sincronización de archivos. | [Web oficial](https://rsync.samba.org/) |

La elección de estas herramientas permite diseñar una infraestructura basada principalmente en software libre y tecnologías ampliamente utilizadas.

## 4. 🖥️ Diseño del servidor web

### 4.1. Sistema operativo

Se propone utilizar **Ubuntu Server** como sistema operativo de los servidores.

Ubuntu Server proporciona un entorno adecuado para alojar servicios web y administrar aplicaciones de servidor.

🔗 Página oficial: [Ubuntu Server](https://ubuntu.com/server)

### 4.2. Servidor Apache

**Apache HTTP Server** será el encargado de recibir y procesar las peticiones web que lleguen desde HAProxy.

Sus principales funciones serán:

- Atender las solicitudes HTTP y HTTPS que se le dirijan.
- Servir los archivos de la página web.
- Integrarse con PHP.
- Registrar información de acceso y errores.
- Permitir la configuración de los sitios web.

🔗 Página oficial: [Apache HTTP Server](https://httpd.apache.org/)

📖 Documentación: [Documentación de Apache](https://httpd.apache.org/docs/)

### 4.3. PHP

**PHP** se utilizará para ejecutar la parte dinámica de las aplicaciones web.

Permitirá procesar formularios, realizar operaciones y comunicarse con el sistema gestor de bases de datos.

🔗 Página oficial: [PHP](https://www.php.net/)

📖 Manual en español: [Manual oficial de PHP](https://www.php.net/manual/es/)

## 5. 🗄️ Diseño de las bases de datos

Para almacenar la información se propone utilizar **MySQL** o **MariaDB**.

Se crearán dos bases de datos lógicas independientes para separar la información de la página web y la gestión interna.

### 5.1. Base de datos web

Nombre propuesto: `web_empresa`

Esta base de datos almacenará la información necesaria para el funcionamiento de la página web.

Ejemplos de información:

- Usuarios.
- Contenidos.
- Formularios.
- Información pública.
- Datos relacionados con la actividad web.

### 5.2. Base de datos de gestión interna

Nombre propuesto: `gestion_interna`

Esta base de datos almacenará información utilizada por los trabajadores y administradores de la empresa.

Ejemplos de información:

- Empleados.
- Clientes.
- Productos.
- Pedidos.
- Registros internos.

### 5.3. Separación de las bases de datos

La separación permitirá organizar mejor la información y establecer permisos diferentes para cada aplicación.

En una primera implementación, ambas bases de datos podrán alojarse en una misma instancia de MySQL o MariaDB, sin necesidad de disponer de dos servidores físicos independientes.

🔗 Páginas oficiales:

- [MySQL](https://www.mysql.com/)
- [Documentación de MySQL](https://dev.mysql.com/doc/)
- [MariaDB](https://mariadb.org/)
- [Documentación de MariaDB](https://mariadb.com/docs/server/)

## 6. 🌐 Diseño de HAProxy

**HAProxy** se situará delante del servidor Apache y actuará como intermediario entre los usuarios y el servicio web.

Su función será recibir las conexiones entrantes y dirigirlas hacia los servidores web configurados.

### 6.1. Funciones principales

- Recibir las peticiones de los usuarios.
- Redirigir las conexiones al servidor Apache.
- Comprobar el estado de los servidores configurados.
- Facilitar futuras ampliaciones de la infraestructura.
- Permitir incorporar varios servidores web como destinos.

### 6.2. Flujo de conexión

```mermaid
flowchart LR
    A[🌐 Usuario] --> B[HAProxy]
    B --> C{Servidor disponible}
    C --> D[Apache]
    D --> E[PHP]
    E --> F[MySQL o MariaDB]
```

En el diseño inicial se contempla un único servidor Apache. Por tanto, HAProxy actuará como intermediario, pero no proporcionará por sí solo un balanceo real entre varios servidores ni eliminará el punto único de fallo.

Para disponer de balanceo entre servidores será necesario incorporar más de un servidor Apache como destino.

🔗 Página oficial: [HAProxy](https://www.haproxy.org/)

📖 Documentación: [HAProxy Documentation](https://www.haproxy.com/documentation/)

## 7. 🔐 Acceso remoto y seguridad

La administración de los servidores se realizará mediante **SSH**.

### 7.1. SSH

SSH permitirá conectarse de forma remota a los servidores para realizar tareas de administración y mantenimiento.

Se propone aplicar las siguientes medidas:

- Utilizar autenticación mediante claves SSH.
- Evitar el acceso directo del usuario root.
- Utilizar contraseñas seguras cuando se permita autenticación por contraseña.
- Limitar el acceso a los usuarios autorizados.
- Mantener actualizado el servicio.

🔗 Página oficial: [OpenSSH](https://www.openssh.com/)

### 7.2. Firewall UFW

**UFW** se utilizará para controlar las conexiones entrantes y salientes del servidor.

Se permitirá únicamente el tráfico necesario para el funcionamiento de los servicios.

| Puerto | Servicio | Uso |
|---|---|---|
| 22 | SSH | Administración remota. |
| 80 | HTTP | Acceso web sin cifrar o redirección a HTTPS. |
| 443 | HTTPS | Acceso web cifrado. |
| 19999 | Netdata | Acceso al panel de monitorización, si se habilita. |
| 3306 | MySQL/MariaDB | Acceso a la base de datos, restringido a los equipos autorizados. |

Los puertos deberán abrirse únicamente cuando sean necesarios y limitando su acceso según el diseño de red.

🔗 Página de referencia: [UFW - Ubuntu Manpages](https://manpages.ubuntu.com/manpages/jammy/en/man8/ufw.8.html)

### 7.3. Certificados HTTPS

Para proteger las comunicaciones web se utilizarán certificados TLS.

Se propone utilizar **Certbot** junto con **Let's Encrypt** para automatizar la obtención y renovación de certificados.

Si HTTPS termina en HAProxy, el certificado deberá configurarse en HAProxy y el procedimiento de renovación tendrá que integrarse con esa arquitectura.

🔗 Referencias oficiales:

- [Certbot](https://certbot.eff.org/)
- [Let's Encrypt](https://letsencrypt.org/)

## 8. 📊 Monitorización

Se propone utilizar **Netdata** para supervisar el estado de los servidores.

La herramienta permitirá consultar información relacionada con:

- Uso de CPU.
- Memoria RAM.
- Espacio de almacenamiento.
- Actividad de red.
- Estado de los servicios.
- Comportamiento general del sistema.

La monitorización facilitará la detección de problemas y permitirá actuar antes de que afecten gravemente al funcionamiento de la infraestructura.

🔗 Página oficial: [Netdata](https://www.netdata.cloud/)

📖 Documentación: [Netdata Documentation](https://learn.netdata.cloud/docs/)

## 9. 💾 Copias de seguridad

Se diseñará un sistema de copias de seguridad para proteger la información almacenada en los servidores.

Se utilizarán dos herramientas principales:

### 9.1. mysqldump

Se utilizará para generar copias lógicas de las bases de datos MySQL.

Ejemplo de comando:

```bash
mysqldump -u usuario -p web_empresa > web_empresa.sql
```

Para la segunda base de datos:

```bash
mysqldump -u usuario -p gestion_interna > gestion_interna.sql
```

📖 Documentación oficial: [mysqldump](https://dev.mysql.com/doc/refman/8.0/en/mysqldump.html)

### 9.2. rsync

Se utilizará para sincronizar los archivos de las copias de seguridad con otro directorio o ubicación de almacenamiento.

Ejemplo:

```bash
rsync -av /ruta/copias/ /ruta/destino/
```

🔗 Página oficial: [rsync](https://rsync.samba.org/)

### 9.3. Rotación de copias

Se establecerá una política de rotación para evitar que las copias antiguas ocupen todo el espacio disponible.

La política definitiva deberá establecerse según las necesidades del cliente y el espacio de almacenamiento disponible.

También se deberá comprobar periódicamente que las copias pueden restaurarse correctamente.

## 10. 🔌 Comunicaciones y puertos

La siguiente tabla resume las comunicaciones principales de la infraestructura.

| Origen | Destino | Puerto | Protocolo | Función |
|---|---|---|---|---|
| Usuario | HAProxy | 80 | HTTP | Acceso web. |
| Usuario | HAProxy | 443 | HTTPS | Acceso web cifrado. |
| HAProxy | Apache | 80 | HTTP | Comunicación interna web. |
| Apache | MySQL/MariaDB | 3306 | TCP | Acceso a bases de datos. |
| Administrador | Servidor Linux | 22 | SSH | Administración remota. |
| Administrador | Netdata | 19999 | TCP | Consulta de monitorización, si se habilita. |

Los puertos y protocolos se deberán adaptar a la configuración definitiva de la infraestructura.

## 11. 🔄 Diagrama de funcionamiento

El siguiente diagrama representa el recorrido general de una petición web y la relación entre los diferentes componentes.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant H as HAProxy
    participant A as Apache
    participant P as PHP
    participant B as MySQL/MariaDB

    U->>H: Solicitud web
    H->>A: Redirige la petición
    A->>P: Procesa la aplicación
    P->>B: Consulta información
    B-->>P: Devuelve los datos
    P-->>A: Genera respuesta
    A-->>H: Devuelve contenido
    H-->>U: Entrega respuesta
```

## 12. 📈 Escalabilidad

La infraestructura se diseñará teniendo en cuenta posibles ampliaciones futuras.

Entre las mejoras que se podrían incorporar se encuentran:

- Añadir más servidores Apache para distribuir las conexiones mediante HAProxy.
- Separar el servidor de bases de datos del servidor web.
- Incorporar almacenamiento externo para las copias de seguridad.
- Ampliar los recursos de CPU, memoria y almacenamiento.
- Mejorar la monitorización y las alertas.
- Incorporar mecanismos adicionales de alta disponibilidad.

Estas ampliaciones permitirían adaptar la infraestructura al crecimiento de la empresa.

## 13. ✅ Conclusión

El diseño propuesto organiza los diferentes servicios necesarios para el funcionamiento de la infraestructura de la empresa.

La combinación de Ubuntu Server, Apache, PHP, MySQL o MariaDB y HAProxy permitirá disponer de una plataforma web estructurada.

Además, la incorporación de SSH, UFW, Netdata y un sistema de copias de seguridad ayudará a mejorar la seguridad, la supervisión y la protección de la información.

Este diseño servirá como referencia para desarrollar los documentos de instalación, operación y recuperación.

## 14. 📚 Referencias oficiales

A continuación se recogen las páginas oficiales y documentación de las tecnologías utilizadas en el proyecto.

| Tecnología | Página oficial | Documentación |
|---|---|---|
| **Ubuntu Server** | [Web oficial](https://ubuntu.com/server) | [Documentación](https://ubuntu.com/server/docs) |
| **Apache** | [Web oficial](https://httpd.apache.org/) | [Manual](https://httpd.apache.org/docs/) |
| **PHP** | [Web oficial](https://www.php.net/) | [Manual en español](https://www.php.net/manual/es/) |
| **MySQL** | [Web oficial](https://www.mysql.com/) | [Documentación](https://dev.mysql.com/doc/) |
| **MariaDB** | [Web oficial](https://mariadb.org/) | [Documentación](https://mariadb.com/docs/server/) |
| **HAProxy** | [Web oficial](https://www.haproxy.org/) | [Documentación](https://www.haproxy.com/documentation/) |
| **OpenSSH** | [Web oficial](https://www.openssh.com/) | [Manual](https://www.openssh.com/manual.html) |
| **UFW** | [Proyecto oficial](https://launchpad.net/ufw) | [Manual de Ubuntu](https://manpages.ubuntu.com/manpages/jammy/en/man8/ufw.8.html) |
| **Certbot** | [Web oficial](https://certbot.eff.org/) | [Instrucciones](https://certbot.eff.org/instructions) |
| **Let's Encrypt** | [Web oficial](https://letsencrypt.org/) | [Documentación](https://letsencrypt.org/docs/) |
| **Netdata** | [Web oficial](https://www.netdata.cloud/) | [Documentación](https://learn.netdata.cloud/docs/) |
| **rsync** | [Web oficial](https://rsync.samba.org/) | [Documentación](https://rsync.samba.org/documentation.html) |
