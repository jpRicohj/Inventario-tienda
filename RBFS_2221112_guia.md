# Guía de estudio contestada --- Tecnologías Computacionales I

**Estudiante:** Fátima Sofía Rico Bernal\
**Número de cuenta:** 2221112\
**Modalidad:** Individual\
**Proyecto:** Inventario-Tienda\
**Asignatura:** Tecnologías Computacionales I (LINC49) · Periodo 2026B



# 1. Cómputo en la nube

## Ejercicio 1.1. Clasificación de servicios

**Procedimiento:** identificar qué administra el proveedor y quién
utiliza el servicio; después determinar si la infraestructura es
pública, privada, comunitaria o híbrida.

-   **(a)** IaaS, nube pública. La universidad renta máquinas virtuales
    y administra el sistema operativo y la aplicación.
-   **(b)** IaaS, nube privada. OpenStack se ejecuta en el centro de
    datos propio y sólo lo usa la organización.
-   **(c)** PaaS, nube comunitaria, si el gobierno ofrece una plataforma
    compartida a varias alcaldías. Si sólo entrega una aplicación
    terminada, también podría clasificarse como SaaS.
-   **(d)** FaaS, normalmente en nube pública. El código Python se
    ejecuta por evento cuando llega un archivo al bucket, sin
    administrar servidores.
-   **(e)** SaaS, nube pública. El usuario consume correo y procesador
    de textos completos mediante una suscripción.
-   **(f)** Nube híbrida. La base de datos permanece en infraestructura
    propia y un proveedor público absorbe los picos de demanda. El
    servicio público será IaaS o PaaS según lo que se rente.

## Ejercicio 1.2. Disponibilidad compuesta

En componentes en serie, todos deben funcionar, por lo que se
multiplican sus disponibilidades.

**(a) Una instancia de API**

\[ A=0.999(0.995)(0.9995)=0.993508 \]

Disponibilidad = **99.3508 %**.

Un mes de 30 días tiene (30`\times24`{=tex}`\times60`{=tex}=43,200)
minutos.

\[ `\text{Caída}`{=tex}=(1-0.993508)(43,200)=280.45`\text{ min}`{=tex}
\]

Resultado: aproximadamente **280.45 minutos al mes** (4 h 40 min).

**(b) Dos réplicas independientes de API**

La disponibilidad conjunta de las dos API en paralelo es:

\[ A\_{API}=1-(1-0.995)\^2=0.999975 \]

Luego:

\[ A=0.999(0.999975)(0.9995)=0.998476 \]

Disponibilidad = **99.8476 %**. Caída:

\[ (1-0.998476)(43,200)=65.86`\text{ min}`{=tex} \]

**(c)** Ahora la base de datos (99.95 %) es el componente individual
menos disponible. Se puede mejorar con réplica y failover probado,
respaldos y recuperación o un servicio administrado de alta
disponibilidad. No basta con multiplicar disponibilidades como en las
API: una base de datos debe mantener consistencia, elegir un primario y
resolver fallas correlacionadas.

## Ejercicio 1.3. Volumen de datos IoT y cómputo en el borde

**(a) Volumen original**

Bytes cada 10 segundos:

\[
5,000`\times200`{=tex}`\times1.30`{=tex}=1,300,000`\text{ bytes}`{=tex}
\]

Hay (86,400/10=8,640) intervalos diarios:

\[ 1,300,000`\times8`{=tex},640=11,232,000,000 \]

Resultado: **11.232 GB/día**. En un año:

\[
11.232`\times365`{=tex}=4,099.68`\text{ GB}`{=tex}=4.09968`\text{ TB}`{=tex}
\]

Ancho de banda promedio:

\[
(1,300,000`\times8`{=tex})/10=1,040,000`\text{ bit/s}`{=tex}=1.04`\text{ Mbps}`{=tex}
\]

**(b) Agregación en gateway**

Un mensaje por sensor por minuto:

\[ 5,000`\times120`{=tex}`\times1.30`{=tex}`\times1`{=tex},440
=1,123,200,000`\text{ bytes/día}`{=tex} \]

Resultado: **1.1232 GB/día**. Reducción:

\[ 11.232/1.1232=10 \]

Se reduce el tráfico **10 veces (90 %)**.

**(c)** Riesgos: se pierde el detalle de las muestras originales y el
gateway puede ser un punto único de falla o manipulación. No conviene
agregar cuando se deben conservar todas las muestras, por ejemplo para
detectar picos muy breves o cumplir requisitos regulatorios.

## Ejercicio 1.4. Responsabilidad compartida ante un incidente

-   **(i) Falla de disco físico:** responsabilidad del proveedor IaaS,
    que administra hardware y centro de datos.
