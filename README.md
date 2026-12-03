# Inventario-Tienda

## 1. Descripción del proyecto

Inventario-Tienda es una aplicación web desarrollada para facilitar la administración y el control de los productos de una tienda.

El sistema permite gestionar la información de los productos mediante una interfaz web conectada a un backend y una base de datos SQLite.

El proyecto fue desarrollado como parte de la asignatura Tecnologías Computacionales I.

## 2. Objetivo

Desarrollar una aplicación web que permita administrar un inventario de manera sencilla, facilitando el registro, consulta y actualización de los productos.

## 3. Tecnologías utilizadas

### Frontend
- Next.js
- React
- TypeScript

El frontend proporciona la interfaz visual con la que interactúa el usuario.

### Backend
- Kotlin
- Ktor
- Exposed

El backend procesa las solicitudes realizadas desde el frontend y gestiona las operaciones relacionadas con los productos.

### Base de datos
- SQLite

Se utiliza para almacenar la información de los productos.

### Contenedores y repositorio
- Docker
- Docker Compose
- GitHub
- Docker Hub

Docker permite ejecutar los servicios del proyecto mediante contenedores.

## 4. Estructura del proyecto

```text
Inventario-tienda/
│
├── backend/
│   ├── Dockerfile
│   └── src/
│
├── frontend/
│   ├── Dockerfile
│   └── src/
│
├── docker-compose.yml
├── README.md
└── RBFS_2221112_guia.md
```

## 5. Puertos utilizados

| Servicio | Puerto |
|---|---|
| Frontend | 3000 |
| Backend | 8080 |

## 6. Cómo ejecutar el proyecto con Docker Compose

### Requisitos
- Tener Docker Desktop instalado.
- Tener Docker Desktop en ejecución.
- Descargar el repositorio del proyecto.

### Pasos

1. Descargar o clonar el repositorio:

```bash
git clone https://github.com/jpRicohj/Inventario-tienda.git
```

2. Entrar a la carpeta:

```bash
cd Inventario-tienda
```

3. Construir e iniciar los servicios:

```bash
docker compose up --build -d
```

4. Comprobar que los contenedores estén activos:

```bash
docker compose ps
```

5. Abrir la aplicación en el navegador:

Frontend:
http://localhost:3000

Backend:
http://localhost:8080

### Detener los servicios

Para detener los contenedores:

```bash
docker compose down
```

Los datos de SQLite se mantienen en el volumen de Docker configurado para la base de datos.

## 7. Ejecutar utilizando imágenes de Docker Hub

También es posible descargar las imágenes publicadas en Docker Hub y ejecutar los servicios sin construirlas localmente.

### Descargar las imágenes

```bash
docker pull nintech/inventario-tienda:backend
docker pull nintech/inventario-tienda:frontend
```

### Iniciar el backend

```bash
docker run -d -p 8080:8080 -v inventario-db:/app/data nintech/inventario-tienda:backend
```

### Iniciar el frontend

```bash
docker run -d -p 3000:3000 nintech/inventario-tienda:frontend
```

### Acceder a la aplicación

Abrir el navegador y entrar a:

http://localhost:3000

El backend utiliza el puerto 8080 y conserva los datos de la base de datos mediante el volumen `inventario-db`.

## 8. Repositorios y publicaciones

**Repositorio de GitHub:**

https://github.com/jpRicohj/Inventario-tienda

**Imágenes publicadas en Docker Hub:**

- Backend: `nintech/inventario-tienda:backend`
- Frontend: `nintech/inventario-tienda:frontend`

## 9. Autora

- Nombre: Fátima Sofía Rico Bernal
- Número de cuenta: 2221112
- Modalidad: Individual
- Proyecto: Inventario-Tienda

## 10. Descripción final
Este proyecto permitió aplicar conocimientos de desarrollo web, programación backend, bases de datos y virtualización mediante contenedores Docker, integrando diferentes tecnologías en una sola aplicación.




Este proyecto permitió aplicar conocimientos de desarrollo web, programación backend, bases de datos y virtualización mediante contenedores Docker, integrando diferentes tecnologías en una sola aplicación.
