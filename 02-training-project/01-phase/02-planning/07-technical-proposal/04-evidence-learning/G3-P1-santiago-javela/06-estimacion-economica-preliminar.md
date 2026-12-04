# A6 · Estimación Preliminar de Condiciones Económicas (12 y 36 Meses)

- **Archivo con fórmulas vivas (obligatorio):** [`06-estimacion-economica-preliminar.xlsx`](./06-estimacion-economica-preliminar.xlsx)
- **Autor:** `@SantiagoJavelaOspino` · Ficha 3413974
- **Variante B:** Tope de presupuesto Año 1 = `$70.000.000 COP` · TRM de referencia = `$4.000 COP/USD` · IVA = `19 %` al final.
- **Método de estimación de esfuerzo declarado:** **Horas por módulo (Bottom-Up)** sobre los 10 bloques funcionales y de ingeniería de Gestión Neiva, a una tarifa promedio de `$65.000 COP/hora` (rango de error preliminar de fase de planeación: **±15 %**).

---

## 1. Desglose de esfuerzo de talento humano (10 ítems ≥ 8)

| # | Módulo / Ítem de esfuerzo | Tipo | Periodicidad | Horas | Tarifa (COP/h) | Costo (COP) |
|---|---|---|---|---:|---:|---:|
| 1 | M1. Levantamiento, SRS y arquitectura multi-tenant | Directo | Único | 40 | $65.000 | $2.600.000 |
| 2 | M2. Autenticación JWT, RBAC y gestión de tiendas (`RF-01`, `RF-02`) | Directo | Único | 48 | $65.000 | $3.120.000 |
| 3 | M3. Categorías recursivas, proveedores y catálogo (`RF-03`, `RF-04`) | Directo | Único | 48 | $65.000 | $3.120.000 |
| 4 | M4. Terminal POS PWA + escáner código de barras (`RF-05`, `RF-06`) | Directo | Único | 72 | $65.000 | $4.680.000 |
| 5 | M5. Motor de ventas atómicas, snapshot y bloqueo `FOR UPDATE` (`RF-06`, `RF-07`) | Directo | Único | 56 | $65.000 | $3.640.000 |
| 6 | M6. Reabastecimiento, lotes perecederos y alertas (`RF-08`, `RF-09`) | Directo | Único | 52 | $65.000 | $3.380.000 |
| 7 | M7. Panel financiero y exportación Excel (`RF-10`) | Directo | Único | 40 | $65.000 | $2.600.000 |
| 8 | M8. Pruebas unitarias, concurrencia, OWASP y QA | Directo | Único | 44 | $65.000 | $2.860.000 |
| 9 | M9. Despliegue cloud, CI/CD, TLS y respaldos | Directo | Único | 32 | $65.000 | $2.080.000 |
| 10 | M10. Documentación técnica, manuales y gestión del proyecto | Indirecto | Único | 28 | $65.000 | $1.820.000 |
| | **TOTAL TALENTO HUMANO** | | | **460** | | **$29.900.000** |

---

## 2. Consolidado preliminar a 12 meses (Año 1) y 36 meses (3 años)

| Categoría | Clasificación | Periodicidad | Año 1 (12 meses) | Total 36 meses |
|---|---|---|---:|---:|
| Talento humano (M1–M9 desarrollo) | Directo | Único | $28.080.000 | $28.080.000 |
| Talento humano (M10 gestión y documentación) | Indirecto | Único | $1.820.000 | $1.820.000 |
| Licencias y servicios SaaS (dominio, notif., monitoreo) | Directo | Recurrente | $1.500.000 | $4.500.000 |
| Hardware POS (2 kits × 2 sedes) | Directo | Único | $3.500.000 | $3.500.000 |
| Nube y operación (configuración única + VPS/BD mensual) | Directo | Único + Recurrente | $4.000.000 | $11.200.000 |
| Capacitación inicial (2 sedes) | Indirecto | Único | $1.200.000 | $1.200.000 |
| Soporte y mantenimiento mensual (`$250.000/mes`) | Indirecto | Recurrente | $3.000.000 | $9.000.000 |
| **SUBTOTAL COSTOS (sin contingencia ni IVA)** | | | **$43.100.000** | **$59.300.000** |
| Reserva de contingencia preliminar (6,96 %; 4 riesgos cubiertos) | Indirecto | Único | $3.000.000 | $3.000.000 |
| **COSTO TOTAL CON CONTINGENCIA** | | | **$46.100.000** | **$62.300.000** |
| **IVA (19 %) sobre Costo Total con Contingencia** | Impuesto | — | **$8.759.000** | **$11.837.000** |
| **TOTAL PRELIMINAR CON IVA (costo cliente sin margen)** | | | **$54.859.000** | **$74.137.000** |

> **Verificación frente al tope de Variante B (`$70.000.000` Año 1):** Incluso agregando el margen comercial del 15 % sobre precio en el presupuesto final de G3-P2 (`$64.540.000` con IVA), el proyecto **respeta el tope de `$70.000.000 COP`** con un margen de seguridad de `$5.460.000 COP`.

---

## 3. Rango de error, supuestos y exclusiones

- **Rango de error estimado:** **±15 %** sobre el subtotal de desarrollo (etapa de especificación previa a negociación): rango esperado del costo total Año 1 sin IVA entre `$39.185.000` y `$53.015.000 COP`.
- **Supuestos:** TRM estable alrededor de `$4.000 COP/USD`; las 2 sedes ya cuentan con energía eléctrica e internet móvil/Wi-Fi; el cliente designa 1 representante para pruebas de aceptación.
- **Exclusiones:** Facturación electrónica directa con la DIAN, integración bancaria con datáfonos, adecuaciones eléctricas o de cableado estructurado en locales y desarrollo de aplicaciones móviles nativas iOS/Android.
