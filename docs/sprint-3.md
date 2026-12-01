# Sprint 3 · Mejora visual

## Cambios realizados

- Inicio presenta las cinco secciones como tarjetas de navegación. La cuadrícula pasa de tres columnas a una en el modo móvil de DataFlex. Cada tarjeta usa un botón con foco visible y admite la activación con teclado.
- Los menús, listados y fichas emplean nombres en castellano. Las fichas comparten un estilo visual y el navegador permite ampliar la página con zoom.
- Los estilos se concentran en `AppHtml/CssStyle/application.css`. Los controles mantienen las rutas de navegación registradas en DataFlex.

## Contenido de las sesiones

### 23 de noviembre · Navegación y presentación

La vista Select sirve para localizar registros y la vista Zoom para abrir una ficha. Al configurar una ruta conviene identificar origen, destino y tipo de navegación. Así se puede decidir dónde gestionar eventos como `OnRowClick`. La interfaz adaptable usa propiedades de los controles para ajustar el diseño al dispositivo.

### 27 de noviembre · Diccionarios de datos

La clase de un Data Dictionary define el comportamiento común. Una instancia DDO puede adaptar ese comportamiento para una vista concreta. En el constructor se identifica la tabla principal y se declaran las dependencias con `Add_Server_File` y `Add_Client_File`. En el proyecto, por ejemplo, el jugador depende del equipo y el equipo depende de la liga.

### 1 de diciembre · Validaciones y guardado

- `Field_Current_Value` permite leer el valor en el buffer del DDO. `Field_Changed_Value` actualiza el valor y marca el campo como modificado para que el guardado lo tenga en cuenta. El buffer de tabla es distinto y se accede a sus campos mediante `tabla.campo`.
- `Request_Save` inicia el guardado desde el DDO. Antes de cambiar el comportamiento de guardado hay que revisar las validaciones del campo y del registro, las dependencias entre DDO y la propagación a las tablas relacionadas.
- El catálogo de nacionalidades previsto usa un tipo en `CodeType` y sus valores en `CodeMast`. Jugadores y entrenadores compartirían ese catálogo, poblado con las nacionalidades existentes, y lo mostrarían en un desplegable.
- Para despedir a un entrenador, la ficha debe quitar su asignación sin borrar su registro. El valor persistido en la clave foránea debe ser `NULL` cuando el esquema lo permita. Hay que comprobar tanto la relación opcional en el DDO como la representación del valor nulo en la conexión SQL.

## Trabajo de datos recogido en clase

Queda por implementar y probar la protección de las claves primarias, los campos requeridos según el esquema, el catálogo de nacionalidades, la desvinculación de entrenadores y la regla sobre el número máximo de equipos por liga. Las reglas de borrado tienen que corresponderse con las claves foráneas del esquema.

## Comprobaciones de la interfaz

En una instancia con acceso a los datos, deben abrirse las cinco secciones desde Inicio y volver desde cada ficha. En móvil, debe poder recorrerse la página sin desplazamiento horizontal. Con teclado, Tab debe marcar cada tarjeta y Entrar debe abrir su listado. En las fichas conviene revisar que los rótulos en castellano correspondan a sus acciones.

Si DataFlex Studio muestra «Unable to open CodeType system table», comprueba primero que el workspace resuelve `Data/Filelist.cfg` y que las tablas de sistema `CodeType` y `CodeMast` están completas en la ruta de datos configurada. Para las tablas SQL, comprueba los descriptores y la conexión del workspace local.
