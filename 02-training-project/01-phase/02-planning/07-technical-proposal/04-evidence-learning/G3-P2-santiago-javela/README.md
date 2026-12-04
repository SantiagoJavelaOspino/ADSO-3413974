# G3 · Propuesta técnica · README de entrega (Producto 2)

## 1. Identificación

| Campo | Valor |
|---|---|
| Producto | P2 — Propuesta técnica y validación |
| Usuario de GitHub del autor | `@SantiagoJavelaOspino` |
| Ficha | 3413974 |
| Variante del escenario asignada (A, B, C o D) | **Variante B** *(120 usuarios totales, 30 concurrentes pico, 2 sedes, 99,5 % disponibilidad mensual, tope Año 1 `$70.000.000 COP`; seleccionada como supuesto del ejercicio al no asignarse letra específica)* |
| Caso de estudio (nombre del proyecto de mi fork) | Gestión Neiva — Sistema POS SaaS Multi-Tenant e Inventario Inteligente |
| Fecha de la última actualización | `2026-12-04` |
| Plazo de entrega | A más tardar el sábado 5 de diciembre de 2026 a las 6:00 a. m. |

## 2. Qué reutilicé de mi trabajo del año

| Artefacto de este producto | Archivo de origen en mi fork (ruta) | Cómo lo reutilicé |
|---|---|---|
| Diagrama de despliegue base | `02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P1-santiago-javela/05-vista-despliegue.drawio` | Lo redibujé y ajusté en `03-diagrama-despliegue-g3.*` incorporando las 2 sedes físicas con Kits POS, DigitalOcean Managed DB y respaldos v1.1. |
| Especificaciones técnicas y estimación preliminar | `02-training-project/01-phase/02-planning/07-technical-proposal/04-evidence-learning/G3-P1-santiago-javela/` | Mantuve consistencia exacta peso a peso entre fichas técnicas, licencias, estimación preliminar A6 y el presupuesto final B2. |
| Alcance funcional y reglas de negocio | `03-execute/proyecto-formativo-inventario/01-srs-gestion-neiva.md` | Base para las secciones de necesidad, inclusiones/exclusiones y matriz TDR de la propuesta técnica. |

## 3. Qué ajusté o construí desde cero

| Artefacto | Qué cambié o construí | Por qué (necesidad del caso o criterio de la rúbrica) |
|---|---|---|
| B1. Comparativo de proveedores | Construí análisis de 2 categorías (Nube + BD y Hardware POS) × 3 alternativas reales con enlaces del `2026-12-03`, matrices ponderadas al 100 % y TCO a 36 meses. | Cumplir C1 (ahorro de `$6.160.000` en nube y `$950.000` en hardware frente a las mejores descartadas). |
| B2. Presupuesto de SW y HW | Construí libro `.xlsx` de 4 pestañas con fórmulas vivas (`Presupuesto_v1.0`, `Matriz_Riesgos`, `Comparativo_Proveedores`, `Presupuesto_v1.1`), contingencia ligada a riesgos, margen 15 % sobre precio, IVA 19 % y trazabilidad a cada nodo del diagrama. | Cumplir C2 y Anexo D sin errores materiales (`$64.540.000` v1.0 y `$67.620.000` v1.1 ≤ `$70.000.000`). |
| B3. Propuesta técnica v1.0 | Redacté documento completo de 12 secciones con diagrama de despliegue ajustado, matriz de 6 riesgos y EDT de 12 tareas con ruta crítica calculada (`52 días hábiles`). | Cumplir C3 con coherencia total frente a P1 y B2. |
| B4 y B5. Presentación y Acta | Diseñé presentación HTML de 10 diapositivas con propósito/MAAN y 4 objeciones; documenté acta de validación (`2026-12-03`) con contraparte `@Tomasberserk`, 4 sugerencias clasificadas y 3 ajustes cuantificados. | Cumplir C4, C5 y C6 (incluyendo 1 rechazo argumentado técnicamente: DIAN a Fase 2). |
| B6 y B7. Contrato/TDR/ANS y v1.1 | Construí lista de 12 elementos de contrato, matriz de 8 TDR, ANS con 4 métricas actualizadas a v1.1 (RPO ≤ 6 h, soporte ≤ 2 h) y propuesta v1.1 con control de cambios. | Cumplir C6 y C7 propagando todos los ajustes a propuesta, presupuesto y ANS. |

## 4. Enlaces a los entregables

### Solo Producto 2

