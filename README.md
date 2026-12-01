# Peluditos Pet Chile — Sistema de Gestión de Leads y Fidelización (Grupo 4)

> **Estado del repositorio:** Versión de cierre **Entrega 4 — Examen Final (MVP)** (30/11/2026). Este monorepo consolida el **Producto Mínimo Viable (MVP)** integrado de principio a fin entre la Bandeja de Tareas Web (HTML/CSS/JS + PHP con identidad visual institucional), el motor BPMN **Flowable OSS 8.0.0** (`Process_1pot1gs00`), el External Worker en PHP desacoplado de la base de datos, el servicio web **Jakarta REST (JAX-RS)** en Java 21 / Spring Boot 4.1.2 y la persistencia relacional en MariaDB (`peluditos_db` separada de `flowable_db`), con configuración externalizada en todos los módulos y sin secretos en el repositorio.

---

## 1. Índice del Monorepo y Matriz de Estados (Cierre Entrega 4 — MVP)

| Carpeta / Archivo | Responsable | Estado al Cierre E4 | Artefactos Implementados y Evidencias |
| :--- | :--- | :--- | :--- |
| [`GUIA_DE_USUARIO.md`](./GUIA_DE_USUARIO.md) | Constanza Núñez | **Completado** | Guía de uso paso a paso en lenguaje simple para la emprendedora (registro de cliente/mascota, seguimientos, fidelización y resolución de errores habituales). |
| [`/Arquitectura`](./Arquitectura) | Constanza Núñez | **Completado** | Diagrama UML final ([`.drawio`](./Arquitectura/Arquitectura-entrega-4-final.drawio), [`.png`](./Arquitectura/Arquitectura-entrega-4-final.drawio.png) y [`.svg`](./Arquitectura/Arquitectura-entrega-4-final.svg)) con límites de despliegue, alcance MVP y [`README.md`](./Arquitectura/README.md). |
| [`/Base-de-Datos`](./Base-de-Datos) | Gabriel Arellano | **Completado e Integrado** | [`esquema_peluditos.sql`](./Base-de-Datos/esquema_peluditos.sql) (`leads`, `pet`, `seguimientos`, `fidelizacion` con 3 FKs, motor `InnoDB`/`utf8mb4`), [`README.md`](./Base-de-Datos/README.md) y evidencias en [`/Evidencia`](./Base-de-Datos/Evidencia). |
| [`/BPMN`](./BPMN) | José Loyola / Gabriel Arellano | **Completado e Integrado** | Modelo definitivo [`modelo to-be + fidelizacion arreglos1.bpmn`](./BPMN/modelo%20to-be%20+%20fidelizacion%20arreglos1.bpmn) (`Process_1pot1gs00`), exportaciones [`.png`](./BPMN/modelo%20to-be%20+%20fidelizacion%20arreglos1.png) y [`.svg`](./BPMN/modelo%20to-be%20+%20fidelizacion%20arreglos1.svg) y [`README.md`](./BPMN/README.md). |
| [`/Proyecto-1-WebServices`](./Proyecto-1-WebServices) | Camila Vega | **Implementado y Verificado (JAX-RS)** | `ClientesResource.java` (Jersey/JAX-RS + Spring Boot 4.1.2 + `JdbcTemplate`): `GET /jakarta/clientes`, `GET /jakarta/clientes/{id_lead}` (HTTP `200`/`400`/`404`) y `GET /api/clientes`. Configuración `PELUDITOS_*` en `application.properties` (puerto `8081`) y evidencias `Entrega4_*.png`. |
| [`/Proyecto-2-ExternalWorker`](./Proyecto-2-ExternalWorker) | Gabriel Arellano | **Implementado e Integrado** | [`worker.php`](./Proyecto-2-ExternalWorker/worker.php) desacoplado de MariaDB: atiende `registrar-resultado-lead` (ramas *Lead Convertido* y *Lead Perdido*), consume `GET /jakarta/clientes` (`8081`), escribe `worker.log`, reporta fallos (`/fail`, 3 reintentos, `PT30S`) y usa [`config.example.php`](./Proyecto-2-ExternalWorker/config.example.php) / ENV. |
| [`/Proyecto-3-WebApp`](./Proyecto-3-WebApp) | Gabriel Arellano | **Implementado e Integrado** | Bandeja Web institucional (`img/logo-peluditos-chile.webp` y paleta CSS), formulario transaccional cliente/mascota/consulta (`registrar_lead.php` inicia `Process_1pot1gs00`), módulos de seguimientos y fidelización sobre MariaDB y configuración externa ([`api/config.example.php`](./Proyecto-3-WebApp/api/config.example.php) / ENV). |
| [`/Videos/Entrega-4`](./Videos/Entrega-4) | Equipo Grupo 4 | **Consolidado (Examen Final)** | Enlaces públicos a los 3 videos obligatorios (uso, técnico de 4 bloques e instalación) en [`Videos/Entrega-4/README.md`](./Videos/Entrega-4/README.md). |
| [`/Actas`](./Actas) | Constanza Núñez | **Completado** | Actas de planificación, seguimiento de acuerdos, gestión de riesgos y cierre final del proyecto. |

