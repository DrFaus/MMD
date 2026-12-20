# Contratos de entrada, normalización y reportes

**Proyecto:** MMD  
**Identificador:** MMD-IO-01 · **Versión:** 0.1 · **Fecha:** 20/12/2026  
**Estado:** Contratos derivados de `sistema_sqlite.py`, importadores especializados y generadores Excel.

## 1. Principio de intercambio

La fuente habitual de datos es un CSV externo. La aplicación valida los registros, los normaliza y los incorpora a SQLite. Una nueva exportación de Excel proviene de SQLite y del motor de conciliación. **El archivo CSV no es una tabla SQLite sincronizada**. Las hojas de Excel generadas no deben utilizarse como fuente de nuevas ventas o movimientos bancarios.

Codificación: **UTF-8 o UTF-8 con BOM**; delimitador CSV estándar coma; primera fila con los encabezados indicados. Fechas: `AAAA-MM-DD`; importes: hasta dos decimales, con punto decimal, sin símbolos monetarios ni separadores de miles; terminales, números y referencias como texto.

## 2. Archivo `terminales.csv`

| Columna | Obligatoria | Significado / validación |
|---|---|---|
| `terminal` | Sí | Identificador textual de la terminal, no vacío. |
| `sucursal` | Sí | Sucursal a la que corresponde, no vacía. |

Si una terminal existente aparece con otra sucursal, el importador detiene la carga para evitar alterar la interpretación histórica. Un nuevo mapeo no debe inventarse sin evidencia.

## 3. Archivo `cobros_tarjeta.csv`

| Columna | Obligatoria para importar | Significado / advertencia |
|---|---|---|
| `fecha_venta` | Sí | Fecha del cobro reportado. |
| `sucursal` | Sí | Identificación textual de la sucursal. |
| `medio_pago` | Sí | Tarjeta crédito/débito; se normaliza. |
| `importe_cobrado` | Sí | Importe exacto; puede existir cero en registros de entrada, sin generar depósito conciliado. |
| `referencia` | No | Evidencia adicional cuando realmente consta. |
| `terminal` | No | Permite exigir una terminal particular al buscar depósitos. |
| `folio_corte` | No | Diferencia cobros que de otra manera serían indistinguibles. |

El sistema normaliza estos siete campos y utiliza su combinación para calcular una huella `id_cobro`. **El importe sí interviene en la identidad**: cambiarlo puede crear otro ID; no constituye corrección automática.

Ejemplo ficticio de encabezado y fila, exclusivamente didáctico:

```csv
fecha_venta,sucursal,medio_pago,importe_cobrado,referencia,terminal,folio_corte
2026-10-29,Sucursal DEMO,Tarjeta débito,1250.00,REF-DEMO-001,TERM-DEMO-01,CORTE-DEMO-10
```

## 4. Archivo `movimientos_bancarios.csv`

| Columna | Obligatoria para importar | Uso |
|---|---|---|
| `cuenta` | Sí | Cuenta bancaria; parte del ID. |
| `fecha_operacion` | Sí | Fecha de operación; parte del ID. |
| `fecha_banco` | Sí | Fecha del registro/abono bancario y criterio de búsqueda. |
| `numero_movimiento` | Sí | Número del movimiento; parte del ID. |
| `descripcion` | Sí como columna | Texto de clasificación; puede contener datos financieros o personales. |
| `codigo_transaccion` | Sí como columna | Código usado para clasificar. |
| `deposito` | Sí como columna | Abono, vacío o cantidad; se normaliza si no vacío. |
| `retiro` | Sí como columna | Cargo, vacío o cantidad; se normaliza si no vacío. |
| `referencia_banco` | No | Posible evidencia. |
| `codigo_sucursal_banco` | No | Dato conservado. |
| `saldo` | No | Dato bancario de referencia. |
| `moneda` | No | Dato bancario de referencia. |
| `descripcion_detallada` | No | Texto de evidencia y clasificación. |
| `cheque` | No | Dato bancario de referencia. |

**Clave actual:** `cuenta|fecha_operacion|numero_movimiento`. La fuente original puede contener cargos y depósitos; no se deben eliminar filas arbitrariamente para «limpiar» los datos. Una clave repetida dentro del mismo CSV provoca error, y la repetición exacta entre cargas se omite.

Ejemplo de encabezado con solo las columnas obligatorias:

```csv
cuenta,fecha_operacion,fecha_banco,numero_movimiento,descripcion,codigo_transaccion,deposito,retiro
CTA-DEMO,2026-10-30,2026-10-30,MOV-DEMO-01,ABONO DE PRUEBA,60,1250.00,0.00
```

El uso del código `60` es **específico de la clasificación del piloto**; la fila es sintética y no debe utilizarse como evidencia bancaria.

## 5. Archivo `efectivo.csv`

