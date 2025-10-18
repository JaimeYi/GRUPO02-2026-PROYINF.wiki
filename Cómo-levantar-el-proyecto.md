# Guía para levantar framework Express y PostgreSQL
## Requisitos Previos

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/) (v2.0+)
- [Node.js](https://nodejs.org/) (opcional, solo para desarrollo local)

## Instalación del proyecto

### 1. Clonar el repositorio
git clone https://github.com/JaimeYi/GRUPO04-2025-PROYINF.git

### 2. Montar contenedores
**Este paso es necesario para la instalación del proyecto, pero de igual manera debe realizarse este paso en caso de modificar alguno de los archivos Docker.**

(debe tener docker-desktop abierto en todo momento)

1. Abrir terminal y navegar hasta la carpeta ~/GRUPO04-2025-PROYINF/Proyecto/server.

2. Ejecutar comando `docker compose up --build` (Esto instalará las dependencias lo cual suele demorar un poco la primera vez).

3. Felicidades! el backend del proyecto ya esta corriendo de manera correcta.

si trabajan desde windows deben tener instalado WSL2 y tenerlo activado en docker desktop, esto se puede verificar en  
Configuración   
-Resources  
  -Configure which WSL 2 distros you want to access Docker from. (esto debe estar activo)  
  -Enable integration with additional distros:(esto debe estar activo)  

## Ejecución del proyecto
(debe tener docker-desktop abierto en todo momento)
(ignorar este paso en caso de que el último comando utilizado haya sido `docker compose up --build`)

### 1. Navegar hasta el directorio correspondiente
Abrir la terminal y navegar hasta el directorio GRUPO04-2025-PROYINF/Proyecto/server.

### 2. Levantar los contenedores
Dado que se construyeron los contenedores en el paso de la instalación no es necesario utilizar el flag `--build`, por lo que el comando para levantar los contenedores quedaria `docker compose up`.

### 3. Bajar contenedores
Al terminar de trabajar con los contenedores se tienen dos opciones:

1. Utilizar `Ctrl+C` para terminar la ejecución de Docker y que de esta manera se bajen los contenedores.
2. Bajar los contenedores directamente desde la aplicación Docker Desktop.

## Comandos útiles 
  - **docker compose up**: Levantar el proyecto sin volver a construir las imágenes.
  - **docker compose up -d**: Levantar el proyecto en segundo plano.
  - **docker compose ps**: Estado de los servicios que están corriendo.
  - **docker compose logs -f**: Ver los logs en tiempo real de todos los servicios.
  - **docker compose logs -f nombre_servicio**: Ver los logs en tiempo real de un servicio específico.
  - **docker compose restart nombre_servicio**: Reiniciar un servicio específico.
  - **docker compose down**: Detener todos los contenedores sin eliminar volúmenes.

# Guía para levantar React (Frontend)

## Ejecución para desarrollo

1. Abrir un terminal y navegar hasta el directorio ~/GRUPO04-2025-PROYINF/Proyecto/client.
2. Ejecutar nmp install; esto instalará las dependencias especificadas en package.json.
3. Ejecutar nmp start
4. Ya tienes el frontend ejecutandose en http://localhost:3000/

## Otros comandos
En caso de querer generar la 'build' final para producción se debe ejecutar npm run build.
Más detalles en [deployment](https://facebook.github.io/create-react-app/docs/deployment).
