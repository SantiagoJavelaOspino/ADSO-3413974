# B1 · Análisis Comparativo de Proveedores (2 Categorías × 3 Alternativas Reales)

- **Caso de estudio:** Gestión Neiva — Sistema POS SaaS Multi-Tenant e Inventario Inteligente (Variante B: 120 usuarios, 30 concurrentes, 2 sedes).
- **Autor:** `@SantiagoJavelaOspino` · Ficha 3413974
- **TRM de referencia:** `$4.000 COP/USD` · **Fecha de consulta de todas las fuentes:** `2026-12-03`
- **Hojas con fórmulas de TCO y matriz ponderada:** Pestaña `Comparativo_Proveedores` en [`02-presupuesto-software-hardware.xlsx`](./02-presupuesto-software-hardware.xlsx).

---

## Categoría 1 · Infraestructura Cloud (VPS 4 vCPU / 8 GB RAM / 160 GB NVMe + BD Relacional + Respaldos)

**Fichas normalizadas de referencia (G3-P1):** `FT-SW-02` (BD ACID administrada) y `FT-HW-01` (VPS 4 vCPU, 8 GB RAM, ≥ 160 GB NVMe, ≥ 100 Mbps, latencia ≤ 90 ms desde Colombia).

### 1.1 Alternativas reales consultadas (3 alternativas)

