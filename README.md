# API REST con Node.js y PostgreSQL

API de productos con Express, PostgreSQL y pgAdmin. Docker Compose ejecuta los servicios y conserva los datos de PostgreSQL en un volumen.

## Estructura

- [src/index.js](src/index.js) contiene el punto de entrada y las rutas de la API.
- [init.sql](init.sql) inicializa los datos de ejemplo.
- [docker-compose.yml](docker-compose.yml) define los servicios de API, base de datos y pgAdmin.
- [.env.example](.env.example) lista las variables requeridas para la configuración local.

## Ejecutar localmente

1. Copia `.env.example` a `.env` y configura tus valores locales.
2. Ejecuta `docker compose up --build`.
3. Usa el puerto de la API definido en Docker Compose para consultar las rutas de `src/index.js`.

El archivo `.env` es local y está excluido de Git.
