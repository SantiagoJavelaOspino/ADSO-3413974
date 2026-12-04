# B7 · Propuesta Técnica Ajustada — Versión 1.1 (Con Control de Cambios)

**Proyecto:** Gestión Neiva — Sistema POS SaaS Multi-Tenant e Inventario Inteligente (Variante B)  
**Versión:** `1.1` *(sustituye a `03-propuesta-tecnica-v1.0.md`)* · **Fecha:** `2026-12-04`  
**Proponente (Autor):** `@SantiagoJavelaOspino` · Ficha 3413974  
**Soporte de cambios:** Acta de Validación [`05-acta-validacion.md`](./05-acta-validacion.md) (`2026-12-03`) · Presupuesto v1.1 [`02-presupuesto-software-hardware.xlsx`](./02-presupuesto-software-hardware.xlsx) · ANS v1.1 [`06-contrato-tdr-ans.md`](./06-contrato-tdr-ans.md)

---

## Control de cambios (v1.0 → v1.1)

| Versión | Fecha | Origen del cambio | Sección afectada | Descripción del cambio (Antes → Después) | Impacto en costo (Año 1 con IVA) | Impacto en plazo |
|---|---|---|---|---|---:|---|
| `1.0` | `2026-12-03` | Emisión inicial | Todas (1–12) | Versión base presentada a la contraparte (`$64.540.000 COP` IVA incluido). | — | 52 días hábiles |
| **`1.1`** | **`2026-12-04`** | `SUG-01` (Aceptada) | Secciones 1, 5, 8, 10 y ANS | **RPO** ajustado de `≤ 24 horas` a **`≤ 6 horas`** mediante respaldos incrementales cada 6 h en DigitalOcean (`+$480.000/año` costo base). | `+$672.000` | `+0 días` |
| **`1.1`** | **`2026-12-04`** | `SUG-02` (Aceptada) | Secciones 1, 8, 10 y ANS | **Soporte Severidad 1** ajustado de `≤ 4 horas` a **`≤ 2 horas`** en horario comercial (`+$1.200.000/año` costo base). | `+$1.680.000` | `+0 días` |
| **`1.1`** | **`2026-12-04`** | `SUG-03` (Negociada) | Secciones 3.1, 6 y 8 | Se agrega al Panel Financiero (`RF-10`) el **reporte descargable de productos sin rotación en 30 días** (`+8 h = +$520.000` único, absorbido en holgura de T08). | `+$728.000` | `+0 días` |
| **`1.1`** | **`2026-12-04`** | `SUG-04` (Rechazada) | Sección 3.2 (Exclusiones) | Se ratifica la exclusión de facturación electrónica DIAN y datáfono bancario en Fase 1 (se documenta como hoja de ruta de Fase 2). | `$0` *(evita +$18,5M)* | `+0 días` |

---

## Secciones actualizadas en la Propuesta v1.1

*(Las secciones 2, 4, 7, 9, 11 y 12 conservan el texto vigente de [`03-propuesta-tecnica-v1.0.md`](./03-propuesta-tecnica-v1.0.md); a continuación se consolidan las secciones modificadas para dejar la oferta definitiva lista para firma contractual).*

### Sección 1 (Actualizada) · Resumen ejecutivo v1.1
La propuesta ajustada **v1.1** entrega la plataforma **Gestión Neiva** para las **2 sedes piloto** (`120` usuarios totales, `30` concurrentes) en los mismos **52 días hábiles**, incorporando tres mejoras acordadas con la contraparte: respaldos cada **6 horas (RPO ≤ 6 h)**, soporte crítico en **≤ 2 horas** y reporte de **productos sin rotación (30 días)**. La inversión definitiva Año 1 es de **`$67.620.000 COP` (IVA del 19 % incluido)**, manteniéndose **`$2.380.000 COP` por debajo del tope de `$70.000.000 COP`** de la Variante B.

### Sección 3.1 y 3.2 (Actualizadas) · Alcance definitivo v1.1
- **Adición aprobada en `RF-10`:** Vista y exportación `.xlsx` de productos activos sin ventas registradas en los últimos 30 días calendario por tienda.
- **Exclusión ratificada (`SUG-04`):** Facturación electrónica directa DIAN y datáfono bancario quedan expresamente diferidos para **Fase 2** tras la estabilización del piloto.

### Sección 6 (Actualizada) · Impacto en cronograma
- Las 8 horas adicionales del reporte de baja rotación se ejecutan en paralelo dentro de la holgura de `T08` (10 días libres), por lo que la **ruta crítica permanece en 52 días hábiles** sin alterar la fecha de salida a producción.

### Sección 8 (Actualizada) · Presupuesto definitivo v1.1 (Pestaña `Presupuesto_v1.1`)
- **Subtotal costos Año 1 (5 categorías):** `$45.300.000 COP` (Software/Servicios: `$41.800.000` · Hardware POS: `$3.500.000`).
- **Reserva de contingencia (suma VE riesgos R1–R4):** `$3.000.000 COP` (`6,62 %` del subtotal, dentro del rango 5 %–15 %).
- **Costo total Año 1:** `$48.300.000 COP`.
- **Margen comercial (15 % sobre precio de venta, `Costo / 0,85`):** `$8.523.529 COP` → **Precio de venta sin IVA:** `$56.823.529 COP`.
- **IVA (19 %):** `$10.796.471 COP` → **PRECIO TOTAL DEFINITIVO AÑO 1 CON IVA (v1.1): `$67.620.000 COP`**.
- **Proyección TCO total 36 meses (con margen e IVA):** `$95.004.000 COP` (desglose anual en `02-presupuesto-software-hardware.xlsx`).

### Sección 10 (Actualizada) · ANS definitivo v1.1
- **Disponibilidad:** ≥ `99,5 %` mensual · **Latencia POS:** ≤ `1,5 s` (p95) · **RPO:** **≤ `6 horas`** · **RTO:** ≤ `30 minutos` · **Soporte Severidad 1:** **≤ `2 horas`** en horario comercial (6:00 a. m. – 10:00 p. m.). Detalle de medición y créditos en [`06-contrato-tdr-ans.md`](./06-contrato-tdr-ans.md).
