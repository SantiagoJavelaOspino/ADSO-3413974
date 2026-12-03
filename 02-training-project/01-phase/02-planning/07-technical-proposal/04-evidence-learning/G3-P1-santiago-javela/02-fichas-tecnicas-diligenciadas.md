# A2 · Fichas Técnicas Diligenciadas (4 Fichas · 7 Características Medibles c/u)

- **Autor:** `@SantiagoJavelaOspino` · Ficha 3413974
- **Formato aplicado:** [`01-formato-ficha-tecnica.md`](./01-formato-ficha-tecnica.md) (15 campos completos en las 4 fichas).
- **Variante B:** 120 usuarios totales · 30 concurrentes · 2 sedes · 99,5 % disponibilidad mensual.
- **Regla de neutralidad tecnológica:** Ninguna ficha exige una marca o modelo comercial como requisito.

---

## Ficha 1 (`FT-SW-01`) — Plataforma Web POS SaaS Multi-Tenant «Gestión Neiva» *(Software propio)*

- **Categoría:** Software de aplicación propio (SaaS Web / PWA)
- **Versión y fecha:** v1.0 · 2026-12-03
- **Descripción:** Aplicación web progresiva multi-tenant para gestión de inventario por lotes, punto de venta (POS) con escaneo de código de barras, alertas de vencimiento/stock mínimo y reportes financieros para 2 sedes piloto.
- **Cantidad y unidad de medida:** `1` instancia productiva multi-tenant (soporta hasta `120` usuarios nombrados y `2` sedes).
- **Trazabilidad:** `RF-01` a `RF-10`, `RNF-01` a `RNF-05` · Nodos `NodoClientePWA` y `NodoServidorAplicacion`.

| # | Característica | Valor mínimo requerido | Unidad | Método de verificación |
|---|---|---|---|---|
| 1 | Capacidad de usuarios concurrentes | ≥ 30 | usuarios simultáneos | Prueba de carga (Locust/JMeter) durante 15 min con 0 % errores 5xx |
| 2 | Tiempo de respuesta POS (búsqueda y cobro) | ≤ 1,5 | segundos (p95) | Medición de latencia percentil 95 bajo carga de 30 usuarios concurrentes |
| 3 | Integridad de inventario bajo concurrencia | 0 | sobreventas (stock < 0) | Prueba automatizada de 20 cobros paralelos sobre la última unidad |
| 4 | Disponibilidad mensual del servicio | ≥ 99,5 | % mensual (≤ 3,6 h caída) | Reporte mensual de monitor externo `/health` cada 60 s |
| 5 | Aislamiento multi-tenant | 100 | % consultas filtradas por tienda | Pruebas de integración cruzada (Tenant A intenta leer ID de Tenant B → 403/404) |
| 6 | Umbral de alerta de vencimiento de lotes | ≤ 15 | días calendario previos | Prueba funcional con lote de prueba a 14 y 16 días de vencer |
| 7 | Tamaño de carga inicial móvil (PWA) | ≤ 2,0 | MB comprimidos (gzip/brotli) | Auditoría Lighthouse móvil en red 4G simulada |

- **Compatibilidad e interoperabilidad:** Navegadores Chromium/Firefox/Safari modernos (móvil y escritorio), API REST/JSON UTF-8, exportación a formato `.xlsx` (OOXML).
- **Requisitos de seguridad:** Autenticación JWT con expiración, contraseñas con hash+sal (Argon2id/bcrypt), tráfico HTTPS TLS 1.3, control RBAC de 3 roles.
- **Normas y estándares aplicables:** Ley 1581 de 2012, Decreto 1074 de 2015, Ley 23 de 1982, Decisión Andina 351 de 1993, ISO/IEC 25010:2023.
- **Licenciamiento / suministro:** Desarrollo propio licenciado bajo suscripción comercial SaaS al cliente.
- **Garantía y soporte mínimo:** 12 meses de garantía por defectos de código y soporte correctivo en horario comercial (6:00 a. m. – 10:00 p. m.).
- **Criterios de aceptación:** 100 % de pruebas funcionales y de concurrencia aprobadas en ambiente de pruebas + acta de validación firmada por la contraparte.
- **Observaciones:** Excluye facturación electrónica DIAN y datáfonos bancarios en Fase 1.

---

## Ficha 2 (`FT-SW-02`) — Servicio Administrado de Base de Datos Relacional ACID *(Software / Servicio)*