| Alternativa | Especificación equivalente cotizada | Costo mensual (USD / COP) | Config. inicial (COP) | TCO 36 meses (COP) | Fuente pública y fecha de consulta |
|---|---|---|---|---:|---|
| **A1. DigitalOcean** *(Recomendada)* | Droplet Basic 4 vCPU / 8 GB / 160 GB NVMe (`$48`) + Managed PostgreSQL Basic (`$15`) + Backups/Spaces (`$12`) | `$75 USD` / **`$300.000`** | `$400.000` | **`$11.200.000`** | [DigitalOcean Pricing](https://www.digitalocean.com/pricing) · `2026-12-03` |
| **A2. AWS (Lightsail + RDS)** *(Mejor descartada)* | Instancia 4 vCPU / 8 GB (`$44`) + RDS PostgreSQL db.t4g.small (`$55`) + S3 Backups (`$16`) | `$115 USD` / **`$460.000`** | `$800.000` | **`$17.360.000`** | [AWS Pricing](https://aws.amazon.com/lightsail/pricing/) · `2026-12-03` |
| **A3. Hetzner Cloud** *(Descartada)* | CPX31 4 vCPU / 8 GB / 160 GB NVMe (`$17`) + BD autogestionada/volumen + Snapshots (`$18`) | `$35 USD` / **`$140.000`** | `$600.000` | **`$5.640.000`** | [Hetzner Cloud Pricing](https://www.hetzner.com/cloud/) · `2026-12-03` |

### 1.2 Matriz ponderada (5 criterios que suman 100 %, escala 1 a 5)

| Criterio | Peso | DigitalOcean (Punt. / Pond.) | AWS (Punt. / Pond.) | Hetzner (Punt. / Pond.) | Justificación del puntaje |
|---|---:|---:|---:|---:|---|
| 1. TCO a 36 meses | **30 %** | 4 / 1,20 | 2 / 0,60 | 5 / 1,50 | Hetzner es la más económica; DigitalOcean ofrece excelente balance; AWS supera por 55 % a DigitalOcean. |
| 2. Cumplimiento de fichas (`FT-HW-01`, `FT-SW-02`) | **25 %** | 5 / 1,25 | 5 / 1,25 | 3 / 0,75 | DigitalOcean y AWS ofrecen BD relacional administrada nativa; Hetzner exige autogestión de BD y respaldos. |
| 3. Latencia desde Colombia y disponibilidad (SLA) | **20 %** | 4 / 0,80 | 5 / 1,00 | 2 / 0,40 | US-East (DO/AWS) entrega ~65–80 ms desde Neiva; servidores europeos de Hetzner superan 140 ms. |
| 4. Facilidad de operación para equipo de 3 personas | **15 %** | 5 / 0,75 | 3 / 0,45 | 3 / 0,45 | DigitalOcean reduce curva operativa (IAM/VPC simples) frente a AWS. |
| 5. Soporte y respaldo automático | **10 %** | 4 / 0,40 | 5 / 0,50 | 3 / 0,30 | DO y AWS integran snapshots automáticos gestionados y restauración con un clic. |
| **TOTAL PONDERADO** | **100 %** | **4,40** | **3,80** | **3,40** | **Ganadora: DigitalOcean (4,40 / 5,00)** |

- **Recomendación y razón de los descartes:** Se recomienda **DigitalOcean** (TCO 36 meses `$11.200.000`) por cumplir el 100 % de `FT-HW-01` y `FT-SW-02` con base de datos administrada, baja latencia (~75 ms desde Neiva) y ahorro de **`$6.160.000`** frente a la mejor descartada (**AWS**, TCO `$17.360.000`, descartada por costo y mayor complejidad operativa). **Hetzner** se descarta pese a su bajo precio porque no provee BD administrada y su latencia desde Colombia afecta `FT-HW-01` (`≤ 90 ms`).

---

## Categoría 2 · Hardware POS por Sede (2 Kits completos: Terminal ≥ 10" + Lector 2D + Impresora Térmica 80 mm)

**Ficha normalizada de referencia (G3-P1):** `FT-HW-02` (`2` kits completos para las `2` sedes de la Variante B, garantía ≥ 12 meses en Colombia, sin marcas obligatorias).

### 2.1 Alternativas reales consultadas (3 alternativas)

| Alternativa | Composición equivalente (× 2 sedes) | Compra única (COP) | Mant./garantía 36 m (COP) | TCO 36 meses (COP) | Fuente pública y fecha de consulta |
|---|---|---|---|---:|---|
| **B1. Distribuidor POS Colombia (Kit modular compatible)** *(Recomendada)* | 2 terminales táctiles 10" 4GB/64GB (`$2.200.000`) + 2 lectores 2D HID (`$560.000`) + 2 impresoras térmicas 80 mm ESC/POS (`$740.000`) | **`$3.500.000`** | `$900.000` (`$300.000/año`) | **`$4.400.000`** | [Mercado Libre Colombia — Kits POS](https://listado.mercadolibre.com.co/kit-pos) · `2026-12-03` |
| **B2. Cadena Retail Nacional (Alkosto / Ktronix)** *(Mejor descartada)* | 2 tabletas 10" (`$2.600.000`) + 2 lectores 2D (`$740.000`) + 2 impresoras térmicas 80 mm (`$960.000`) | **`$4.300.000`** | `$1.050.000` (`$350.000/año`) | **`$5.350.000`** | [Alkosto Tecnología Colombia](https://www.alkosto.com/) · `2026-12-03` |
| **B3. Integrador POS Todo-en-Uno (Tiendas POS especializadas)** *(Descartada)* | 2 terminales POS integrados todo-en-uno con impresora embebida | **`$5.200.000`** | `$1.200.000` (`$400.000/año`) | **`$6.400.000`** | [SAT PCS / Distribuidores POS Colombia](https://www.satpcs.com.co/) · `2026-12-03` |

### 2.2 Matriz ponderada (5 criterios que suman 100 %, escala 1 a 5)

| Criterio | Peso | Prov. B1 Modular (Punt. / Pond.) | Prov. B2 Retail (Punt. / Pond.) | Prov. B3 Todo-en-Uno (Punt. / Pond.) | Justificación del puntaje |
|---|---:|---:|---:|---:|---|
| 1. TCO a 36 meses | **30 %** | 5 / 1,50 | 4 / 1,20 | 2 / 0,60 | B1 logra el menor costo de adquisición y mantenimiento modular. |
| 2. Cumplimiento ficha `FT-HW-02` (ESC/POS, HID, batería ≥ 6 h) | **25 %** | 5 / 1,25 | 4 / 1,00 | 4 / 1,00 | B1 permite elegir cada periférico cumpliendo exactamente los 7 atributos medibles. |
| 3. Facilidad de reemplazo individual por falla | **20 %** | 5 / 1,00 | 5 / 1,00 | 2 / 0,40 | En equipos todo-en-uno (B3), si falla la impresora se inmoviliza todo el terminal. |
| 4. Garantía y respaldo local en Colombia | **15 %** | 4 / 0,60 | 5 / 0,75 | 4 / 0,60 | B2 tiene respaldo directo en tienda física nacional; B1 ofrece garantía de 12 meses con envío ≤ 5 días. |
| 5. Disponibilidad de entrega en Neiva | **10 %** | 4 / 0,40 | 5 / 0,50 | 3 / 0,30 | B1 y B2 despachan en 2–4 días hábiles a Neiva. |
| **TOTAL PONDERADO** | **100 %** | **4,75** | **4,45** | **2,90** | **Ganadora: Prov. B1 Kit Modular (4,75 / 5,00)** |

- **Recomendación y razón de los descartes:** Se recomienda **B1 (Kit modular compatible)** con compra única de **`$3.500.000`** y TCO 36 meses de **`$4.400.000`**, ahorrando **`$950.000`** respecto a la mejor descartada (**B2 Retail**, TCO `$5.350.000`). **B3 (Todo-en-Uno)** se descarta por mayor costo (`$6.400.000`) y alto riesgo operativo ante fallas de un componente integrado.
