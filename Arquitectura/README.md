# Arquitectura y Seguimiento — Entrega 4 (Examen Final / MVP)

> **Estado del documento:** Versión de cierre de Entrega 4 (30/11/2026). El diagrama UML y el detalle técnico reflejan la arquitectura consolidada del **Producto Mínimo Viable (MVP)** integrado de principio a fin (`WebApp` → `MariaDB` / `Flowable OSS 8.0.0` → `External Worker` → `Servicio Web Jakarta REST` → `MariaDB`), con configuración externalizada en todos los módulos (sin secretos en el repositorio) y delimitación explícita del alcance proyectado post-MVP.

## 1. Arquitectura final (MVP) y límites de despliegue

![Diagrama UML de Despliegue y Componentes — Entrega 4](./Arquitectura-entrega-4-final.drawio.png)

El sistema se organiza en cuatro capas funcionales, separando el nodo cliente (navegador web) del entorno de ejecución y despliegue configurable mediante variables de entorno (`PELUDITOS_*`) y archivos locales excluidos del control de versiones (`config.local.php`):

1. **Capa de Presentación y Bandeja Web (`Proyecto-3-WebApp` — Verde):** Interfaz web desarrollada en HTML, CSS, JavaScript y PHP sobre Apache/XAMPP, con identidad visual de Peluditos Pet Chile (`img/logo-peluditos-chile.webp` y paleta institucional naranjo vía variables CSS).
   - **Operación integrada:** cubre el registro transaccional de clientes potenciales, mascota y consulta (`api/registrar_lead.php` sobre `leads`, `pet` y `seguimientos`), el seguimiento comercial (`api/listar_seguimientos.php` y `api/actualizar_seguimiento.php`) y la gestión de campañas de fidelización (`api/gestionar_fidelizacion.php`) (**Flujo 2**). Al registrar un nuevo cliente, inicia automáticamente una instancia del proceso `Process_1pot1gs00` en la API REST de Flowable enviando `id_lead` (**Flujo 1**).
   - **Configuración externa (resuelto en E4):** `api/config.php`, `api/conexion.php` y `api/flowable_config.php` leen variables de entorno `PELUDITOS_*` o el archivo local `api/config.local.php` (a partir de la plantilla `api/config.example.php`), sin credenciales por defecto en el código.
   - *Margen de escalabilidad (Amarillo):* módulo de mensajería y alertas automáticas proyectado para una etapa post-MVP.

2. **Capa de Orquestación BPMN (`BPMN` — Verde):** Flowable OSS `8.0.0` (`flowable-rest`) ejecutado sobre Apache Tomcat 11 con Java 17 en el puerto `8080`, conectado a su base relacional `flowable_db` (**Flujo 5**) con configuración externa (`-Dspring.config.additional-location` y `sslMode=disable` para MariaDB local).
   - **Modelo definitivo en ejecución:** `BPMN/modelo to-be + fidelizacion arreglos1.bpmn` (`Process_1pot1gs00`), que limpia y estandariza los nombres de tópicos externos (`registrar-resultado-lead` en el flujo de atención y conversión de leads; `procesar-fidelizacion` y `registrar-resultado-oferta` en la rama de fidelización individual).

3. **Capa de Automatización y Servicios Web Jakarta REST (`Proyecto-2-ExternalWorker` y `Proyecto-1-WebServices` — Verde):**
   - **External Worker (`Proyecto-2-ExternalWorker/worker.php` — PHP CLI):** completamente desacoplado del acceso directo a MariaDB. Ejecuta HTTP Polling contra Flowable (**Flujo 3**) sobre el tópico definitivo `registrar-resultado-lead` (cubriendo tanto *Lead Convertido* como *Lead Perdido* según `seConcretoLaVenta`), consulta el servicio web Jakarta REST en el puerto `8081` (**Flujo 4**), registra trazas en `worker.log` y reporta fallos mediante `/fail` con hasta 3 reintentos (`PT30S`). Su configuración se gestiona mediante variables `PELUDITOS_*` o `config.local.php` (plantilla `config.example.php`, sin credenciales en código).
   - **Servicios Web Jakarta REST (`Proyecto-1-WebServices`):** servicio en Java 21, Spring Boot `4.1.2` y Jersey (JAX-RS), desplegado en puerto configurable (`8081` vía `PELUDITOS_SERVER_PORT` para evitar colisión con Flowable en `8080`). Expone y valida localmente `GET /jakarta/clientes`, `GET /jakarta/clientes/{id_lead}` (con manejo de errores HTTP `400` para ID inválido y `404` para registro inexistente) y `GET /api/clientes` (Spring MVC). Accede a la tabla `leads` de `peluditos_db` mediante `JdbcTemplate` (**Flujo 6**) usando parámetros externalizados en `application.properties` (`PELUDITOS_*`, sin contraseña por defecto).
   - *Limitación conocida MVP / Escalabilidad (Amarillo):* en el estado actual del Worker, la búsqueda se realiza sobre `GET /jakarta/clientes` (aunque `GET /jakarta/clientes/{id_lead}` ya se encuentra operativo y validado en el servicio). Los tópicos `procesar-fidelizacion` y `registrar-resultado-oferta`, así como eventuales operaciones REST de escritura (`POST`/`PATCH`), quedan fuera del alcance mínimo implementado y documentados como proyección post-MVP.

