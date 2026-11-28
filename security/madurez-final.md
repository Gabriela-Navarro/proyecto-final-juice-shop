# Evaluación de Madurez Final (OWASP SAMM)

**Proyecto:** OWASP Juice Shop - Ciclo de Desarrollo Seguro (SSDLC)
**Autoras:** Gabriela Navarro y Sandra Soria
**Fecha:** Noviembre 2026

---

Esta tabla compara el nivel de madurez que tenía el proyecto al inicio (Fase 0) con el nivel alcanzado después de implementar todas las fases del ciclo de desarrollo seguro.

## Tabla comparativa: antes y después

| Práctica SAMM | Nivel inicial | Nivel final | Evidencia del nivel final |
|---|---|---|---|
| Estrategia y métricas | 0 | 1 | Se centralizaron 148 hallazgos en DefectDojo para medir y dar seguimiento a las vulnerabilidades del proyecto. |
| Políticas y cumplimiento | 0 | 1 | Se creó la política de bloqueo y se protegió la rama master con PR obligatorio y checks requeridos. |
| Educación y guía | 0 | 0 | Fuera del alcance del proyecto. |
| Evaluación de amenazas | 0 | 2 | Se creó el modelo de amenazas STRIDE en Threat Dragon con 12 amenazas y una tabla de trazabilidad que conecta cada amenaza con su requisito ASVS. |
| Requisitos de seguridad | 0 | 1 | Se definieron 12 requisitos ASVS con justificación específica para Juice Shop. |
| Arquitectura de seguridad | 0 | 1 | Se documentó el diagrama de arquitectura, el DFD y la clasificación de datos en tres niveles. |
| Construcción segura | 1 | 2 | El pipeline bloquea el merge si Semgrep o Grype encuentran vulnerabilidades. Se generó el SBOM con 1219 componentes, se configuró Dependabot y se corrigieron 5 hallazgos con PRs. |
| Despliegue seguro | 1 | 2 | Checkov revisa el Dockerfile y docker-compose en el pipeline. El Dockerfile usa imagen distroless y usuario no root. |
| Gestión de defectos | 0 | 1 | Los hallazgos se centralizaron en DefectDojo y se priorizaron con criterios de severidad, probabilidad de explotación y alcanzabilidad. Se documentaron dos casos VEX: decompress (priorización SCA) y lodash (declaración VEX). Se corrigieron 5 hallazgos con PRs. |
| Evaluación de arquitectura | 0 | 0 | Fuera del alcance del proyecto. |
| Pruebas basadas en requisitos | 0 | 0 | Fuera del alcance del proyecto. |
| Pruebas de seguridad | 0 | 1 | ZAP corre en el pipeline contra la aplicación en ejecución. Se documentaron 5 hallazgos DAST y se definió el plan de pentesting con metodología OWASP WSTG. |
| Gestión de incidentes | 1 | 1 | Ya existía SECURITY.md con proceso de reporte de vulnerabilidades. No se modificó. |
| Gestión de entornos | 0 | 0 | Fuera del alcance del proyecto. |
| Gestión operativa | 0 | 0 | Fuera del alcance del proyecto. |

De las 15 prácticas SAMM evaluadas, 9 mejoraron su nivel de madurez. Las 6 restantes se mantuvieron porque estaban fuera del alcance del proyecto o ya tenían el nivel objetivo desde el inicio.
