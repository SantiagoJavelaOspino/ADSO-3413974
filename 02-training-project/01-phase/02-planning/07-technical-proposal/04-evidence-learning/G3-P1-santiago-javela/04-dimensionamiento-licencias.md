# A4 · Dimensionamiento de Licencias e Inventario de Dependencias

- **Caso de estudio:** Gestión Neiva — Sistema POS SaaS Multi-Tenant e Inventario Inteligente.
- **Autor:** `@SantiagoJavelaOspino` · Ficha 3413974
- **Variante aplicada:** **Variante B** (`120` usuarios totales, `30` concurrentes, `2` sedes, TRM = `$4.000 COP/USD`).
- **Origen de dependencias:** Extraído y verificado directamente desde `requirements.txt` y `frontend/package.json` del proyecto formativo `GESTION_INVENTARIO_INTELIGENTE`.

---

## 1. Dimensionamiento de licencias por componente (8 componentes ≥ 6)

| # | Componente | Tipo de licencia | Modelo de cobro | Cantidad calculada (fórmula desde Variante B) | Costo Año 1 (COP) | Costo 36 meses (COP) | Obligación de cumplimiento |
|---|---|---|---|---|---|---|---|
| 1 | **Sistema Operativo Servidor** (Ubuntu Server 24.04 LTS) | Open Source (GPLv2/varias libres) | Gratuita (sin suscripción obligatoria) | `1` instancia VPS (`= 1 servidor para 30 concurrentes`) | `$0` | `$0` | Mantener avisos de copyright si se redistribuye; uso comercial en servidor permitido sin restricciones. |
| 2 | **Motor de Base de Datos** (PostgreSQL 16) | Open Source (PostgreSQL License, permisiva) | Gratuita (el costo del servicio gestionado va en Nube) | `1` instancia BD (`= 1 BD compartida multi-tenant para 2 sedes`) | `$0` *(hosting en rubro Nube)* | `$0` | Conservar aviso de licencia; permite uso comercial y modificaciones privadas sin copyleft. |
| 3 | **Backend y Framework Web** (Python 3.11 + FastAPI + SQLAlchemy 2.0) | Open Source (PSF / MIT) | Gratuita | `1` despliegue backend + `3` entornos de desarrollo | `$0` | `$0` | Incluir texto de licencia MIT/PSF en documentación legal del producto. |
| 4 | **Frontend PWA** (React 19 + Vite + TailwindCSS) | Open Source (MIT) | Gratuita | `1` compilación PWA (`= 120 usuarios / 2 sedes vía navegador`) | `$0` | `$0` | Conservar aviso de derechos de autor MIT en el paquete compilado. |
| 5 | **Caché en Memoria** (Redis 7 / Valkey) | Open Source (BSD-3-Clause / RSALv2 según distribución; se elige **Valkey / Redis 7.2 BSD-3**) | Gratuita | `1` instancia caché (`= 1 nodo para 30 concurrentes`) | `$0` | `$0` | Elegir distribución BSD-3 (Valkey o Redis ≤ 7.2) evita restricciones de redistribución SaaS de RSALv2/SSPL. |
| 6 | **Control de Versiones y CI/CD** (Git + GitHub Free / Actions) | Propietaria Freemium (SaaS) | Gratuita hasta 2.000 min/mes de Actions | `3` cuentas de equipo (`≤ límite gratuito`) | `$0` | `$0` | Cumplir términos de servicio de GitHub; no almacenar secretos en el repositorio. |
| 7 | **Dominio `.co` + Gestión DNS / Certificado TLS** (Let's Encrypt) | Registro anual comercial + SSL gratuito | Suscripción anual por dominio | `1` dominio productivo (`= 1 plataforma SaaS multi-tenant`) | `$180.000` | `$540.000` | Renovación anual obligatoria del dominio y renovación automática cada 90 días del certificado TLS. |
| 8 | **Servicios SaaS complementarios** (Notificaciones SMTP/WhatsApp + Monitoreo Uptime) | Propietaria SaaS | Suscripción mensual por volumen (`120 usuarios × 2 sedes`) | `1` plan básico notificaciones (`$60.000/mes × 12`) + `1` plan monitoreo (`$50.000/mes × 12`) | `$1.320.000` | `$3.960.000` | Respetar cuotas de envío mensual y política anti-spam / Ley 1581 de 2012. |
| | **TOTAL LICENCIAS Y SERVICIOS SAAS** | | | | **`$1.500.000`** | **`$4.500.000`** | |

---

## 2. Inventario de dependencias del código (8 dependencias reales ≥ 5)

| # | Paquete / librería | Origen en el proyecto | Versión | Licencia | Alerta de compatibilidad y acción de cumplimiento |
|---|---|---|---|---|---|
| 1 | `fastapi` | `requirements.txt` | `>=0.115.0` | **MIT** | Compatible con uso comercial propietario. Conservar aviso MIT. |
| 2 | `sqlalchemy` | `requirements.txt` | `>=2.0.30,<2.1` | **MIT** | Compatible con uso comercial propietario. Conservar aviso MIT. |
| 3 | `psycopg2-binary` | `requirements.txt` | `2.9.10` | **LGPL-3.0** *(copyleft débil)* | **Alerta media:** permite uso en software propietario siempre que se enlace dinámicamente sin modificar el código interno de la librería; se documenta atribución LGPL-3.0 y se permite reemplazo por `psycopg` 3 si se requiere. |
| 4 | `pydantic` | `requirements.txt` | `2.10.6` | **MIT** | Compatible con uso comercial propietario. |
| 5 | `openpyxl` | `requirements.txt` | `3.1.2` | **MIT** | Compatible para generación comercial de reportes Excel (`RF-10`). |
| 6 | `react` / `react-dom` | `frontend/package.json` | `^19.0.0` | **MIT** | Compatible con distribución web comercial PWA. |
| 7 | `@zxing/library` | `frontend/package.json` | `^0.21.3` | **MIT** | Compatible para escaneo comercial de códigos de barras en cámara. |
| 8 | `lucide-react` | `frontend/package.json` | `^0.330.0` | **ISC** *(permisiva)* | Compatible con uso comercial propietario; conservar aviso ISC. |

> **Nota sobre costo de reemplazo de componentes (Anexo D):** En caso de requerirse sustituir `psycopg2-binary` (LGPL-3.0) por un driver 100 % permisivo (ej. `asyncpg` Apache-2.0), el esfuerzo estimado sería `8 horas × $65.000 = $520.000 COP`; actualmente no es necesario porque el enlace dinámico cumple íntegramente LGPL-3.0.

---

## 3. Decisión sobre la licencia del propio software («Gestión Neiva»)

- **Licencia elegida:** **Licencia Comercial Propietaria bajo modalidad SaaS (Derechos Patrimoniales reservados a los autores / proveedor, otorgando al cliente licencia de uso no exclusiva e intransferible para las 2 sedes y hasta 120 usuarios).**
- **Justificación técnica y comercial:**
  1. **Viabilidad del modelo de negocio:** Al comercializarse como SaaS multi-tenant para micro-negocios en Neiva, una licencia propietaria protege la inversión de desarrollo (`460 h`) frente a redistribución no autorizada por terceros, amparada en la **Ley 23 de 1982** y la **Decisión Andina 351 de 1993**.
  2. **Compatibilidad total con dependencias:** Todas las librerías clave del stack son permisivas (`MIT`, `ISC`, `PostgreSQL`, `BSD-3`) o `LGPL-3.0` enlazada dinámicamente, por lo que no existe obligación de *copyleft fuerte* (GPL/AGPL) que impida licenciar el producto como comercial propietario.
  3. **Protección al cliente:** En el contrato (B6) se garantizan la propiedad de los **datos del cliente** (exportables en cualquier momento en `.xlsx`/SQL) y la continuidad del servicio mediante ANS.
