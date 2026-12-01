# FutbolWebApp

Aplicación web en DataFlex 25.0 para consultar y mantener jugadores, entrenadores, equipos, ligas y posiciones. Desde Inicio se accede a los listados y a las fichas de cada sección.

La [memoria del Sprint 3](docs/sprint-3.md) recoge los cambios visuales, los apuntes de las sesiones y las comprobaciones del sprint.

## Abrir el proyecto

1. Abre el workspace `.sws` de la instalación local del proyecto en DataFlex Studio 25.0. El repositorio contiene el código y parte de la configuración. Para compilar y ejecutar hacen falta también el workspace local, el motor web de DataFlex y la conexión y los descriptores de la base de datos.
2. Incorpora las vistas de `AppSrc` y los archivos de `AppHtml` en los directorios equivalentes del workspace. `AppHtml/Index.html` es el punto de entrada web y carga `CssStyle/application.css`.
3. Selecciona `WebApp.src`, compila en 64 bits y abre la URL configurada en el proyecto. El servidor de DataFlex e IIS deben tener registrada la aplicación.

## Base de datos local

La conexión `FUTBOL` abre la base `football` en `127.0.0.1:3307` con el controlador MySQL ODBC 26.10 Unicode de 64 bits. En este equipo el puerto 3306 pertenece a Dolibarr. XAMPP y phpMyAdmin usan el 3307.

Los archivos `.int` de `Data` enlazan las tablas SQL con los diccionarios de la aplicación. Si se restaura una copia del proyecto que solo conserva los archivos `.dat`, hay que reconstruir los índices de WebAppSession, WebAppUser y WebAppServerProps en Database Builder, desde Maintenance → Reindex, con la aplicación cerrada.
