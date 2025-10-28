# Rioja Nature Pharma — Organización GitHub

> **Rioja Nature Pharma S.L.**  
> Repositorios oficiales y estándares para el equipo de desarrollo. Bienvenido/a.

---

## Visión y propósito
Rioja Nature Pharma desarrolla soluciones de software y herramientas de soporte para procesos farmacéuticos e industriales. Esta organización agrupa los repositorios del equipo de desarrollo, plantillas, infraestructuras y proyectos relacionados con integración IoT, backends empresariales y frontends usados en producción y pruebas.

---

## Repositorios destacados
*(Repositorios anclados — revisa cada `README` para más detalle)*

- **`rnp-api-gateway`** — API Gateway y punto de entrada principal para las APIs internas de RNP.  
- **`rnp-autenticacion`** — Servicio de autenticación/autorización y gestión de usuarios.  
- **`rnp-infra`** — Manifiestos e infra (docker-compose, k8s, terraform, scripts de despliegue).  
- **`api-gatewayRNP`** — Variante/implementación relacionada del gateway (historia/experimentación).

> Si faltan repositorios anclados o quieres cambiar su descripción, actualiza la lista y los `README` individuales.

---

## ¿Cómo usar este espacio?
- **Visitantes / clientes internos:** Consulta los `README` de cada repositorio para instalaciones, endpoints y documentación de uso.  
- **Desarrolladores:** Clona, crea PRs y sigue los flujos de CI/CD definidos por cada repositorio.  
- **Operaciones / Infra:** Revisa `rnp-infra` para despliegues, secretos y manifiestos.

---

## Normas y buenas prácticas (resumen)
- **Ramas:** `main` = producción, `develop` = integración; `feature/*`, `hotfix/*` para trabajo diario.  
- **Commits:** Preferimos *Conventional Commits* (`feat:`, `fix:`, `chore:`).  
- **PRs:** Descripción clara, issue relacionado, checklist de QA, pasar CI antes de merge.  
- **Revisiones:** Al menos 1 revisor; activar branch protection en `main`.  
- **Tests y linters:** Obligatorios en CI; cobertura mínima acordada por proyecto (recomendado >= 70%).  
- **Secrets:** Nunca subir `.env` con secretos. Usar GitHub Secrets / Vault para producción.

---

## Estructura y convenciones de repositorio
Propuesta estándar (ejemplo):
