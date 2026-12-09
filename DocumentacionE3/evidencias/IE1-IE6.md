# Matriz de Trazabilidad y Evidencias (IE1 – IE6) — `EstadisticasMs-ET`

Este documento consolida las evidencias técnicas que respaldan el cumplimiento de los indicadores **IE1 – IE6** de la Evaluación Final Transversal (**DOY0101 — Ingeniería DevOps**), integradas y verificadas sobre las ramas `develop` y `main`. El índice general de capturas se encuentra en [README.md](README.md).

---

## 1. Matriz General de Cumplimiento (IE1 – IE6)

| IE | Criterio y Evidencia | Método de Verificación / Comando | Resultado Observado | Estado | Captura / Artefacto |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **IE1** | **Observabilidad y Métricas (Actuator + Prometheus)** | Consulta HTTP a `/actuator/health` y `/actuator/prometheus`, más revisión de `http://localhost:9090/targets`. | Estado `UP`, conexión `db_estadisticas` saludable y target `estadisticasms` activo (`up == 1`). | Validado | `01-prometheus-targets.png` |
| **IE1** | **Visualización de Métricas en Grafana** | Aprovisionamiento automático en `docker-compose.observabilidad.yml` (`dashboard-estadisticasms.json`). | Dashboard operativo en `http://localhost:3000` mostrando disponibilidad (`1`), CPU, memoria JVM Heap, solicitudes HTTP/s y errores. | Validado | `02-grafana-metricas.png` |
| **IE1 / IE3** | **Logs Centralizados (Loki + Grafana Alloy)** | Generación de logs en `./logs/estadisticas-ms.log`, ingesta vía `config.alloy` hacia Loki (`3100`) y panel `dashboard-logs.json`. | Logs estructurados en tiempo real filtrables por servicio (`service="estadisticasms"`) y severidad (`WARN / ERROR`). | Validado | `03-grafana-logs.png` |
| **IE2** | **Contenerización y Orquestación (Docker + Kubernetes)** | `docker compose up -d --build` (6 servicios en `red-estadisticas`) y validación de manifiestos `k8s/` en GitHub Actions. | Imagen multi-etapa con usuario no-root (`appuser`), *Smoke Test* (`HTTP 200` en `/api/estadisticas`) y manifiestos Kubernetes validados en `main`. | Validado | `08-actions-pipeline-exitoso.png`, `09-docker-compose-ps.png` |
| **IE4** | **Gobernanza GitFlow y Documentación Modular** | Flujo `feature/observabilidad` → `develop` → `main` vía Pull Requests, `CONTRIBUTING.md` y documentación en `DocumentacionE3/`. | Trazabilidad completa por commits convencionales, arquitectura documentada con diagramas y guías reproducibles. | Validado | [DocumentacionE3](../Readme.md) |
| **IE5** | **Calidad, Cobertura JaCoCo y SonarCloud** | Ejecución automatizada de JUnit 5 + JaCoCo (`target/site/jacoco/jacoco.xml`) y análisis estático en SonarCloud. | Pruebas aprobadas, umbral de cobertura cumplido y *Quality Gate: Passed* en `kevishowardgonzalez_EstadisticasMs-Devops`. | Validado | `04-jacoco-cobertura.png`, `06-sonarcloud-quality-gate.png` |
| **IE5 / IE6** | **Seguridad Shift-Left (Snyk + Rulesets GitHub)** | Escaneo de dependencias Maven con **Snyk** en `ci.yml`, gestión de secretos en `.env`/GitHub Secrets y protección de rama `main`. | Auditoría sin vulnerabilidades críticas bloqueantes y merges directos prohibidos en `main` sin PR y checks en verde. | Validado | `05-snyk-seguridad.png`, `07-github-ruleset-main.png` |

---

## 2. Ejecuciones Remotas Verificadas en GitHub Actions

| Ejecución / PR | Rama / Evento | Resultado | Detalle Técnico |
| :--- | :--- | :---: | :--- |
| **PR `#18`** (`develop` → `main`) | `pull_request` | **Merged** | Validación previa de calidad (JaCoCo, Snyk, SonarCloud) antes de habilitar la fusión hacia `main`. |
| **Ejecución `#28`** (`Merge pull request #18`) | `push` en `main` | **5/5 Jobs en Verde** | Ejecución completa aprobada: `Pruebas y Cobertura JaCoCo`, `Escaneo de Seguridad Snyk`, `Analisis SonarCloud`, `Construccion Docker y Smoke Test` y `Despliegue Kubernetes (EKS) y Metricas`. |

- **Enlace directo a Actions:** [CI/CD Pipeline - EP3 (Observabilidad y Gobernanza)](https://github.com/kevishowardgonzalez/EstadisticasMs-ET/actions)

---

## 3. Guía Rápida de Verificación y Capturas

1. **Actuator y Prometheus:** Verificar `http://localhost:8082/actuator/health` (`{"status":"UP"}`) y `http://localhost:9090/targets` (`estadisticasms` en verde).
2. **Grafana (Métricas y Logs):** Abrir `http://localhost:3000` (`admin` / `admin`) → *Dashboards* → carpeta **DOY0101 Observabilidad** para visualizar `Observabilidad - estadisticasms (DOY0101)` y `Observabilidad - Logs estadisticasms`.
3. **Pipeline y Gobernanza:** Revisar en GitHub la pestaña **Actions** (ejecución `#28` en verde con los 5 jobs) y **Settings → Rules → Rulesets** para confirmar la protección activa sobre `main`.