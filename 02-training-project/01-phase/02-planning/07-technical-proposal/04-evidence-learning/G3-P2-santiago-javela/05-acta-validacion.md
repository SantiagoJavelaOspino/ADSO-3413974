# B5 · Acta de Validación de Propuesta Técnica, Sugerencias y Ajustes

- **Proyecto:** Gestión Neiva — Sistema POS SaaS Multi-Tenant e Inventario Inteligente (Variante B)
- **Fecha de la reunión:** `2026-12-03` *(anterior a la fecha límite de entrega del sábado 5 de diciembre de 2026)*
- **Medio:** Reunión síncrona por videollamada con revisión compartida de la presentación (`04-presentacion-contraparte.html`), propuesta v1.0 y hoja de presupuesto.
- **Participantes:**
  - **Proponente (Autor):** `@SantiagoJavelaOspino` (Analista / Desarrollador)
  - **Contraparte (Cliente / Validador):** `@Tomasberserk` (Rol: Product Owner representante de las 2 sedes piloto)

---

## 1. Sugerencias y objeciones documentadas (4 sugerencias clasificadas)

| ID | Sugerencia u objeción de la contraparte | Requisito verificable formulado | Clasificación | Prioridad | Efecto en costo (Año 1 sin IVA) | Efecto en plazo | Justificación técnica y comercial |
|---|---|---|---|---|---|---:|---|
| **SUG-01** | «Un respaldo cada 24 horas nos hace perder todo un día de ventas si el servidor falla a las 8:00 p. m.» | Reducir el **RPO** de la base de datos administrada de `≤ 24 horas` a **`≤ 6 horas`** mediante respaldos incrementales cada 6 horas con retención de 30 días. | **Aceptada** | Alta | `+$480.000` (`+$40.000/mes` en nube) | `+0 días` | Mitiga la pérdida de transacciones del turno comercial sin afectar el cronograma y mantiene el presupuesto dentro del tope. |
| **SUG-02** | «En horas pico de fin de semana, esperar 4 horas por soporte crítico detiene las ventas en caja.» | Reducir el tiempo de respuesta de soporte **Severidad 1** en horario comercial (6:00 a. m. – 10:00 p. m.) de `≤ 4 horas` a **`≤ 2 horas`** en el ANS. | **Aceptada** | Alta | `+$1.200.000` (`+$100.000/mes` en soporte) | `+0 días` | Mejora la continuidad operativa de las 2 sedes con un incremento controlado que mantiene el precio total bajo `$70.000.000`. |
| **SUG-03** | «Queremos ver qué productos llevan 30 días sin venderse para sacar promociones antes de que venzan.» | Agregar al Panel Financiero (`RF-10`) un filtro/reporte descargable de **productos sin rotación en los últimos 30 días** por tienda. | **Negociada** | Media | `+$520.000` (`+8 h × $65.000` único) | `+0 días` *(absorbido en holgura de T8)* | Aceptado como reporte tabular sobre las tablas existentes (`producto` y `detalle_venta`), sin agregar modelos de predicción complejos. |
| **SUG-04** | «¿Pueden incluir de una vez facturación electrónica directa con la DIAN y conexión con datáfono bancario sin subir el presupuesto?» | Integrar emisión XML UBL 2.1 con proveedor tecnológico DIAN y pasarela de datáfonos físicos en Fase 1. | **Rechazada** | Baja (Fase 2) | Evita `+$18.500.000` aprox. | Evita `+30 días` | **Argumento técnico:** La integración DIAN exige certificación ante proveedor tecnológico, firma digital, resolución de numeración y homologación de hardware bancario, lo cual desborda el tope de `$70.000.000` de la Variante B y duplica el plazo. Queda documentado como alcance de **Fase 2**. |

---

## 2. Tabla de parámetros técnicos modificados (3 ajustes ≥ 2 reflejados en v1.1, presupuesto y ANS)

| # | Parámetro técnico | Antes (v1.0) | Después (v1.1) | Motivo | Impacto en costo (Año 1 con IVA) | Impacto en plazo | Impacto en riesgo |
|---|---|---|---|---|---:|---|---|
| **1** | **RPO de respaldos de BD** (`FT-SW-02`, A5, ANS) | `≤ 24 horas` (respaldo diario 2:00 a. m.) | **`≤ 6 horas`** (respaldos incrementales cada 6 h) | `SUG-01` aceptada | `+$672.000` *(incl. margen 15 % + IVA 19 %)* | `+0 días` | Reduce impacto de pérdida de datos de un día completo a máximo un cuarto de jornada. |
| **2** | **Tiempo de respuesta Soporte Severidad 1** (ANS B6) | `≤ 4 horas` en horario comercial | **`≤ 2 horas`** en horario comercial (6:00 a. m. – 10:00 p. m.) | `SUG-02` aceptada | `+$1.680.000` *(incl. margen 15 % + IVA 19 %)* | `+0 días` | Disminuye riesgo de detención prolongada de cajas en horas pico. |
| **3** | **Alcance Panel Financiero (`RF-10`)** | Resumen ventas/utilidad + exportación cuadre de caja | Incluye **reporte de productos sin rotación (30 días)** | `SUG-03` negociada | `+$728.000` *(incl. margen 15 % + IVA 19 %)* | `+0 días` *(absorbido en holgura)* | Reduce riesgo de merma por baja rotación. |
| | **IMPACTO TOTAL AJUSTES (v1.0 → v1.1)** | **`$64.540.000` (con IVA)** | **`$67.620.000` (con IVA)** | **3 ajustes reflejados en v1.1, B2 y B6** | **`+$3.080.000` (sigue ≤ `$70.000.000`)** | **`+0 días` en ruta crítica** | **Riesgo operativo reducido** |

---

## 3. Confirmación escrita de la contraparte

> *«Confirmo haber asistido el `2026-12-03` a la presentación de la propuesta técnica de Gestión Neiva (v1.0), haber formulado las 4 sugerencias registradas (`SUG-01` a `SUG-04`) y estar de acuerdo con la clasificación, el rechazo técnico de la integración DIAN/datáfono para Fase 2 y el nuevo valor total ajustado de `$67.620.000 COP` (IVA incluido) para el Año 1 dentro del tope acordado.»*  
> **Contraparte:** `@Tomasberserk` (Rol: Product Owner Tiendas Piloto) · **Fecha:** `2026-12-03`  
> **Proponente:** `@SantiagoJavelaOspino` · **Fecha:** `2026-12-03`
