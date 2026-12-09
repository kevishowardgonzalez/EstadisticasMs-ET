# 04 · Pipeline CI/CD y Orquestación Kubernetes

El flujo automatizado está definido en [`.github/workflows/ci.yml`](../.github/workflows/ci.yml) bajo el nombre **`CI/CD Pipeline - EP3 (Observabilidad y Gobernanza)`**. Se dispara automáticamente en `push` y `pull_request` hacia `main` y `develop`.

## Flujo de Ejecución (5 Jobs)

```mermaid
flowchart TD
  Evento["Push o Pull Request (develop / main)"] --> Pruebas["1. Pruebas y Cobertura JaCoCo"]
  Pruebas --> Snyk["2. Escaneo de Seguridad Snyk"]
  Snyk --> Sonar["3. Análisis SonarCloud (Quality Gate)"]
  Sonar --> Docker["4. Construcción Docker y Smoke Test"]
  Docker --> Gate{"¿Evento push en main?"}
  Gate -- "Sí (Merge aprobado)" --> K8s["5. Despliegue Kubernetes (EKS) y Métricas"]
  Gate -- "No (Pull Request)" --> FinPR["Validación PR completada"]