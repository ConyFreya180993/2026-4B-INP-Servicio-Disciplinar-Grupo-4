Servicios Web REST – Peluditos Pet Chile
Integración de Plataformas – Servicio Disciplinar – Grupo 4
Entrega 4 – Examen final
Responsable del componente: Camila Vega
Fecha de pruebas locales: 29 de noviembre de 2026
1. Descripción del componente
El módulo de Servicios Web proporciona operaciones REST en Java para consultar información de clientes potenciales (leads) almacenada en MariaDB. Forma parte de la arquitectura de Peluditos Pet Chile, junto con Flowable OSS, el External Worker desarrollado en PHP y la aplicación web propia.

El servicio utiliza Jakarta REST (JAX-RS) mediante Jersey y Spring JDBC para recuperar datos de la tabla leads y entregar respuestas en formato JSON. También conserva un endpoint de consulta general desarrollado con Spring MVC.

Estado: servicio de consulta implementado y probado localmente. La integración completa con el proceso BPMN definitivo requiere validación conjunta.
2. Tecnologías
- Java JDK 21.
- Spring Boot 4.1.2.
- Spring Web / Spring MVC.
- Jakarta REST (JAX-RS) y Jersey.
- Spring JDBC (JdbcTemplate).
- MariaDB.
- Apache Maven (Maven Wrapper).
- Visual Studio Code, Git y GitHub.
3. Estructura del componente
- src/main/java/com/example/peluditoswebservice/ClientesResource.java: recursos Jakarta REST de consulta de clientes.
- src/main/java/com/example/peluditoswebservice/JerseyConfig.java: registro de ClientesResource.
- src/main/java/com/example/peluditoswebservice/ClientesController.java: consulta mediante Spring MVC.
- src/main/java/com/example/peluditoswebservice/PruebaController.java: servicio de prueba inicial.
- src/main/resources/application.properties: configuración del servicio y conexión a la base de datos.
- pom.xml: dependencias Maven.
- Evidencia/: capturas de las pruebas realizadas.
4. Operaciones REST
Método	Endpoint	Entrada	Resultado	Estado
GET	/jakarta/clientes	Sin parámetros	Listado de leads en JSON	Verificado localmente
GET	/jakarta/clientes/{id_lead}	ID entero positivo	Cliente en JSON	Verificado localmente
GET	/api/clientes	Sin parámetros	Listado de leads en JSON	Verificado localmente
GET	/api/consultas/prueba	Sin parámetros	Estado y mensaje JSON	Documentado en etapas anteriores; no vuelto a probar en Entrega 4


La ruta base de Jersey es /jakarta por defecto y puede configurarse mediante PELUDITOS_JERSEY_PATH.
4.1. Consulta general
GET http://localhost:8081/jakarta/clientes

Consulta SQL:
SELECT * FROM leads;
Durante las pruebas del 29 de noviembre se recuperaron tres registros en formato JSON.
4.2. Consulta individual
GET http://localhost:8081/jakarta/clientes/1

Consulta SQL parametrizada:
SELECT * FROM leads WHERE id_lead = ?;
Ejemplo ilustrativo de respuesta JSON (datos ficticios):
{
  "id_lead": 1,
  "nombre_cliente": "Cliente de ejemplo",
  "contacto_cliente": "900000000",
  "canal_origen": "Instagram",
  "fecha_registro": "2026-10-25T22:14:33.000+00:00"
}
La consulta devuelve un objeto JSON correspondiente al identificador solicitado.
4.3. Validación y manejo de errores
Código HTTP	Condición
200	Consulta exitosa
400	Identificador menor o igual a cero
404	Identificador válido sin registro asociado


El recurso utiliza WebApplicationException para indicar los errores 400 y 404. En las pruebas desde Chrome, Spring Boot presentó su página de error predeterminada con el código correspondiente. No se afirma que los errores devuelvan un cuerpo JSON personalizado.
5. Configuración externa
La conexión a MariaDB y los parámetros del servidor se definen en application.properties mediante variables de entorno.
Variable	Propósito	Valor predeterminado
PELUDITOS_DB_URL	URL JDBC de MariaDB	jdbc:mariadb://127.0.0.1:3306/peluditos_db
PELUDITOS_DB_USER	Usuario de base de datos	peluditos_app
PELUDITOS_DB_PASSWORD	Contraseña de base de datos	Sin valor predeterminado
PELUDITOS_JERSEY_PATH	Ruta base de Jakarta REST	/jakarta
PELUDITOS_SERVER_PORT	Puerto del servicio	8080


Para la ejecución integrada se utiliza el puerto 8081, reservando el 8080 para Flowable según la configuración del equipo.

