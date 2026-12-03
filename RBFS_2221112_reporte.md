# Reporte técnico --- Inventario-Tienda

**Estudiante:** Fátima Sofía Rico Bernal\
**Número de cuenta:** 2221112\
**Modalidad:** Individual\
**Asignatura:** Tecnologías Computacionales I (LINC49) · Ciclo 2026B\
**Repositorio:** https://github.com/jpRicohj/Inventario-tienda


## 1. Descripción y objetivo

Inventario-Tienda es una aplicación web escolar para organizar y
administrar productos de una tienda. Su objetivo es permitir consultar y
mantener registros de productos desde una interfaz web, enviando la
información al backend y almacenándola en una base de datos.

Las operaciones contempladas son visualizar, registrar, consultar y
modificar productos; eliminar productos si esa función está implementada
en la versión final.

## 2. Arquitectura

La arquitectura se divide en frontend, backend y base de datos:

-   **Frontend:** Next.js, React y TypeScript. Servicio `frontend`,
    puerto 3000.
-   **Backend:** Kotlin y Ktor. Servicio `backend`, puerto 8080.
-   **Base de datos:** SQLite. El acceso a datos se ha descrito mediante
    Exposed.

El frontend presenta las pantallas y envía solicitudes HTTP al backend.
El backend procesa las solicitudes y consulta o actualiza la base de
datos.

### 2.1 Diagrama de arquitectura

``` mermaid
flowchart LR
    U[Usuario / navegador] -->|HTTP :3000| F[Frontend<br/>Next.js + React + TypeScript]
    F -->|Solicitudes HTTP| B[Backend<br/>Kotlin + Ktor :8080]
    B -->|Exposed| D[(SQLite)]
```

![Diagrama de arquitectura del proyecto](imagenes/arquitectura-inventario.jpg)

**Figura 1.** Diagrama de arquitectura incluido en el reporte de avance.

**\[POR COMPROBAR\]** Confirmar la URL de API utilizada por el frontend
y la ruta exacta del archivo SQLite.

## 3. Modelo de servicios

La configuración Docker Compose compartida anteriormente identifica dos
servicios:

  -----------------------------------------------------------------------
  Servicio          Construcción      Puerto            Función
  ----------------- ----------------- ----------------- -----------------
  `backend`         `./backend`,      `8080:8080`       API y lógica del
                    Dockerfile                          servidor

  `frontend`        `./frontend`,     `3000:3000`       Interfaz web
                    Dockerfile                          
  -----------------------------------------------------------------------

La configuración anterior define un volumen `inventario-db`, montado en
`/app/data` dentro del backend, para conservar la base de datos.



## 4. Modelo de despliegue

Los comandos Docker Hub proporcionados para descargar las imágenes son:

``` bash
docker pull nintech/inventario-tienda:backend
docker pull nintech/inventario-tienda:frontend
```

Los comandos compartidos para ejecutar los contenedores son:

``` bash
docker run -d -p 8080:8080 -v inventario-db:/app/data nintech/inventario-tienda:backend
docker run -d -p 3000:3000 nintech/inventario-tienda:frontend
```

La interfaz se abre en:

``` text
http://localhost:3000
```

Este procedimiento corresponde a ejecución local en contenedores. **No
demuestra por sí solo un despliegue en un proveedor de nube.**



## 5. Decisiones técnicas

-   **Next.js:** estructura y ejecución de la aplicación web.
-   **React:** construcción de interfaces mediante componentes.
-   **TypeScript:** tipos para el código del frontend.
-   **Kotlin:** lenguaje utilizado en el backend.
-   **Ktor:** servidor y rutas HTTP.
-   **SQLite:** almacenamiento relacional de los productos.
-   **Exposed:** biblioteca Kotlin para acceder a la base de datos.
-   **Docker:** empaquetado y ejecución de los servicios en
    contenedores.

La separación entre frontend, backend y base de datos distingue
presentación, procesamiento y almacenamiento. Docker permite ejecutar
los servicios en contenedores.



## 6. Pruebas y evidencias

