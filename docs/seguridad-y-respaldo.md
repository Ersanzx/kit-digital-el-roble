# Seguridad de la Información, Permisos en la Nube y Plan de Respaldo 3-2-1

## 1. Estructura homologada en la nube (ElRoble_KitDigital)
1. 01_Kit_Marca — Manual de marca, logotipo y plantillas base.
2. 02_Propuestas — Cotizaciones comerciales emitidas (AAAA-MM-DD_Cotizacion_Cliente).
3. 03_Ventas — Hoja de control de ventas e inventario y plan financiero.
4. 04_Clientes — Cartera comercial bajo lineamientos LOPDP.
5. 05_Tecnico — Política LOPDP, reportes técnicos CMD y evidencias.

## 2. Matriz de permisos por rol (Principio de mínimo privilegio)
| Rol operativo | 01_Kit_Marca y 02_Propuestas | 03_Ventas (.xlsx) | 04_Clientes (LOPDP) | 05_Tecnico y Respaldos |
| :--- | :--- | :--- | :--- | :--- |
| *Gerente General* | Propietario (Control total) | Propietario (Control total) | Propietario (Control total) | Propietario (Control total) |
| *Encargado de Compras y Adm.* | Editor | Editor | Editor (con historial) | Lector / Descarga autorizada |
| *Vendedor de Mostrador* | Lector / Comentarista | Editor restringido (registro diario) | Editor limitado (sin descarga masiva) | Sin acceso |
| *Bodeguero* | Lector (catálogo técnico) | Lector (rotación de stock) | Solo lectura parcial (despacho) | Sin acceso |

## 3. Plan de Respaldo (Regla 3-2-1)
- *3 copias* de la información crítica, en *2 soportes distintos* (equipo local + unidad USB corporativa bajo llave en Gerencia) y *1 copia externa* en la nube con verificación en dos pasos (2FA).
- *Respaldo diario (18:30):* Cotizaciones emitidas y hoja de control de ventas.
- *Respaldo semanal (viernes 17:00):* Cartera de clientes y comprobantes.
- *Respaldo mensual:* Manual de marca, política LOPDP y reporte técnico.
- *Prueba de recuperación:* El primer lunes de cada mes el Gerente General valida la apertura de respaldos con un tiempo objetivo de recuperación (*RTO) menor a **60 minutos*.