-   **(ii) OpenSSL sin parche en el sistema operativo de la VM:**
    responsabilidad del cliente en IaaS, porque administra el sistema
    operativo invitado.
-   **(iii) Bucket de respaldos público:** responsabilidad del cliente,
    que configura permisos y acceso a sus datos.

Si migra a FaaS, el proveedor normalmente parchea el sistema operativo y
runtime administrados, pero el cliente sigue respondiendo por su código
y dependencias empaquetadas. En SaaS el proveedor administra también la
aplicación, aunque el cliente conserva responsabilidad sobre usuarios,
datos y configuración. El bucket público sigue siendo responsabilidad
del cliente porque los permisos de sus datos deben configurarse
correctamente.

# 2. Contenedores y orquestadores

## Ejercicio 2.1. Diagnóstico de un Dockerfile

**(a)** El `COPY . .` está antes de instalar dependencias. Si cambia
`app/main.py`, Docker invalida esa capa y todas las posteriores:
`apt-get` tarda 90 s y `pip install` 120 s. Total aproximado: **210 s**.

Una organización mejor es instalar primero las dependencias y copiar el
código después:

``` dockerfile
FROM python:3.12-slim
WORKDIR /code
RUN apt-get update && apt-get install -y --no-install-recommends gcc libpq-dev \
    && rm -rf /var/lib/apt/lists/*
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app/ ./app/
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

Si sólo cambia `app/main.py`, se reutilizan las capas de sistema y
dependencias; sólo se copia de nuevo el código, por lo que el cambio
puede tardar menos de 5 s según el supuesto del ejercicio.

**(b)** Borrar archivos en una instrucción `RUN` posterior no elimina
los bytes de una capa anterior. La limpieza debe ir en el mismo `RUN`
que instala paquetes, como en el ejemplo.

**(c)** En shell-form el shell puede quedar como PID 1 y no reenviar
correctamente `SIGTERM` al proceso hijo. La forma JSON
(`CMD ["uvicorn", ...]`) hace que Uvicorn sea PID 1 y reciba la señal de
parada.

**(d)** Para multi-stage, instalar/compilar dependencias en una etapa
`builder` y copiar sólo el entorno y archivos necesarios a una etapa
`runtime`, que no incluya `gcc`. Un `.dockerignore` mínimo:

``` text
.git
.venv
venv
__pycache__
*.pyc
.env
.pytest_cache
```

## Ejercicio 2.2. Reparto de CPU con cgroups

Pesos: A=1024, B=2048, C=512. Suma = (3584).

**(a) Procesos multihilo:** se reparten los 2 núcleos en proporción a
los pesos.

-   A: (2(1024/3584)=0.5714) núcleos.
-   B: (2(2048/3584)=1.1429) núcleos.
-   C: (2(512/3584)=0.2857) núcleos.

**(b) Procesos de un solo hilo:** ninguno puede usar más de un núcleo. B
alcanza 1 núcleo; queda 1 núcleo que se reparte entre A y C en
proporción 2:1. Resultado: A=0.6667, B=1 y C=0.3333 núcleos.

**(c)** Si B y C están ociosos, A puede utilizar los 2 núcleos:
`cpu-shares` es un peso relativo cuando existe contención, no un límite
rígido. En cambio, `--cpus 0.5` limita A a medio núcleo.

**(d)** Para `--cpus 1.5`, se puede usar
`--cpu-period 100000 --cpu-quota 150000`, porque (150000/100000=1.5).

## Ejercicio 2.3. Planificación de memoria y bin packing

**(a)** Cuatro workers consumen (4`\times150`{=tex}=600) MB; el maestro
consume 60 MB. Total: 660 MB. Con 25 % de margen:

\[ 660`\times1.25`{=tex}=825`\text{ MB}`{=tex} \]

Se propone `--memory=825m` (o redondear a 850m). Si supera el límite, el
kernel puede activar el OOM killer y terminar procesos o el contenedor.

**(b)** Memoria utilizable por nodo: (4-0.5=3.5) GB = 3500 MB.

\[
`\lfloor3500`{=tex}/825`\rfloor=4`{=tex}`\text{ réplicas por nodo}`{=tex}
\]

Para 14 réplicas hacen falta 4 nodos por capacidad. Para tolerar la
caída de uno y mantener capacidad para 14, se requieren **5 nodos**:
después de perder uno quedan 4 nodos × 4 = 16 espacios.

**(c)** Con límite de 1 GB caben 3 réplicas por nodo. Para mantener 14
réplicas después de perder un nodo se necesitan 6 nodos: quedan 5 × 3 =
15 espacios. Al aumentar las asignaciones se reduce la densidad, se
necesitan más nodos y suben los costos; además, una falla puede provocar
reubicaciones y presión adicional de recursos.

## Ejercicio 2.4. Volúmenes y permisos UID/GID

**(a)** El proceso dentro del contenedor usa UID 1000, pero
`/srv/uploads` pertenece a `root:root` y tiene permisos 755. Sólo root
puede escribir; UID 1000 no tiene permiso, por eso aparece
`Permission denied`.

**(b)** Dos soluciones: 1. Cambiar el propietario del directorio del
host al UID/GID del contenedor, por ejemplo
`sudo chown 1000:1000 /srv/uploads`. 2. Crear un grupo compartido,
asignar el directorio a ese grupo y ejecutar el proceso con el GID
correspondiente.

`chmod 777` es mala práctica porque permite escribir a cualquier usuario
y amplía innecesariamente el riesgo.

**(c)** Un volumen nombrado vacío puede inicializarse con el contenido y
los metadatos del directorio de la imagen, incluido el dueño UID 1000.
Un bind mount oculta el directorio de la imagen y presenta los permisos
existentes en el host.

## Ejercicio 2.5. Depuración de un Deployment y Service en Kubernetes

Cinco problemas y correcciones:

1.  **Selector no coincide:** Pods tienen `app: api-web`, pero el
    Service busca `app: api`. Unificar las etiquetas para que el Service
    encuentre los Pods.
2.  **Puerto incorrecto:** la app escucha en 8000, pero `targetPort`
    es 80. Cambiar `targetPort: 8000`.
3.  **Falta `readinessProbe`:** Kubernetes podría enviar tráfico antes
    de que la API esté lista. Añadir una sonda de disponibilidad.
4.  **Liveness consulta la base de datos:** si la BD falla o tarda,
    Kubernetes reinicia Pods que sí están vivos. Los reinicios aumentan
    la carga y pueden crear una falla en cascada. La liveness debe
    revisar que el proceso esté vivo; la disponibilidad de dependencias
    se expresa con readiness o degradación controlada.
5.  **Despliegue poco seguro:** falta estrategia de actualización y
    controles de disponibilidad. Definir rolling update con
    `maxUnavailable: 0`, `maxSurge: 1`, readiness y recursos. Evitar el
    tag mutable `latest`; fijar una versión inmutable o digest.

## Ejercicio 2.6. Aritmética de actualizaciones progresivas

**(a)** Réplicas (r=10). `maxSurge=25 %`:
(`\lceil2.5`{=tex}`\rceil=3`{=tex}). `maxUnavailable=25 %`:
(`\lfloor2.5`{=tex}`\rfloor=2`{=tex}).

-   Máximo de Pods: (10+3=13).
-   Mínimo disponible: (10-2=8).

**(b)** Swarm actualiza 12 réplicas en lotes de 3: (12/3=4) lotes. Cada
lote tarda 20 s y hay 3 pausas de 15 s entre lotes:

\[ 4(20)+3(15)=125`\text{ s}`{=tex} \]

Estimación: **125 segundos**, sin contar una pausa final innecesaria.

**(c)** Durante el rolling update conviven versiones vieja y nueva. Si
cambia el nombre de un campo JSON, una versión puede no entender las
respuestas de la otra. Blue/green despliega la nueva versión en un
entorno separado, la prueba y cambia el tráfico de forma controlada.
También se necesita compatibilidad hacia atrás durante la transición.

## Ejercicio 2.7. Quórum y zonas de disponibilidad

**(a)** La mayoría necesaria es (`\lfloor `{=tex}n/2`\rfloor`{=tex}+1);
las fallas toleradas son (`\lfloor`{=tex}(n-1)/2`\rfloor`{=tex}).

    Nodos   Mayoría   Fallas toleradas
  ------- --------- ------------------
        1         1                  0
        2         2                  0
        3         2                  1
        4         3                  1
        5         3                  2
        6         4                  2
        7         4                  3

Cuatro administradores no son mejores que tres en tolerancia: ambos
toleran una falla, pero cuatro requieren una mayoría de tres.

**(b)** En distribución 3+2, si cae la zona de 3 quedan 2 de 5, menos
que la mayoría de 3: se pierde quórum. En tres zonas 2+2+1, perder una
zona de 2 deja 3 nodos y se conserva la mayoría; perder la zona de 1
deja 4.

**(c)** Sin quórum, Swarm no puede realizar operaciones de control que
requieren consenso, como cambios administrativos, programación y
actualizaciones de servicios. Las tareas que ya están ejecutándose
pueden seguir atendiendo tráfico, pero no se garantiza reprogramación ni
recuperación ante nuevas fallas.

## Ejercicio 2.8. Agotamiento de puertos efímeros

**(a)** El rango 32768--60999 contiene:

\[ 60999-32768+1=28,232`\text{ puertos}`{=tex} \]

Con 60 s en `TIME_WAIT`:

\[ 28,232/60=470.5 \]

Capacidad aproximada: **470 conexiones nuevas por segundo** hacia el
mismo destino.

**(b)** El rango 25000--65000 contiene 40 001 puertos:

\[ 40,001/60=666.7`\text{ conexiones/s}`{=tex} \]

Teóricamente supera 600/s, pero deja poco margen. Hay que comprobar que
no choque con puertos reservados y considerar otros sockets y límites
del host.

**(c)** La solución de fondo es reutilizar conexiones con pool o
keep-alive y limitar concurrencia. Así se evitan conexiones nuevas por
cada petición y se reduce `TIME_WAIT` y el costo del handshake. Ampliar
el rango del kernel sólo aumenta temporalmente la capacidad.

## Ejercicio 2.9. Descubrimiento de servicios

-   **Lado del cliente:** el cliente consulta el registro y elige una
    instancia. El balanceo vive en el cliente; puede evitar un salto de
    proxy, pero acopla al cliente al registro. Si una instancia muere,
    el cliente debe descartarla y reintentar.
-   **Lado del servidor:** el cliente llama a un proxy o balanceador
    estable. La lógica de balanceo vive en ese intermediario; añade un
    salto, pero desacopla al cliente del registro y el proxy puede
    detectar instancias no sanas.
-   **Kubernetes ClusterIP:** patrón del lado del servidor, porque el
    cliente llama a una IP virtual del Service.
-   **DNS interno de Docker Compose con varias réplicas:** entrega
    destinos al cliente; corresponde al descubrimiento del lado del
    cliente, y la aplicación debe tolerar destinos que fallen.

## Ejercicio 2.10. Endurecimiento de contenedores

Montar `/var/run/docker.sock` permite enviar órdenes al daemon de
Docker, que normalmente tiene privilegios de root en el anfitrión. Por
eso, controlar el socket puede equivaler a controlar el host.
`--privileged` amplía todavía más los permisos.

**Ejemplo ilustrativo del riesgo (no ejecutar en equipos ajenos):**

``` bash
docker run --rm -it -v /:/host alpine chroot /host
# Desde ese entorno se tendría acceso a los archivos del anfitrión.
```

La mejor solución es **no montar el socket** si el dashboard sólo
necesita métricas; usar una API de sólo lectura o un proxy con
operaciones estrictamente filtradas.

Una ejecución más restringida, siguiendo el ejemplo de la guía, sería:

``` bash
docker run -d --cap-drop=ALL --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  --tmpfs /run:rw,noexec,nosuid,size=16m \
  -p 8080:80 dashboard:1.0