Completar la columna de resultado después de ejecutar cada prueba en la
versión final:

  -----------------------------------------------------------------------
  Prueba                              
  ----------------------------------- -----------------------------------
  Abrir `http://localhost:3000`      

  Consultar productos                 

  Registrar un producto               

  Editar un producto                 

  Eliminar un producto, si está      
  implementado                        

  Verificar registros en SQLite     

  Ejecutar                            
  `docker compose up --build`         

  Persistencia después de             
  `docker compose down` y un nuevo    
  inicio                              
  -----------------------------------------------------------------------

Las siguientes evidencias son imágenes reales incorporadas desde el documento de avance adjunto:

### 6.1 Consulta del inventario

![Pantalla de consulta del inventario](imagenes/consulta-inventario.png)

**Figura 2.** Pantalla del inventario con los productos registrados.

### 6.2 Registro de un producto

![Formulario para agregar un producto](imagenes/formulario-nuevo-producto.png)

**Figura 3.** Formulario de captura de un nuevo producto.

![Formulario de producto con datos capturados](imagenes/registro-producto.png)

**Figura 4.** Datos capturados antes de guardar el producto.

### 6.3 Edición y resultado del inventario

![Edición de un producto](imagenes/edicion-producto.png)

**Figura 5.** Formulario de edición de un producto existente.

![Inventario después de las operaciones mostradas](imagenes/inventario-actualizado.png)

**Figura 6.** Vista del inventario después de las operaciones mostradas en la captura.

### 6.4 Verificación de SQLite y ejecución de Docker

![Consulta de productos en SQLite](imagenes/verificacion-sqlite.png)

**Figura 7.** Consulta de registros en la base de datos SQLite.

![Ejecución de los servicios Docker](imagenes/ejecucion-docker.png)

**Figura 8.** Salida de terminal durante la ejecución de los servicios Docker.

**Nota sobre las evidencias:** las imágenes se conservaron del documento adjunto. La captura de SQLite muestra una consulta de productos y la captura de Docker muestra la salida de ejecución; no se agregan resultados que no estén visibles en ellas.


``` markdown
![Pantalla inicial](imagenes/pantalla-inicial.png)
```

## 7. Seguridad y configuración

sqlite3 inventario.db
.tables
SELECT * FROM products;
Comprueba que puedes detener y volver a iniciar los servicios:
docker compose down
Después:
docker compose up -d
Y finalmente:
docker compose ps
Resultado esperado
 Los servicios vuelven a estar activos.
 

## 8. Historial, tablero e integración continua

-   Repositorio: https://github.com/jpRicohj/Inventario-tienda
-   Historial: https://github.com/jpRicohj/Inventario-tienda/commit/b310203d16f39a44496b7e25e1a47cd290e1aa90


## 9. Referencias y código de terceros

Documentación oficial de las tecnologías identificadas:

-   Next.js: https://nextjs.org/docs
-   React: https://react.dev/learn
-   TypeScript: https://www.typescriptlang.org/docs/
-   Kotlin: https://kotlinlang.org/docs/home.html
-   Ktor: https://ktor.io/docs/
-   SQLite: https://www.sqlite.org/docs.html
-   Exposed: https://www.jetbrains.com/help/exposed/
-   Docker: https://docs.docker.com/
-   Docker Compose: https://docs.docker.com/compose/


## 10. Lista final de verificación

-   [ ] Código de frontend, API y base de datos en el repositorio.
-   [ ] Dockerfile y `.dockerignore` por servicio.
-   [ ] `compose.yaml` inicia todos los servicios con
    `docker compose up --build`.
-   [ ] `.env.example` presente; no hay secretos en el repositorio ni en
    las imágenes.
-   [ ] README permite iniciar el proyecto desde un clon limpio.
-   [ ] Los datos se conservan después de detener y reiniciar los
    servicios.
-   [ ] Historial de commits, tablero y pipeline CI/CD comprobados.
-   [ ] Pruebas ejecutadas y documentadas con resultados reales.
-   [ ] Imágenes y referencias agregadas.
-   [ ] Reporte guardado en la raíz del repositorio con el nombre
    solicitado.
