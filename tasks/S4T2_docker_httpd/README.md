# S4T2 - Apache httpd en Docker

Sesión 4 (Contenedores: Docker, Build, Registry, Hub), Tarea 2.

## Objetivo
Arrancar un contenedor a partir de la imagen oficial `httpd` de Docker Hub. Como extra, se sirve el HTML construido para el E01 (VM Fedora + Apache), adaptado al contenedor.

## Contenido
```
S4T2_docker_httpd/
├── README.md
├── Dockerfile      FROM httpd:2.4 + COPY ./html/ al docroot
└── html/
    └── index.html  página estática derivada del E01
```

## Cómo ejecutarlo

### Opción A - Imagen propia (Dockerfile)
```bash
cd tasks/S4T2_docker_httpd
docker build -t md002-httpd:1.0 .
docker run -d --name md002-httpd -p 8081:80 md002-httpd:1.0
```
Abrir <http://localhost:8081>.

### Opción B - Imagen oficial + bind mount (editar el HTML en caliente)
```bash
docker run -d --name md002-httpd-dev -p 8082:80 \
  -v "$PWD/html:/usr/local/apache2/htdocs/" httpd:2.4
```
Abrir <http://localhost:8082>. Los cambios en `html/index.html` se ven al recargar.

### Comprobar y limpiar
```bash
docker ps
docker logs md002-httpd
curl -s http://localhost:8081 | grep MD002-SESION4-TAREA2-OK
docker rm -f md002-httpd md002-httpd-dev
```

## Notas
- Docroot de la imagen oficial: `/usr/local/apache2/htdocs/`.
- Un bind mount sobre `htdocs/` oculta el contenido original de la imagen.
- Respecto al HTML del E01 se sustituyeron las variables de plantilla por valores fijos y se quitaron las filas propias de la VM (hostname, VirtualBox, SO invitado).