---

## 2. Arquitectura Final del Sistema (Entrega 4 — MVP)

![Diagrama UML de Despliegue y Componentes — Entrega 4](./Arquitectura/Arquitectura-entrega-4-final.drawio.png)

### Trazabilidad del Flujo Integrado (Recorrido Principal MVP)

1. **Registro transaccional desde Bandeja Web (`Proyecto-3-WebApp`):** La emprendedora ingresa cliente, mascota y consulta en `index.html`. `api/registrar_lead.php` valida los datos, inserta de forma atómica en `leads`, `pet` y `seguimientos` dentro de `peluditos_db` (**Flujo 2**) e inicia una instancia del proceso **`Process_1pot1gs00`** en Flowable REST (`puerto 8080`) pasando la variable `id_lead` (**Flujo 1**).
2. **Orquestación en Flowable OSS 8.0.0 (`BPMN`):** Se ejecutan las tareas de usuario (*Responder Consulta Registrando Datos de Posible Cliente* y *Agendar Seguimiento Comercial*). La compuerta evalúa `seConcretoLaVenta` y deriva a *Sincronizar Datos de Cliente en Base de Datos* (`true`) o *Registrar Venta no Realizada* (`false`); ambas tareas externas publican en el tópico **`registrar-resultado-lead`**, persistiendo el estado del motor en `flowable_db` (**Flujo 5**).
3. **Automatización desacoplada vía External Worker (`Proyecto-2-ExternalWorker`):** `worker.php` adquiere los trabajos del tópico `registrar-resultado-lead` mediante HTTP Polling contra Flowable (**Flujo 3**) y, **sin conectarse directamente a MariaDB**, consulta al servicio web **Jakarta REST** en el puerto `8081` (**Flujo 4**).
4. **Consulta de datos vía JAX-RS (`Proyecto-1-WebServices`):** `ClientesResource.java` (Jersey / Spring Boot 4.1.2) consulta la tabla `leads` en `peluditos_db` (`puerto 3306`) mediante `JdbcTemplate` (**Flujo 6**) y responde en formato JSON.
5. **Cierre o Reintento Controlado:** Si el cliente existe, el Worker completa el trabajo en Flowable y la instancia finaliza en **Lead Convertido** o **Lead Perdido**. Ante caídas del servicio o datos inválidos, registra el detalle con fecha y hora en `worker.log` e invoca `/fail` (hasta 3 reintentos cada `PT30S`).

---

## 3. Configuración Externa y Portabilidad entre Entornos

No existen contraseñas reales ni archivos de configuración local versionados en Git (`.gitignore` excluye `config.local.php`). Todos los módulos leen parámetros desde variables de entorno (`PELUDITOS_*`) o archivos locales creados a partir de plantillas de ejemplo:

### A. Servicio Web Jakarta REST (`Proyecto-1-WebServices/.../application.properties`)

