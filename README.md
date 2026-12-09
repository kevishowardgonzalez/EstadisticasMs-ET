# Proyecto Microservicio `estadisticasms` — Ingeniería DevOps (DOY0101)

Microservicio REST de estadísticas y métricas diarias desarrollado en **Java 21**, **Spring Boot 3.4 / 4.1.2** y **MariaDB 11.4**, integrado en un flujo DevOps completo con **GitFlow**, **GitHub Actions**, controles de seguridad **Shift-Left** (**JaCoCo**, **Snyk**, **SonarCloud**), orquestación en **Kubernetes (Amazon EKS)** y observabilidad integral con **Spring Boot Actuator, Micrometer, Prometheus, Grafana Loki, Grafana Alloy y Grafana**.

## Documentación Modular y Evidencias

- [Guía de Contribución y Gobernanza GitFlow](CONTRIBUTING.md)
- [Índice Técnico y Estado de Verificación](DocumentacionE3/Readme.md)
- [01 · Arquitectura y Topología](DocumentacionE3/01-Arquitectura.md)
- [02 · Monitoreo, Métricas PromQL y Logging](DocumentacionE3/02-Monitoreo.md)
- [03 · Seguridad, Calidad y Auditoría Shift-Left](DocumentacionE3/03-Seguridad.md)
- [04 · Pipeline CI/CD y Orquestación Kubernetes](DocumentacionE3/04-Pipeline-CICD.md)
- [05 · Guía de Reproducción Local](DocumentacionE3/05-Reproduccion-local.md)
- [06 · Cierre Técnico y Validaciones](DocumentacionE3/06-Cierre-tecnico.md)
- [Matriz de Trazabilidad y Evidencias (IE1 – IE6)](DocumentacionE3/evidencia/Matriz-IE1-IE6.md)

## Integrante

- Kevis Howard González

---

## 1. Modelo de Ramificación Seleccionado (GitFlow)

**Modelo elegido:** GitFlow

### Comparativa frente a otros enfoques (TBD y GitHub Flow)
| Criterio | GitFlow (Elegido) | Trunk-Based Development (TBD) | GitHub Flow |
| :--- | :--- | :--- | :--- |
| **Estructura** | `main`, `develop`, `feature/*`, `hotfix/*`. | Rama única (`main` / `trunk`) con ramas de vida muy corta. | `main` + ramas `feature/*` directas. |
| **Control de Calidad** | Valida primero en `develop` y exige Quality Gates estrictos antes de promover a `main`. | Depende de *feature flags* maduros para evitar código incompleto en producción. | Menos aislamiento previo si convergen varias funcionalidades simultáneas. |
| **Por qué se eligió** | Garantiza trazabilidad auditada por Pull Requests y protege `main` con Rulesets antes de desplegar a GHCR/Kubernetes. | Descartado por priorizar velocidad de entrega directa sobre la separación formal entre integración y producción. | Descartado al requerir un ambiente de integración dedicado (`develop`) para pruebas y Smoke Tests previos. |

---

## 2. Convenciones de Trabajo y Buenas Prácticas

### Naming de Ramas
- `main`: Código probado y estable en producción (protegida mediante reglas de rama y Pull Requests).
- `develop`: Rama principal de integración de nuevas funcionalidades.
- `feature/<descripcion>`: Desarrollo de nuevas capacidades (ej: `feature/observabilidad`).
- `hotfix/<descripcion>`: Correcciones urgentes sobre producción.

### Convención de Commits (*Conventional Commits*)
- `feat: <descripción>` — Nueva funcionalidad o componente.
- `fix: <descripción>` — Corrección de errores.
- `docs: <descripción>` — Actualización de documentación y evidencias.
- `ci: <descripción>` — Cambios en workflows de GitHub Actions o configuración DevOps.

### Estrategia de Revisión y Merge
1. **Pull Requests obligatorios:** Ningún cambio se integra directamente sobre `main` sin pasar por PR y validaciones automáticas.
2. **Checks bloqueantes:** Los pipelines de compilación, pruebas (**JaCoCo**), escaneo de vulnerabilidades (**Snyk**) y calidad (**SonarCloud**) deben aprobar antes de fusionar.

---

## 3. Evolución del Proyecto DevOps (EP1 → EP2 → EP3 / Evaluación Final)

| Etapa | Alcance Implementado | Artefactos Clave |
| --- | --- | --- |
| **EP1 · Control de Versiones y CI Básico** | Estructura GitFlow (`main`, `develop`, `feature/*`, `hotfix/*`), convenciones de commits y primeros workflows automatizados en GitHub Actions. | `.github/workflows/`, `README.md` |
| **EP2 · Contenerización y Orquestación** | Empaquetado multi-etapa con **Docker** (Java 21, usuario no-root `appuser`), orquestación local con **Docker Compose** y manifiestos declarativos de **Kubernetes (`Deployment` y `Service`)** en Amazon EKS. | `Dockerfile`, `docker-compose.yml`, `k8s/` |
| **EP3 / ET · Observabilidad y Shift-Left** | Instrumentación con **Spring Boot Actuator + Micrometer**, recolección de métricas en **Prometheus** (`localhost:9090`), ingesta centralizada de logs con **Grafana Alloy + Loki** (`localhost:3100`), visualización en **Grafana** (`localhost:3000`), escaneo **Snyk**, cobertura **JaCoCo** y Quality Gate en **SonarCloud**. | `pom.xml`, `docker-compose.observabilidad.yml`, `observabilidad/`, `DocumentacionE3/` |

