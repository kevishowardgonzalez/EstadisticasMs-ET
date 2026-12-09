### 3. `DocumentacionE3/03-Seguridad.md`
```markdown
# 03 · Seguridad, Calidad y Auditoría Shift-Left

El proyecto aplica controles automatizados bajo el enfoque **Shift-Left**, detectando vulnerabilidades, deuda técnica y fallos de cobertura antes de permitir la integración en `main`.

## Controles Implementados

| Control | Herramienta / Configuración | Evidencia y Efecto |
| :--- | :--- | :--- |
| **Cobertura de Código** | **JaCoCo** integrado en Maven (`target/site/jacoco/jacoco.xml`). | Ejecución automática de pruebas JUnit 5; falla el pipeline si no cumple el umbral mínimo. |
| **Vulnerabilidades (SCA)** | **Snyk** (`snyk/actions/maven`) en `.github/workflows/ci.yml` + parches en `pom.xml`. | Escanea el árbol de dependencias Maven frente a CVEs conocidos antes de construir la imagen Docker. |
| **Análisis Estático (SAST)** | **SonarCloud** (`kevishowardgonzalez_EstadisticasMs-Devops`). | Evalúa *bugs*, *code smells*, vulnerabilidades y cobertura; exige *Quality Gate: Passed*. |
| **Hardening de Contenedor** | `Dockerfile` multi-etapa con usuario no-root (`appuser`). | Evita la ejecución como `root` dentro del contenedor y reduce la superficie de ataque usando JRE. |
| **Gestión de Secretos** | Variables de entorno en `.env` (ignorado en `.gitignore`) y GitHub Secrets. | Ninguna contraseña o token (`SNYK_TOKEN`, `SONAR_TOKEN`, credenciales BD) está expuesta en el código. |
| **Gobernanza de Ramas** | **Rulesets** de GitHub sobre `main` + `CONTRIBUTING.md`. | Bloquea *pushes* directos a `main` y exige Pull Requests con checks obligatorios en verde. |