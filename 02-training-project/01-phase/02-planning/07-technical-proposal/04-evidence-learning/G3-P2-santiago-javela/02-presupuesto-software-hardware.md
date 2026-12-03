# B2 · Presupuesto de Software y Hardware (Resumen y Trazabilidad)

- **Hoja de cálculo oficial con fórmulas vivas (obligatoria):** [`02-presupuesto-software-hardware.xlsx`](./02-presupuesto-software-hardware.xlsx)
  - Pestaña 1 (`Presupuesto_v1.0`): Presupuesto base de la Propuesta v1.0 (6 categorías, SW/HW separados, directos/indirectos, únicos/recurrentes, trazabilidad a nodos de arquitectura, contingencia ligada a riesgos, margen 15 % sobre precio, IVA 19 % y flujo 36 meses).
  - Pestaña 2 (`Matriz_Riesgos`): 6 riesgos con `=Probabilidad * Impacto` y suma de los 4 riesgos cubiertos con reserva (`$3.000.000`).
  - Pestaña 3 (`Comparativo_Proveedores`): TCO 36 meses y matrices ponderadas (100 %) de B1.
  - Pestaña 4 (`Presupuesto_v1.1`): Presupuesto ajustado tras el Acta de Validación (`05-acta-validacion.md`) reflejando los 3 ajustes cuantificados (`$67.620.000 COP` con IVA Año 1 ≤ tope `$70.000.000`).

---

## Resumen comparativo v1.0 vs. v1.1 (Año 1 y 36 meses · COP)

| Concepto | Clasificación | Nodo / Componente ligado | Año 1 (v1.0) | Año 1 (v1.1) | 36 meses (v1.1) |
|---|---|---|---:|---:|---:|
| **1. Talento humano (SW desarrollo M1–M9)** | Directo · Único | `NodoServidorAplicacion`, `NodoClientePWA` | $28.080.000 | $28.600.000 *(+$520k reporte)* | $28.600.000 |
| **1b. Talento humano (gestión/doc. M10)** | Indirecto · Único | Transversal (proyecto) | $1.820.000 | $1.820.000 | $1.820.000 |
| **2. Licencias y servicios SaaS (SW)** | Directo · Recurrente | `CompAlertasReportes`, DNS/TLS | $1.500.000 | $1.500.000 | $4.500.000 |
| **3. Hardware POS — 2 kits × 2 sedes (HW)** | Directo · Único | `NodoClientePWA` (2 sedes) | $3.500.000 | $3.500.000 | $3.500.000 |
| **4. Nube y operación (Infra/BD/Caché)** | Directo · Único + Rec. | `NodoServidorAplicacion`, `NodoCacheRedis`, `NodoBaseDatosPostgreSQL` | $4.000.000 | $4.480.000 *(+$480k RPO 6h)* | $12.640.000 |
| **5. Capacitación (único) y soporte (recurrente)** | Indirecto · Único + Rec. | Transversal (2 sedes + ANS) | $4.200.000 | $5.400.000 *(+$1.2M ANS 2h)* | $13.800.000 |
| **SUBTOTAL COSTOS (sin contingencia)** | — | — | **$43.100.000** | **$45.300.000** | **$64.860.000** |
| **6. Contingencia (suma VE riesgos R1–R4)** | Indirecto · Reserva | Riesgos cubiertos (`6,96 %` / `6,62 %`) | $3.000.000 | $3.000.000 | $3.000.000 |
| **COSTO TOTAL (Subtotal + Contingencia)** | — | — | **$46.100.000** | **$48.300.000** | **$67.860.000** |
| **Margen comercial (15 % sobre precio de venta)** | Utilidad (`Costo/(1-0,15) - Costo`) | — | $8.135.294 | $8.523.529 | $11.975.294 |
| **PRECIO DE VENTA SIN IVA (`Costo / 0,85`)** | — | — | **$54.235.294** | **$56.823.529** | **$79.835.294** |
| **IVA (19 % sobre Precio de Venta sin IVA)** | Impuesto | — | $10.304.706 | $10.796.471 | $15.168.706 |
| **PRECIO TOTAL CON IVA** | — | — | **$64.540.000** | **$67.620.000** | **$95.004.000** |
| **Tope Variante B Año 1 (`$70.000.000`)** | Cumplimiento | — | **CUMPLE (`-$5.460.000`)** | **CUMPLE (`-$2.380.000`)** | — |

> **Fórmula de margen declarada (Anexo D):** Se aplica **margen sobre el precio de venta** (`Precio = Costo / (1 - 0,15)`), equivalente a un recargo del `17,65 %` sobre el costo. Todos los valores en dólares de nube fueron convertidos a la TRM de referencia de `$4.000 COP/USD`.
