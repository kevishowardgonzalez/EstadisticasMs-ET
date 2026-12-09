# Documentación Técnica — Observabilidad, Calidad y Despliegue (`estadisticasms`)

Este directorio contiene la documentación modular del microservicio **`estadisticasms`** (Spring Boot 3.4 / 4.1.2, Java 21, MariaDB 11.4), detallando su arquitectura, monitoreo con **Prometheus, Loki, Grafana Alloy y Grafana**, controles de seguridad **Shift-Left**, pipeline **CI/CD** y evidencias de validación.

## Índice

- [01 · Arquitectura y componentes](01-Arquitectura.md)
- [02 · Monitoreo, PromQL y logging](02-Monitoreo.md)
- [03 · Seguridad, calidad y cumplimiento](03-Seguridad.md)
- [04 · Pipeline CI/CD y despliegue en Kubernetes](04-Pipeline-CICD.md)
- [05 · Guía de reproducción local](05-Reproduccion-local.md)
- [06 · Cierre técnico y validaciones](06-Cierre-tecnico.md)
- [Matriz de evidencias (IE1 – IE6)](evidencia/Matriz-IE1-IE6.md)

## Estado de Verificación

| Contexto | Alcance |
| --- | --- |
| **Stack Local y Observabilidad** | 6 contenedores orquestados sobre `red-estadisticas` (`mariadb-estadisticas`, `estadisticas-ms-app` en puerto `8082`, `estadisticas-prometheus` en `9090`, `estadisticas-loki` en `3100`, `estadisticas-alloy` leyendo `./logs/estadisticas-ms.log` y `estadisticas-grafana` en `3000` con dashboards aprovisionados). |
| **Calidad y cobertura** | Compilación con Java 21, generación de reporte XML **JaCoCo** (`target/site/jacoco/jacoco.xml`) con umbral mínimo bloqueante y análisis estático aprobado en **SonarCloud** (`kevishowardgonzalez_EstadisticasMs-Devops`). |
| **Seguridad Shift-Left** | Escaneo automatizado de dependencias con **Snyk**, parches explícitos de versiones seguras en `pom.xml`, gestión de secretos en `.env` (ignorado en Git) / GitHub Secrets y protección mediante *Rulesets* en `main`. |
| **Pipeline CI/CD y Gobernanza** | Flujo **GitFlow** (`feature/*` → `develop` → `main`) validado en GitHub Actions (ejecución `#28`, PR `#18`) con los 5 jobs aprobados en verde, incluyendo *Smoke Test* (`HTTP 200` en `/api/estadisticas`). |
| **Orquestación Cloud** | Empaquetado multi-etapa en imagen **Docker** con usuario no-root (`appuser`) y despliegue declarativo en **Kubernetes (Amazon EKS)** mediante manifiestos en `k8s/` validados en el pipeline. |