| Variable de Entorno | Descripción | Valor por Defecto / Integración |
| :--- | :--- | :--- |
| `PELUDITOS_SERVER_PORT` | Puerto HTTP del servicio Java (usar `8081` para evitar choque con Flowable) | `8080` *(integración: `8081`)* |
| `PELUDITOS_JERSEY_PATH` | Ruta base para endpoints JAX-RS (Jersey) | `/jakarta` |
| `PELUDITOS_DB_URL` | Cadena JDBC hacia MariaDB | `jdbc:mariadb://127.0.0.1:3306/peluditos_db` |
| `PELUDITOS_DB_USER` | Usuario de conexión a MariaDB | `peluditos_app` |
| `PELUDITOS_DB_PASSWORD` | Contraseña de MariaDB *(obligatoria, sin valor en repositorio)* | *(Definir en el entorno)* |

### B. External Worker PHP (`Proyecto-2-ExternalWorker/config.example.php` → `config.local.php`)

| Variable de Entorno | Clave en `config.local.php` | Descripción | Valor por Defecto |
| :--- | :--- | :--- | :--- |
| `PELUDITOS_FLOWABLE_URL` | `flowable_url` | URL base de Flowable REST | `http://127.0.0.1:8080/flowable-rest` |
| `PELUDITOS_FLOWABLE_USER` | `flowable_usuario` | Usuario de Flowable REST | *(Obligatorio, sin defecto)* |
| `PELUDITOS_FLOWABLE_PASSWORD` | `flowable_password` | Contraseña de Flowable REST | *(Obligatoria, sin defecto)* |
| `PELUDITOS_WS_URL` | `servicio_url` | URL base del servicio web JAX-RS | `http://127.0.0.1:8081/jakarta` |
| `PELUDITOS_WORKER_ID` | `worker_id` | Identificador del Worker | `peluditos-worker-1` |

### C. Aplicación Web PHP (`Proyecto-3-WebApp/api/config.example.php` → `api/config.local.php`)

| Variable de Entorno | Clave en `api/config.local.php` | Descripción | Valor por Defecto |
| :--- | :--- | :--- | :--- |
| `PELUDITOS_DB_HOST` | `db_host` | Host de MariaDB | `127.0.0.1` |
| `PELUDITOS_DB_PORT` | `db_puerto` | Puerto de MariaDB | `3306` |
| `PELUDITOS_DB_NAME` | `db_nombre` | Esquema de negocio | `peluditos_db` |
| `PELUDITOS_DB_USER` | `db_usuario` | Usuario de MariaDB | *(Obligatorio, sin defecto)* |
| `PELUDITOS_DB_PASSWORD` | `db_password` | Contraseña de MariaDB | *(Obligatoria, sin defecto)* |
| `PELUDITOS_FLOWABLE_SERVICE_URL` | `flowable_url` | URL del servicio REST de Flowable | `http://127.0.0.1:8080/flowable-rest/service` |
| `PELUDITOS_FLOWABLE_USER` | `flowable_usuario` | Usuario de Flowable REST | *(Obligatorio, sin defecto)* |
| `PELUDITOS_FLOWABLE_PASSWORD` | `flowable_password` | Contraseña de Flowable REST | *(Obligatoria, sin defecto)* |

```powershell
# Ejemplo de variables en PowerShell para el Servicio Web (sin secretos reales)
$env:PELUDITOS_DB_URL = "jdbc:mariadb://127.0.0.1:3306/peluditos_db"
$env:PELUDITOS_DB_USER = "peluditos_app"
$env:PELUDITOS_DB_PASSWORD = "REEMPLAZAR_CON_CONTRASENA_LOCAL"
$env:PELUDITOS_JERSEY_PATH = "/jakarta"
$env:PELUDITOS_SERVER_PORT = "8081"

```

---

## 4. Instrucciones de Instalación y Puesta en Marcha (Entorno Limpio)

### Requisitos y Versiones

