# Miniproyecto 2: imagen propia con Dockerfile

Web estática empaquetada en una imagen propia basada en `nginx:alpine`, con dos versiones (1.0 y 2.0) para practicar actualización y rollback.

## Cómo arrancarlo

```bash
docker build -t mi-web:2.0 .
docker run -d -p 8081:80 --name web1 mi-web:2.0
```

## Qué aprendí

- Escribir un Dockerfile (`FROM`, `COPY`).
- Versionar imágenes con etiquetas.
- Desplegar un cambio sustituyendo el contenedor (inmutabilidad) y volver atrás.