| Columna | Obligatoria en el importador actual | Significado |
|---|---|---|
| `fecha_corte` | Sí | Fecha del corte. |
| `sucursal` | Sí | Sucursal responsable. |
| `folio_corte` | Sí como columna | Identificador del corte; debería distinguir cortes del mismo día/sucursal. |
| `efectivo_bruto` | Sí | Efectivo contabilizado antes de fondo fijo. |
| `fondo_fijo` | Sí | Importe separado de caja. |
| `importe_esperado` | Sí | Debe ser igual a bruto menos fondo. |
| `observaciones` | Sí como columna | Aclaraciones y evidencia de preparación. |

La clave utiliza fecha, sucursal y folio, por lo que el folio es crítico cuando existen varios cortes semejantes. El depósito efectivo bancario no se asocia automáticamente a una sucursal.

```csv
fecha_corte,sucursal,folio_corte,efectivo_bruto,fondo_fijo,importe_esperado,observaciones
2026-10-29,Sucursal DEMO,CORTE-EF-01,1500.00,200.00,1300.00,Ejemplo ficticio
```

## 6. Archivo `transferencias_reportadas.csv`

| Columna | Obligatoria para importar | Significado |
|---|---|---|
| `fecha_reporte` | Sí | Fecha del reporte por sucursal. |
| `sucursal` | Sí | Origen del reporte. |
| `importe` | Sí | Importe positivo. |
| `referencia` | No | Referencia del reportante si consta. |
| `clave_rastreo` | No | Clave de rastreo si consta. |
| `folio` | No | Recomendado para conservar identidad al corregir otros atributos. |
| `observaciones` | No | Notas de evidencia. |

Las referencias cortas, vacías o triviales no prueban identidad. En la implementación de referencia, un folio disponible estabiliza la clave; sin folio, importe y referencias intervienen en la huella.

```csv
fecha_reporte,sucursal,importe,referencia,clave_rastreo,folio,observaciones
2026-11-03,Sucursal DEMO,850.00,REF-DEMO,CLAVE-DEMO,FOL-DEMO,Ejemplo ficticio
```

## 7. Reglas de importación comunes

- Si falta una columna obligatoria, detener y explicar cuál falta.
- Normalizar fechas e importes, pero no inventar identificadores, folios o referencias ausentes.
- Detectar duplicados dentro del archivo; comprobar ID y contenido frente a SQLite.
- Conservar el original completo en datos JSON normalizados; la aplicación no debe alterar el archivo CSV origen.
- Verificar que el periodo objetivo esté abierto antes de insertar una fila nueva.
- Retornar conteos de **nuevos registros** por tipo. La implementación no expone todavía un desglose por fila de repetidos o conflictos.
- No considerar que eliminar una fila del archivo implica una operación de borrado en SQLite.

## 8. Resultados Excel

El libro principal se genera desde la información de SQLite. La implementación completa incorpora un conjunto de hojas; algunas solo aparecen en circunstancias específicas, según módulos activos o si el mes no contiene cobros de tarjeta.

| Conjunto | Hojas de referencia identificadas en el código |
|---|---|
| Tarjetas y resumen base | `RESUMEN`, `ELECTRONICOS PEND`, `REVISION`, `ASIGNACIONES`, `DEPOSITOS TARJETA`, `MOVIMIENTOS BANCO`, `CATALOGOS`, `GUIA` |
| Historial individual | `HISTORIAL`, `RESERVAS` |
| Grupos avanzados | `ASIGNACIONES GRUPOS`, `HISTORIAL GRUPOS`, `COMISIONES TARJETA`, `EVENTOS GRUPOS` |
| Efectivo | `ASIGNACIONES EFECTIVO`, `DEPOSITOS EFECTIVO`, `EFECTIVO PEND`, `RESUMEN GENERAL` |
| Transferencias | `ASIGNACIONES TRANSFER`, `TRANSFERENCIAS PEND`, `DEPOSITOS TRANSFER`, `RECHAZOS TRANSFER` |
| Periodo | `CONTROL PERIODO` |

**Fórmulas reales:** ciertas hojas incluyen celdas calculadas. No asumir que sus resultados almacenados en caché están actualizados antes de que Excel recalcule; la lógica de aprobación en SQLite usa datos originales y verificaciones propias.

### Registro de decisiones desde Excel

El módulo de importación de revisiones lee decisiones de la hoja `ELECTRONICOS PEND` y acepta exclusivamente `Aprobar`, `Rechazar` o sin decisión (`Pendiente`); comprueba los campos originales antes de guardar. El diseño de reconstrucción debe documentar la ubicación exacta de las columnas usadas, o usar un contrato por encabezados formalizado y probado, **sin aceptar archivos arbitrarios**.

## 9. Confidencialidad

Los extractos reales pueden identificar cuentas y terceros. Los archivos de capacitación, los CSV de demostración de este paquete y las pruebas deben usar datos sintéticos. Evitar subir `conciliacion.db`, CSV reales o Excel originales a un repositorio de código sin autorización específica y controles de seguridad.

### Control documental

| Versión | Fecha | Descripción |
|---|---|---|
| 0.1 | 20/12/2026 | Contratos de cinco CSV y catálogo de hojas Excel derivados del código. |
