# Diseño lógico de datos y persistencia

**Proyecto:** MMD  
**Identificador:** MMD-DAT-01 · **Versión:** 0.1 · **Fecha:** 20/12/2026  
**Estado:** Esquema verificado en el código; reconstrucción de sus relaciones. No implica aval de producción.

## 1. Objetivo

Especificar información persistente, identidades, relaciones, restricciones y operaciones atómicas. **MMD-FUN-01** define la regla de negocio; este documento describe cómo conservarla. La implementación de referencia usa SQLite, pero una réplica con otra tecnología deberá respetar las invariantes.

## 2. Modelo conceptual

- **Reportes de origen:** cobros de tarjeta, cortes de efectivo y transferencias reportadas; cada uno identifica una obligación o importe a revisar.
- **Evidencia bancaria:** movimientos de una o varias cuentas. Contiene tanto abonos como cargos y metadatos originales.
- **Correspondencia / decisión:** relación entre un reporte y uno o varios movimientos; puede ser propuesta, rechazo, aprobación o anulación según el módulo.
- **Reserva / asignación de saldo:** evita que una aprobación utilice de nuevo un movimiento o una porción de importe ya consumida.
- **Auditoría:** eventos de aprobación, rechazo, anulación, vinculación, cierre y reapertura.
- **Periodo y cobertura:** identifican el mes de ventas/cortes y los intervalos de extractos bancarios que un responsable declara revisados.

## 3. Tablas de referencia — agrupadas por dominio

| Tabla | Clave primaria | Datos principales | Rol |
|---|---|---|---|
| `terminales` | `terminal` | `sucursal` | Asocia terminal y sucursal. |
| `cobros` | `id_cobro` | `fecha_venta`, `sucursal`, `medio_pago`, `importe_centavos`, `datos_json` | Reporte de cobro de tarjeta. |
| `movimientos` | `id_movimiento` | `fecha_operacion`, `fecha_banco`, `deposito_centavos`, `datos_json` | Registro original bancario. |
| `decisiones` | `(id_cobro, ids_depositos)` | `decision`, `actualizado_el` | Aprobación/rechazo individual de tarjetas. |
| `reservas` | `id_movimiento` | `id_cobro`, `ids_depositos` | Ocupación exclusiva de depósitos aprobados individualmente. |
| `eventos` | `id` | fecha, cobro, depósitos, decisión previa/nueva, origen | Historial de decisiones de tarjeta. |
| `cortes_efectivo` | `id_corte` | fecha, sucursal, esperado en centavos, JSON | Corte/cantidad de efectivo esperada. |
| `asignaciones_efectivo` | `(id_corte, id_movimiento)` | importe, justificación, fecha | Vinculaciones parciales de efectivo. |
| `eventos_efectivo` | `id` | acción, corte, movimiento, importe, justificación | Auditoría de efectivo. |
| `transferencias_reportadas` | `id_transferencia` | fecha, sucursal, importe, JSON | Transferencias declaradas por sucursales. |
| `asignaciones_transferencias` | `(id_transferencia, id_movimiento)` | importe, justificación, responsable, fecha | Asociaciones parciales de transferencias. |
| `rechazos_transferencias` | `(id_transferencia, id_movimiento)` | responsable, motivo, fecha | Exclusión/revisión de candidatos rechazados. |
| `eventos_transferencias` | `id` | acción, importe, responsable, motivo | Auditoría de transferencias. |
| `grupos_tarjeta` | `id_grupo` | tipo, datos JSON, estado, responsable, motivo, fecha | Correspondencias avanzadas. |
| `reservas_grupo_cobros` | `id_cobro` | `id_grupo` | Cobros ocupados en grupos aprobados. |
| `reservas_grupo_movimientos` | `id_movimiento` | `id_grupo` | Movimientos ocupados en grupos aprobados. |
| `eventos_grupo_tarjeta` | `id` | grupo, cambio de estado, responsable, motivo, JSON | Auditoría de grupos. |
| `cobertura_bancaria` | `id` | mes, cuenta, inicio/fin, documento, responsable | Extractos declarados como revisados. |
| `periodos` | `mes` | estado, cierre, responsable, motivo, diagnóstico JSON | Cierre mensual. |
| `eventos_periodo` | `id` | mes, acción, fecha, responsable, motivo, JSON | Trazabilidad de cierres y reaperturas. |

Las columnas `datos_json` contienen los campos normalizados de la entrada original; la réplica debe conservarlos aunque su tecnología no use JSON. Los importes procesados se almacenan como **enteros de centavos**, no como `float` de precisión binaria.

## 4. Relacionamiento lógico (simplificado)

