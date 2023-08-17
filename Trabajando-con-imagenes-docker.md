# Trabajando con imagenes de Docker

## Dockerfile
para contruir una imagen, debemos aramarla en un fichero *Dockerfile* tal cual, sin extensión.  
Aqui crearemos una imagen a partir de ubuntu e instalaremos Apache2.

    FROM ubuntu
    RUN apt-get update && apt-get install -y apache2

Una vez creado el Dockerfile ya podremos crear la imagen con el siguiente comando.  

    docker build -t apache-ubuntu .
    
tener en cuenta que el (punto) es parte del comando.


## Comandos comunes
    $ docker images --digests   (es una especie de codigo de la imagen)
    $ docker pull -a jenkins    (descargar todas las tag de una imagen)
    $ docker run --rm gcr.io/google-containers/busybox echo "Hello world"
    $ docker run mcr.microsoft.com/mcr/hello-world
    (descarga una imagen desde otro sitio)

    (Busqueda con Filtros)
    $ docker search --filter=starts=3 --no-trunc apache
    $ docker search --filter is-official=true filte r stars=3 ubuntu

    (A partir de un Dockerfile en ./x-directorio)
    $ docker build -t image-1 ./directorio-de-dockerfile

    (Con un dockerfile con otro nombre "docker-file")
    $ docker build -t image-2 -f docker-file ./directorio

## Buenas practicas al crear un Dockerfile
- Los contenedores deben ser efimeros
- Uso de ficheros .dockerignore     (ignora ciertas intrucciones que le indiquemos)
- No instalar paquetes innecesarios (solo lo que necesitamos)
- Minimizar el numero de capas
- Indicar las intrucciones a ejecutar en multiples lineas   

    RUN apt-get update && apt-get install -y \  
    git \  
    apache2 \  
    php \ 5

## Instrucciones de Dockerfile
* [FROM](#FROM)
* [ARG](#ARG)
* [MAINTAINER](#MAINTAINER)
* [RUN](#RUN)
* [ENV](#ENV)
* [ADD](#ADD)
* [COPY](#COPY)
* [CMD](#CMD)
* [ENTRYPOINT](#ENTRYPOINT)
* [WORKDIR](#WORKDIR)
* [EXPOSE](#EXPOSE)
* [LABEL](#LABEL)
* [USER](#USER)
* [VOLUME](#VOLUME)

## FROM
`FROM` indica la imagen base que va a utilizar para seguir futuras Instrucciones. Buscará si la imagen se encuentra localmente, en caso de que no, la descargará de internet.

    "FROM <imagen> ó "FROM <imagen>:<tag>

## ARG
Las instrucciones `FROM` soportan variables que son declaradas por cualquier instrucción `ARG` que ocurra antes del primer `FROM`

    ARG <name>[-<default value>]

```dockerfile
ARG CODE_VERSION-latest
FROM base:$(CODE_VERSION)
CMD /code/run-app
```

## MAINTAINER
Esta instrucción nos permite configurar datos del autor que genera la imagen.  
`MAINTAINER <nombre> <correo`>

## RUN
Ejecutar comandos dentro del contenedor  
```dockerfile
RUN <comandos>
```

## ENV
Configura las variables de ambientes, estos valores esatarán en los ambientes de todos los comandos  que sigan en el Dockerfile.

    ENV <key> <value> ó ENV <key>-<value>

## ADD
Copia los archivos o directorios de una ubicación especificada y los agrega al sistema de archivos del contenedor en la ruta especificada. Tiene dos formas:  

    ADD <src>... <dest> ó ADD ["<src>",... "<dest>]  

## CMD
Es proporcionar valor por defecto para un contenedor en ejecución  

    CMD["ejecutable", "param1", "param2"]  

    CMD["param1", "param2"]  

Como parametros por defecto de ENTRYPOINT  

    docker run -d --name test-cmd test-cmd
    docker rm -f test-cmd

## ENTRYPOINT
Le permite configurar un contenedor que se se ejecuta como un ejecutable  

    ENTRYPOINT["ejecutable", "param1", "param2"]  

    docker build -t test-entrypoint .

    docker run -d --name test-entrypoint test-entrypoint

    ver logs


## WORKDIR
Permite modificar el directorio de trabajo.
La instrucción WORKDIR establece el directorio de trabajo para cualquier instruccion RUN, CMD, ENTRYPOINT, COPY y ADD que le siga en el Dockerfile. Sie l WORKDIR no existe, se crea aunque  no se utilice en ningun instrucion Dockerfile posterior.

    docker build -t test-workdir .

    docker run -d --name test-workdir test-workdir

    docker exec -ti  test-workdir bash

    cat prueba.html


## EXPOSE
EXPOSE informa  a docker que el contenedor escucha en los puertos de red especificados en tiempo de ejecución. Puede especificar si el puerto escucha en TCP o UDP, y el valor predeterminado es TCP si no se especifica el protocolo

    docker build -t test-expose .

    docker run -d --name test-expose -p 8080:80 test-expose

    http://localhost:8080

## LABEL
Añade metadatos a una imagen. Una ETIQUETA es un par clave-valor. Para incluir espacios dentro de un valor de LABEL, utilice comilla s y barras invertidas como lo haria en el analisis de linea de comandos. ejemplo.

    LABEL "com.example.vendor"="AC Tecnology"  
    LABEL com.example.label-with-value="foo"
    LABEL version="1.0"
    LABEL description="Este texto ilustra
    que los valores de las  etiquetas pueden abarcar varias lineas"

    docker build -t test-label .

    docker run -d --name test-label test-label 

## USER

**para que falle**

    docker build -t test-user-fail .

    docker run -d --name test-user-fail test-user-fail 

**para que no falle**

    docker build -t test-user .

    docker run -d --name test-user test-user 

    docker exec -ti test-user bash

    cat user2.html

## VOLUMES
Crea un punto de montaje con el nombre especificado y lo marca como contenedor de volumenes montados externamente desde el HOST nativo u otros contenedores. El valor puede ser una matriz 'JSON', 'VOLUME ["/var/log/"]', o una cadena simple con multiples argumentos, como 'VOLUME /var/log' ó 'VOLUME /var/log /var/db'.

    docker build -t test-volumes .  

    docker run -d --name test-volumes test-volumes  

    docker exec -ti test-volumes bash  

    cat /var/www/html/user1.html  

    docker image inspect test-volumes --format '{{json .}}' > docker-image.json  

## Buenas Practicas

FROM nginx

### mala practica
LABEL version=1  
RUN echo "1" >> /usr/share/nginx/html/test.txt  
RUN echo "2" >> /usr/share/nginx/html/test.txt  
RUN echo "3" >> /usr/share/nginx/html/test.txt


### Buenas Practicas
LABEL version=2  
RUN \  
    echo "1" >> /usr/share/nginx/html/test.txt && \  
    echo "2" >> /usr/share/nginx/html/test.txt && \  
    echo "3" >> /usr/share/nginx/html/test.txt  

## COMANDOS
    docker logs -f nombre-de-contenedor  

    docker inspect nombre-de-contenedor  

    docker images -f dangling=true          # listar images huerfanas (-q para mostrar los IDs)

###  Eliminar huerfanas  
    docker images -f dangling=true -q | xargs docker rmi
    docker compose down --remove-orphans 

    docker-compose down -v                  # elimina los volumenes junto a los contenedores  

### Dar formato en json y agregar a fichero
    docker image inspect test-volumes --format '{{json .}}' > docker-image.json  

### Ver ficheros del contenedor
    docker exec -it nombre-contenedor ls -l /app
