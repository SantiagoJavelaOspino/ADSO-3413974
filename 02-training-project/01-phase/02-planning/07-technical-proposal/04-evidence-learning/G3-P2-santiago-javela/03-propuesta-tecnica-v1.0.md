# B3 · Propuesta Técnica de Solución de Software y Hardware — Versión 1.0

**Proyecto:** Gestión Neiva — Sistema POS SaaS Multi-Tenant e Inventario Inteligente  
**Versión:** `1.0` · **Fecha:** `2026-12-03`  
**Proponente (Autor):** `@SantiagoJavelaOspino` · Ficha 3413974 (ADSO — SENA)  
**Escenario aplicable:** **Variante B** (`120` usuarios totales · `30` concurrentes pico · `2` sedes · `99,5 %` disponibilidad mensual · tope Año 1 = `$70.000.000 COP`)

---

## 1. Resumen ejecutivo

Presentamos la propuesta técnica y económica para el diseño, construcción, despliegue y puesta en marcha de **Gestión Neiva**, una plataforma web progresiva (PWA) SaaS multi-tenant de Punto de Venta (POS) e Inventario Inteligente orientada a las **2 sedes piloto** del cliente (`120` usuarios totales, `30` concurrentes pico).

La solución elimina el control manual de existencias, previene pérdidas por vencimiento de perecederos mediante alertas automáticas a ≤ 15 días, garantiza **cero sobreventas** bajo concurrencia real y entrega visibilidad diaria de ingresos y utilidad neta. El proyecto se ejecuta en **52 días hábiles** (~10,5 semanas) con una inversión total para el Año 1 de **`$64.540.000 COP` (IVA del 19 % incluido)** — cumpliendo estrictamente el tope de `$70.000.000 COP` de la Variante B — e incluye software a la medida, infraestructura cloud administrada en DigitalOcean, 2 kits de hardware POS completos, capacitación presencial y 12 meses de soporte.

---

## 2. Entendimiento de la necesidad

Las tiendas y micro-negocios atendidos en las 2 sedes presentan cinco dolores operativos críticos identificados en el SRS (`03-execute/proyecto-formativo-inventario/01-srs-gestion-neiva.md`):
1. **Control manual y quiebres de stock:** dependencia de cuadernos físicos y memoria del tendero, generando desabastecimiento de productos de alta rotación.
2. **Merma por caducidad:** ausencia de trazabilidad por lotes y fechas de vencimiento en productos perecederos.
3. **Riesgo de sobreventa y errores de cobro:** en horas pico con múltiples cajeros, falta de sincronización inmediata al descontar inventario.
4. **Desconocimiento de utilidad neta diaria:** imposibilidad de consolidar ventas, costos y cuadre de caja en tiempo real.
5. **Restricción de conectividad y hardware:** necesidad de operar desde terminales livianos o celulares con conectividad móvil y bajo presupuesto operativo.

---

## 3. Alcance: inclusiones, exclusiones y supuestos

