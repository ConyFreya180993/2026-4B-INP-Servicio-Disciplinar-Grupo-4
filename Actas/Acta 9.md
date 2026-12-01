# Acta de Cierre Final — Entrega 4 (Examen Final / MVP)

- **Proyecto:** Peluditos Pet Chile — Sistema de Gestión de Leads y Fidelización
- **Asignatura:** Integración de Plataformas — Servicio Disciplinar (Grupo 4)
- **Fecha de cierre:** 30 de noviembre de 2026
- **Responsable de consolidación:** Constanza Núñez Sánchez
- **Integrantes:** Camila Vega, Gabriel Arellano, José Loyola y Constanza Núñez

---

## 1. Objetivo del Cierre

Consolidar el monorepo definitivo para la **Entrega 4 (Examen Final)** bajo enfoque de **Producto Mínimo Viable (MVP)**, atendiendo las observaciones de la retroalimentación de la Entrega 3 , documentando con transparencia el estado real de cada entregable y generando la etiqueta de cierre `entrega-final`.

---

## 2. Resumen de Entregables Consolidados al Cierre

| Área / Entregable | Responsable | Estado al Cierre (30/11/2026) | Evidencia en el Repositorio |
| :--- | :--- | :--- | :--- |
| **Arquitectura Final (UML)** | Constanza Núñez | **Completado** | `Arquitectura/Arquitectura-entrega-4-final.drawio`, `.drawio.png`, `.svg` y `Arquitectura/README.md`. |
| **Documentación Raíz y Guía de Uso** | Constanza Núñez | **Completado** | `README.md` raíz actualizado y `GUIA_DE_USUARIO.md` alineada a los campos reales de la interfaz. |
| **Modelos BPMN Definitivos** | José Loyola | **Completado** | `BPMN/modelo to-be + fidelizacion arreglos1.bpmn` (`Process_1pot1gs00`), `.png`, `.svg` y `BPMN/README.md`. |
| **Servicios Web Jakarta REST (JAX-RS)** | Camila Vega | **Completado y Verificado** | `Proyecto-1-WebServices/` (`GET /jakarta/clientes`, `/{id_lead}`, manejo `400`/`404`, puerto `8081`, variables `PELUDITOS_*`, `README.md` y evidencias `Entrega4_*.png`). |
| **Base de Datos, External Worker y WebApp** | Gabriel Arellano | **Código y Docs en `main`** | `Base-de-Datos/esquema_peluditos.sql`, `Proyecto-2-ExternalWorker/` (`worker.php`, tópico `registrar-resultado-lead`, `config.example.php`, pruebas documentadas) y `Proyecto-3-WebApp/` (formulario transaccional con mascota, seguimientos, fidelización y `api/config.example.php`). |
| **Videotutorial de Uso (Emprendedora)** | Constanza Núñez *(contingencia)* | **Completado** | Enlace público en `Videos/Entrega-4/README.md` (recorrido de interfaz + respaldo en `GUIA_DE_USUARIO.md`). |
| **Video Técnico (Docente)** | Equipo Grupo 4 | **Parcial (3 de 4 bloques)** | Bloques 1 (Constanza), 2 (José) y 3 (Camila) publicados y verificados en `Videos/Entrega-4/README.md`. Bloque 4 (Gabriel) no entregado al cierre. |
| **Videotutorial de Instalación** | Gabriel Arellano | **No entregado al cierre** | Respaldo documental completo en Secciones 3 y 4 del `README.md` raíz y documentación por módulo. |

---

## 3. Decisiones Técnicas y Gestión de Contingencia al Cierre

1. **Congelamiento en alcance MVP:** Tras validar en `main` el flujo principal integrado (`Proyecto-3-WebApp` → `peluditos_db` → `Flowable OSS 8.0.0 / Process_1pot1gs00` → `External Worker / registrar-resultado-lead` → `Jakarta REST 8081`), se acordó no incorporar nuevas operaciones REST de escritura a último minuto para resguardar la estabilidad del sistema.
2. **Externalización y seguridad:** Todos los módulos (`Java`, `External Worker` y `WebApp`) operan con variables de entorno `PELUDITOS_*` y/o archivos `config.local.php` excluidos en `.gitignore`, publicando únicamente plantillas `config.example.php` sin credenciales reales.
3. **Contingencia de videos al cierre:** Habiéndose coordinado los pendientes por los canales del equipo el 29 y 30 de noviembre y sin respuesta ni entrega de material audiovisual adicional por parte de Gabriel Arellano hasta el horario límite de consolidación (23:00 del 30/11/2026), se activó un plan de contingencia para asegurar el **Videotutorial de Uso** (grabación honesta del recorrido de interfaz junto con `GUIA_DE_USUARIO.md`) y se procedió al cierre formal del repositorio para resguardar el cumplimiento del plazo del examen.

---

## 4. Limitaciones Conocidas Documentadas

- **Consumo de endpoint individual:** `GET /jakarta/clientes/{id_lead}` está operativo y verificado en `Proyecto-1-WebServices`, mientras `buscarCliente()` en `worker.php` mantiene el filtrado sobre `GET /jakarta/clientes`.
- **Tópicos de fidelización y escritura REST:** `procesar-fidelizacion`, `registrar-resultado-oferta`, endpoints de escritura (`POST`/`PATCH`) y mensajería automática quedan acotados como margen de escalabilidad post-MVP.
- **Evidencia audiovisual pendiente:** El Bloque 4 del video técnico y el videotutorial de instalación en entorno vivo quedaron pendientes al momento del etiquetado final.

---

## 5. Cierre Formal y Etiquetado

Se confirma la consolidación en la rama `main`, la verificación de enlaces públicos en `Videos/Entrega-4/README.md` y la creación de la etiqueta **`entrega-final`** previo al vencimiento del plazo oficial del 30/11/2026.
