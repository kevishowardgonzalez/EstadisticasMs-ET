# 01 · Arquitectura y Topología del Sistema (`estadisticasms`)

`estadisticasms` es una API REST de estadísticas desarrollada en **Spring Boot 3.4 / 4.1.2**, **Java 21**, **Spring Data JPA** y **MariaDB 11.4**. Sigue una arquitectura en capas (`Controller` → `Service` → `Repository`) con exposición de métricas y estado de salud mediante **Spring Boot Actuator** y **Micrometer**.

## Topología Local (Docker Compose)

```mermaid
flowchart LR
  Cliente --> API["estadisticasms (:8082)"]
  API --> DB["MariaDB 11.4 (:3306)"]
  API --> Actuator["Actuator / Prometheus"]
  Actuator --> Prom["Prometheus (:9090)"]
  API --> LogFile["./logs/estadisticas-ms.log"]
  LogFile --> Alloy["Grafana Alloy"]
  Alloy --> Loki["Grafana Loki (:3100)"]
  Prom --> Grafana["Grafana (:3000)"]
  Loki --> Grafana