```

Se eliminan capacidades, el sistema de archivos raíz queda de sólo
lectura y `/tmp` y `/run` son temporales. Sólo se deben añadir
capacidades indispensables después de revisar qué necesita realmente la
aplicación; no existe una lista universal segura para todos los
dashboards.

# 3. Modelo de cómputo sin servidor

## Ejercicio 3.1. Punto de equilibrio: FaaS frente a una máquina virtual

Tarifas: 0.20 USD por millón de invocaciones y 0.0000166667 USD por
GB·s. VM: 70 USD/mes.

**(a)** Memoria = 0.5 GB; duración = 0.2 s.

\[ 0.5`\times0.2`{=tex}`\times0.0000166667`{=tex}=0.00000166667 \]

Cargo por invocación: (0.20/1,000,000=0.0000002).

Costo total por invocación:

\[ 0.00000166667+0.0000002=0.00000186667`\text{ USD}`{=tex} \]

Punto de equilibrio:

\[
70/0.00000186667`\approx37.5`{=tex}`\text{ millones de invocaciones/mes}`{=tex}
\]

Un mes de 30 días tiene 2 592 000 segundos:

\[ 37,500,000/2,592,000`\approx14.47`{=tex}`\text{ peticiones/s}`{=tex}
\]

Por debajo de ese volumen FaaS es más barato según el modelo; por
encima, la VM.

**(b)** Con 1 GB y 0.11 s:

\[ 1`\times0.11`{=tex}`\times0.0000166667`{=tex}=0.00000183334 \]

Sumando invocación: 0.00000203334 USD. Equilibrio:

\[ 70/0.00000203334`\approx34.43`{=tex}`\text{ millones/mes}`{=tex} \]

Equivale a 13.28 peticiones/s. En este supuesto, el costo sube porque
duplicar memoria no se compensa con la menor duración. Podría convenir
por menor latencia, menor concurrencia o menos timeouts.

**(c)** Costos omitidos que favorecen FaaS: administración y parches del
servidor, alta disponibilidad y capacidad ociosa. Un costo que puede
favorecer a la VM: descuentos por uso comprometido o instancia
reservada; también pueden existir costos de red y servicios auxiliares
en FaaS.

## Ejercicio 3.2. Concurrencia y arranque en frío

**(a)** Ley de Little: (L=`\lambda `{=tex}W).

\[ 300`\text{ peticiones/s}`{=tex}`\times0.25`{=tex}`\text{ s}`{=tex}=75
\]

Se necesitan **75 ejecuciones concurrentes**. El límite de 50 no
alcanza. Rendimiento máximo:

\[ 50/0.25=200`\text{ peticiones/s}`{=tex} \]

El resto se retrasa, limita o rechaza.

**(b)** Latencia caliente = 80 ms. Fría = (80+900=980) ms. Si 98 % son
calientes y 2 % frías:

\[ 0.98(80)+0.02(980)=98`\text{ ms}`{=tex} \]

Promedio = **98 ms**. El p99 cae en el grupo frío, por lo que es
aproximadamente **980 ms**. El promedio oculta que una minoría
experimenta mucha latencia.

**(c)** Dos técnicas: - Concurrencia provisionada o instancias
precalentadas: reduce arranques fríos, pero cuesta mantener capacidad. -
Reducir runtime, dependencias e inicialización pesada: puede acelerar el
arranque, aunque quizá limite bibliotecas o funcionalidad.

## Ejercicio 3.3. Diseño orientado a eventos e idempotencia

**(a)** Si la función guarda miniaturas en el mismo bucket/prefijo que
dispara el evento, la miniatura puede volver a activar la función y
producir una recursión de invocaciones y costos. Filtrar eventos para
procesar sólo originales y escribir miniaturas en un prefijo o bucket
excluido.

**(b)** La entrega "al menos una vez" puede duplicar invocaciones,
miniaturas e inserciones. Crear una clave idempotente (bucket + nombre
del objeto + versión/ETag), generar un nombre de salida determinista y
usar `upsert` o restricción única en la tabla para no duplicar
metadatos.

**(c)** La política `s3:*` sobre `*` concede permisos excesivos. Aplicar
mínimo privilegio: permitir sólo leer objetos originales del
bucket/prefijo de entrada, escribir miniaturas en el prefijo específico
y escribir en la tabla concreta. Limitar acciones y recursos ARN.

**(d)** Si el nombre del archivo se concatena directamente en SQL, un
valor malicioso puede cerrar la cadena e insertar instrucciones SQL.
Usar consultas parametrizadas o prepared statements y validar longitud y
formato; nunca concatenar directamente el dato del evento.

## Ejercicio 3.4. ¿Sin servidor o contenedores?

-   **(a) Webhook de pagos, 200 eventos/día:** FaaS con cola y base de
    datos administradas. El tráfico es esporádico y las funciones
    cortas; puede escalar a cero. Debe usar idempotencia y responder
    rápido.
-   **(b) Juego multijugador con WebSocket de 40 minutos:**
    contenedores/orquestador o servicio especializado. Son conexiones
    largas y sostenidas, poco adecuadas para límites de duración de
    FaaS.
-   **(c) Videos de 2 horas:** workers en contenedores/orquestador o
    servicio administrado de transcodificación, disparado por cola. FaaS
    puede coordinar, pero no conviene que procese directamente una tarea
    tan larga.
-   **(d) API de catálogo con 800 peticiones/s constantes y p99 de 50
    ms:** contenedores u PaaS con capacidad mínima permanente y
    autoescalamiento. La carga sostenida requiere controlar latencia y
    costo; FaaS podría tener cold starts, límites de concurrencia y
    costo alto.

# 4. Agilidad y DevOps

## Ejercicio 4.1. Métricas DORA a partir de una bitácora

**(a)** En 10 días hábiles hubo 10 despliegues:

-   Frecuencia: (10/10=1) despliegue por día hábil.
-   Lead time: suma de horas (3+5+2+26+4+6+3+8+1+30=88). Media:
    (88/10=8.8) h.
-   Ordenados: \[1, 2, 3, 3, 4, 5, 6, 8, 26, 30\]. Mediana:
    ((4+5)/2=4.5) h.
-   Tasa de fallas de cambio: (3/10=30%).
-   MTTR: ((40+120+20)/3=60) minutos.

Conviene informar mediana y media: los valores extremos 26 y 30 h elevan
la media.

**(b)** Las dos entregas más lentas (26 y 30 h) fallaron. Esto sugiere
asociación, pero no prueba causalidad. Una práctica útil es realizar
cambios pequeños y frecuentes, revisión por pares, pruebas automatizadas
y despliegues graduales.

**(c)** La tasa de fallas de cambio de 30 % es la métrica más débil.
Mejorarla con pruebas de integración/contrato, análisis estático,
despliegues canary y rollback automático.

## Ejercicio 4.2. Revisión de un pipeline de GitHub Actions

Problemas de seguridad/diseño:

1.  Imprimir tokens en los logs expone credenciales.
2.  Interpolar secretos directamente en comandos puede dejarlos visibles
    en procesos o registros.
3.  No limitar permisos del `GITHUB_TOKEN` viola mínimo privilegio.
4.  Publicar siempre `latest` dificulta identificar y revertir
    exactamente una versión.
5.  Desplegar con cada push sin separar ramas, ambientes ni aprobación
    puede llevar cambios no revisados a producción.
6.  `pytest || true` oculta errores y permite que el pipeline continúe
    aunque fallen las pruebas.
7.  Usar acciones de terceros sin fijarlas a una versión inmutable
    aumenta el riesgo de cambios no revisados.

Diseño corregido, como ejemplo:

``` yaml
name: CI
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Instalar dependencias
        run: pip install -r requirements.txt
      - name: Ejecutar pruebas
        run: pytest
