# Proyecto Microservicio `estadisticasms` — Ingeniería DevOps (DOY0101)

Microservicio REST de estadísticas y métricas diarias desarrollado en **Java 21**, **Spring Boot 4.1.2** y **MariaDB**, integrado en un flujo DevOps completo con **GitFlow**, **GitHub Actions**, controles de seguridad **Shift-Left** (**SonarCloud**, **JaCoCo**, parches CVE), orquestación en **Kubernetes (Amazon EKS)** y observabilidad en tiempo real con **Spring Boot Actuator, Micrometer y Prometheus**.

## Documentación Modular y Evidencias

- [Índice Técnico y Estado de Verificación](DocumentacionE3/Readme.md)
- [01 · Arquitectura y Topología](DocumentacionE3/01-Arquitectura.md)
- [02 · Monitoreo, Métricas PromQL y Logging](DocumentacionE3/02-Monitoreo.md)
- [03 · Seguridad, Calidad y Auditoría Shift-Left](DocumentacionE3/03-Seguridad.md)
- [04 · Pipeline CI/CD y Orquestación Kubernetes](DocumentacionE3/04-Pipeline-CICD.md)
- [05 · Guía de Reproducción Local](DocumentacionE3/05-Reproduccion-local.md)
- [06 · Cierre Técnico y Validaciones](DocumentacionE3/06-Cierre-tecnico.md)
- [Matriz de Trazabilidad y Evidencias (IE1 – IE6)](DocumentacionE3/evidencia/Matriz-IE1-IE6.md)

## Integrante

- Kevin Howard González

---

## 1. Modelo de Ramificación Seleccionado (GitFlow)

**Modelo elegido:** GitFlow

### Comparativa frente a Trunk-Based Development (TBD)
| Criterio | GitFlow (Elegido) | Trunk-Based Development (TBD) |
| :--- | :--- | :--- |
| **Estructura de ramas** | `main`, `develop`, `feature/*`, `hotfix/*`. | Rama principal única (`main`) con ramas de vida muy corta. |
| **Control de calidad** | Permite validar primero en `develop` y aplicar Quality Gates estrictos antes de promover a `main`. | Requiere *feature flags* maduros para evitar código incompleto en producción. |
| **Justificación** | Garantiza trazabilidad auditada mediante Pull Requests y protege `main` con Rulesets antes de desplegar. | Descartado por priorizar velocidad directa sobre la separación entre integración y producción. |



### Comparativa frente a otros enfoques (TBD y GitHub Flow)
| Criterio | GitFlow (Elegido) | Trunk-Based Development (TBD) | GitHub Flow |
| :--- | :--- | :--- | :--- |
| **Estructura** | `main`, `develop`, `feature/*`, `hotfix/*`. | Rama única (`main` / `trunk`) con ramas de vida muy corta. | `main` + ramas `feature/*` directas. |
| **Control de Calidad** | Valida primero en `develop` y exige Quality Gates estrictos antes de promover a `main`. | Depende de *feature flags* maduros para evitar código incompleto en producción. | Menos aislamiento previo si convergen varias funcionalidades simultáneas. |
| **Por qué se eligió** | Garantiza trazabilidad auditada por Pull Requests y protege `main` con Rulesets antes de desplegar a GHCR/Kubernetes. | Descartado por priorizar velocidad de entrega directa sobre la separación formal entre integración y producción. | Descartado al requerir un ambiente de integración dedicado (`develop`) para pruebas y Smoke Tests previos.  . 

---

## 2. Convenciones de Trabajo y Buenas Prácticas

### Naming de Ramas
- `main`: Código probado y estable en producción (protegida mediante reglas de rama y Pull Requests).
- `develop`: Rama principal de integración de nuevas funcionalidades.
- `feature/<descripcion>`: Desarrollo de nuevas capacidades (ej: `feature/observabilidad-prometheus`).
- `hotfix/<descripcion>`: Correcciones urgentes sobre producción.

### Convención de Commits (Conventional Commits)
- `feat: <descripción>` — Nueva funcionalidad.
- `fix: <descripción>` — Corrección de errores.
- `docs: <descripción>` — Actualización de documentación y evidencias.
- `ci: <descripción>` — Cambios en workflows de GitHub Actions o configuración DevOps.

### Estrategia de Revisión y Merge
1. **Pull Requests obligatorios:** Ningún cambio se integra directamente sobre `main` sin pasar por PR y validaciones automáticas.
2. **Checks bloqueantes:** Los pipelines de compilación, pruebas, cobertura **JaCoCo** y **SonarCloud** deben aprobar antes de fusionar.

---

