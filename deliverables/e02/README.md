# E02 - Apache con Docker

Desde esta carpeta, construye y arranca el contenedor:

```bash
docker compose up --build -d
```

Abre <http://localhost:8081>. Los cambios en `html/` se ven al recargar la página. Si modificas el Dockerfile, vuelve a ejecutar el comando anterior.

Para detener el contenedor:

```bash
docker compose down
```
