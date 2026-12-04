# A5 · Estimación de Condiciones Técnicas (Capacidad y Servicio)

- **Caso de estudio:** Gestión Neiva — Sistema POS SaaS Multi-Tenant e Inventario Inteligente.
- **Autor:** `@SantiagoJavelaOspino` · Ficha 3413974
- **Variante aplicada:** **Variante B** (`120` usuarios totales · `30` concurrentes pico · `2` sedes · `99,5 %` disponibilidad mensual).
- **Coherencia:** Todos los valores coinciden exactamente con las 4 fichas de [`02-fichas-tecnicas-diligenciadas.md`](./02-fichas-tecnicas-diligenciadas.md).

---

## Parámetros de capacidad y servicio estimados (7 parámetros ≥ 5)

| # | Parámetro técnico | Valor estimado | Fórmula o supuesto declarado (derivado de Variante B) | Ficha técnica asociada |
|---|---|---|---|---|
| **1** | **Usuarios totales y concurrentes (pico)** | `120` totales / `30` concurrentes pico (`2` sedes) | Parámetro directo de **Variante B**: relación de concurrencia pico del `25 %` (`120 × 0,25 = 30 usuarios simultáneos` en horas pico de caja en 2 sedes). | `FT-SW-01`, `FT-HW-01` |
| **2** | **Almacenamiento inicial y crecimiento anual** | Inicial: `25 GB` · Crecimiento: `+15 GB/año` · Total 36 meses: `70 GB` (aprovisionado: `160 GB NVMe` + `25 GB` BD) | Supuesto: `120 usuarios × 15 ventas/día × 365 días × 2 KB/venta ≈ 1,31 GB/año` de datos transaccionales + `2 GB` catálogo/activos + `15 GB` respaldos diarios (retención 30 días) + margen de crecimiento de `2,2×`. | `FT-SW-02`, `FT-HW-01` |
| **3** | **Ancho de banda y tráfico mensual** | Pico: `≥ 100 Mbps` · Tráfico mensual: `~350 GB/mes` (aprovisionado: `4 TB/mes`) | Fórmula: `30 concurrentes × 250 KB/petición × 8 bits / 1,5 s = 40 Mbps` en pico; se aplica factor de seguridad `2,5×` → `100 Mbps`. Tráfico: `30 × 200 peticiones/h × 12 h × 30 días × 150 KB ≈ 324 GB/mes`. | `FT-HW-01` |
| **4** | **Disponibilidad objetivo** | `≥ 99,5 %` mensual | Parámetro directo de **Variante B**: indisponibilidad máxima permitida = `720 h/mes × (1 - 0,995) = 3,6 horas/mes` (`216 minutos/mes`), medida mediante monitoreo externo `/health`. | `FT-SW-01`, `FT-SW-02`, `FT-HW-01` |
| **5** | **Tiempo de respuesta (latencia POS)** | `≤ 1,5 s` (p95) extremo a extremo (`≤ 50 ms` en BD) | Presupuesto de latencia: red móvil Colombia–Cloud (`≤ 90 ms` RTT) + procesamiento FastAPI/Redis (`≤ 120 ms`) + consulta indexada PostgreSQL (`≤ 50 ms`) + renderizado PWA (`≤ 300 ms`) = `~0,56 s` esperado, garantizando margen amplio bajo `1,5 s`. | `FT-SW-01`, `FT-SW-02`, `FT-HW-01` |
| **6** | **RPO (Objetivo de Punto de Recuperación)** | `≤ 24 horas` *(línea base v1.0)* | Respaldo automático diario (`pg_dump`) programado a las 2:00 a. m. con copia en almacenamiento externo cifrado y retención de 30 días. *(Sujeto a mejora en negociación B5/v1.1).* | `FT-SW-02` |
| **7** | **RTO (Objetivo de Tiempo de Recuperación)** | `≤ 30 minutos` | Tiempo máximo estimado para restaurar respaldo de `~25–70 GB` en instancia administrada y reiniciar contenedores con verificación `/health` (validado mediante prueba mensual de restauración). | `FT-SW-02`, `FT-HW-01` |