```mermaid
erDiagram
    TERMINALES ||--o{ COBROS : orienta
    COBROS ||--o{ DECISIONES : recibe
    COBROS ||--o{ RESERVAS : ocupa
    MOVIMIENTOS ||--o| RESERVAS : reserva_individual
    COBROS ||--o| RESERVAS_GRUPO_COBROS : pertenece
    MOVIMIENTOS ||--o| RESERVAS_GRUPO_MOVIMIENTOS : pertenece
    GRUPOS_TARJETA ||--o{ RESERVAS_GRUPO_COBROS : agrupa
    GRUPOS_TARJETA ||--o{ RESERVAS_GRUPO_MOVIMIENTOS : agrupa
    CORTES_EFECTIVO ||--o{ ASIGNACIONES_EFECTIVO : recibe
    MOVIMIENTOS ||--o{ ASIGNACIONES_EFECTIVO : abona
    TRANSFERENCIAS_REPORTADAS ||--o{ ASIGNACIONES_TRANSFERENCIAS : recibe
    MOVIMIENTOS ||--o{ ASIGNACIONES_TRANSFERENCIAS : abona
    PERIODOS ||--o{ EVENTOS_PERIODO : audita
    PERIODOS ||--o{ COBERTURA_BANCARIA : evidencia
```

El diagrama refleja asociaciones lógicas; **no todas están declaradas como claves foráneas físicas**. Por ejemplo, `cobertura_bancaria.mes` es una asociación conceptual al periodo y puede registrarse antes de existir una fila de cierre.

## 5. Identificadores existentes

| Registro | Cálculo actual | Consecuencia |
|---|---|---|
| Movimiento bancario | `cuenta + fecha_operacion + numero_movimiento` | Si cambia un dato no clave, el ID permanece y la importación bloquea diferencias; cambiar un dato clave puede crear otro movimiento. |
| Cobro tarjeta | SHA-256 abreviado de fecha, sucursal, medio normalizado, importe, referencia, terminal, folio | No depende del orden de filas; cambiar cualquiera de esos atributos cambia el ID y puede crear un duplicado lógico. |
| Corte efectivo | SHA-256 abreviado de fecha, sucursal y folio | El importe puede cambiar sin cambiar el ID; se detecta discrepancia y se bloquea. Se necesitan folios para cortes indistinguibles. |
| Transferencia | SHA-256 abreviado de fecha, sucursal y folio si existe; sin folio se incluyen importe y referencias | Con folio, cambios de importe se detectan; sin folio, pueden cambiar la identidad. |
| Grupo tarjeta | SHA-256 abreviado de tipo y conjuntos ordenados de cobros y movimientos | Independiente del orden de selección. |

**Decisión pendiente MMD-DEC-01:** un ID permanente externo para cobros y un flujo de correcciones auditables **no existen actualmente**. No debe especificarse un `UPDATE` automático como si fuera función aprobada.

## 6. Invariantes de integridad

- `decisiones`: un cobro tiene a lo sumo una aprobación individual activa (índice parcial único). Un mismo par cobro-depósitos conserva su estado actual.
- `reservas`: un movimiento bancario no puede reservarse para dos cobros individuales porque `id_movimiento` es clave primaria.
- `reservas_grupo_cobros` / `reservas_grupo_movimientos`: impiden reutilizar los identificadores en varios grupos aprobados.
- Los motores de aprobación deben verificar **también** conflictos entre asignaciones individuales, grupales, efectivo y transferencias: las claves únicas aisladas no bastan para todos los cruces.
- Efectivo y transferencias admiten asignaciones **parciales**: suma de asignaciones por reporte ≤ importe reportado; suma por movimiento ≤ importe bancario disponible.
- Los movimientos aprobados y las decisiones históricas no se pierden por reimportar un CSV ni por generar otro Excel.
- `periodos.estado=CERRADO` impide las operaciones de escritura que el código protege por `exigir_abierto`; se requiere reapertura auditada.
- Aprobación/rechazo con reservas, vinculación, desvinculación, cierre y reapertura son operaciones **atómicas**: o se aplican completamente o no alteran la base.
- Las tablas de eventos son de auditoría: no deben borrarse para ocultar cambios, rechazos o anulaciones.

## 7. Importación versus actualización

| Caso | Comportamiento verificado |
|---|---|
| ID nuevo, datos válidos | Inserción. |
| ID existente, fila normalizada idéntica | Omisión sin duplicación. |
| ID existente, contenido distinto | Error y rechazo del lote afectado. |
| Duplicado dentro del CSV | Error por identificación indistinguible. |
| Cambio de datos que participan en la clave | Puede producir nuevo ID; no equivale a actualización. |
| Fila eliminada del CSV | Sigue existiendo en SQLite. |

La importación de varios archivos utiliza una transacción SQLite. El diseño debe evitar una importación parcial si cualquier fila del lote es inválida.

## 8. Conservación, auditoría y privacidad

Se han manejado datos financieros de empresa y posibles datos personales en referencias y descripciones bancarias. La aplicación debe preservar registros completos para comprobación, pero evitar mostrarlos fuera de los roles y equipos autorizados. Los ejemplos del repositorio documental serán sintéticos. La base de trabajo `datos/conciliacion.db` debe respaldarse de forma consistente; no sustituirla por una base de demostración al actualizar software.

### Control documental

| Versión | Fecha | Descripción |
|---|---|---|
| 0.1 | 20/12/2026 | Esquema lógico derivado de los módulos 1–7; documenta identidad y actualizaciones pendientes. |
