# FutbolWebApp

Aplicación web en DataFlex 25.0 para consultar y mantener jugadores, entrenadores, equipos, ligas y posiciones. Desde Inicio se accede a los listados y a las fichas de cada sección.

La [memoria del Sprint 3](docs/sprint-3.md) recoge los cambios visuales, los apuntes de las sesiones y las comprobaciones del sprint.

## Abrir el proyecto

1. Abre el workspace `.sws` de la instalación local del proyecto en DataFlex Studio 25.0. El repositorio contiene el código y parte de la configuración. Para compilar y ejecutar hacen falta también el workspace local, el motor web de DataFlex y la conexión y los descriptores de la base de datos.
2. Incorpora las vistas de `AppSrc` y los archivos de `AppHtml` en los directorios equivalentes del workspace. `AppHtml/Index.html` es el punto de entrada web y carga `CssStyle/application.css`.
3. Selecciona `WebApp.src`, compila en 64 bits y abre la URL configurada en el proyecto. El servidor de DataFlex e IIS deben tener registrada la aplicación.
