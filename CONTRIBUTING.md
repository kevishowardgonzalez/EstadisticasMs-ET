# Guía de Contribución y Buenas Prácticas (`EstadisticasMs-ET`)

Este documento establece las convenciones de control de versiones, ramificación y validación automatizada utilizadas en el microservicio de Estadísticas.

## 1. Estructura de Ramas (GitFlow)

* **`main`**: Rama principal protegida que contiene el código estable y validado listo para despliegue productivo. No admite *pushes* directos ni borrado; todo cambio ingresa mediante Pull Request aprobado.
* **`develop`**: Rama de integración continua donde convergen las nuevas funcionalidades antes de ser promovidas a `main`.
* **`feature/<descripcion>`**: Ramas temporales creadas desde `develop` para incorporar nuevas características, configuraciones o mejoras (ej. `feature/observabilidad-grafana`).
* **`hotfix/<descripcion>`**: Ramas temporales creadas desde `main` para resolver correcciones críticas o ajustes urgentes en producción, fusionándose posteriormente hacia `main` y `develop`.

## 2. Convención de Mensajes de Commit (*Conventional Commits*)

Todos los commits deben seguir el formato `<tipo>(<alcance>): <descripción breve en imperativo>`:

* `feat`: Nueva funcionalidad o componente (ej. `feat(observabilidad): agrega panel de metricas en Grafana`).
* `fix`: Corrección de errores en código o pipeline (ej. `fix(ci): mantiene tag local estadisticas-ms:latest`).
* `docs`: Cambios exclusivamente en documentación o evidencias (ej. `docs(gitflow): incorpora guia CONTRIBUTING.md`).
* `ci`: Ajustes en flujos de GitHub Actions, Docker o Kubernetes (ej. `ci(sonar): configura quality gate obligatorio`).
* `test`: Incorporación o ajuste de pruebas unitarias e integración.

## 3. Reglas de Pull Request y Gobernanza Shift-Left

1. Todo Pull Request hacia `main` dispara automáticamente el flujo de integración continua (`.github/workflows/ci.yml`).
2. Para habilitar el *merge* en `main`, el Ruleset exige que aprueben obligatoriamente los controles de calidad y seguridad:
   * **Pruebas y Cobertura JaCoCo** (cobertura mínima configurada en `pom.xml`).
   * **Escaneo de Seguridad Snyk** (análisis de vulnerabilidades en dependencias).
   * **Análisis SonarCloud** (*Quality Gate: Passed* sin bloqueos críticos).
3. Tras el *merge* en `main`, el pipeline construye la imagen Docker, ejecuta el *Smoke Test* (`HTTP 200` en `/api/estadisticas`), publica el artefacto versionado en GHCR y valida los manifiestos en Kubernetes.