Los valores pueden cambiarse sin modificar el código fuente. No se deben publicar contraseñas reales, tokens ni archivos de configuración local que contengan secretos.
6. Instalación y ejecución local
6.1. Requisitos
- Java JDK 21 disponible en la terminal.
- MariaDB en ejecución.
- Base de datos peluditos_db y tabla leads, preparadas según los scripts o instrucciones del equipo.
- Usuario de aplicación autorizado para consultar la tabla.
- Código fuente del repositorio y Maven Wrapper.
6.2. Configurar el entorno
Abrir PowerShell desde la raíz del repositorio:
cd Proyecto-1-WebServices/peluditos-webservice
$env:PELUDITOS_DB_URL = "jdbc:mariadb://127.0.0.1:3306/peluditos_db"
$env:PELUDITOS_DB_USER = "peluditos_app"
$env:PELUDITOS_DB_PASSWORD = "REEMPLAZAR_CON_CONTRASENA_LOCAL"
$env:PELUDITOS_JERSEY_PATH = "/jakarta"
$env:PELUDITOS_SERVER_PORT = "8081"
Reemplazar el valor de ejemplo de la contraseña por la credencial local autorizada. No incluir la contraseña real en capturas, videos ni commits.
6.3. Iniciar el servicio
.\mvnw.cmd clean compile
.\mvnw.cmd spring-boot:run
Comprobar que la terminal indique el inicio de Tomcat en el puerto 8081. Mantener esta terminal abierta durante las pruebas.
6.4. Verificar el funcionamiento
Desde el navegador:
- http://localhost:8081/jakarta/clientes
- http://localhost:8081/jakarta/clientes/1
- http://localhost:8081/jakarta/clientes/99999
- http://localhost:8081/jakarta/clientes/0
El ID 1 debe existir en los datos de prueba y el ID 99999 debe estar ausente para reproducir estos resultados. En otro entorno, utilizar identificadores equivalentes.
7. Pruebas de la Entrega 4
Pruebas locales realizadas el 29 de noviembre de 2026:
Prueba	Resultado observado	Estado
Inicio de Spring Boot	Tomcat iniciado en puerto 8081	Correcto
GET /api/clientes	Tres registros JSON	Correcto
GET /jakarta/clientes	Tres registros JSON	Correcto
GET /jakarta/clientes/1	Registro individual en JSON	Correcto
GET /jakarta/clientes/99999	HTTP 404 – Not Found	Correcto
GET /jakarta/clientes/0	HTTP 400 – Bad Request	Correcto
Comunicación real con Worker y Flowable	No ejecutada durante estas pruebas	Pendiente de validación conjunta
Servicio caído y reintentos del Worker	No ejecutada durante estas pruebas	Pendiente de validación conjunta


8. Evidencias
Las capturas se guardan en la carpeta Evidencia/. Nombres previstos para las nuevas evidencias de la Entrega 4:
Archivo	Descripción
Entrega4_Servicio_Java_8081.png	Inicio del servicio Java en puerto 8081
Entrega4_Consulta_REST_Clientes.png	Consulta general mediante Spring MVC
Entrega4_Jakarta_REST_MariaDB.png	Consulta general mediante Jakarta REST
Entrega4_Consulta_Cliente_ID.png	Consulta individual mediante Jakarta REST
Entrega4_Cliente_No_Encontrado_404.png	Prueba con cliente inexistente
Entrega4_ID_Invalido_400.png	Prueba con identificador inválido


Verificar que los nombres coincidan con los archivos efectivamente incorporados al repositorio. Utilizar únicamente datos de prueba o anonimizar información personal antes de publicar las evidencias.

Se conservan las evidencias históricas de las entregas anteriores en la misma carpeta.
9. Relación con el External Worker y Flowable
El Worker PHP tiene configurada como URL base del servicio:
http://127.0.0.1:8081/jakarta
Su configuración permite reemplazar esa dirección mediante PELUDITOS_WS_URL o config.local.php.

En el código del Worker revisado, la función buscarCliente() consulta /clientes y busca el identificador dentro del listado. El endpoint individual /clientes/{id_lead} ya se encuentra disponible y ha sido validado localmente, por lo que el responsable del Worker puede utilizarlo directamente.

La compatibilidad de las rutas fue revisada mediante inspección de código y configuración. Esto no sustituye una prueba de ejecución integrada.

El tópico atendido por el Worker revisado es registrar-resultado-lead. Según su documentación, quedan pendientes el registro del resultado de la venta mediante una operación de escritura y los tópicos procesar-fidelizacion y registrar-resultado-oferta. La implementación de operaciones adicionales debe acordarse según el alcance BPMN definitivo y el esquema de base de datos.

La versión definitiva de Flowable OSS debe confirmarse con el equipo, dado que la documentación de los componentes registra versiones diferentes.
10. Dificultades técnicas y soluciones
10.1. Rutas HTTP
Durante las pruebas, /clientes y /api/clientes/1 devolvieron HTTP 404. Al revisar ClientesResource.java, JerseyConfig.java y application.properties, se identificó que la ruta de Jakarta REST utiliza el prefijo /jakarta.

Se verificaron exitosamente /jakarta/clientes y /jakarta/clientes/1, sin necesidad de modificar el código.
10.2. Puerto del servidor
La aplicación inició inicialmente en el puerto predeterminado 8080. Se configuró PELUDITOS_SERVER_PORT=8081 antes de reiniciar el servicio, verificando que Tomcat iniciara en el nuevo puerto.
10.3. Avances anteriores
En las etapas previas se desarrolló el servicio inicial de prueba, se incorporó Jersey, se configuraron las dependencias Maven y se estableció la conexión con MariaDB mediante Spring JDBC. También se implementó el endpoint de consulta general con Spring MVC.
11. Estado final y limitaciones
El módulo de consulta REST se encuentra implementado y probado localmente. Se verificaron la consulta general, la búsqueda por ID, la conexión a MariaDB, el puerto configurable y los códigos de error 400 y 404.

Queda pendiente coordinar la ejecución conjunta con Flowable y el External Worker, verificar el comportamiento ante la caída del servicio y confirmar las operaciones adicionales necesarias para el alcance final. Las operaciones de escritura y fidelización no se declaran implementadas en este módulo.

Las evidencias y la documentación permiten reproducir las pruebas locales y facilitan la integración con los demás componentes del proyecto.