# Miniproyecto 1: servidor web con nginx en Docker

Arranco un servidor web nginx desde la imagen oficial de Docker Hub y lo expongo en el puerto 8080.

## Cómo arrancarlo

```bash
docker run -d -p 8080:80 --name mi-nginx nginx
docker ps
docker logs mi-nginx
docker stop mi-nginx && docker rm mi-nginx
```

## Qué aprendí

- Diferencia entre imagen y contenedor.
- Publicar puertos (`-p host:contenedor`).
- Ver logs y gestionar el ciclo de vida de un contenedor.
