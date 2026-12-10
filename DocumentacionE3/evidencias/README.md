# Evidencias Visuales y Trazabilidad — Evaluación Final Transversal (DOY0101)

Este índice centraliza las capturas y respaldos técnicos del microservicio **`estadisticasms`** (`EstadisticasMs-ET`) organizados por dominio. Los criterios completos y el detalle de cumplimiento se encuentran en la [Matriz de Trazabilidad (IE1 – IE6)](../Matriz-IE1-IE6.md).

---

## 1. Monitoreo y Observabilidad (`evidencias/monitoreo/`) — IE1 e IE3

| Evidencia | Archivo | Descripción |
| :--- | :--- | :--- |
| **Targets Prometheus** | `monitoreo/01-prometheus-targets.png` | Endpoint `/actuator/prometheus` activo y target `estadisticasms` en estado `UP` (`localhost:9090/targets`). |
| **Dashboard Métricas Grafana** | `monitoreo/02-grafana-metricas.png` | Panel de disponibilidad (`1`), uso de CPU, memoria JVM Heap, solicitudes HTTP/s y errores (`dashboard-estadisticasms.json`). |
| **Logs Centralizados (Loki + Alloy)** | `monitoreo/03-grafana-logs.png` | Recolección en tiempo real desde `./logs/estadisticas-ms.log` hacia Loki visualizada en Grafana (`dashboard-logs.json`). |

---

## 2. Cobertura y Calidad de Código (`evidencias/cobertura/`) — IE5

| Evidencia | Archivo | Descripción |
| :--- | :--- | :--- |
| **Cobertura JaCoCo** | `cobertura/04-jacoco-cobertura.png` | Reporte XML generado con Java 21 / Maven (`target/site/jacoco/jacoco.xml`) aprobando el umbral mínimo. |
| **Quality Gate SonarCloud** | `cobertura/06-sonarcloud-quality-gate.png` | Proyecto `kevishowardgonzalez_EstadisticasMs-Devops` con estado *Quality Gate: Passed*. |

---

## 3. Seguridad Shift-Left y Gobernanza (`evidencias/seguridad/`) — IE5

| Evidencia | Archivo | Descripción |
| :--- | :--- | :--- |
| **Escaneo de Vulnerabilidades Snyk** | `seguridad/05-snyk-seguridad.png` | Auditoría de dependencias Maven sin vulnerabilidades críticas bloqueantes. |
| **Gobernanza y Rulesets GitFlow** | `seguridad/07-github-ruleset-main.png` | Regla de protección activa sobre la rama `main` exigiendo Pull Requests y checks aprobados. |

---

## 4. Pipeline CI/CD y Despliegue (`evidencias/cicd-gitflow/` y `evidencias/despliegue-local/`) — IE2, IE4 e IE6

| Evidencia | Archivo | Descripción |
| :--- | :--- | :--- |
| **Pipeline Completo en Verde (6 Jobs)** | `cicd-gitflow/08-actions-pipeline-exitoso.png` | Ejecución en GitHub Actions (`develop` → `main`) con los **6 procesos aprobados**: Pruebas/JaCoCo, Snyk, SonarCloud, Build Docker, Smoke Test y Kubernetes EKS. |
| **Contenedores Activos (Stack Local)** | `despliegue-local/09-docker-compose-ps.png` | Los 6 servicios operativos sobre la red `red-estadisticas` (`mariadb-estadisticas`, `estadisticas-ms-app`, `prometheus`, `loki`, `alloy` y `grafana`). |

---

## Fuentes y Trazabilidad en GitHub

- **Repositorio Principal:** [kevishowardgonzalez/EstadisticasMs-ET](https://github.com/kevishowardgonzalez/EstadisticasMs-ET)
- **Ejecuciones de GitHub Actions:** [Workflow CI/CD Pipeline - EP3](https://github.com/kevishowardgonzalez/EstadisticasMs-ET/actions)
- **Flujo de Integración:** `feature/observabilidad` → `develop` → `main`.