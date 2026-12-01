# Videos Obligatorios — Entrega 4 / Examen Final (Grupo 4)


---

## 1. Videotutorial de Uso para la Emprendedora

https://drive.google.com/file/d/1XHr3GfnTGuvcMGOKgaiVwoVR9Bv4dQFv/view?usp=sharing

**Contenido:** Recorrido guiado por la interfaz web de Peluditos Pet Chile (`Proyecto-3-WebApp/index.html`) —registro de clientes potenciales y mascota, seguimientos comerciales y campañas de fidelización—, respaldado por el procedimiento paso a paso y tabla de errores habituales documentados en [`GUIA_DE_USUARIO.md`](../../GUIA_DE_USUARIO.md).
- **Nota de alcance:** La grabación muestra el recorrido de la interfaz; la ejecución de procesos automatizados y la persistencia dependen de los servicios de backend configurados según el entorno de instalación.

---

## 2. Video Técnico para el Docente (10 pts)
> **Reglas de rúbrica:** Participación oral obligatoria de los 4 integrantes (máximo **5 minutos** por persona / **20 minutos** en total). El recorrido comienza con el **diagrama de arquitectura actualizado**.

- **Bloque 1 — Arquitectura, Despliegue, Documentación y Consolidación (Constanza Núñez):** https://drive.google.com/file/d/11BbVbZwxWqYnpvpJV-iOv_MzwZQuS9ig/view?usp=sharing
  - *Contenido:* Diagrama de arquitectura final como punto de partida, organización del monorepo, configuración externa, guía de uso, actas, trazabilidad y limitaciones conocidas.
- **Bloque 2 — Modelos BPMN y Orquestación en Flowable OSS (José Loyola):** https://drive.google.com/file/d/1jorIVdujCiNOcxPsV37d5scK6Je8LcSM/view?usp=sharing
  - *Contenido:* Modelos BPMN definitivos (editables e imagen), variables, tópicos alineados con el Worker y demostración del proceso desplegado en Flowable OSS.
- **Bloque 3 — Servicios Web Jakarta REST y Pruebas (Camila Vega):** https://drive.google.com/file/d/1vcsGaceXn3rv6nWZx306ijIc6CVGijd9/view?usp=sharing 
  - *Contenido:* Endpoints JAX-RS implementados, configuración externa sin secretos reales, integración con el Worker y pruebas funcionales/manejo de errores (`400`/`404`).
- **Bloque 4 — Interfaz Propia, External Worker y Persistencia MariaDB (Gabriel Arellano):** `[Pendiente enlace Entrega 4]`
  - *Contenido:* Recorrido integrado desde la Bandeja Web, ejecución del External Worker contra JAX-RS, externalización de configuración PHP y demostración de persistencia real tras reiniciar los componentes.

---

## 3. Videotutorial Técnico: Instalación y Puesta en Marcha 
- **Responsable:** *[]*
- **Enlace:** `[Pendiente enlace Entrega 4]`
- **Contenido:** Procedimiento reproducible y coherente con el `README.md` principal: requisitos de software y versiones, obtención del código, preparación de bases de datos (`peluditos_db` y `flowable_db`), configuración de variables de entorno con valores de ejemplo (sin secretos reales), orden de arranque de componentes, verificación del estado y prueba funcional final.
