# B6 · Lista de Verificación para Contrato, Matriz TDR y Acuerdo de Niveles de Servicio (ANS)

- **Proyecto:** Gestión Neiva — Sistema POS SaaS Multi-Tenant e Inventario Inteligente (Variante B)
- **Autor:** `@SantiagoJavelaOspino` · Ficha 3413974 · **Versión:** `v1.1` (refleja ajustes del Acta `05-acta-validacion.md`)

---

## 1. Lista de verificación para el contrato (12 elementos ≥ 10)

| # | Elemento contractual obligatorio | Sección de la propuesta donde se cumple (`07-propuesta-tecnica-v1.1.md`) | Estado |
|---|---|---|---|
| 1 | **Identificación de las partes** (proponente y cliente, sin datos personales reales en repo público) | Encabezado y Sección 7 (Equipo y contraparte) | Cubierto |
| 2 | **Objeto del contrato** (desarrollo, despliegue SaaS, suministro de 2 kits POS y soporte) | Sección 1 (Resumen ejecutivo) y Sección 3.1 | Cubierto |
| 3 | **Alcance, inclusiones y exclusiones** (10 RF, 5 RNF, reporte sin rotación, exclusión DIAN Fase 1) | Sección 3 (Inclusiones, exclusiones y supuestos) | Cubierto |
| 4 | **Valor total y moneda** (`$67.620.000 COP` IVA incluido Año 1, TRM `$4.000`) | Sección 8 y `02-presupuesto-software-hardware.xlsx` (`Presupuesto_v1.1`) | Cubierto |
| 5 | **Forma e hitos de pago** (30 % H1, 30 % H2, 30 % H3/T11, 10 % H4) | Sección 11 (Condiciones comerciales) | Cubierto |
| 6 | **Plazos y cronograma** (52 días hábiles, ruta crítica y 4 hitos) | Sección 6 (EDT de 12 tareas y ruta crítica) | Cubierto |
| 7 | **Entregables verificables** (plataforma PWA, BD, 2 kits POS, manuales, pruebas, actas) | Secciones 3.1, 5 y 6 | Cubierto |
| 8 | **Criterios de aceptación** (pruebas funcionales, carga 30 usuarios, 0 sobreventas, acta firmada) | Sección 5 y `G3-P1/02-fichas-tecnicas-diligenciadas.md` | Cubierto |
| 9 | **Garantías y soporte** (12 meses software y hardware en Colombia; soporte Sev-1 ≤ 2 h) | Sección 10 y Sección 3 de este documento (ANS) | Cubierto |
| 10 | **Propiedad intelectual y titularidad** (Ley 23/1982, Decisión Andina 351; licencia SaaS y datos 100 % del cliente) | Sección 11 y `G3-P1/04-dimensionamiento-licencias.md` | Cubierto |
| 11 | **Confidencialidad y protección de datos personales** (Ley 1581/2012, Decreto 1074/2015, TLS 1.3, hash+sal) | Sección 5, Sección 11 y `G3-P1/03-referente-tecnico-normativo.md` | Cubierto |
| 12 | **ANS, terminación y vigencia de la oferta** (4 métricas con compensación, salida ordenada de datos, 30 días) | Secciones 10, 11, 12 y Tabla 3 de este documento | Cubierto |

---

## 2. Matriz de cumplimiento de Términos de Referencia (TDR — 8 requisitos ≥ 6)

*(TDR simulados en acuerdo con la contraparte para la Variante B: 2 sedes, 120 usuarios, 30 concurrentes, tope $70M).*