* **Base de datos y servidor Web PHP:** XAMPP (Apache + MariaDB `InnoDB`/`utf8mb4` + PHP 8.x).
* **Motor BPMN:** Flowable OSS `8.0.0` (`flowable-rest.war`) sobre Apache Tomcat 11 con **Java 17**.
* **Servicios Web REST:** **Java JDK 21** y Apache Maven Wrapper (`mvnw.cmd`).

### Orden de Instalación y Arranque

1. **Base de Datos (`MariaDB`, puerto `3306`) y Apache:**
* Iniciar `MySQL` y `Apache` desde XAMPP.
* Importar [`Base-de-Datos/esquema_peluditos.sql`](https://www.google.com/search?q=./Base-de-Datos/esquema_peluditos.sql) para crear `peluditos_db` (con `leads`, `pet`, `seguimientos` y `fidelizacion`) y crear la base vacía `flowable_db` para el motor BPMN.


2. **Motor BPMN (`Flowable OSS 8.0.0`, puerto `8080`):**
* Iniciar Apache Tomcat 11 (Java 17) pasando la configuración externa mediante `-Dspring.config.additional-location` hacia `flowable_db` (incluyendo `sslMode=disable` para MariaDB local).
* Desplegar el modelo definitivo [`BPMN/modelo to-be + fidelizacion arreglos1.bpmn`](https://www.google.com/search?q=./BPMN/modelo%2520to-be%2520%2B%2520fidelizacion%2520arreglos1.bpmn) (`Process_1pot1gs00`).


3. **Servicio Web Jakarta REST (`Proyecto-1-WebServices`, puerto `8081`):**
```powershell
cd Proyecto-1-WebServices\peluditos-webservice
$env:PELUDITOS_DB_URL = "jdbc:mariadb://127.0.0.1:3306/peluditos_db"
$env:PELUDITOS_DB_USER = "peluditos_app"
$env:PELUDITOS_DB_PASSWORD = "REEMPLAZAR_CON_CONTRASENA_LOCAL"
$env:PELUDITOS_JERSEY_PATH = "/jakarta"
$env:PELUDITOS_SERVER_PORT = "8081"
.\mvnw.cmd spring-boot:run

```


* Verificar en el navegador `http://127.0.0.1:8081/jakarta/clientes` y `http://127.0.0.1:8081/jakarta/clientes/1`.


4. **External Worker (`Proyecto-2-ExternalWorker`):**
* Copiar `Proyecto-2-ExternalWorker/config.example.php` como `config.local.php` y completar credenciales de Flowable (o definir `PELUDITOS_FLOWABLE_USER` y `PELUDITOS_FLOWABLE_PASSWORD` por entorno).
* Ejecutar:
```powershell
cd Proyecto-2-ExternalWorker
C:\xampp\php\php.exe worker.php

```




5. **Bandeja Web (`Proyecto-3-WebApp`):**
* Copiar `Proyecto-3-WebApp/api/config.example.php` como `api/config.local.php` y completar credenciales de MariaDB y Flowable.
* Publicar la carpeta en `htdocs/peluditos/` de XAMPP y abrir `http://localhost/peluditos/`.


6. **Prueba de funcionamiento y persistencia:**
* Registrar un cliente de prueba con su mascota y consulta desde la Bandeja Web (verificando la creación en `peluditos_db` y el ID de proceso en Flowable), actualizar su seguimiento y reiniciar los servicios para comprobar que los datos permanecen persistidos en MariaDB.



---

## 5. Pruebas Realizadas, Manejo de Errores y Alcance MVP

| Escenario | Componente(s) | Resultado Verificado | Evidencia |
| --- | --- | --- | --- |
| **1. Venta concretada (`seConcretoLaVenta = true`)** | Flowable + Worker + JAX-RS + MariaDB | Con `Process_1pot1gs00` y `id_lead = 1`, el Worker atiende `registrar-resultado-lead`, consulta `GET /jakarta/clientes` y finaliza en **Lead Convertido**. | [`Proyecto-2-ExternalWorker/README.md`](https://www.google.com/search?q=./Proyecto-2-ExternalWorker/README.md) |
| **2. Venta no concretada (`seConcretoLaVenta = false`)** | Flowable + Worker + JAX-RS + MariaDB | El Worker atiende `Registrar Venta no Realizada` bajo el mismo tópico y finaliza en **Lead Perdido**. | [`Proyecto-2-ExternalWorker/README.md`](https://www.google.com/search?q=./Proyecto-2-ExternalWorker/README.md) |
| **3. Consulta general e individual JAX-RS (`200`)** | `Proyecto-1-WebServices` (puerto `8081`) | `GET /jakarta/clientes`, `GET /jakarta/clientes/1` y `GET /api/clientes` devuelven los registros desde `peluditos_db` en JSON. | [`Evidencia/`](https://www.google.com/search?q=./Proyecto-1-WebServices/peluditos-webservice/Evidencia) (`Entrega4_Cliente_No_Encontrado_404.png`)|
| **4. Manejo de errores HTTP `400` y `404**` | `Proyecto-1-WebServices` y Worker | `GET /jakarta/clientes/0` responde **HTTP 400**; `GET /jakarta/clientes/99999` responde **HTTP 404**. En el Worker, un ID inexistente registra error en `worker.log` y descuenta reintentos sin avanzar erróneamente el proceso. | [`Evidencia/`](https://www.google.com/search?q=./Proyecto-1-WebServices/peluditos-webservice/Evidencia) y `worker.log` |
| **5. Servicio caído y recuperación automática** | External Worker + Flowable | Con el servicio Java detenido (`HTTP 0`), el Worker reporta `/fail` (`PT30S`) y completa la tarea automáticamente al levantarse el servicio. | [`Proyecto-2-ExternalWorker/README.md`](https://www.google.com/search?q=./Proyecto-2-ExternalWorker/README.md) |
| **6. Validación transaccional y de entrada** | `Proyecto-3-WebApp` (`index.html`, `script.js`, `registrar_lead.php`) | Exige 8 dígitos tras `+569`, fecha de cumpleaños no futura y transacción atómica sobre `leads`, `pet` y `seguimientos` (con `rollback` ante fallo). | [`Proyecto-3-WebApp/api/registrar_lead.php`](https://www.google.com/search?q=./Proyecto-3-WebApp/api/registrar_lead.php) |

### Limitaciones Conocidas del MVP y Escalabilidad Post-MVP

Con el objetivo de asegurar un recorrido estable y verificable de principio a fin, las siguientes capacidades quedan explícitamente documentadas como limitaciones conocidas o margen de escalabilidad fuera del MVP:

1. **Consumo del listado vs. endpoint individual en el Worker:** `ClientesResource.java` ya implementa y valida `GET /jakarta/clientes/{id_lead}`; sin embargo, `buscarCliente()` en `worker.php` mantiene temporalmente el filtrado sobre `GET /jakarta/clientes` (su reemplazo requiere modificar únicamente esa función).
2. **Tópicos de fidelización y operaciones REST de escritura:** los tópicos `procesar-fidelizacion` y `registrar-resultado-oferta` del modelo BPMN, así como eventuales endpoints `POST`/`PATCH` en JAX-RS para persistir resultados de venta desde el Worker, quedan proyectados para una iteración posterior (actualmente los seguimientos y campañas se actualizan desde la WebApp contra MariaDB).
3. **Mensajería y alertas automáticas:** el envío automático de notificaciones (ej. WhatsApp) queda representado como componente proyectado post-MVP en el diagrama de arquitectura.

---

## 6. Guía de Uso y Videos Obligatorios (Entrega 4 — Examen Final)

* 📘 **Guía de Uso para la Emprendedora:** [`GUIA_DE_USUARIO.md`](https://www.google.com/search?q=./GUIA_DE_USUARIO.md)
* 🎬 **Índice Consolidado de Videos Obligatorios (Uso, Técnico 4 bloques e Instalación):** [`Videos/Entrega-4/README.md`](https://www.google.com/search?q=./Videos/Entrega-4/README.md)