- [x] B1. Análisis comparativo de proveedores (2 categorías, 3 alternativas cada una): [01-analisis-comparativo-proveedores.md](./01-analisis-comparativo-proveedores.md)
- [x] B2. Presupuesto de software y hardware (hoja de cálculo con fórmulas, columna de trazabilidad y margen): [02-presupuesto-software-hardware.xlsx](./02-presupuesto-software-hardware.xlsx) · [Resumen MD](./02-presupuesto-software-hardware.md)
- [x] B3. Propuesta técnica (12 secciones, diagrama de despliegue ajustado) versión 1.0: [03-propuesta-tecnica-v1.0.md](./03-propuesta-tecnica-v1.0.md) · [Diagrama (.svg)](./03-diagrama-despliegue-g3.svg) / [(.drawio)](./03-diagrama-despliegue-g3.drawio)
- [x] B4. Presentación a la contraparte (10 diapositivas): [04-presentacion-contraparte.html](./04-presentacion-contraparte.html)
- [x] B5. Acta de validación (4 sugerencias clasificadas y 3 ajustes): [05-acta-validacion.md](./05-acta-validacion.md)
- [x] B6. Lista de verificación para contrato (12), matriz TDR (8) y ANS (4 métricas): [06-contrato-tdr-ans.md](./06-contrato-tdr-ans.md)
- [x] B7. Propuesta ajustada versión 1.1 con control de cambios: [07-propuesta-tecnica-v1.1.md](./07-propuesta-tecnica-v1.1.md)

## 5. Autoevaluación de mínimos (marca solo lo que verificaste)

| Mínimo | Mi conteo |
|---|---|
| [P2] Alternativas por categoría / criterios que suman 100 % | `3` alternativas × `2` categorías / **sí** (100 %) |
| [P2] Riesgos en la matriz (6 o más) / tareas de la EDT (10 o más, con duración y predecesoras) | `6` riesgos / `12` tareas con holgura y ruta crítica (`52` días) |
| [P2] Sugerencias clasificadas (4 o más) / ajustes de parámetros (2 o más) | `4` sugerencias (incl. 1 rechazada) / `3` ajustes cuantificados |
| [P2] Fecha del acta de validación (anterior a la entrega) | `2026-12-03` |
| Mis hojas de cálculo usan fórmulas | **sí** (`02-presupuesto-software-hardware.xlsx`, 4 pestañas) |

## 6. Historial de trabajo

| Fecha | Qué hice ese día | Commits |
|---|---|---|
| `2026-12-03` | Comparativo de proveedores B1, libro de presupuesto B2 `.xlsx`, diagrama de despliegue y propuesta técnica v1.0 B3 | 2 commits en `G3-P2-santiago-javela/` |
| `2026-12-04` | Presentación B4, acta de validación B5, contrato/TDR/ANS B6, propuesta v1.1 B7 y cierre `README.md` | 2 commits en `G3-P2-santiago-javela/` (total: 4 commits en 2 días) |

## 7. Fuentes consultadas

| Fuente (nombre y enlace) | Fecha de consulta | Para qué la usé |
|---|---|---|
| DigitalOcean Pricing (https://www.digitalocean.com/pricing) | `2026-12-03` | Alternativa recomendada de nube y BD administrada (B1 y B2). |
| AWS Lightsail Pricing (https://aws.amazon.com/lightsail/pricing/) | `2026-12-03` | Alternativa descartada de nube (B1). |
| Hetzner Cloud Pricing (https://www.hetzner.com/cloud/) | `2026-12-03` | Tercera alternativa de nube comparada (B1). |
| Mercado Libre Colombia (https://listado.mercadolibre.com.co/kit-pos), Alkosto (https://www.alkosto.com/) y SAT PCS (https://www.satpcs.com.co/) | `2026-12-03` | Comparativo real de 3 alternativas de kits de hardware POS en Colombia (B1 y B2). |

## 8. Uso de herramientas de IA (declaración)

| Herramienta | Para qué la usé | Qué parte del producto | Cómo verifiqué el resultado |
|---|---|---|---|
| Antigravity (Gemini) | Apoyo en redacción de propuesta v1.0/v1.1, maquetación de presentación HTML, diagrama de despliegue `.drawio`/`.svg` y generación del libro `.xlsx` con fórmulas vivas. | `01-*` a `07-*` y `README.md` | Verifiqué la aritmética de la ruta crítica (52 días), comprobé que la contingencia equivale exactamente a la suma de R1–R4 (`$3.000.000`), validé la fórmula de margen sobre precio (`Costo/0,85`) e IVA 19 %, y confirmé la propagación exacta de los 3 ajustes en v1.1, B2 y B6. |

## 9. Declaración de autoría

Declaro que este producto es de mi autoría, que lo elaboré reutilizando y ajustando el trabajo que realicé durante el año en mi fork, que las fuentes están citadas, que los usos de IA están declarados arriba y que puedo explicar cada decisión y cada cálculo en la verificación oral del sábado 5 de diciembre de 2026. Si trabajé con compañeros de equipo, lo indico aquí: `@Tomasberserk` participó únicamente como contraparte validadora en la reunión del acta (`05-acta-validacion.md`); la propuesta, el presupuesto y los ajustes son trabajo individual.

Declaro además que no incluí datos personales reales ni documentos reales de terceros en este repositorio público.

Usuario de GitHub: `@SantiagoJavelaOspino` · Fecha: `2026-12-04`