### 3.1 Inclusiones (10 Requisitos Funcionales y 5 RNF)
- **Módulo Multi-Tenant y RBAC (`RF-01`, `RF-02`):** administración de 2 sedes/tiendas aisladas por `id_tienda`, 3 roles (`Superadministrador`, `AdministradorTienda`, `Cajero`) y gestión de múltiples teléfonos.
- **Catálogo, Categorías y Proveedores (`RF-03`, `RF-04`, `RF-05`):** categorías recursivas, productos por unidad o granel, código de barras EAN/UPC, baja lógica y búsqueda rápida POS.
- **Motor POS Atómico y Snapshot (`RF-06`, `RF-07`):** carrito multi-ítem, medios de pago (Efectivo, Nequi, Tarjeta), políticas de descuento (Patrón Estrategia), snapshot inmutable de precio/nombre y bloqueo de fila `SELECT ... FOR UPDATE`.
- **Reabastecimiento, Lotes y Alertas (`RF-08`, `RF-09`):** entradas a proveedores, lotes perecederos y alertas automáticas de stock mínimo y vencimiento ≤ 15 días.
- **Panel Financiero y Exportación (`RF-10`):** dashboard de ventas/utilidad por fechas y exportación de cuadre de caja a `.xlsx`.
- **Infraestructura y Hardware:** servidor cloud administrado (DigitalOcean), base de datos PostgreSQL 16 administrada, 2 kits POS físicos (terminal táctil ≥ 10", lector 2D, impresora 80 mm), capacitación presencial y soporte 12 meses.

### 3.2 Exclusiones explícitas
- Integración directa de facturación electrónica con la DIAN (planificada para Fase 2).
- Integración física/bancaria con datáfonos comerciales.
- Aplicaciones móviles nativas en tiendas App Store / Google Play (se entrega PWA web responsiva).
- Adecuaciones eléctricas, internet o cableado estructurado dentro de los locales.

### 3.3 Supuestos
- TRM de referencia de `$4.000 COP/USD` para servicios cloud; las 2 sedes disponen de energía eléctrica y acceso a internet; la contraparte designa un representante para validación y aceptación en ≤ 3 días hábiles por hito.

---

## 4. Solución y arquitectura (Diagrama de despliegue propio ajustado)

Se adopta un **Monolito Modular en 4 Capas** (Presentación PWA → Aplicación/Fachada `PosVentaFacade` → Dominio Puro con Patrón Estrategia `IPoliticaDescuento` → Infraestructura PostgreSQL 16 + Redis 7), reutilizado y ajustado desde la entrega de Guía 2 (`G2-P1-santiago-javela/05-vista-despliegue.drawio`) para incorporar explícitamente las **2 sedes con sus Kits POS**, el servicio administrado de **DigitalOcean** y los protocolos cifrados requeridos por la **Variante B**.

![Diagrama de Despliegue Gestión Neiva — Variante B (2 Sedes + DigitalOcean)](./03-diagrama-despliegue-g3.svg)

- **Fuente editable:** [03-diagrama-despliegue-g3.drawio](./03-diagrama-despliegue-g3.drawio)
- **Protocolos y aislamiento:** Cliente PWA en 2 sedes ↔ Servidor Nginx/FastAPI por **HTTPS 443 (TLS 1.3)**; Servidor ↔ Caché Redis por **TCP 6379** (red privada); Servidor ↔ Managed PostgreSQL 16 por **TCP 5432** (red privada TLS, sin exposición pública).

---

## 5. Especificaciones técnicas y cumplimiento normativo

Las especificaciones medibles detalladas, la normatividad legal vigente y el licenciamiento completo residen en el **Producto 1 (`G3-P1-santiago-javela/`)**, garantizando coherencia al 100 %:
- **Formato y 4 fichas técnicas sin marcas:** [`G3-P1/01-formato-ficha-tecnica.md`](../G3-P1-santiago-javela/01-formato-ficha-tecnica.md) y [`G3-P1/02-fichas-tecnicas-diligenciadas.md`](../G3-P1-santiago-javela/02-fichas-tecnicas-diligenciadas.md) (`FT-SW-01`, `FT-SW-02`, `FT-HW-01`, `FT-HW-02`).
- **Referentes legales verificados (`2026-12-03`):** Ley 1581/2012 + Decreto 1074/2015, Ley 23/1982, Decisión Andina 351/1993, ISO/IEC 25010:2023 y Ley 1273/2009 ([`G3-P1/03-referente-tecnico-normativo.md`](../G3-P1-santiago-javela/03-referente-tecnico-normativo.md)).
- **Licenciamiento e inventario de 8 dependencias reales:** [`G3-P1/04-dimensionamiento-licencias.md`](../G3-P1-santiago-javela/04-dimensionamiento-licencias.md).
- **Condiciones técnicas de capacidad (Variante B):** [`G3-P1/05-condiciones-tecnicas.md`](../G3-P1-santiago-javela/05-condiciones-tecnicas.md) (120 usuarios, 30 concurrentes, 99,5 % disponibilidad, latencia ≤ 1,5 s, RPO ≤ 24 h en v1.0, RTO ≤ 30 min).

---

## 6. Metodología y cronograma (EDT de 12 tareas con ruta crítica calculada)

Se emplea **Scrum con prácticas técnicas de XP** (3 sprints de entrega incremental + pruebas automatizadas). La duración total calculada por método del camino crítico (CPM) es de **52 días hábiles**.

| ID | Tarea (EDT — 12 tareas ≥ 10) | Duración (días) | Predecesoras | ES | EF | LS | LF | Holgura | ¿Crítica? |
|---|---|---:|---|---:|---:|---:|---:|---:|---|
| **T01** | Levantamiento, SRS y arquitectura multi-tenant *(Hito H1)* | 5 | — | 0 | 5 | 0 | 5 | **0** | **Sí** |
| **T02** | Aprovisionamiento cloud DigitalOcean, PostgreSQL y Redis | 3 | T01 | 5 | 8 | 35 | 38 | 30 | No |
| **T03** | Módulo Autenticación JWT, RBAC y gestión de tiendas | 6 | T01 | 5 | 11 | 5 | 11 | **0** | **Sí** |
| **T04** | Módulo Categorías recursivas, proveedores y catálogo | 6 | T03 | 11 | 17 | 11 | 17 | **0** | **Sí** |
| **T05** | Adquisición y alistamiento de 2 kits Hardware POS | 5 | T01 | 5 | 10 | 39 | 44 | 34 | No |
| **T06** | Terminal POS PWA + escáner de códigos de barras *(Hito H2)* | 9 | T04 | 17 | 26 | 17 | 26 | **0** | **Sí** |
| **T07** | Motor de ventas atómicas, snapshot y bloqueo `FOR UPDATE` | 7 | T06 | 26 | 33 | 26 | 33 | **0** | **Sí** |
| **T08** | Módulo reabastecimiento, lotes perecederos y alertas | 6 | T04 | 17 | 23 | 27 | 33 | 10 | No |
| **T09** | Panel financiero y exportación Excel *(Hito H3)* | 5 | T07, T08 | 33 | 38 | 33 | 38 | **0** | **Sí** |
| **T10** | Pruebas integrales, concurrencia, carga (30 usuarios) y OWASP | 6 | T09, T02 | 38 | 44 | 38 | 44 | **0** | **Sí** |
| **T11** | Despliegue TLS 1.3, instalación hardware en 2 sedes y capacitación | 5 | T10, T05 | 44 | 49 | 44 | 49 | **0** | **Sí** |
| **T12** | Cierre, manuales y acta de recepción a satisfacción *(Hito H4)* | 3 | T11 | 49 | 52 | 49 | 52 | **0** | **Sí** |

- **Ruta crítica calculada (holgura = 0):** `T01 → T03 → T04 → T06 → T07 → T09 → T10 → T11 → T12` (**52 días hábiles**).
- **Hitos clave:** H1 Firma arquitectura (día 5), H2 Demo POS funcional (día 26), H3 Integración completa y reportes (día 38), H4 Salida a producción en 2 sedes (día 52).

---

## 7. Equipo y roles

| Rol | Dedicación | Responsabilidad principal |
|---|---|---|
| **Arquitecto / Desarrollador Backend (`@SantiagoJavelaOspino`)** | 100 % | Arquitectura multi-tenant, BD PostgreSQL, motor POS atómico, seguridad, despliegue y documentación. |
| **Desarrollador Frontend PWA** | 80 % | Vistas responsivas React 19, escáner cámara ZXing, panel financiero y accesibilidad móvil. |
| **Especialista QA y Capacitación** | 50 % | Pruebas de carga/concurrencia, verificación OWASP, instalación de kits POS y capacitación en 2 sedes. |
| **Contraparte / Product Owner (`@Tomasberserk`)** | Parcial (hitos) | Validación de incrementos en *Sprint Reviews*, aprobación de actas y recepción final. |

---

## 8. Costos y resumen presupuestal (v1.0)

El detalle con fórmulas vivas y trazabilidad a cada nodo del diagrama reside en [`02-presupuesto-software-hardware.xlsx`](./02-presupuesto-software-hardware.xlsx) y [`02-presupuesto-software-hardware.md`](./02-presupuesto-software-hardware.md):
- **Subtotal costos Año 1 (5 categorías):** `$43.100.000 COP` (Software/Servicios: `$39.600.000` · Hardware POS: `$3.500.000`).
- **Reserva de contingencia (suma VE riesgos R1–R4):** `$3.000.000 COP` (`6,96 %` del subtotal).
- **Costo total Año 1:** `$46.100.000 COP`.
- **Margen comercial (15 % sobre el precio de venta, `Costo / 0,85`):** `$8.135.294 COP` → **Precio de venta sin IVA:** `$54.235.294 COP`.
- **IVA (19 %):** `$10.304.706 COP` → **PRECIO TOTAL AÑO 1 CON IVA (v1.0): `$64.540.000 COP`** (cumple el tope de `$70.000.000 COP`).

---

## 9. Matriz de riesgos (6 riesgos con valor esperado)

| N.º | Riesgo | Causa | Prob. | Impacto (COP) | Valor esperado (COP) | ¿Con reserva? | Respuesta y acción concreta | Responsable |
|---|---|---|---:|---:|---:|---|---|---|
| **R1** | Retraso en adopción por conectividad móvil deficiente en sedes | Cobertura 4G inestable en horas pico | 25 % | $4.000.000 | **$1.000.000** | **Sí** | **Mitigar:** PWA liviana ≤ 2 MB, caché local de catálogo y pruebas en 4G real. | Arquitecto Backend |
| **R2** | Cambio de reglas de negocio en ventas a granel o descuentos | Requisitos evolutivos durante demos con tenderos | 30 % | $3.500.000 | **$1.050.000** | **Sí** | **Mitigar:** Patrón Estrategia (`IPoliticaDescuento`) y control formal de cambios. | Product Owner / Dev |
| **R3** | Incremento de TRM por encima de $4.000 COP/USD en servicios cloud | Volatilidad cambiaria del dólar | 20 % | $2.500.000 | **$500.000** | **Sí** | **Aceptar con reserva:** Reserva cambiaria en presupuesto y facturación anual en COP. | Arquitecto Backend |
| **R4** | Falla de hardware POS (lector/impresora) fuera de garantía inmediata | Uso intensivo en mostrador de barrio | 15 % | $3.000.000 | **$450.000** | **Sí** | **Transferir / Mitigar:** Kit modular (reemplazo individual) y garantía 12 meses en Colombia. | QA / Proveedor HW |
| **R5** | Indisponibilidad temporal del proveedor externo de notificaciones | Caída de API SMTP/WhatsApp | 20 % | $1.500.000 | $300.000 | No | **Mitigar:** Alertas siempre visibles en panel interno + reintento asíncrono. | Arquitecto Backend |
| **R6** | Rotación de cajeros en las 2 sedes piloto | Alta rotación laboral en comercio minorista | 35 % | $1.000.000 | $350.000 | No | **Mitigar:** Interfaz intuitiva y cápsulas de video-guía de 3 minutos. | Especialista QA |
| | **RESERVA DE CONTINGENCIA (R1 + R2 + R3 + R4)** | | | | **`$3.000.000`** | **6,96 %** | Cubre los 4 riesgos con impacto financiero directo. | |

---

## 10. Garantías, soporte y ANS

- **Garantía de software:** 12 meses contra defectos de programación sin costo adicional a partir del acta de recepción.
- **Garantía de hardware POS:** 12 meses en Colombia con reemplazo o reparación en ≤ 5 días hábiles.
- **Niveles de servicio base (v1.0, detallados en `06-contrato-tdr-ans.md`):** Disponibilidad ≥ `99,5 %` mensual, latencia POS ≤ `1,5 s` (p95), RPO ≤ `24 horas`, RTO ≤ `30 minutos` y soporte Severidad 1 en ≤ `4 horas` en horario comercial (6:00 a. m. – 10:00 p. m.).

---

## 11. Condiciones comerciales y propiedad intelectual

- **Forma e hitos de pago:** 30 % a la firma del contrato e inicio (H1), 30 % contra entrega del POS funcional en pruebas (H2), 30 % contra despliegue en las 2 sedes y capacitación (H3/T11), y 10 % contra acta final de recepción a satisfacción (H4).
- **Propiedad intelectual (Ley 23/1982 y Decisión Andina 351/1993):** El proponente conserva la titularidad patrimonial del código fuente de la plataforma SaaS y otorga al cliente licencia comercial de uso no exclusiva para las 2 sedes y hasta 120 usuarios; **el cliente es dueño exclusivo del 100 % de sus datos** (catálogo, ventas, inventario), exportables en cualquier momento.
- **Confidencialidad y Ley 1581/2012:** Acuerdo mutuo de confidencialidad y tratamiento de datos personales limitado a la operación del POS.

---

## 12. Vigencia de la oferta y anexos

- **Vigencia de la oferta:** **30 días calendario** a partir de la fecha de emisión (`2026-12-03` hasta `2027-01-02`), sujeta a validación de TRM de referencia (`$4.000 COP/USD`).
- **Anexos que integran esta propuesta:**
  - Anexo 1: Fichas técnicas, referentes legales, licencias y capacidad ([`G3-P1-santiago-javela/`](../G3-P1-santiago-javela/))
  - Anexo 2: Análisis comparativo de proveedores ([`01-analisis-comparativo-proveedores.md`](./01-analisis-comparativo-proveedores.md))
  - Anexo 3: Libro de presupuesto y TCO con fórmulas vivas ([`02-presupuesto-software-hardware.xlsx`](./02-presupuesto-software-hardware.xlsx))
  - Anexo 4: Diagramas de casos de uso, clases, arquitectura y BD ([`G1` y `G2`](../../06-architecture/04-evidence-learning/G2-P1-santiago-javela/))
  - Anexo 5: Contrato, matriz TDR y ANS ([`06-contrato-tdr-ans.md`](./06-contrato-tdr-ans.md))
