# 01. Análisis del proyecto

## Índice

1. [Introducción](#1-introducción)
2. [Descripción del cliente](#2-descripción-del-cliente)
3. [Necesidades del cliente](#3-necesidades-del-cliente)
4. [Objetivos del proyecto](#4-objetivos-del-proyecto)
5. [Requisitos funcionales](#5-requisitos-funcionales)
6. [Requisitos no funcionales](#6-requisitos-no-funcionales)
7. [Alcance del proyecto](#7-alcance-del-proyecto)
8. [Riesgos identificados](#8-riesgos-identificados)
9. [Trazabilidad de requisitos](#9-trazabilidad-de-requisitos)
10. [Conclusión](#10-conclusión)

---

## 1. Introducción

El presente documento recoge el análisis inicial de una infraestructura tecnológica para una pequeña y mediana empresa (PYME) que necesita disponer de una plataforma web y de un sistema interno para gestionar su actividad.

El objetivo es diseñar una solución basada en tecnologías de código abierto que permita alojar una página web, almacenar información empresarial, facilitar el acceso remoto seguro y supervisar el funcionamiento de los servicios.

El proyecto se plantea como una planificación y documentación técnica del despliegue. No se realizará una instalación real de los servicios, sino que se describirán los procedimientos necesarios para llevarla a cabo.

## 2. Descripción del cliente

El cliente es una PYME que necesita mejorar su infraestructura tecnológica para centralizar sus servicios y disponer de una plataforma fiable.

La empresa requiere una solución que permita:

- Publicar una página web accesible desde Internet.
- Gestionar información interna de la empresa.
- Almacenar los datos de forma organizada.
- Administrar los servidores de manera remota.
- Controlar el estado de los servicios.
- Realizar copias de seguridad periódicas.
- Recuperar la información ante posibles incidencias.

La infraestructura deberá ser sencilla de administrar, segura y preparada para poder ampliarse en el futuro.

## 3. Necesidades del cliente

Después de analizar las necesidades de la empresa, se identifican los siguientes requisitos principales:

| Código | Necesidad | Descripción |
|---|---|---|
| N01 | Servicio web | Disponer de una página web accesible desde Internet. |
| N02 | Aplicación PHP | Permitir ejecutar aplicaciones desarrolladas en PHP. |
| N03 | Base de datos | Almacenar la información de la web y de la gestión interna. |
| N04 | Administración remota | Acceder a los servidores mediante SSH. |
| N05 | Seguridad | Controlar las conexiones mediante un firewall. |
| N06 | Monitorización | Supervisar el estado y los recursos de los servidores. |
| N07 | Copias de seguridad | Realizar copias periódicas de las bases de datos y archivos. |
| N08 | Recuperación | Disponer de procedimientos para recuperar los servicios. |
| N09 | Disponibilidad | Reducir las interrupciones de los servicios. |
| N10 | Escalabilidad | Permitir ampliar la infraestructura cuando sea necesario. |

## 4. Objetivos del proyecto

### 4.1. Objetivo general

Diseñar y documentar una infraestructura LAMP con monitorización que permita a una PYME disponer de servicios web, almacenamiento de información y herramientas de administración seguras.

### 4.2. Objetivos específicos

- Diseñar un servidor Linux para alojar los servicios.
- Incorporar Apache como servidor web.
- Utilizar PHP para ejecutar aplicaciones web.
- Configurar MySQL o MariaDB como sistema gestor de bases de datos.
- Separar la información de la web y la gestión interna.
- Establecer conexiones remotas seguras mediante SSH.
- Definir reglas de seguridad con UFW.
- Incorporar HAProxy como elemento de distribución de conexiones.
- Diseñar un sistema de monitorización con Netdata.
- Planificar copias de seguridad mediante `mysqldump` y `rsync`.
- Documentar las tareas de mantenimiento y recuperación.

## 5. Requisitos funcionales

Los requisitos funcionales describen las operaciones que deberá permitir realizar la infraestructura.

| Código | Requisito | Descripción |
|---|---|---|
| RF01 | Alojamiento web | El sistema deberá permitir publicar una página web. |
| RF02 | Ejecución PHP | El servidor deberá ejecutar aplicaciones PHP. |
| RF03 | Gestión de datos | El sistema deberá almacenar información en MySQL o MariaDB. |
| RF04 | Separación de datos | Se deberán separar los datos de la web y de la gestión interna. |
| RF05 | Acceso remoto | Los administradores podrán acceder mediante SSH. |
| RF06 | Control de conexiones | El firewall deberá permitir o bloquear conexiones según las reglas establecidas. |
| RF07 | Monitorización | El sistema deberá mostrar información sobre el estado de los servidores. |
| RF08 | Copias de seguridad | Se deberán generar copias de seguridad de las bases de datos. |
| RF09 | Copia de archivos | Se deberán sincronizar los archivos necesarios mediante rsync. |
| RF10 | Recuperación | Se deberán documentar los pasos para recuperar los servicios. |
| RF11 | Distribución de tráfico | HAProxy deberá actuar como intermediario entre los clientes y el servidor web. |
| RF12 | Mantenimiento | Se deberán definir tareas periódicas de mantenimiento. |

## 6. Requisitos no funcionales

Los requisitos no funcionales establecen las características de calidad que deberá cumplir la solución.

| Código | Requisito | Descripción |
|---|---|---|
| RNF01 | Seguridad | Los servicios deberán configurarse siguiendo buenas prácticas de seguridad. |
| RNF02 | Disponibilidad | La infraestructura deberá minimizar las interrupciones. |
| RNF03 | Rendimiento | Los servicios deberán responder de forma adecuada a las solicitudes. |
| RNF04 | Mantenimiento | La solución deberá ser sencilla de administrar. |
| RNF05 | Escalabilidad | La infraestructura deberá permitir futuras ampliaciones. |
| RNF06 | Integridad | Se deberán proteger los datos frente a pérdidas o modificaciones no autorizadas. |
| RNF07 | Documentación | Los procedimientos deberán estar documentados de forma clara. |
| RNF08 | Recuperación | Deberá existir un procedimiento de recuperación ante incidencias. |

## 7. Alcance del proyecto

El proyecto contempla el diseño y la documentación de los siguientes elementos:

- Sistema operativo Linux para los servidores.
- Servidor web Apache con PHP.
- Sistema gestor de bases de datos MySQL o MariaDB.
- Dos bases de datos lógicas: una para la web y otra para la gestión interna.
- Acceso remoto mediante SSH.
- Firewall UFW.
- HAProxy como intermediario de las conexiones web.
- Monitorización mediante Netdata.
- Copias de seguridad con `mysqldump` y `rsync`.
- Procedimientos de mantenimiento.
- Plan de recuperación ante desastres.

No se contempla la instalación real de los servicios. El trabajo consiste en planificar, diseñar y documentar los procedimientos necesarios.

## 8. Riesgos identificados

Durante el análisis se identifican diferentes riesgos que pueden afectar al funcionamiento de la infraestructura.

| Riesgo | Consecuencia | Medida preventiva |
|---|---|---|
| Fallo del servidor web | La página web deja de estar disponible. | Documentar procedimientos de recuperación. |
| Pérdida de datos | Pérdida de información empresarial. | Realizar copias de seguridad periódicas. |
| Acceso no autorizado | Compromiso de la infraestructura. | Utilizar SSH seguro y reglas de firewall. |
| Fallo de la base de datos | Las aplicaciones no pueden acceder a la información. | Realizar copias y comprobar su recuperación. |
| Consumo elevado de recursos | Reducción del rendimiento. | Monitorizar CPU, memoria y almacenamiento. |
| Configuración incorrecta | Interrupción de los servicios. | Documentar y revisar los cambios. |
| Fallo de HAProxy | Las conexiones web pueden dejar de llegar al servidor. | Supervisar el servicio y documentar su recuperación. |

## 9. Trazabilidad de requisitos

La siguiente tabla relaciona las necesidades del cliente con los requisitos definidos y los documentos donde se desarrollarán.

| Necesidad | Requisitos relacionados | Documento |
|---|---|---|
| Servicio web | RF01, RF02 | `servidor-web.md` |
| Base de datos | RF03, RF04 | `base-de-datos.md` |
| Administración remota | RF05 | `ssh-firewall.md` |
| Seguridad | RF05, RF06, RNF01 | `ssh-firewall.md` |
| Monitorización | RF07 | `monitorizacion.md` |
| Copias de seguridad | RF08, RF09 | `backups.md` |
| Distribución de tráfico | RF11 | `servidor-web.md` |
| Mantenimiento | RF12 | `05-operacion.md` |
| Recuperación | RF10, RNF08 | `06-recuperacion.md` |

## 10. Conclusión

El análisis permite identificar las necesidades principales de la empresa y establecer los requisitos que deberá cumplir la infraestructura.

La solución propuesta se basa en tecnologías ampliamente utilizadas en entornos de servidores, con el objetivo de disponer de una plataforma organizada, segura y preparada para futuras ampliaciones.

Este documento servirá como punto de partida para desarrollar el diseño técnico y la planificación del despliegue.