- **Categoría:** Servicio de base de datos relacional gestionado (DBaaS)
- **Versión y fecha:** v1.0 · 2026-12-03
- **Descripción:** Motor relacional ACID administrado en red privada para alojar las 11 tablas normalizadas en 3FN, soportar bloqueos de fila (`SELECT ... FOR UPDATE`) y respaldos automáticos diarios.
- **Cantidad y unidad de medida:** `1` instancia productiva administrada + `1` almacenamiento de respaldo externo.
- **Trazabilidad:** `RNF-01`, `RNF-02`, `RNF-03`, `RNF-04` · Nodo `NodoBaseDatosPostgreSQL`.

| # | Característica | Valor mínimo requerido | Unidad | Método de verificación |
|---|---|---|---|---|
| 1 | Cumplimiento transaccional | 100 % ACID con bloqueo de fila | nivel `READ COMMITTED` | Ejecución del script `05-script-creacion.sql` y prueba de concurrencia |
| 2 | Memoria RAM dedicada al motor | ≥ 2 | GB | Consola del proveedor y comando de configuración del motor |
| 3 | Almacenamiento SSD aprovisionado | ≥ 25 (escalable a 100) | GB SSD | Panel de métricas de disco del proveedor |
| 4 | Conexiones simultáneas soportadas | ≥ 50 | conexiones concurrentes | Prueba de pool de conexiones bajo carga de 30 usuarios pico |
| 5 | Tiempo de respuesta de consulta indexada | ≤ 50 | milisegundos (p95) | `EXPLAIN ANALYZE` sobre índice `(id_tienda, codigo_barras)` |
| 6 | Frecuencia de respaldo automático (RPO) | ≤ 24 | horas (retención ≥ 30 días) | Verificación de lista de snapshots automáticos y prueba mensual de restauración |
| 7 | Tiempo objetivo de recuperación (RTO) | ≤ 30 | minutos | Simulacro mensual de restauración con cronómetro y acta |

- **Compatibilidad e interoperabilidad:** Protocolo estándar TCP/IP sobre red privada (puerto 5432 o equivalente relacional), driver asíncrono compatible con SQLAlchemy 2.0 y migraciones Alembic.
- **Requisitos de seguridad:** Sin IP pública expuesta a internet, cifrado TLS en tránsito y cifrado AES-256 en reposo.
- **Normas y estándares aplicables:** Ley 1581 de 2012 (seguridad de datos personales), ISO/IEC 25010:2023.
- **Licenciamiento / suministro:** Suscripción mensual DBaaS sobre motor Open Source (licencia permisiva tipo PostgreSQL).
- **Garantía y soporte mínimo:** SLA del proveedor ≥ 99,5 % mensual y soporte técnico por ticket 24×7.
- **Criterios de aceptación:** Ejecución sin errores del DDL completo, verificación de firewall privado y primera prueba de restauración exitosa.
- **Observaciones:** Neutral respecto al proveedor; cualquier motor relacional administrado que cumpla los 7 parámetros es elegible.

---

## Ficha 3 (`FT-HW-01`) — Servidor Virtual en la Nube (Aplicación Web + Caché) *(Infraestructura)*

- **Categoría:** Infraestructura Cloud (IaaS / VPS)
- **Versión y fecha:** v1.0 · 2026-12-03
- **Descripción:** Instancia virtual Linux en centro de datos de baja latencia hacia Colombia para ejecutar proxy inverso con TLS, backend de aplicación, caché en memoria y planificador diario de alertas.
- **Cantidad y unidad de medida:** `1` instancia virtual dedicada (vCPU dedicadas o compartidas de alto rendimiento).
- **Trazabilidad:** `RNF-02`, `RNF-04`, `RNF-05` · Nodos `NodoServidorAplicacion` y `NodoCacheRedis`.

| # | Característica | Valor mínimo requerido | Unidad | Método de verificación |
|---|---|---|---|---|
| 1 | Capacidad de cómputo | ≥ 4 | vCPU (x86_64 / ARM64) | Salida de `nproc` / `lscpu` en terminal |
| 2 | Memoria RAM | ≥ 8 | GB | Salida de `free -h` en terminal |
| 3 | Almacenamiento principal | ≥ 160 | GB SSD NVMe | Salida de `df -h` en terminal |
| 4 | Transferencia mensual incluida | ≥ 4 | TB/mes | Especificación contratada y panel de tráfico |
| 5 | Ancho de banda de red | ≥ 100 | Mbps simétricos | Prueba de velocidad y monitoreo de interfaz |
| 6 | Latencia de red desde Colombia | ≤ 90 | milisegundos (RTT) | Prueba `ping` / `curl` desde Neiva al punto de entrada HTTPS |
| 7 | Disponibilidad de infraestructura | ≥ 99,9 | % mensual (SLA proveedor) | Contrato SLA público del proveedor cloud |