4. **Capa de Persistencia Relacional (`Base-de-Datos` — Azul):** MariaDB en el puerto `3306` (motor `InnoDB`, codificación `utf8mb4`), manteniendo la separación entre `flowable_db` (estado del motor BPMN) y `peluditos_db` (esquema de negocio definido en `Base-de-Datos/esquema_peluditos.sql`: tablas `leads`, `pet`, `seguimientos` y `fidelizacion`, vinculadas mediante tres claves foráneas), garantizando la persistencia real de los registros ante reinicios de los componentes.

## 2. Evolución arquitectónica (Entrega 2 → Entrega 4)

| Aspecto | Entrega 2 | Entrega 3 | Entrega 4 (MVP Final) |
| :--- | :--- | :--- | :--- |
| **Servicios Web (`Proyecto-1`)** | Consulta mediante `@RestController` (Spring MVC); JAX-RS estático en puerto `8080`. | JAX-RS (`ClientesResource.java`) con `GET /jakarta/clientes` y `/{id_lead}` (`400`/`404`) en puerto `8081`. | Validación completa en puerto `8081` (`Spring Boot 4.1.2`), evidencias `200`/`400`/`404` y configuración `PELUDITOS_*` documentada sin secretos. |
| **Orquestación BPMN (`BPMN`)** | Modelo inicial en local/Cloud sin tópicos unificados. | `modelo to-be+fidelizacion.bpmn` (`Process_1pot1gs`), tópico antiguo y ajuste de fidelización pendiente. | Modelo definitivo `modelo to-be + fidelizacion arreglos1.bpmn` (`Process_1pot1gs00`) en Flowable OSS `8.0.0`, con tópicos limpios y trazables. |
| **External Worker (`Proyecto-2`)** | Conexión directa a MariaDB (`mysqli`), tópico `sincronizar-cliente`. | Desacoplado de MariaDB, consumo JAX-RS (`8081`), `worker.log` y reintentos `/fail`, tópico antiguo. | Alineado al tópico definitivo `registrar-resultado-lead` (ramas *Lead Convertido* y *Lead Perdido*), con `config.example.php` / `config.local.php` y ENV `PELUDITOS_*`. |
| **Interfaz Web (`Proyecto-3`)** | Paleta genérica verde sin logotipo; configuración fija en código. | Identidad visual institucional y conexión inicial a Flowable; credenciales aún en PHP. | Formulario completo (cliente, mascota y consulta en transacción), módulos de seguimiento y fidelización, inicio de `Process_1pot1gs00` y configuración externalizada (`api/config.example.php`). |
| **Base de Datos y Configuración** | Externalización parcial en Java; documentación de 3 tablas. | Esquema real de 4 tablas; ENV en Java y Worker, pendiente en WebApp. | Externalización completa en Java, Worker y WebApp (sin contraseñas en el repositorio) y persistencia relacional en `peluditos_db` + `flowable_db`. |

## 3. Alcance MVP, trazabilidad y artefactos de esta carpeta

Para efectos de transparencia y cumplimiento de la rúbrica, se distinguen explícitamente los componentes integrados y verificados (en verde y azul en el diagrama) de las capacidades de escalabilidad o limitaciones conocidas (en amarillo):
- **Recorrido MVP cubierto:** registro desde la WebApp → persistencia en `peluditos_db` → inicio de instancia `Process_1pot1gs00` en Flowable → procesamiento del tópico `registrar-resultado-lead` por el Worker → consulta al servicio Jakarta REST (`8081`) → cierre de instancia (*Lead Convertido* / *Lead Perdido*).
- **Limitaciones conocidas documentadas:** los tópicos `procesar-fidelizacion` y `registrar-resultado-oferta`, la escritura de resultados vía servicio REST y las alertas/mensajería automática se mantienen como proyección post-MVP para resguardar la estabilidad del flujo principal.
- **Artefactos vigentes (Entrega 4):**
  - Editable: `Arquitectura-entrega-4-final.drawio`
  - Exportaciones visuales: `Arquitectura-entrega-4-final.drawio.png` y `Arquitectura-entrega-4-final.svg`