```

Para producción, fijar las acciones de terceros a SHA completo auditado,
usar secretos del repositorio o OIDC, separar jobs de
publicación/despliegue, restringir permisos por job y exigir aprobación
para producción. La etiqueta de imagen debe incluir el commit.

## Ejercicio 4.3. Ruta crítica de un pipeline

**(a) Secuencial**

\[ 0.5+1+6+4+8+3+1+2+2=27.5`\text{ min}`{=tex} \]

En paralelo, después de checkout corren lint (1 min), unitarias (6 min)
y build (4 min). Tras build corren integración (8 min) y escaneo (3
min). Publicar espera a todas.

Ruta crítica: checkout → build → integración → publicar → staging →
smoke tests.

\[ 0.5+4+8+1+2+2=17.5`\text{ min}`{=tex} \]

**(b)** Conviene optimizar primero integración, que tarda 8 min y está
en la ruta crítica. Reducir unitarias de 6 a 3 min no reduce el total
porque ya terminan antes que integración.

## Ejercicio 4.4. Idempotencia en gestión de configuración

**(a)** La instrucción `echo ... >> /etc/sysctl.conf` agrega una línea
cada vez. Tras 10 ejecuciones, la línea aparece 10 veces. Idempotencia
significa que ejecutar una tarea repetidamente deja el mismo estado
final que ejecutarla una vez. Es esencial en IaC para evitar duplicados
y deriva de configuración.

**(b)** Usar un módulo declarativo de Ansible:

``` yaml
- name: Ajustar memoria virtual para la BD
  ansible.posix.sysctl:
    name: vm.max_map_count
    value: "262144"
    state: present
    sysctl_file: /etc/sysctl.conf
    reload: true