## 3. Evolución del Proyecto DevOps (EP1 → EP2 → EP3 / Evaluación Final)

| Etapa | Alcance Implementado | Artefactos Clave |
| --- | --- | --- |
| **EP1 · Control de Versiones y CI Básico** | Estructura GitFlow (`main`, `develop`, `feature/*`, `hotfix/*`), convenciones de commits y primeros workflows automatizados en GitHub Actions. | `.github/workflows/`, `README.md` |
| **EP2 · Contenerización y Orquestación** | Empaquetado multi-etapa con **Docker** (Java 21) y despliegue orquestado mediante manifiestos declarativos de **Kubernetes (`Deployment` y `Service`)** en Amazon EKS. | `Dockerfile`, `k8s/` |
| **EP3 / ET · Observabilidad y Shift-Left** | Instrumentación con **Spring Boot Actuator + Micrometer**, recolección de métricas en **Prometheus** (`localhost:9090`), logs estructurados (`logs/estadisticas-ms.log`), parches explícitos de seguridad en `pom.xml`, cobertura **JaCoCo** y Quality Gate en **SonarCloud**. | `pom.xml`, `application.properties`, `observabilidad/prometheus.yml`, `DocumentacionE3/` |

---

## 4. Pipeline CI/CD y Controles de Calidad (IE5, IE6)

El flujo automatizado en **GitHub Actions** ejecuta las siguientes etapas de validación:
1. **Compilación y Pruebas (`Maven + Java 21`):** Construcción del artefacto y ejecución de pruebas automatizadas con reporte XML de cobertura **JaCoCo** (`target/site/jacoco/jacoco.xml`).
2. **Análisis Estático y Seguridad Shift-Left (`SonarCloud` + Parches CVE):** Evaluación de calidad, bugs, vulnerabilidades y deuda técnica en `kevishowardgonzalez_EstadisticasMs-Devops`, sumado a la fijación explícita de versiones seguras en `pom.xml` (`jackson-databind 3.1.8`, `tomcat 11.0.27`, `spring-framework 7.0.10`).
3. **Bloqueo Automático (`Quality Gate`):** Ante fallos en pruebas unitarias, incumplimiento del umbral mínimo de cobertura en `jacoco:check` o rechazo en SonarCloud, el pipeline detiene la ejecución e impide el despliegue.
4. **Entrega Continua (`Docker + Kubernetes EKS`):** Generación de imagen etiquetada y actualización del despliegue en el clúster.

---

## 5. Observabilidad y Monitoreo con Prometheus (IE1, IE3, IE4)

El microservicio expone métricas internas y estado de salud a través de **Spring Boot Actuator**:
- **Salud (`http://localhost:8082/actuator/health`):** Verifica en tiempo real la conexión con **MariaDB** (`db_estadisticas`), espacio en disco y sondas `livenessState` / `readinessState`.
- **Métricas Prometheus (`http://localhost:8082/actuator/prometheus`):** Recolectadas cada 10 segundos por **Prometheus** (`http://localhost:9090/targets`), permitiendo consultar disponibilidad (`up{job="estadisticasms"}`), tráfico HTTP y errores (`http_server_requests_seconds_count`), CPU (`process_cpu_usage`) y memoria JVM (`jvm_memory_used_bytes`).
- **Logs operativos:** Persistidos en `logs/estadisticas-ms.log` para trazabilidad de arranque, consultas SQL y excepciones controladas.
- **Dashboards Personalizados (`http://localhost:3000`):** Visualización gráfica en **Grafana** conectada a Prometheus (`docker-compose.observabilidad.yml`) para monitorear disponibilidad, latencia HTTP y consumo de memoria/CPU en tiempo real.

---

## 6. Declaración Ética de Uso de Inteligencia Artificial

En cumplimiento con las normativas académicas de la asignatura **DOY0101 - Ingeniería DevOps** y la guía de Bibliotecas Duoc UC, declaro el uso de **Google Gemini** como herramienta de asistencia técnica para:
- Depurar errores de entorno local en Windows (configuración de base de datos MariaDB, sintaxis YAML de Prometheus y propiedades de Spring Boot Actuator).
- Estructurar y estandarizar la documentación modular en Markdown y diagramas Mermaid.

Todo el código fuente Java, la lógica de negocio, la configuración de pipelines CI/CD, los manifiestos de despliegue, la ejecución de pruebas y la captura de evidencias fueron desarrollados y validados íntegramente por el autor.
Referencia institucional: https://bibliotecas.duoc.cl/ia
---

## 7. Reflexión Individual
Agradable ramo, conceptos nuevos para mi y nuevas funcionalidades.

