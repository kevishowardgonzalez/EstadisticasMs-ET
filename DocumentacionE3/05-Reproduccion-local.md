### 5. `DocumentacionE3/05-Reproduccion-local.md`
```markdown
# 05 · Guía de Reproducción Local con Docker Compose

## Requisitos Previos
- **Docker Desktop** (o Docker Engine + Docker Compose v2) activo en modo contenedores Linux.
- Puertos disponibles en `localhost`: `3306` (MariaDB), `8082` (API), `9090` (Prometheus), `3100` (Loki) y `3000` (Grafana).

## Pasos de Despliegue

1. **Clonar el repositorio y ubicarse en la raíz del proyecto:**
   ```bash
   git clone [https://github.com/kevishowardgonzalez/EstadisticasMs-ET.git](https://github.com/kevishowardgonzalez/EstadisticasMs-ET.git)
   cd EstadisticasMs-ET