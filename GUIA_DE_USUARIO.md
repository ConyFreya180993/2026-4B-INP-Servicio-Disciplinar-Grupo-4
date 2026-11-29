# Guía de Uso de la Aplicación — Peluditos Pet Chile

> Esta guía explica paso a paso cómo utilizar el **Sistema de gestión de clientes y tareas** de **Peluditos Pet Chile** en el trabajo diario, sin necesidad de conocimientos técnicos. Sirve también como guion de referencia para el **Videotutorial de uso para la emprendedora**.

---

## 1. ¿Para qué sirve esta aplicación?

La **Bandeja de Tareas de Peluditos Pet Chile** permite centralizar en un solo lugar:
1. El registro de **clientes potenciales** que consultan por canales digitales (WhatsApp, Instagram o Facebook), junto con los datos de su **mascota** y su **consulta de pastel**.
2. El **seguimiento comercial** de cada consulta para registrar si terminó en venta concretada, venta no concretada o sigue pendiente.
3. El control de las **campañas de fidelización** (cumpleaños y celebraciones), cambiando su estado entre *Programado* y *Enviado*.

Toda la información se guarda en la base de datos del negocio (`peluditos_db`), por lo que permanece disponible aunque el equipo o los servicios se reinicien.

---

## 2. Cómo ingresar a la aplicación

1. Verifique con la persona encargada de soporte o instalación que los servicios del sistema estén encendidos (servidor web, base de datos MariaDB y motor de procesos Flowable, según las instrucciones del `README.md`).
2. Abra su navegador web habitual (Chrome, Edge o Firefox).
3. Ingrese la dirección web asignada a su entorno de trabajo (por ejemplo, `http://<DIRECCION_DEL_SERVIDOR>/Proyecto-3-WebApp/`).
4. Verá el encabezado institucional de **Peluditos Pet Chile** y las tres secciones principales dentro de la **Bandeja de Tareas**:
   - **Registrar clientes potenciales**
   - **Seguimientos comerciales**
   - **Fidelización de clientes**

> **Seguridad:** Esta aplicación no requiere mostrar contraseñas, tokens ni archivos de configuración interna durante el uso diario. Nunca comparta capturas de archivos de configuración ni credenciales del servidor.

---

## 3. Operaciones Principales (Paso a Paso)

### A. Registrar un nuevo cliente potencial, su mascota y su consulta

Cuando reciba una nueva consulta de un cliente:

1. Ubique la sección **Registrar clientes potenciales** (*"Ingresar nuevos clientes con su mascota y su consulta"*).
2. Complete todos los campos obligatorios del formulario:
   - **Nombre del Cliente:** nombre y apellido de quien consulta (ej. *Juan Pérez*, máximo 50 caracteres).
   - **Número de contacto:** el prefijo **`+569`** ya aparece fijo en el recuadro; ingrese únicamente los **8 dígitos restantes** (ej. `12345678`, sin espacios ni guiones).
   - **Canal de origen:** seleccione `WhatsApp`, `Instagram` o `Facebook`.
   - **Nombre de la mascota:** nombre del festejado (ej. *Luna*, máximo 50 caracteres).
   - **Tipo de mascota:** seleccione `Gato` o `Perro`.
   - **Cumpleaños de la mascota:** seleccione la fecha en el calendario (no se permiten fechas futuras).
   - **Consulta del cliente:** describa brevemente el pedido o consulta (ej. *Pastel de cumpleaños para Luna*, máximo 1000 caracteres).
   - **Tamaño del pastel:** seleccione `Pequeño`, `Mediano` o `Grande`.
3. Presione el botón **Registrar Cliente**.
4. **Resultado esperado en pantalla:**
   - Aparecerá un mensaje emergente de confirmación indicando: *"Cliente, mascota y consulta registrados, y proceso Flowable iniciado"*, junto con el **ID del cliente** y el **ID del proceso Flowable**.
   - El formulario se limpiará automáticamente y la nueva consulta aparecerá de inmediato en la tabla de **Seguimientos comerciales** en estado **`Pendiente`**.

---

