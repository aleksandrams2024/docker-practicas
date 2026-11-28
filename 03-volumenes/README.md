# Miniproyecto 3: persistencia con volúmenes

Demostración de que los datos dentro de un contenedor se pierden al borrarlo, y de cómo conservarlos con un volumen de Docker y con una carpeta compartida (bind mount).

## Cómo probarlo

```bash
docker volume create mis-datos
docker run --rm -v mis-datos:/datos alpine sh -c 'echo nota >> /datos/notas.txt'
docker run --rm -v mis-datos:/datos alpine cat /datos/notas.txt
docker volume rm mis-datos
```

## Qué aprendí

- Los contenedores son efímeros; el estado va en volúmenes.
- Volumen con nombre vs. bind mount (`-v carpeta:/ruta:ro`).
- Equivalente en Kubernetes: PersistentVolume.
