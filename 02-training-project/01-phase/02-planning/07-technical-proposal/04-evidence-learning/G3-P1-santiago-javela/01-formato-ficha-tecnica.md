# A1 · Formato Propio de Ficha Técnica (15 Campos)

- **Caso de estudio:** Gestión Neiva — Sistema POS SaaS Multi-Tenant e Inventario Inteligente.
- **Autor:** `@SantiagoJavelaOspino` · Ficha 3413974
- **Variante aplicada:** **Variante B** (120 usuarios totales, 30 concurrentes, 2 sedes, 99,5 % disponibilidad, tope Año 1 = `$70.000.000 COP`).
- **Estándares de referencia del formato:** Basado en **ISO/IEC 25010:2023** (características de calidad de producto software), **IEEE 830 / ISO/IEC/IEEE 29148** (especificación verificable y sin ambigüedad) y criterios de contratación pública de Colombia Compra Eficiente (neutralidad tecnológica, sin exigir marcas).

---

## Estructura del formato estándar (15 campos obligatorios)

| # | Campo | Descripción y regla de diligenciamiento |
|---|---|---|
| 1 | **Código de ficha** | Identificador único con formato `FT-[SW|HW]-NN` (ej. `FT-SW-01`). |
| 2 | **Nombre genérico del ítem** | Denominación técnica **sin marca ni modelo comercial** (salvo compatibilidad justificada). |
| 3 | **Categoría** | Clasificación: Software propio, Servicio/Software de terceros, Infraestructura Cloud o Hardware POS. |
| 4 | **Versión y fecha** | Control documental (`v1.0`, `AAAA-MM-DD`). |
| 5 | **Descripción funcional / técnica** | Propósito del componente dentro de la arquitectura de Gestión Neiva y nodo asociado. |
| 6 | **Cantidad y unidad de medida** | Número exacto requerido y unidad (instancia, unidad, kit, licencia, sede) derivado de la Variante B. |
| 7 | **Tabla de características medibles (≥ 6)** | Cada fila exige 4 columnas: *Atributo*, *Valor mínimo requerido*, *Unidad* y *Método objetivo de verificación*. |
| 8 | **Compatibilidad e interoperabilidad** | Protocolos, formatos, navegadores, sistemas operativos o interfaces con los que debe operar. |
| 9 | **Requisitos de seguridad** | Controles obligatorios (TLS 1.3, hash+sal, firewall, aislamiento multi-tenant). |
| 10 | **Normas y estándares aplicables** | Referentes legales y técnicos que debe cumplir el componente (remite a `03-referente-tecnico-normativo.md`). |
| 11 | **Licenciamiento o modalidad de suministro** | Tipo de licencia (propietaria, Open Source, suscripción SaaS) o compra directa de equipo. |
| 12 | **Garantía y soporte mínimo** | Duración de garantía, tiempo de respuesta y cobertura exigida al proveedor. |
| 13 | **Criterios de aceptación** | Pruebas concretas que determinan la recepción a satisfacción del componente. |
| 14 | **Trazabilidad a requisitos / arquitectura** | IDs de RF/RNF y nodo del diagrama de despliegue que soporta el componente. |
| 15 | **Observaciones y restricciones** | Notas de neutralidad tecnológica, exclusiones o condiciones operativas en Neiva. |

---

## Plantilla en blanco (lista para copiar y diligenciar)

```markdown
### Ficha Técnica: [FT-XX-00] — [Nombre genérico sin marca]
- **Categoría:** [Software / Servicio / Hardware / Infraestructura]
- **Versión y fecha:** v1.0 · [AAAA-MM-DD]
- **Descripción:** [Propósito del componente]
- **Cantidad y unidad de medida:** [N] [unidad]
- **Trazabilidad:** [RF-XX, RNF-XX · Nodo]

| # | Característica | Valor mínimo requerido | Unidad | Método de verificación |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
| 5 | | | | |
| 6 | | | | |

- **Compatibilidad e interoperabilidad:** [ ]
- **Requisitos de seguridad:** [ ]
- **Normas y estándares aplicables:** [ ]
- **Licenciamiento / suministro:** [ ]
- **Garantía y soporte mínimo:** [ ]
- **Criterios de aceptación:** [ ]
- **Observaciones:** [ ]
```
