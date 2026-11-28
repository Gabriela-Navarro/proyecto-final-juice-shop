# Priorización de hallazgos SCA y caso VEX

**Proyecto:** OWASP Juice Shop
**Autoras:** Gabriela Navarro y Sandra Soria
**Fecha:** Noviembre 2026
**Fase:** Fase 4 - Dependencias (SCA y SBOM)

---

Se generó el SBOM completo del proyecto con cdxgen (1219 componentes, 1185 paquetes npm) y se escaneó con Grype. El resultado fue de 65 vulnerabilidades (9 críticas, 25 altas, 30 medias, 1 baja). De las 65, 58 tienen corrección disponible y 7 no la tienen.

## Tabla de priorización

Se seleccionaron los hallazgos más relevantes según cuatro criterios que pide la guía del proyecto.

**Criterios utilizados**

| Criterio | Qué mide | Fuente |
|---|---|---|
| CVSS | Qué tan grave es la vulnerabilidad, de 0 a 10 | NVD / GitHub Advisory |
| EPSS | Probabilidad de que sea explotada en los próximos 30 días, de 0% a 100% | FIRST.org |
| CISA KEV | Si la vulnerabilidad ya está siendo explotada activamente y aparece en el catálogo de CISA | CISA Known Exploited Vulnerabilities |
| Alcanzabilidad | Si Juice Shop realmente usa la función vulnerable de esa librería | Revisión manual del código |

## Hallazgos priorizados

| # | Librería | Versión | Vulnerabilidad | Severidad | CVSS | EPSS | CISA KEV | Alcanzabilidad | Corrección |
|---|---|---|---|---|---|---|---|---|---|
| 1 | lodash | 2.4.2 | GHSA-35jh-r3h4-6jhm | Alta | 7.4 | 20.6% (98°) | No | Sí, lodash se usa en múltiples archivos del backend para manipulación de objetos | Actualizar a 4.17.21 |
| 2 | jsonwebtoken | 0.4.0 | GHSA-c7hr-j4mj-j2w6 | Crítica | 9.8 | 8.4% (95°) | No | Sí, Juice Shop usa jsonwebtoken para firmar y verificar los tokens de sesión | Actualizar a 4.2.2 o superior |
| 3 | lodash | 2.4.2 | GHSA-jf85-cpcp-j695 | Crítica | 9.1 | 5.0% (93°) | No | Sí, misma librería que el hallazgo 1 (Prototype Pollution en defaultsDeep) | Actualizar a 4.17.12 |
| 4 | crypto-js | 3.3.0 | GHSA-xwcq-pm8m-c4vf | Crítica | 9.1 | 0.6% (45°) | No | Sí, crypto-js se usa para operaciones criptográficas en el frontend | Actualizar a 4.2.0 |
| 5 | sanitize-html | 1.4.2 | GHSA-cgfm-xwp7-2cvr | Alta | 7.5 | 1.6% (76°) | No | Sí, sanitize-html se usa para limpiar la entrada de las reseñas de productos | Actualizar a 2.7.1 |
| 6 | marsdb | 0.6.11 | GHSA-5mrr-rgp6-x4gr | Crítica | 9.8 | N/A | No | Sí, MarsDB es la base de datos en memoria de las reseñas, la inyección ocurre en el operador $where de DocumentMatcher | Sin corrección disponible |
| 7 | express-jwt | 0.1.3 | GHSA-6g6m-m6h5-w9gf | Alta | 7.5 | 1.1% (64°) | No | Sí, express-jwt se usa para validar los tokens JWT en las rutas protegidas | Actualizar a 6.0.0 |
| 8 | decompress | 4.2.1 | GHSA-hrh2-vp3x-79xf | Crítica | 9.8 | 1.0% (60°) | No | No, Juice Shop no descomprime archivos subidos por los usuarios | Sin corrección disponible |

Ninguno de los 65 hallazgos aparece en el catálogo CISA KEV (Known Exploited Vulnerabilities) a la fecha de este análisis. Los valores de EPSS y el percentil fueron obtenidos directamente del escaneo con Grype. Los hallazgos se ordenaron por EPSS de mayor a menor, ya que un EPSS alto indica mayor probabilidad de explotación real.

## Caso VEX (Vulnerability Exploitability eXchange)

La guía pide documentar al menos un caso con VEX. Se eligió la vulnerabilidad GHSA-hrh2-vp3x-79xf de la librería `decompress`.

| Campo | Valor |
|---|---|
| Librería | decompress 4.2.1 |
| Vulnerabilidad | GHSA-hrh2-vp3x-79xf |
| Severidad | Crítica (CVSS 9.8) |
| Descripción | Permite escribir archivos fuera del directorio esperado al descomprimir un archivo malicioso (path traversal) |
| Estado VEX | **No afectado** |
| Justificación | Juice Shop no utiliza la función de descompresión de archivos en ningún flujo accesible por los usuarios. La librería decompress es una dependencia transitiva (viene incluida dentro de otra librería) y la función vulnerable no se invoca en ningún punto del código de la aplicación. Por lo tanto, aunque la vulnerabilidad existe en la librería instalada, no es alcanzable ni explotable en este proyecto. |
| Acción | Se documenta como "not_affected" y no se prioriza su corrección. No existe una versión corregida disponible. |