| ID TDR | Requisito de los Términos de Referencia | Cumplimiento | Evidencia verificable en la entrega |
|---|---|---|---|
| **TDR-01** | Soportar 120 usuarios totales y 30 concurrentes en 2 sedes aisladas con latencia ≤ 1,5 s. | **Cumple** | `FT-SW-01`, `FT-HW-01` (`G3-P1/02`) y `03-diagrama-despliegue-g3.svg`. |
| **TDR-02** | Cumplir neutralidad tecnológica en fichas técnicas sin exigir marcas comerciales. | **Cumple** | 4 fichas con 7 atributos medibles y sin marcas (`G3-P1/02`). |
| **TDR-03** | Cumplir Ley 1581/2012, Ley 23/1982 y Decisión Andina 351 con vigencia verificada. | **Cumple** | `G3-P1/03-referente-tecnico-normativo.md` (consultado `2026-12-03`). |
| **TDR-04** | Mantener la inversión total del Año 1 (IVA incluido) en o por debajo de `$70.000.000 COP`. | **Cumple** | `Presupuesto_v1.1` en `02-presupuesto-software-hardware.xlsx`: `$67.620.000 COP`. |
| **TDR-05** | Garantizar cero sobreventas bajo cobros simultáneos e inmutabilidad de precios históricos. | **Cumple** | `FT-SW-01` (criterio 3), `FT-SW-02` (`FOR UPDATE`) y diseño `G2-P2`. |
| **TDR-06** | Proveer hardware POS completo para 2 sedes con garantía mínima de 12 meses en Colombia. | **Cumple** | `FT-HW-02` y comparativo B1 (Kit modular `$3.500.000`, garantía 12 meses). |
| **TDR-07** | Garantizar respaldo con RPO ≤ 6 h (ajustado en validación) y RTO ≤ 30 min. | **Cumple** | Ajustado en `05-acta-validacion.md` (`SUG-01`), `Presupuesto_v1.1` y ANS abajo. |
| **TDR-08** | Incluir facturación electrónica directa con la DIAN dentro de Fase 1. | **No cumple** *(excluido justificadamente)* | Rechazado con argumento técnico en `05-acta-validacion.md` (`SUG-04`) por exceder tope de `$70M`; programado para Fase 2. |

---

## 3. Acuerdo de Niveles de Servicio (ANS — 4 métricas medibles ≥ 3 · Actualizado a v1.1)

| # | Métrica ANS | Valor v1.0 | Valor definitivo **v1.1** | Ventana de medición | Fuente objetiva de medición | Compensación por incumplimiento |
|---|---|---|---|---|---|---|
| **1** | **Disponibilidad mensual del servicio** | ≥ 99,5 % | **≥ 99,5 %** *(≤ 3,6 h caída/mes)* | Mensual (24×7, excluye ventanas programadas avisadas con 48 h) | Monitor externo HTTP `/health` cada 60 s (reporte mensual) | Crédito del `5 %` del canon mensual de soporte/nube por cada `0,5 %` por debajo de `99,5 %` (tope `25 %` mensual). |
| **2** | **Tiempo de respuesta POS (latencia)** | ≤ 1,5 s (p95) | **≤ 1,5 s (p95)** en búsqueda y cobro | Mensual en horario comercial (6:00 a. m. – 10:00 p. m.) | Logs APM de percentil 95 sobre endpoints `/api/pos/*` | Plan correctivo obligatorio en ≤ 5 días hábiles; crédito del `5 %` mensual si reincide 2 meses consecutivos. |
| **3** | **RPO / RTO de respaldos de BD** | RPO ≤ 24 h / RTO ≤ 30 min | **RPO ≤ 6 h** *(ajustado `SUG-01`)* / **RTO ≤ 30 min** | Mensual (respaldos cada 6 h + 1 prueba mensual de restauración) | Consola DigitalOcean Managed DB + acta mensual de restauración | Crédito del `10 %` mensual ante incumplimiento de RPO/RTO en incidente real o falta de prueba mensual. |
| **4** | **Tiempo de respuesta Soporte Severidad 1** *(caída de caja)* | ≤ 4 horas | **≤ 2 horas** *(ajustado `SUG-02`)* | Horario comercial (6:00 a. m. – 10:00 p. m., lunes a domingo) | Sistema de tickets con marca de tiempo de apertura y primera atención | Crédito del `5 %` del soporte mensual por cada incidente Severidad 1 atendido fuera de las 2 horas (tope `20 %`). |