- **Compatibilidad e interoperabilidad:** Sistema operativo Linux LTS de 64 bits con soporte para contenedores OCI/Docker y red privada hacia el servicio de base de datos.
- **Requisitos de seguridad:** Firewall perimetral (solo puertos 443 y 80 abiertos al público; SSH restringido por llave), actualizaciones automáticas de seguridad.
- **Normas y estándares aplicables:** ISO/IEC 25010:2023, Ley 1273 de 2009 (protección contra acceso abusivo).
- **Licenciamiento / suministro:** Suscripción mensual IaaS sin permanencia obligatoria.
- **Garantía y soporte mínimo:** Reemplazo automático de host físico ante fallo y SLA ≥ 99,9 % de red/energía.
- **Criterios de aceptación:** Despliegue exitoso del backend, certificado TLS 1.3 activo (calificación A en SSL Labs) y prueba de carga con 30 usuarios concurrentes aprobada.
- **Observaciones:** Sin exigencia de marca de hipervisor ni proveedor específico.

---

## Ficha 4 (`FT-HW-02`) — Kit de Hardware para Punto de Venta (Terminal + Lector + Impresora) *(Hardware)*

- **Categoría:** Hardware de punto de venta (equipos físicos en sede)
- **Versión y fecha:** v1.0 · 2026-12-03
- **Descripción:** Conjunto de dispositivos físicos por sede para operar la PWA de Gestión Neiva en mostrador: terminal táctil con navegador, lector de códigos de barras 1D/2D y impresora térmica de comprobantes.
- **Cantidad y unidad de medida:** `2` kits completos (`1` kit por cada una de las `2` sedes de la Variante B).
- **Trazabilidad:** `RF-05`, `RF-06`, `RNF-05` · Nodo `NodoClientePWA`.

| # | Característica | Valor mínimo requerido | Unidad | Método de verificación |
|---|---|---|---|---|
| 1 | Pantalla del terminal táctil | ≥ 10,0 | pulgadas (resolución ≥ 1280×800) | Ficha del fabricante y verificación física en entrega |
| 2 | Memoria RAM y almacenamiento del terminal | ≥ 4 GB RAM y ≥ 64 GB | GB | Consulta en configuración del sistema operativo del equipo |
| 3 | Conectividad del terminal | Wi-Fi doble banda (2,4/5 GHz) + Bluetooth ≥ 5.0 | estándares inalámbricos | Prueba de conexión a red local e impresora |
| 4 | Capacidad de lectura del escáner | Códigos 1D (EAN-13, UPC-A) y 2D (QR) | simbologías soportadas | Prueba de lectura sobre 10 productos reales de tienda |
| 5 | Velocidad de lectura del escáner | ≥ 100 | lecturas / segundo | Ficha técnica del equipo y prueba continua en caja |
| 6 | Ancho y velocidad de impresora térmica | 80 mm · ≥ 150 mm/s | mm y mm/s | Impresión de 5 comprobantes consecutivos cronometrados |
| 7 | Autonomía de batería del terminal (respaldo eléctrico) | ≥ 6 | horas en uso continuo POS | Prueba de operación desconectado de corriente |

- **Compatibilidad e interoperabilidad:** El lector debe operar en modo teclado HID (USB o Bluetooth) sin drivers propietarios; la impresora debe soportar estándar ESC/POS por USB/Bluetooth.
- **Requisitos de seguridad:** Bloqueo por PIN/patrón en el terminal y cierre automático de sesión tras inactividad.
- **Normas y estándares aplicables:** Estándar GS1 (EAN-13/UPC-A) para códigos de barras comerciales; normativa colombiana de garantía legal (Estatuto del Consumidor, Ley 1480 de 2011).
- **Licenciamiento / suministro:** Compra directa de hardware nuevo con factura legal en Colombia.
- **Garantía y soporte mínimo:** Garantía mínima de `12 meses` en Colombia contra defectos de fabricación con reemplazo o reparación en ≤ 5 días hábiles.
- **Criterios de aceptación:** Prueba integral de escaneo, registro de venta en PWA e impresión de ticket térmico en ambas sedes.
- **Observaciones:** Se prohíbe exigir marcas comerciales específicas; cualquier equipo nuevo que cumpla las 7 características medibles y protocolo ESC/POS/HID es aceptado.