### B. Consultar y actualizar seguimientos comerciales

Para revisar las consultas recibidas y registrar el resultado de cada venta:

1. Baje hasta la sección **Seguimientos comerciales** → tabla **Consultas pendientes**.
2. Revise las columnas disponibles: **Cliente**, **Mascota**, **Consulta**, **Estado** y **Acciones**.
3. En la fila del cliente que desea actualizar, abra la lista desplegable (*"Seleccione un resultado"*) y elija una opción:
   - **`Venta Concretada`**
   - **`Venta No Concretada`**
   - **`Pendiente`**
4. Haga clic en el botón **Guardar** de esa misma fila.
5. **Resultado esperado en pantalla:**
   - Aparecerá una confirmación indicando *"Seguimiento actualizado correctamente en MariaDB"* con el nombre del cliente, su mascota y el nuevo estado.
   - La columna **Estado** de la tabla se actualizará al instante y el cambio quedará guardado de forma permanente.

---

### C. Consultar y actualizar campañas de fidelización

Para llevar control de las campañas asociadas a fechas importantes de las mascotas:

1. Baje hasta la sección **Fidelización de clientes** → tabla **Campañas programadas**.
2. Revise los datos mostrados: **Cliente**, **Mascota**, **Fecha del evento** (en formato `DD-MM-AAAA`), **Tipo de campaña** (`Cumpleaños` o `Celebración`), **Estado** y **Acción**.
3. Para cambiar el estado de una campaña en la columna **Acción**, abra el selector (*"Seleccione un estado"*) y elija:
   - **`Programado`**
   - **`Enviado`**
4. Presione el botón **Guardar** de esa fila.
5. **Resultado esperado en pantalla:**
   - Verá el aviso *"Campaña actualizada correctamente en MariaDB"* con el detalle del cliente, mascota y nuevo estado, actualizándose la fila en pantalla.

---

## 4. Errores Habituales y Consideraciones Importantes

| Mensaje o situación en pantalla | Causa más común | Cómo resolverlo |
| :--- | :--- | :--- |
| **"Complete correctamente todos los campos."** o **"El telefono debe tener 8 digitos"** | Faltó llenar un campo obligatorio o el número de contacto no tiene exactamente 8 dígitos numéricos después de `+569`. | Revise que todos los campos estén completos y escriba solo los 8 números del teléfono (ej. `12345678`), sin espacios ni símbolos. |
| **"El cumpleaños no puede ser una fecha futura"** | Se seleccionó una fecha posterior al día de hoy. | Ingrese la fecha real de nacimiento o una fecha igual o anterior a hoy. |
| **"Debe seleccionar un resultado válido."** o **"Debe seleccionar un estado válido."** | Se presionó **Guardar** en una tabla sin elegir primero una opción en la lista desplegable. | Abra el selector de esa fila, elija un estado y vuelva a presionar **Guardar**. |
| **"Cliente, mascota y consulta registrados en MariaDB, pero no se pudo iniciar Flowable"** | Los datos del cliente y su mascota **sí quedaron guardados** en la base de datos, pero el motor de procesos Flowable estaba detenido o reiniciándose. | No vuelva a ingresar al cliente (para evitar duplicados). Avise a soporte técnico para revisar que Flowable esté iniciado. |
| **"No se pudieron cargar los seguimientos..."** o **"Falta la configuración de la base de datos."** | El servidor de base de datos MariaDB está apagado o falta el archivo local de configuración del entorno. | Solicite al encargado técnico verificar el estado de MariaDB y la configuración del servidor según el `README.md`. |

---

## 5. Alcance Actual y Consideraciones de Uso

- **Persistencia comprobada:** al recargar la página o reiniciar los servicios, los clientes, seguimientos y campañas guardados vuelven a cargarse automáticamente desde MariaDB.
- **Integración con procesos:** al registrar un nuevo cliente se inicia automáticamente su proceso de atención en Flowable. Las tareas internas del flujo automatizado y futuras ampliaciones del módulo de fidelización automática están detalladas en la documentación técnica (`README.md`) como alcance proyectado tras el Producto Mínimo Viable (MVP).
