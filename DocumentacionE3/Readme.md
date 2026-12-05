# Documentación Técnica — Observabilidad, Calidad y Despliegue (`estadisticasms`)

Este directorio contiene la documentación modular del microservicio **`estadisticasms`** (Spring Boot 4.1.2, Java 21, MariaDB), detallando su arquitectura, monitoreo con **Prometheus**, controles de seguridad **Shift-Left**, pipeline **CI/CD** y evidencias de validación[cite: 10, 17].

## Índice

- [01 · Arquitectura y componentes](01-Arquitectura.md)[cite: 10, 17]
- [02 · Monitoreo, PromQL y logging](02-Monitoreo.md)[cite: 10, 17]
- [03 · Seguridad, calidad y cumplimiento](03-Seguridad.md)[cite: 10, 17]
- [04 · Pipeline CI/CD y despliegue en Kubernetes](04-Pipeline-CICD.md)[cite: 10, 17]
- [05 · Guía de reproducción local](05-Reproduccion-local.md)[cite: 10, 17]
- [06 · Cierre técnico y validaciones](06-Cierre-tecnico.md)[cite: 10, 17]
- [Matriz de evidencias (IE1 – IE6)](evidencia/Matriz-IE1-IE6.md)[cite: 10, 17]

## Estado de Verificación

| Contexto | Alcance |
| --- | --- |
| **Validado localmente** | Microservicio activo en puerto `8082`, base de datos MariaDB `db_estadisticas` conectada (`UP`), endpoints `/actuator/health` y `/actuator/prometheus` operativos, target `estadisticasms` en estado `UP` en Prometheus (`localhost:9090`) y logs persistentes en `logs/estadisticas-ms.log`. |
| **Calidad y cobertura** | Compilación con Java 21, generación de reporte XML **JaCoCo** (`target/site/jacoco/jacoco.xml`) con umbral mínimo bloqueante (`jacoco-check`) y análisis estático configurado en **SonarCloud** (`kevishowardgonzalez_EstadisticasMs-Devops`). |
| **Seguridad Shift-Left** | Parches explícitos de dependencias críticas en `pom.xml` (`jackson-databind 3.1.8`, `tomcat 11.0.27`, `spring-framework 7.0.10`), gestión de secretos en GitHub Secrets y protección sobre rama `main`. |
| **Orquestación Cloud** | Empaquetado en imagen **Docker** y despliegue declarativo en **Kubernetes (Amazon EKS)** mediante manifiestos de `Deployment` y `Service`. |