---

## 4. Pipeline CI/CD y Controles de Calidad (IE5, IE6)

El flujo automatizado en **GitHub Actions** (`.github/workflows/ci.yml`) ejecuta cinco etapas secuenciales:
1. **Pruebas y Cobertura JaCoCo:** Compilación con Java 21 (Temurin) y ejecución de pruebas automatizadas con validación de cobertura (`target/site/jacoco/jacoco.xml`).
2. **Escaneo de Seguridad Snyk:** Auditoría temprana (*Shift-Left*) de dependencias Maven frente a vulnerabilidades conocidas (CVE).
3. **Análisis SonarCloud:** Evaluación estática de calidad de código, bugs, *code smells* y *Quality Gate* obligatorio.
4. **Construcción Docker y Smoke Test:** Empaquetado multi-etapa con usuario sin privilegios (`appuser`) y verificación de disponibilidad (`HTTP 200` en `/api/estadisticas`).
5. **Despliegue Kubernetes (EKS) y Métricas:** Validación de sintaxis de manifiestos declarativos (`k8s/`) y simulación/medición de despliegue tras el *merge* a `main`.

---

## 5. Observabilidad Centralizada (Prometheus, Loki, Alloy y Grafana)

El microservicio cuenta con un stack completo de observabilidad definido en `docker-compose.observabilidad.yml` sobre la red `red-estadisticas`:
- **Salud (`http://localhost:8082/actuator/health`):** Verifica en tiempo real la conexión con **MariaDB** (`db_estadisticas`), espacio en disco y sondas `livenessState` / `readinessState`.
- **Métricas Prometheus (`http://localhost:9090`):** Recolectadas cada 15 segundos desde `/actuator/prometheus` para monitorear disponibilidad (`up{job="estadisticasms"}`), tráfico HTTP (`http_server_requests_seconds_count`), CPU (`process_cpu_usage`) y memoria JVM (`jvm_memory_used_bytes`).
- **Logs Centralizados (`Loki + Grafana Alloy`):** **Grafana Alloy** lee en tiempo real el volumen compartido `./logs/estadisticas-ms.log` y envía los registros etiquetados (`service="estadisticasms"`) hacia **Grafana Loki** (`http://localhost:3100`).
- **Dashboards Aprovisionados (`http://localhost:3000`):** Visualización gráfica automática en **Grafana** para métricas JVM/HTTP y consola de logs/errores en vivo.

---

## 6. Declaración Ética de Uso de Inteligencia Artificial

En cumplimiento con las normativas académicas de la asignatura **DOY0101 - Ingeniería DevOps** y la guía de Bibliotecas Duoc UC, declaro el uso de **Google Gemini** como herramienta de asistencia técnica para:
- Depurar configuraciones de entorno local en Windows (base de datos MariaDB, sintaxis YAML de Docker Compose, Loki, Alloy y Prometheus).
- Estructurar y estandarizar la documentación modular en Markdown y las consultas PromQL/LogQL de los dashboards en Grafana.

Todo el código fuente Java, la lógica de negocio, la configuración de pipelines CI/CD, los manifiestos de despliegue, la ejecución de pruebas y la captura de evidencias fueron desarrollados y validados íntegramente por el autor.
Referencia institucional: https://bibliotecas.duoc.cl/ia

---

## 7. Reflexión 


A lo largo del desarrollo de este proyecto pude comprender de manera práctica cómo cada pieza de la cultura DevOps se conecta dentro de un flujo real de entrega de software. Pasar de un desarrollo local aislado a implementar **GitFlow** con ramas protegidas (`main` y `develop`), convenciones de commits y Pull Requests obligatorios me permitió valorar la importancia de la gobernanza y la trazabilidad antes de liberar cualquier cambio.

Uno de los principales desafíos técnicos fue integrar la automatización en **GitHub Actions** junto con los controles **Shift-Left** (**JaCoCo**, **Snyk** y **SonarCloud**), así como configurar la contenerización multi-etapa en **Docker** y el stack de observabilidad (**Prometheus, Loki, Alloy y Grafana**) cuidando los permisos de usuario no-root y la exposición segura de variables de entorno. Superar estos problemas de sintaxis YAML, redes entre contenedores y validación de pipelines consolidó mi capacidad para diagnosticar fallos de infraestructura y asegurar la calidad del microservicio de principio a fin.