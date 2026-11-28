# Miniproyecto 4: Prometheus + Grafana con Docker Compose

Stack de monitorización local definido en `compose.yaml`: Prometheus recoge métricas y Grafana las visualiza, conectados por la red interna de Compose.

## Cómo arrancarlo

```bash
docker compose up -d
# Prometheus: puerto 9090 · Grafana: puerto 3000 (admin/admin)
# Data source en Grafana: http://prometheus:9090
docker compose down
```

## Qué aprendí

- Definir varios servicios en un solo archivo.
- DNS entre contenedores por nombre de servicio.
- Configuración por archivo montado y por variables de entorno.
