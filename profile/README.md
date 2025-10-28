# Rioja Nature Pharma — Organización GitHub

<div align="center">
  <a href="https://www.riojanaturepharma.com" target="_blank">
    <img src="https://www.riojanaturepharma.com/assets/img/logo-big.png" alt="Rioja Nature Pharma Logo" width="400"/>
  </a>
  
  [![Build Status](https://img.shields.io/badge/Build-Passing-green)](https://github.com/rioja-nature-pharma)
  [![Java](https://img.shields.io/badge/Java-17+-orange)](https://openjdk.org/)
  [![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.0+-green)](https://spring.io/projects/spring-boot)
  [![License](https://img.shields.io/badge/License-Proprietary-red)](LICENSE)
</div>

**Rioja Nature Pharma S.L.**  
Repositorios oficiales y estándares para el equipo de desarrollo.

---

## Visión y propósito

Rioja Nature Pharma desarrolla soluciones de software y herramientas de soporte para procesos farmacéuticos e industriales. Esta organización centraliza los repositorios del equipo de desarrollo, plantillas, infraestructuras y proyectos relacionados con integración IoT, backends empresariales, frontends y automatización de despliegues.

---

## Arquitectura del sistema

<div align="center">
  <img src="./docs/images/arquitectura-general.png" alt="Arquitectura General del Sistema" width="80%"/>
  <p><em>Diagrama de arquitectura general de los servicios RNP</em></p>
</div>

## Repositorios destacados

(Repositorios anclados — consulte el `README` de cada repositorio para información detallada)

- **`rnp-api-gateway`** — API Gateway y punto de entrada principal para las APIs internas de RNP.  
- **`rnp-autenticacion`** — Servicio de autenticación y autorización.  
- **`rnp-infra`** — Manifiestos de infraestructura, `docker-compose`, Kubernetes, Terraform y scripts de despliegue.  
- **`api-gatewayRNP`** — Variante o implementación relacionada del gateway.

---

## Uso y responsabilidades

- **Visitantes / clientes internos:** Consultar el `README` de cada repositorio para instrucciones de instalación, endpoints y documentación de uso.  
- **Desarrolladores:** Clonar repositorios, trabajar mediante branches y pull requests conforme a las políticas de la organización.  
- **Operaciones / Infraestructura:** Gestionar despliegues y configuraciones desde `rnp-infra` y garantizar la gestión segura de secretos.

---

## Normas y prácticas de desarrollo

### Branching
- `main` → producción.  
- `develop` → integración.  
- `feature/*`, `hotfix/*` → trabajo diario.  

### Commits
Uso de *Conventional Commits* (`feat:`, `fix:`, `chore:`, etc.).  

### Pull Requests
- Título descriptivo
- Descripción del cambio
- Issue relacionado cuando aplique
- Checklist de verificación
- Pasar todos los checks de CI antes de merge

### Revisiones de código
Al menos un revisor requerido. Branch protection habilitado en `main`.  

### Tests y calidad
- Linters y suites de tests obligatorios en CI
- Cobertura mínima acordada por proyecto (recomendado ≥ 70%)

### Formateo
Aplicar reglas de formato y linters (Prettier/ESLint para JS/TS, Checkstyle/Formatter para Java).  

### Seguridad de secretos
No subir secretos al repositorio ni archivos `.env` con datos sensibles. Usar GitHub Secrets o un gestor de secretos centralizado.

---

## Estructura estándar de repositorio

Estructura recomendada:

```
README.md
CONTRIBUTING.md
CODE_OF_CONDUCT.md
/assets/              # Logos, iconos, imágenes del README
  ├── logo-rnp.png
  ├── logo-rnp.svg
  └── favicon.ico
/backend/              # Servicios Java Spring Boot, etc.
                      # p. ej. cremerproduction como BD estándar en proyectos industriales
/frontend/            # Aplicaciones React + Vite
/iot/                 # Código de integración Raspberry Pi / WebSockets
/infrastructure/      # docker-compose, k8s manifests, terraform
/docs/                # Documentación técnica y diagramas
  ├── images/         # Diagramas, capturas de pantalla, esquemas
  │   ├── arquitectura-general.png
  │   ├── flujo-datos.svg
  │   └── dashboard-screenshots/
  └── api/            # Documentación de APIs
/.github/             # Plantillas, workflows, CODEOWNERS
```

- Cada servicio debe incluir `Dockerfile` y, cuando proceda, `docker-compose.yml`.  
- Mantener documentación técnica actualizada en `docs/`.

---

## CI / CD

- Pipelines para `build`, `test`, `lint`, `security-scan` y `publish-image`.  
- Validación de PRs: lint → test → build → security scan.  
- Publicación de imágenes en registro privado (GHCR, Artifactory u otro).  
- Entornos diferenciados: `staging` y `production`.
- Control de versiones de infraestructura y despliegues automatizados desde `rnp-infra`.

---

## Seguridad y cumplimiento

- Reportar vulnerabilidades y riesgos a **desarrollos@naturepharma.es**.  
- Activar escaneo de dependencias (Dependabot o SCA) en los repositorios críticos.  
- Garantizar trazabilidad y auditoría en servicios que afecten procesos productivos.  
- No incluir información regulada o datos personales en repositorios públicos o sin control de acceso.

---

## Plantillas y archivos obligatorios (`.github/`)

Incluir en la organización los siguientes archivos y plantillas para estandarizar flujos y cumplimiento:

- `CONTRIBUTING.md` — Guía de contribución y flujo de trabajo.  
- `CODE_OF_CONDUCT.md` — Normas de conducta.  
- `ISSUE_TEMPLATE.md` — Plantilla de issue.  
- `PULL_REQUEST_TEMPLATE.md` — Plantilla de pull request.  
- `CODEOWNERS` — Definición de revisores y responsables por carpetas.  
- Workflows: `backend-ci.yml`, `frontend-ci.yml`, `infra-ci.yml`.

### Ejemplo `CODEOWNERS`

```
# Dueños de código por carpeta
/backend/ @equipo-backend
/frontend/ @equipo-frontend
/infrastructure/ @equipo-infra
```

### Ejemplo `PULL_REQUEST_TEMPLATE.md`

```markdown
## Descripción
(Descripción breve del cambio y motivo)

## Cambios principales
- Lista de cambios importantes

## Cómo probar
- Pasos para reproducir y verificar localmente

## Checklist
- [ ] Tests añadidos/actualizados
- [ ] CI verde
- [ ] Documentación actualizada
```

---

## Onboarding

1. Solicitar acceso a la organización a través de owners.
2. Revisar `CONTRIBUTING.md` y `CODE_OF_CONDUCT.md`.
3. Clonar el repositorio de interés y ejecutar el entorno local con Docker o los pasos documentados.
4. Asignar responsable técnico y añadir en `CODEOWNERS` cuando proceda.

---

## Gobernanza

- Mantener este README y las plantillas actualizados como fuente de referencia de la organización.
- Controlar cambios importantes mediante issues y pull requests públicos dentro de la organización.
- Registrar decisiones críticas y cambios de política en un CHANGELOG o en issues de gobernanza.

---

## Contacto y administración

- **Soporte de desarrollo:** desarrollos@naturepharma.es
- **Responsable técnico:** Juan Frauca (@desarrollos)
- **Administración GitHub:** Owners de la organización

---

## Licencia y propiedad

El contenido de esta organización y sus plantillas son propiedad de **Rioja Nature Pharma S.L.**. Consultar el archivo `LICENSE` en cada repositorio para los términos específicos de licencia del código y artefactos.
