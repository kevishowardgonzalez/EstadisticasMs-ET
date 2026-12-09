### 2. `DocumentacionE3/02-Monitoreo.md`
```markdown
# 02 · Monitoreo, Métricas PromQL y Logging (`estadisticasms`)

## Métricas y Disponibilidad (Prometheus + Grafana)

Spring Boot Actuator expone `/actuator/health`, `/actuator/info` y `/actuator/prometheus` en el puerto `8082`. **Prometheus** (`observabilidad/prometheus.yml`) realiza *scraping* cada 15 segundos sobre `estadisticas-ms-app:8082`.

**Grafana** (`http://localhost:3000`) aprovisiona automáticamente los datasources `prometheus` y `loki` junto con el dashboard **`Observabilidad - estadisticasms (DOY0101)`**:

| Panel | Consulta PromQL | Propósito |
| :--- | :--- | :--- |
| **Disponibilidad del microservicio** | `up{job="estadisticasms"}` | Confirma que Prometheus alcanza el endpoint (`1` = UP, `0` = DOWN). |
| **Uso de CPU (%)** | `process_cpu_usage{application="estadisticasms"} * 100` | Monitorea el consumo porcentual de CPU del proceso JVM. |
| **Memoria JVM Heap** | `sum(jvm_memory_used_bytes{application="estadisticasms",area="heap"})` | Controla la memoria utilizada en el *heap* de Java. |
| **Solicitudes HTTP/s** | `sum(rate(http_server_requests_seconds_count{application="estadisticasms",uri!="/actuator/prometheus"}[5m]))` | Mide el tráfico real de negocio excluyendo el *scrape* de Prometheus. |
| **Errores registrados/s** | `sum(rate(logback_events_total{application="estadisticasms",level="error"}[5m]))` | Detecta picos de excepciones o errores registrados por Logback. |

## Logs Centralizados (Grafana Alloy + Loki)

El microservicio escribe sus eventos operativos en `./logs/estadisticas-ms.log` (volumen compartido entre el contenedor de aplicación y el recolector). **Grafana Alloy** (`observabilidad/config.alloy`) monitorea el archivo de forma continua sin requerir acceso al socket de Docker y envía los registros hacia **Grafana Loki** (`observabilidad/loki.yml`).

En **Grafana** (dashboard **`Observabilidad - Logs estadisticasms`** o pestaña **Explore → Loki**), se utilizan las siguientes consultas LogQL:

```logql
{service="estadisticasms"}
{service="estadisticasms"} |= "Started"
{service="estadisticasms"} |~ "WARN|ERROR"