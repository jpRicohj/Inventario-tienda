# Reporte técnico --- Inventario-Tienda

**Estudiante:** Fátima Sofía Rico Bernal\
**Número de cuenta:** 2221112\
**Modalidad:** Individual\
**Asignatura:** Tecnologías Computacionales I (LINC49) · Ciclo 2026B\
**Repositorio:** https://github.com/jpRicohj/Inventario-tienda

> **Nota:** Este borrador se basa en la información disponible del
> proyecto y el reporte de avance. Los puntos marcados **\[POR
> COMPROBAR\]** deben verificarse en el repositorio y mediante una
> ejecución real antes de entregar.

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

**\[POR COMPROBAR\]** Verificar que el `compose.yaml` final conserva
esta configuración y que los datos persisten después de detener y volver
a iniciar los servicios.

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

-   Proveedor y servicio de nube: **\[POR COMPROBAR\]**
-   URL pública: **\[POR COMPROBAR\]**
-   Red, almacenamiento persistente y respaldos: **\[POR COMPROBAR\]**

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

**\[POR COMPROBAR\]** Añadir versiones exactas y decisiones adicionales
demostrables en el código.

## 6. Pruebas y evidencias

Completar la columna de resultado después de ejecutar cada prueba en la
versión final:

  -----------------------------------------------------------------------
  Prueba                              Resultado
  ----------------------------------- -----------------------------------
  Abrir `http://localhost:3000`       **\[POR COMPROBAR\]**

  Consultar productos                 **\[POR COMPROBAR\]**

  Registrar un producto               **\[POR COMPROBAR\]**

  Editar un producto                  **\[POR COMPROBAR\]**

  Eliminar un producto, si está       **\[POR COMPROBAR\]**
  implementado                        

  Verificar registros en SQLite       **\[POR COMPROBAR\]**

  Ejecutar                            **\[POR COMPROBAR\]**
  `docker compose up --build`         

  Persistencia después de             **\[POR COMPROBAR\]**
  `docker compose down` y un nuevo    
  inicio                              
  -----------------------------------------------------------------------

Guardar capturas reales en `imagenes/`. Ejemplo de referencia:

``` markdown
![Pantalla inicial](imagenes/pantalla-inicial.png)
```

## 7. Seguridad y configuración

El repositorio debe incluir `.env.example` con nombres de variables y
valores de ejemplo, sin contraseñas reales. El archivo `.env`, llaves y
certificados privados no deben subirse a GitHub ni incorporarse a las
imágenes.

**\[POR COMPROBAR\]** Revisar `.gitignore`, los Dockerfiles y que el
proyecto funcione después de copiar `.env.example` a `.env`.

## 8. Historial, tablero e integración continua

-   Repositorio: https://github.com/jpRicohj/Inventario-tienda
-   Historial: consultar la pestaña **Commits** del repositorio.
-   Tablero de tareas: **\[POR COMPROBAR\]** crear o enlazar un GitHub
    Project.
-   Pipeline CI/CD: **\[POR COMPROBAR\]** agregar un workflow en
    `.github/workflows/` y verificar que se ejecute correctamente.

No se afirma que el tablero o pipeline estén implementados hasta contar
con evidencia.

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

**Código de terceros: \[POR COMPROBAR\].** Declarar las bibliotecas,
plantillas, fragmentos o recursos externos efectivamente utilizados y su
procedencia.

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