```

**(c)** Hay dependencia circular si el servidor CI necesita la
infraestructura para arrancar, pero es el único sistema que puede
crearla. Romper el ciclo con un entorno bootstrap externo mínimo
(estación administrativa o runner temporal), credenciales controladas y
estado IaC respaldado. Después se puede desplegar CI en la
infraestructura creada.

## Ejercicio 4.5. Pronóstico ágil y ley de Little en Kanban

**(a)** Velocidades: 21, 34, 18 y 27 puntos por sprint. Mínimo = 18;
máximo = 34. Con 160 puntos:

\[ 160/34=4.71,`\qquad160`{=tex}/18=8.89 \]

Pronóstico: **aproximadamente 5 a 9 sprints**. Un solo número oculta
variabilidad, cambios de alcance y diferencias de capacidad.

**(b)** Ley de Little:

\[
`\text{Tiempo de ciclo}`{=tex}=WIP/`\text{rendimiento}`{=tex}=12/3=4`\text{ días}`{=tex}
\]

Para un tiempo de 2 días con rendimiento de 3 tarjetas/día:

\[ WIP=3`\times2`{=tex}=6`\text{ tarjetas}`{=tex} \]

El límite objetivo es **6 tarjetas**.

# 5. Desarrollo para móviles

## Ejercicio 5.1. El event loop de Dart

La salida es:

``` text
A
C
D
B
E
```

**Procedimiento:** A se imprime inmediatamente. `scheduleMicrotask`
agenda C y `Future.value().then` agenda D en la cola de microtareas. Las
microtareas se procesan antes de continuar con eventos. `Future(()...)`
agenda B en la cola de eventos. `Future.delayed(Duration.zero)` agenda
la continuación del `await`; por eso B se procesa antes de reanudar e
imprimir E.

## Ejercicio 5.2. Bloqueo del hilo principal en Android

**(a)** La lectura HTTP se realiza en el hilo principal. En Android
moderno puede producir `NetworkOnMainThreadException`. Si se desactiva
la protección, la interfaz queda congelada; una espera de 8 s puede
provocar ANR.

**(b)** Mover la petición a una corrutina en un `ViewModel`, usando
`viewModelScope` e `IO` para la red y actualizando el estado observado
por la UI:

``` kotlin
class LibrosViewModel : ViewModel() {
    private val _libros = MutableStateFlow<List<Libro>>(emptyList())
    val libros: StateFlow<List<Libro>> = _libros

