# G3 · Propuesta técnica · README de entrega (Producto 1)

## 1. Identificación

| Campo | Valor |
|---|---|
| Producto | P1 — Especificaciones técnicas |
| Usuario de GitHub del autor | `@SantiagoJavelaOspino` |
| Ficha | 3413974 |
| Variante del escenario asignada (A, B, C o D) | **Variante B** *(120 usuarios totales, 30 concurrentes pico, 2 sedes, 99,5 % disponibilidad mensual, tope Año 1 `$70.000.000 COP`; seleccionada como supuesto del ejercicio al no asignarse letra específica)* |
| Caso de estudio (nombre del proyecto de mi fork) | Gestión Neiva — Sistema POS SaaS Multi-Tenant e Inventario Inteligente |
| Fecha de la última actualización | `2026-12-04` |
| Plazo de entrega | A más tardar el sábado 5 de diciembre de 2026 a las 6:00 a. m. |

## 2. Qué reutilicé de mi trabajo del año

| Artefacto de este producto | Archivo de origen en mi fork (ruta) | Cómo lo reutilicé |
|---|---|---|
| Contexto, RF y RNF para fichas técnicas y capacidad | `03-execute/proyecto-formativo-inventario/01-srs-gestion-neiva.md` | Tomé los 10 RF, 5 RNF y 7 reglas de negocio para derivar los 7 atributos medibles de cada ficha técnica y los parámetros de capacidad. |
| Principios de arquitectura y despliegue base | `02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P1-santiago-javela/05-vista-despliegue.md` | Usé los nodos cliente, servidor, caché y base de datos como base para estructurar las fichas `FT-SW-01`, `FT-SW-02`, `FT-HW-01` y `FT-HW-02`. |
| Dependencias reales del proyecto formativo | Repositorio del equipo `GESTION_INVENTARIO_INTELIGENTE` (`requirements.txt` y `frontend/package.json`) | Extraje 8 dependencias reales (`fastapi`, `sqlalchemy`, `psycopg2-binary`, `pydantic`, `openpyxl`, `react`, `@zxing/library`, `lucide-react`) para auditar sus licencias. |

## 3. Qué ajusté o construí desde cero

| Artefacto | Qué cambié o construí | Por qué (necesidad del caso o criterio de la rúbrica) |
|---|---|---|
| A1. Formato de ficha técnica | Construí desde cero una plantilla propia de 15 campos basada en ISO/IEC 25010:2023 e IEEE 830. | Cumplir C1 (≥ 12 campos con valor, unidad, verificación y neutralidad tecnológica). |
| A2. Fichas técnicas diligenciadas | Construí 4 fichas completas (`FT-SW-01`, `FT-SW-02`, `FT-HW-01`, `FT-HW-02`) con 7 características medibles c/u, sin exigir marcas, ajustadas a la Variante B (120/30 usuarios, 2 sedes). | Cumplir C2 (2 SW + 2 HW/Infra con ≥ 6 atributos medibles verificables). |
| A3. Referente técnico normativo | Construí tabla de 5 referentes (Ley 1581/2012 + Decreto 1074/2015, Ley 23/1982, Decisión Andina 351/1993, ISO/IEC 25010:2023 y Ley 1273/2009) verificados en fuentes oficiales el `2026-12-03`, separando las reglas internas del proyecto. | Cumplir C3 sin confundir normativa interna con legislación vigente. |
| A4. Dimensionamiento de licencias | Construí tabla de 8 componentes con fórmulas desde Variante B, inventario de 8 dependencias reales con alerta LGPL-3.0 y decisión de licencia comercial SaaS propia. | Cumplir C4 (≥ 6 componentes, ≥ 5 dependencias, decisión propia justificada). |
| A5 y A6. Condiciones técnicas y económicas | Calculé 7 parámetros de capacidad con fórmulas y creé libro Excel `.xlsx` con fórmulas vivas a 12 y 36 meses (10 ítems de esfuerzo, directos/indirectos, rango ±15 %). | Cumplir C5 y C6 con trazabilidad exacta hacia el presupuesto de G3-P2. |

## 4. Enlaces a los entregables

### Solo Producto 1

