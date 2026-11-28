# Política de bloqueo del pipeline

**Proyecto:** OWASP Juice Shop - Ciclo de Desarrollo Seguro (SSDLC)
**Autoras:** Gabriela Navarro y Sandra Soria
**Fecha:** Noviembre 2026

---

<<<<<<< HEAD
2. **SCA (Grype):**
   * **Qué bloquea:** Vulnerabilidades en dependencias de severidad **High** o **Critical** (`severity-cutoff: high`, `fail-build: true`).
   * **Qué solo avisa:** Severidades Medium, Low y Unknown.
   * *Nota:* Juice Shop no incluye `package-lock.json`, por lo que todavía no se revisan las librerías de npm. Esto se completa en la Fase 4.

   
=======
## Protección de rama

La rama `master` está protegida con las siguientes reglas:

- Todo cambio debe pasar por un Pull Request, no se permite push directo.
- Se requiere al menos 1 aprobación antes de hacer merge.
- Los checks de Semgrep (SAST) y Grype (SCA) deben pasar antes de hacer merge.

## Herramientas que bloquean el merge

Estas herramientas son checks requeridos en GitHub. Si fallan, el PR no se puede aprobar.

**Semgrep (SAST)** analiza el código fuente en busca de vulnerabilidades. Si encuentra al menos un hallazgo de severidad alta, el pipeline falla y bloquea el merge. Los hallazgos de severidad media o baja se registran en el reporte SARIF para revisión, pero no impiden el merge.

**Grype (SCA)** analiza las dependencias del proyecto en busca de vulnerabilidades conocidas. Si encuentra al menos una de severidad alta o crítica, el pipeline falla y bloquea el merge. Las severidades media, baja y desconocida se registran en el reporte para revisión, pero no impiden el merge.

## Herramientas que solo reportan

Estas herramientas corren en el pipeline pero no impiden el merge.

**Checkov (IaC)** revisa la configuración de infraestructura (Dockerfile y docker-compose) para detectar malas prácticas de seguridad. Los resultados se publican en la pestaña Security de GitHub, pero no impiden el merge.

**ZAP (DAST)** prueba la aplicación mientras está en ejecución para detectar vulnerabilidades desde afuera, como lo haría un atacante. El reporte se guarda como artefacto del pipeline, pero no impide el merge.

## Herramientas fuera del pipeline

Estas herramientas no forman parte del pipeline de GitHub Actions, pero complementan el proceso de seguridad.

**Dependency-Track** recibe el SBOM del proyecto y lo compara contra bases de datos de vulnerabilidades (OSV, NVD). Tiene una política de riesgo que marca como violación los componentes con severidad Critical o High.

**DefectDojo** centraliza los hallazgos de Semgrep y Grype en un solo lugar para facilitar la priorización y el seguimiento de la remediación.

**Dependabot** genera PRs automáticos cuando hay actualizaciones de seguridad en dependencias npm y GitHub Actions. Estos PRs pasan por el mismo pipeline antes de poder ser aceptados.

## Resumen

| Herramienta | ¿Bloquea el merge? | ¿Qué hace? |
|---|---|---|
| Semgrep (SAST) | Sí | Detecta vulnerabilidades en el código fuente |
| Grype (SCA) | Sí | Detecta vulnerabilidades en las dependencias |
| Checkov (IaC) | No | Revisa la configuración de infraestructura |
| ZAP (DAST) | No | Prueba la aplicación en ejecución |
| Dependency-Track | Fuera del pipeline | Gestiona el SBOM y sus vulnerabilidades |
| DefectDojo | Fuera del pipeline | Centraliza todos los hallazgos |
| Dependabot | Fuera del pipeline | Genera PRs de actualización automáticos |
>>>>>>> 40ceb286f3920d1c7677ac3d52f33b186d78b6aa
