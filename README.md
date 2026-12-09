# Infraestructura TI para una PYME

**Documentación técnica del diseño, planificación y despliegue de una infraestructura LAMP con monitorización, seguridad y copias de seguridad.**

---

## 📌 Descripción del proyecto

Este proyecto tiene como finalidad diseñar y documentar una infraestructura tecnológica para una pequeña y mediana empresa (PYME), simulando el trabajo de un departamento de sistemas de una consultora tecnológica.

La solución propuesta contempla una infraestructura basada en Linux que permita alojar servicios web, gestionar bases de datos, garantizar el acceso remoto seguro y supervisar el estado de los sistemas.

El proyecto se centra en la planificación, el diseño y la documentación técnica de todos los procedimientos necesarios para su futura implementación, utilizando Markdown y GitHub como herramientas principales de trabajo colaborativo.

## 🎯 Objetivos

- Diseñar una infraestructura de servidores basada en Linux.
- Planificar el despliegue de un entorno LAMP.
- Documentar la configuración de Apache, PHP y MySQL/MariaDB.
- Establecer mecanismos de acceso remoto seguro mediante SSH.
- Definir políticas de seguridad y filtrado de tráfico mediante UFW.
- Diseñar un sistema de monitorización de servidores.
- Establecer una estrategia automatizada de copias de seguridad.
- Documentar procedimientos de mantenimiento y recuperación ante desastres.
- Aplicar buenas prácticas de documentación técnica y control de versiones con Git.
- Fomentar el trabajo colaborativo mediante ramas, Pull Requests y revisiones de código.

## 🏗️ Arquitectura de la infraestructura

La infraestructura propuesta contempla los siguientes componentes:

| Componente | Tecnología | Función |
|---|---|---|
| Sistema operativo | Ubuntu Server 22.04 | Plataforma de servidores |
| Servidor web | Apache | Alojamiento de aplicaciones web |
| Lenguaje de programación | PHP | Procesamiento de aplicaciones web |
| Base de datos | MySQL / MariaDB | Almacenamiento de información |
| Balanceador de carga | HAProxy | Distribución del tráfico web |
| Acceso remoto | OpenSSH | Administración remota segura |
| Firewall | UFW | Control del tráfico de red |
| Monitorización | Netdata | Supervisión de recursos y servicios |
| Copias de seguridad | mysqldump + rsync | Protección y recuperación de información |
| Control de versiones | Git | Gestión del historial de cambios |
| Repositorio remoto | GitHub | Colaboración y almacenamiento documental |

## 📂 Estructura del repositorio

El repositorio está organizado para facilitar la localización de la documentación y separar las diferentes áreas de la infraestructura.

```text
infraestructura-pyme/
│
├── README.md
│
├── docs/
│   ├── 01-analisis.md
│   ├── 02-diseno.md
│   ├── 03-planificacion.md
│   │
│   ├── 04-instalacion/
│   │   ├── servidor-web.md
│   │   ├── base-de-datos.md
│   │   ├── ssh-firewall.md
│   │   ├── monitorizacion.md
│   │   └── backups.md
│   │
│   ├── 05-operacion.md
│   └── 06-recuperacion.md
│
├── CHANGELOG.md
├── REVISION.md
└── tareas.md
```

## 📖 Documentación del proyecto

La documentación se divide en diferentes apartados:

| Documento | Descripción |
|---|---|
| [Análisis](docs/01-analisis.md) | Requisitos y necesidades del cliente. |
| [Diseño](docs/02-diseno.md) | Diseño de la infraestructura y arquitectura de red. |
| [Planificación](docs/03-planificacion.md) | Organización y planificación de las tareas. |
| [Servidor web](docs/04-instalacion/servidor-web.md) | Diseño del servicio Apache, PHP y HAProxy. |
| [Base de datos](docs/04-instalacion/base-de-datos.md) | Configuración prevista de MySQL/MariaDB. |
| [SSH y Firewall](docs/04-instalacion/ssh-firewall.md) | Acceso remoto y políticas de seguridad. |
| [Monitorización](docs/04-instalacion/monitorizacion.md) | Supervisión del estado de la infraestructura. |
| [Backups](docs/04-instalacion/backups.md) | Política de copias de seguridad y rotación. |
| [Operación](docs/05-operacion.md) | Procedimientos de mantenimiento. |
| [Recuperación](docs/06-recuperacion.md) | Plan de recuperación ante desastres. |

## 🔐 Seguridad y mantenimiento

La seguridad constituye uno de los pilares fundamentales de la infraestructura propuesta.

Se contemplan las siguientes medidas:

- Acceso administrativo remoto mediante SSH.
- Restricción de conexiones mediante reglas de firewall UFW.
- Separación de bases de datos y servicios.
- Control de accesos y permisos.
- Supervisión de recursos y disponibilidad de los servicios.
- Realización periódica de copias de seguridad.
- Definición de procedimientos de recuperación ante incidentes.

## 🔄 Metodología de trabajo y control de versiones

El desarrollo documental se realizará mediante Git y GitHub, siguiendo una metodología de trabajo colaborativo.

Se utilizarán las siguientes prácticas:

- **Main:** rama principal y estable del proyecto.
- **Feature branches:** ramas destinadas al desarrollo de nuevas funcionalidades o documentación.
- **Bugfix branches:** ramas destinadas a corregir errores.
- **Pull Requests:** mecanismo para proponer e integrar cambios.
- **Code Review:** revisión cruzada de los cambios realizados por los integrantes.
- **Merge:** integración de modificaciones aprobadas.
- **Rebase:** actualización de ramas y resolución de conflictos.
- **Issues:** seguimiento y organización de tareas.
- **Releases:** publicación de versiones documentales.

La rama `main` estará protegida y los cambios se incorporarán mediante Pull Requests con, al menos, una aprobación del compañero.

## 👥 Equipo de trabajo

| Integrante | Responsabilidad |
|---|---|
| Raúl Albalat Pérez | Documentación y diseño de infraestructura. |
| Ángel García Martínez | Documentación de operaciones, monitorización y recuperación. |

Los roles serán intercambiados durante el desarrollo para garantizar que ambos integrantes participen en todas las áreas del proyecto.

## 📋 Estado del proyecto

El proyecto se desarrollará en cuatro sesiones de trabajo:

- [x] Sesión 1: creación del repositorio, estructura inicial y primeras ramas.
- [ ] Sesión 2: revisión de Pull Requests, integración y resolución de conflictos mediante merge.
- [ ] Sesión 3: intercambio de roles, documentación restante y resolución de conflictos mediante rebase.
- [ ] Sesión 4: incorporación de HAProxy, integración final y publicación de la versión 1.0.

## 🛠️ Herramientas utilizadas

- **Git:** control de versiones.
- **GitHub:** alojamiento del repositorio y colaboración.
- **Markdown:** elaboración de documentación técnica.
- **Ubuntu Server:** sistema operativo de referencia para la infraestructura.
- **Visual Studio Code:** edición de archivos y documentación.

## 📌 Consideraciones

Este repositorio contiene documentación técnica, propuestas de configuración, procedimientos y planificación de una infraestructura empresarial.

No representa una instalación real ni un entorno de producción operativo. Las configuraciones descritas constituyen la propuesta técnica para su futura implementación.

---

**Proyecto académico de Desarrollo de Aplicaciones Web (Administración Básica de Sistemas Operativos).**

**Versión:** 1.0  
**Estado:** En desarrollo  
**Año:** 2026