- [x] A1. Formato de ficha técnica: [01-formato-ficha-tecnica.md](./01-formato-ficha-tecnica.md)
- [x] A2. Fichas técnicas diligenciadas (4 fichas): [02-fichas-tecnicas-diligenciadas.md](./02-fichas-tecnicas-diligenciadas.md)
- [x] A3. Referente técnico (5 referentes verificados): [03-referente-tecnico-normativo.md](./03-referente-tecnico-normativo.md)
- [x] A4. Dimensionamiento de licencias e inventario de dependencias: [04-dimensionamiento-licencias.md](./04-dimensionamiento-licencias.md)
- [x] A5. Estimación de condiciones técnicas (7 parámetros): [05-condiciones-tecnicas.md](./05-condiciones-tecnicas.md)
- [x] A6. Estimación preliminar de condiciones económicas (hoja de cálculo con fórmulas): [06-estimacion-economica-preliminar.xlsx](./06-estimacion-economica-preliminar.xlsx) · [Resumen MD](./06-estimacion-economica-preliminar.md)

## 5. Autoevaluación de mínimos (marca solo lo que verificaste)

| Mínimo | Mi conteo |
|---|---|
| [P1] Fichas diligenciadas / características medibles por ficha | `4` fichas / `7` características medibles c/u |
| [P1] Referentes técnicos (4 o más) / incluyen Ley 1581 de 2012, Ley 23 de 1982, Decisión Andina 351 y un estándar | `5` referentes / **sí** |
| [P1] Componentes de licencias / dependencias inventariadas | `8` componentes / `8` dependencias |
| Mis hojas de cálculo usan fórmulas | **sí** (`06-estimacion-economica-preliminar.xlsx`) |

## 6. Historial de trabajo

| Fecha | Qué hice ese día | Commits |
|---|---|---|
| `2026-12-03` | Formato de ficha A1, 4 fichas técnicas A2 y referentes legales verificados A3 | 2 commits en `G3-P1-santiago-javela/` |
| `2026-12-04` | Dimensionamiento de licencias A4, condiciones técnicas A5, hoja `.xlsx` con fórmulas A6 y cierre `README.md` | 2 commits en `G3-P1-santiago-javela/` (total: 4 commits en 2 días) |

## 7. Fuentes consultadas

| Fuente (nombre y enlace) | Fecha de consulta | Para qué la usé |
|---|---|---|
| SUIN-Juriscol — Ley 1581 de 2012 (https://www.suin-juriscol.gov.co/viewDocument.asp?ruta=Leyes/1684507) y SIC (https://www.sic.gov.co/proteccion-de-datos-personales) | `2026-12-03` | Verificar vigencia y obligaciones de protección de datos personales (A3). |
| Secretaría del Senado — Ley 23 de 1982 (http://www.secretariasenado.gov.co/senado/basedoc/ley_0023_1982.html) y Ley 1273 de 2009 (http://www.secretariasenado.gov.co/senado/basedoc/ley_1273_2009.html) | `2026-12-03` | Verificar derechos de autor y delitos informáticos en Colombia (A3). |
| Comunidad Andina — Decisión 351 de 1993 (https://www.comunidadandina.org/DocOficialesFiles/Gacetas/Gace145.pdf) | `2026-12-03` | Verificar protección supranacional del soporte lógico (A3 y A4). |
| ISO/IEC 25010:2023 (https://www.iso.org/standard/78176.html) | `2026-12-03` | Estándar de calidad de producto software para fichas A1–A2 y referente A3. |
| DigitalOcean Pricing (https://www.digitalocean.com/pricing) | `2026-12-03` | Referencia de costos mensuales de nube para A6. |

## 8. Uso de herramientas de IA (declaración)

| Herramienta | Para qué la usé | Qué parte del producto | Cómo verifiqué el resultado |
|---|---|---|---|
| Antigravity (Gemini) | Apoyo en estructuración de tablas A1–A5, verificación contra `Rubricas_G3.md` y generación del libro `.xlsx` con fórmulas vivas. | `01-*` a `06-*` y `README.md` | Comprobé que ninguna ficha exigiera marcas, verifiqué los 8 paquetes en `requirements.txt` y `package.json`, validé vigencia de las 5 normas y comprobé manualmente las fórmulas de 12 y 36 meses frente al tope de `$70.000.000`. |

## 9. Declaración de autoría

Declaro que este producto es de mi autoría, que lo elaboré reutilizando y ajustando el trabajo que realicé durante el año en mi fork, que las fuentes están citadas, que los usos de IA están declarados arriba y que puedo explicar cada decisión y cada cálculo en la verificación oral del sábado 5 de diciembre de 2026. Si trabajé con compañeros de equipo, lo indico aquí: el proyecto formativo base (`GESTION_INVENTARIO_INTELIGENTE`) es compartido con el equipo (`@Tomasberserk`, `@Doritotes444`), pero todas las fichas, referentes, cálculos y archivos de esta carpeta son trabajo individual.

Declaro además que no incluí datos personales reales ni documentos reales de terceros en este repositorio público.

Usuario de GitHub: `@SantiagoJavelaOspino` · Fecha: `2026-12-04`
