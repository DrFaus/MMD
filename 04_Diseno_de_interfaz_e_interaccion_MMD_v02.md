# Diseño de interfaz e interacción

**Proyecto:** MMD  
**Identificador:** MMD-UI-01 · **Versión:** 0.2 · **Fecha:** 20/12/2026  
**Estado:** Catálogo funcional con nueve bocetos visuales. Los bocetos representan la distribución de referencia, no capturas reales ni especificaciones de píxel.

## 1. Propósito

Definir pantallas, controles, información visible y acciones esperadas. La interfaz debe ser comprensible para un operador administrativo y mantener clara la diferencia entre **un cobro declarado**, **una coincidencia sugerida**, **una decisión aprobada** y **un depósito efectivamente acreditado**. El color, el tamaño exacto de un botón y el framework no definen la integridad del sistema.

## 2. Estructura general de escritorio

La implementación usa una ventana clásica de Windows con encabezado «Conciliación bancaria», selector de **Periodo de ventas** (`AAAA-MM`), botón **Actualizar**, botón **Respaldar base**, una franja de indicadores y una barra de **nueve pestañas**. Las pestañas no constituyen procesos independientes: comparten la misma base SQLite.

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ Conciliación bancaria                     [Respaldar base]                  │
│ Periodo de ventas [2026-10 ▼] [Actualizar]                                  │
│ Cobros: ... | Propuestas: ... | Aprobados: ... | Sin propuesta: ...         │
├──────────────────────────────────────────────────────────────────────────────┤
│ Inicio | Cobros | Tarjetas | Grupos | Efectivo | Transferencias |           │
│ Historial | Periodos | Excel                                               │
├──────────────────────────────────────────────────────────────────────────────┤
│                     Contenido de la pestaña activa                         │
│                                                                              │
│                     Datos · detalle · acciones                             │
├──────────────────────────────────────────────────────────────────────────────┤
│ Mensaje de operación / advertencia / error                                 │
└──────────────────────────────────────────────────────────────────────────────┘
```

Diagrama conceptual, **no captura de pantalla ni medida exacta**. La réplica puede reorganizar componentes si mantiene acciones, resultados y advertencias.

## 3. Catálogo de pantallas

Se incluyen **nueve paneles visuales** en [`paneles/`](paneles/README.md), uno por pestaña, en PNG y SVG editable. Los datos, nombres y cifras de las imágenes son **ficticios**. La especificación escrita prevalece si un rótulo o disposición del boceto resulta ambiguo.


| ID | Pestaña | Finalidad | Requisitos |
|---|---|---|---|
| UI-01 | Inicio | Elegir hasta cinco CSV, importar y ver resumen de contenido. | RF-01 a RF-06, RF-25 |
| UI-02 | Cobros | Ver todos los cobros de un periodo, incluidos los que no tienen propuesta. | RF-08, RF-09, RF-21 |
| UI-03 | Tarjetas | Ver propuestas básicas y evidencia, aprobar o rechazar. | RF-08, RF-09, RF-11 |
| UI-04 | Grupos | Revisar agregaciones y parcialidades de tarjetas; tomar decisiones. | RF-10, RF-11, RF-12 |
| UI-05 | Efectivo | Elegir un corte y un depósito, vincular/desvincular importes con evidencia. | RF-04, RF-13, RF-14 |
| UI-06 | Transferencias | Revisar reportes, buscar candidatos, aprobar parcialidades, rechazar o anular. | RF-05, RF-15, RF-16 |
| UI-07 | Historial | Consultar decisiones anteriores de tarjetas y su origen bancario. | RF-12, RF-21 |
| UI-08 | Periodos | Registrar cobertura, consultar diagnóstico, cerrar y reabrir. | RF-17 a RF-20 |
| UI-09 | Excel | Generar, localizar/abrir y registrar decisiones del reporte controlado. | RF-22, RF-23 |

## 4. UI-01 — Inicio e importación

![UI-01 — Boceto de Inicio](paneles/UI-01.png)

[SVG editable](paneles/UI-01.svg) · [PNG](paneles/UI-01.png)


**Campos:** rutas seleccionadas de `cobros_tarjeta.csv`, `movimientos_bancarios.csv`, `terminales.csv`, `efectivo.csv` y `transferencias_reportadas.csv`, cada una con botón **Examinar…**.  
**Acción:** **Importar archivos seleccionados**.  
**Resultado:** conteos de filas nuevas por familia, actualización de periodos e indicadores, o error que impida una importación incorrecta.  
**Advertencia:** no escribir directamente en el archivo SQLite ni presumir que editar el CSV actualiza registros anteriores.

Las rutas son de entrada; el usuario no necesita navegar dentro de `conciliacion.db` para utilizar el programa.

## 5. UI-02 — Cobros reportados

![UI-02 — Boceto de Cobros](paneles/UI-02.png)

[SVG editable](paneles/UI-02.svg) · [PNG](paneles/UI-02.png)


Tabla con **Venta, Sucursal, Tarjeta, Cobro y Situación**. Incluye cobros sin candidato, con importe cero o aprobados. Debe exhibir una advertencia visible: **«Sin propuesta» no equivale a depósito faltante confirmado**; puede faltar cobertura de extractos posteriores o información de la operación. La consulta no modifica decisiones.

## 6. UI-03 — Revisión de tarjetas

![UI-03 — Boceto de Tarjetas](paneles/UI-03.png)

[SVG editable](paneles/UI-03.svg) · [PNG](paneles/UI-03.png)


**Elementos:** tabla de propuestas con fecha de venta, sucursal, tipo de tarjeta, importe cobrado, importe bancario, fecha de depósito y estado; panel de **detalle de movimientos originales**; botones **Aprobar propuesta** y **Rechazar propuesta**.  
**Estados principales:** `Por verificar`, `Ambigua` y aprobación histórica en la vista correspondiente.  
**Reglas:** seleccionar una propuesta antes de actuar; comprobar el detalle bancario; mostrar aviso en ambiguas; una aprobación requiere volver a validar y reservar sin conflictos. Las propuestas son informativas hasta la confirmación explícita.

## 7. UI-04 — Grupos de tarjetas

![UI-04 — Boceto de Grupos](paneles/UI-04.png)

[SVG editable](paneles/UI-04.svg) · [PNG](paneles/UI-04.png)


Presenta agrupaciones avanzadas, su tipo, los cobros y depósitos participantes, importes y diferencias; permite **aprobar, rechazar y anular** cuando corresponda. Debe indicar que un depósito agrupado no puede reservarse simultáneamente en una conciliación individual. Las aprobaciones se registran con responsable y motivo conforme a las validaciones del motor.

## 8. UI-05 — Efectivo

![UI-05 — Boceto de Efectivo](paneles/UI-05.png)

[SVG editable](paneles/UI-05.svg) · [PNG](paneles/UI-05.png)


Muestra listado de cortes con importe esperado, vinculado, pendiente y situación; al seleccionar un corte muestra depósitos elegibles con saldo disponible. La persona indica **importe a vincular** y **evidencia/justificación**. Una vista permite consultar vinculaciones y **desvincular** las registradas. No debe existir un botón «Conciliar todo automáticamente» para efectivo, dado que el banco no garantiza sucursal de origen.

## 9. UI-06 — Transferencias

![UI-06 — Boceto de Transferencias](paneles/UI-06.png)

[SVG editable](paneles/UI-06.svg) · [PNG](paneles/UI-06.png)


Permite seleccionar una transferencia reportada, consultar candidatos, ver **evidencia y ambigüedad**, solicitar **mostrar todos** cuando se desea revisar también los rechazados, indicar importe y responsable y ejecutar **Aprobar, Rechazar o Anular** según el contexto. Las asignaciones parciales deben mostrar cuánto se ha aplicado y qué saldo está pendiente. La vista bancaria no debe mezclar transferencias recibidas con salidas.

## 10. UI-07 — Historial

![UI-07 — Boceto de Historial](paneles/UI-07.png)

[SVG editable](paneles/UI-07.svg) · [PNG](paneles/UI-07.png)


Tabla de decisiones de tarjetas con cobro, depósito(s), decisión, periodo, sucursal, importe y fecha. Al seleccionar una fila aparece detalle de movimientos bancarios. Un historial no equivale a un listado de propuestas por aprobar: **puede contener rechazos**.

## 11. UI-08 — Periodos

![UI-08 — Boceto de Periodos](paneles/UI-08.png)

[SVG editable](paneles/UI-08.svg) · [PNG](paneles/UI-08.png)


Presenta diagnóstico de cobertura por cuenta, intervalos revisados y faltantes; dispone de captura de **cuenta, inicio, fin, documento y responsable**, registro de cobertura y sección de **cierre/reapertura** con responsable y motivo. Botones de cierre **sin pendientes**, cierre **con pendientes** y **reabrir** deben confirmar reglas de MMD-FUN-01 antes de ejecutar.

## 12. UI-09 — Excel

![UI-09 — Boceto de Excel](paneles/UI-09.png)

[SVG editable](paneles/UI-09.svg) · [PNG](paneles/UI-09.png)


Permite generar el libro del mes seleccionado, abrir el archivo y registrar en SQLite decisiones previamente ingresadas en la hoja de revisión permitida. Debe alertar si se reemplazará un Excel que exista, asegurar respaldo apropiado y evitar perder decisiones sin registrar.

## 13. Comportamientos transversales

- Los controles de selección no suponen aprobación; guardar o aprobar son acciones explícitas.
- Después de una operación exitosa, actualizar indicadores y la vista pertinente; en caso de error, conservar el contexto para corregir.
- Mostrar importes legibles con dos decimales, fechas identificables y referencias completas cuando el usuario esté autorizado.
- Las operaciones irreversibles o de gran impacto deben informar consecuencias antes de confirmarse.
- En pantallas administrativas, la evidencia debe estar disponible sin depender exclusivamente del color del estado.
- La interfaz no debe ejecutar SQL de aprobación como sustituto del servicio; delega en reglas verificables.

## 14. Propuestas de interfaz NO implementadas

**UI-P01:** listado de conflictos de importación con comparación «dato anterior / dato propuesto».  
**UI-P02:** búsqueda manual guiada de movimientos para cobros sin propuesta, con justificación y validaciones cruzadas.  
**UI-P03:** permisos por perfil y bitácora de usuario autenticado.  
Estas ideas necesitan definición y aprobación antes de incorporarse a una reconstrucción estrictamente equivalente.

### Control documental

| Versión | Fecha | Descripción |
|---|---|---|
| 0.1 | 20/12/2026 | Inventario de nueve pestañas, información visible y acciones principales. |
| 0.2 | 20/12/2026 | Nueve paneles visuales de referencia en PNG y SVG, enlaces desde cada sección. |