    private val _error = MutableStateFlow<String?>(null)
    val error: StateFlow<String?> = _error

    fun cargarLibros() {
        viewModelScope.launch {
            try {
                val resultado = withContext(Dispatchers.IO) {
                    val json = URL("https://api.biblio.mx/libros/").readText()
                    parsear(json)
                }
                _libros.value = resultado
                _error.value = null
            } catch (e: Exception) {
                _error.value = "No fue posible cargar los libros"
            }
        }
    }
}
```

En una aplicación real también se recomienda usar una biblioteca HTTP y
manejar estados de carga y cancelación.

**(c)** En la versión original, la petición bloquea la UI y puede
perderse o duplicarse al recrear la Activity por rotación. En la versión
con `ViewModel`, `viewModelScope` sobrevive a cambios de configuración y
la UI observa el estado. El trabajo se cancela cuando el ViewModel deja
de existir. Mantener una sola petición activa evita duplicados.

## Ejercicio 5.3. Reintentos con retroceso exponencial

**(a)** Con (b=0.2) s, (c=5) s y (k=0,`\ldots`{=tex},4):

\[ 0.2, 0.4, 0.8, 1.6, 3.2 \]

Suma: (0.2+0.4+0.8+1.6+3.2=6.2) s.

Con (c=1) s: (0.2+0.4+0.8+1+1=3.4) s.

**(b)** Full jitter elige aleatoriamente entre cero y el máximo de cada
espera. Su valor esperado es la mitad de la suma máxima:

\[ 6.2/2=3.1`\text{ s}`{=tex} \]

El jitter dispersa los reintentos de 10 000 aplicaciones y evita que
todas vuelvan a solicitar al mismo tiempo (thundering herd).

**(c)** No se deben reintentar automáticamente operaciones no
idempotentes, como un POST que crea un préstamo o realiza un pago, salvo
que exista una clave de idempotencia y deduplicación del servidor. GET,
PUT y DELETE son idempotentes por semántica HTTP si la implementación
respeta esa semántica. Reintentar sólo errores transitorios y con
límite.

## Ejercicio 5.4. Caché HTTP y consumo de datos

**(a) Sin ETag**

\[ 20`\times400`{=tex}=8,000`\text{ KB}`{=tex}=8`\text{ MB/día}`{=tex}
\]

**Con ETag:** suponiendo dos respuestas 200 por los dos cambios y 18
respuestas 304:

\[ 2(400)+18(0.5)=809`\text{ KB}`{=tex}=0.809`\text{ MB/día}`{=tex} \]

Ahorro aproximado:

\[ (8,000-809)/8,000`\times100`{=tex}=89.9% \]

El resultado exacto depende del momento de los cambios.

**(b)** Guardar localmente el último catálogo válido, el ETag y la fecha
de actualización. Sin red, mostrar el catálogo almacenado e indicar que
puede estar desactualizado. Un préstamo solicitado sin conexión queda
pendiente; no se confirma hasta sincronizar. Al recuperar conexión, el
servidor valida disponibilidad y reglas. Usar un identificador único de
operación para evitar duplicados.

## Ejercicio 5.5. Secretos en aplicaciones móviles

La ofuscación no protege una llave privada incluida en el binario: puede
extraerse mediante ingeniería inversa, inspección de memoria o análisis
del tráfico. No se debe incluir una llave de servidor en la aplicación.

Arquitectura correcta: la app se autentica con el usuario mediante
HTTPS; un backend propio conserva la llave de pago en un gestor de
secretos y realiza la operación después de validar permisos, límites y
datos. En el dispositivo sólo se guardan tokens de usuario de vida corta
en almacenamiento seguro (Keychain o Keystore).

# 6. Problemas integradores

## Ejercicio 6.1. Monitoreo de invernaderos de extremo a extremo

**(a) Arquitectura propuesta**

Sensores → gateway MQTT/HTTPS → broker o cola administrada →
almacenamiento de series temporales administrado. Una regla de evento
activa una función FaaS para revisar si la temperatura supera 35 °C y
enviar una notificación push. La API de consulta puede ejecutarse en
PaaS o contenedores administrados. La app Flutter consume la API HTTPS y
recibe notificaciones push.

Se eligen servicios administrados y FaaS porque el equipo es pequeño,
tiene poca experiencia operando servidores y necesita mantener bajo el
costo operativo. La alerta debe ser idempotente y cumplir el objetivo de
menos de 60 s.

**(b) Mensajes y volumen**

Sensores: (40`\times25`{=tex}=1,000).

Mensajes por segundo:

\[ 1,000/30=33.33`\text{ mensajes/s}`{=tex} \]

Segundos por año: 31 536 000. Mensajes anuales:

\[ 33.33`\ldots`{=tex}`\times31`{=tex},536,000=1,051,200,000 \]

Volumen:

\[ 1,051,200,000`\times150`{=tex}=157,680,000,000`\text{ bytes}`{=tex}
\]

Resultado: **157.68 GB/año**, sin contar protocolos, índices ni
replicación.

**(c) Pipeline y despliegue**

Pipeline: commit/PR → lint y pruebas unitarias → análisis de
dependencias y secretos → construcción de imagen etiquetada con commit →
pruebas de integración → escaneo → publicación en registro → staging y
smoke tests → despliegue gradual a producción.

Para la API, rolling update con readiness, `maxUnavailable: 0`,
`maxSurge` mayor que cero, migraciones compatibles hacia atrás y
posibilidad de rollback.

**(d) Riesgos y mitigación**

1.  Pérdida de conectividad o falla del gateway: buffer local,
    reintentos, monitoreo y sincronización posterior.
2.  Alertas falsas, omitidas o retrasadas: validar sensores y reloj,
    usar redundancia e histéresis y realizar pruebas de extremo a
    extremo. Proteger credenciales y datos con TLS, IAM de mínimo
    privilegio y rotación.

## Ejercicio 6.2. De Docker Compose a producción

**(a) Diferencias entre funcionar localmente y estar listo para
producción**

1.  **Persistencia:** volúmenes administrados, retención y pruebas de
    recuperación; no depender del sistema de archivos efímero del
    contenedor.
2.  **Secretos:** gestor de secretos, rotación y permisos mínimos; nunca
    incluirlos en imágenes ni repositorio.
3.  **Observabilidad:** logs centralizados, métricas, trazas, alertas y
    health checks.
4.  **Respaldos:** copias automáticas, cifradas y externas; probar
    restauraciones y definir RPO/RTO.
5.  **Escalamiento:** réplicas stateless de API, balanceador, límites y
    capacidad de base de datos. No escalar la BD sin estrategia.
6.  **Seguridad de red:** base de datos no expuesta a Internet, redes
    privadas, TLS, firewall, segmentación y mínimo privilegio.
7.  También se requieren procesos de actualización, monitoreo, capacidad
    y recuperación ante incidentes.

**(b) Elección de plataforma**

Elegiría un **PaaS de contenedores**, siempre que cumpla los requisitos
de red, persistencia y escalamiento. Para un equipo sin experiencia
operativa reduce la administración de servidores y permite desplegar
contenedores. Kubernetes administrado da más control y un ecosistema
amplio, pero tiene mayor complejidad; Swarm es más sencillo, aunque con
ecosistema y mercado menores. Según los criterios de Grubor, la decisión
debe considerar necesidades técnicas reales, popularidad/comunidad y
competencia del equipo, no elegir Kubernetes sólo por moda.

**(c) Migración de esquema sin interrupción**

Aplicar estrategia *expand-contract*:

1.  Agregar la nueva columna como nullable o con un valor predeterminado
    compatible.
2.  Desplegar código que pueda leer ambos campos y escriba tanto el
    antiguo como el nuevo.
3.  Completar los datos históricos por lotes.
4.  Verificar los datos y cambiar las lecturas para usar el campo nuevo.
5.  En un despliegue posterior, aplicar `NOT NULL` y retirar el campo
    antiguo.

No se debe desplegar una API que exige la columna mientras la base de
datos aún no la tiene. Las versiones nueva y anterior deben ser
compatibles durante el rolling update.

------------------------------------------------------------------------

## Referencia de la guía

Respuestas desarrolladas a partir de *Tecnologías Computacionales I
(LINC49), Guía de estudio y ejercicios, periodo 2026B*, proporcionada
para esta actividad. Para conceptos y comandos se recomienda consultar
también la documentación oficial de Docker, Kubernetes, GitHub Actions,
Android y Dart.
