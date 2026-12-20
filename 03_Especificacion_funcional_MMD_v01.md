# Especificación de requisitos funcionales

**Proyecto:** MMD  
**Identificador:** MMD-FUN-01 · **Versión:** 0.1 · **Fecha:** 20/12/2026  
**Estado:** Referencia funcional del comportamiento implementado en módulos 1–7, pendiente de aceptación empresarial. Las mejoras futuras están marcadas como propuestas.

## 1. Propósito y precedencia

Describir **qué debe observar la persona usuaria**, con independencia de cómo se programe. MMD-VIS-01 justifica el proyecto; MMD-DAT-01 regula identidad y persistencia; MMD-IO-01 define archivos; MMD-UI-01 define las pantallas; MMD-PRU-01 define pruebas. Las reglas de este documento prevalecen sobre sus representaciones gráficas.

## 2. Inventario de requisitos

| ID | Objetivo | Requisito observable | Estado |
|---|---|---|---|
| RF-01 | OBJ-01 | Importar terminales desde CSV y asociarlas a sucursal, sin cambiar una asociación existente silenciosamente. | Verificado |
| RF-02 | OBJ-01 | Importar cobros de tarjetas con validaciones de fecha, tipo de pago, importe y duplicidad. | Verificado |
| RF-03 | OBJ-01 | Importar movimientos bancarios completos, incluyendo abonos y cargos. | Verificado |
| RF-04 | OBJ-01 | Importar cortes de efectivo y verificar `bruto – fondo = esperado`. | Verificado |
| RF-05 | OBJ-01 | Importar transferencias reportadas por sucursales. | Verificado |
| RF-06 | OBJ-01, OBJ-05 | Reimportar sin duplicar filas idénticas y bloquear conflictos por mismo ID. | Verificado |
| RF-07 | OBJ-02 | Clasificar movimientos bancarios por tipo, preservando la evidencia original. | Verificado; dependiente del formato bancario |
| RF-08 | OBJ-02 | Buscar coincidencias exactas de tarjetas en una ventana configurable y mostrar motivos. | Verificado |
| RF-09 | OBJ-02 | Señalar propuestas ambiguas y casos sin propuesta sin afirmar pago o faltante. | Verificado |
| RF-10 | OBJ-02, OBJ-03 | Proponer agrupaciones avanzadas, sin aprobarlas automáticamente. | Verificado |
| RF-11 | OBJ-03, OBJ-05 | Aprobar o rechazar tarjetas de forma controlada y reservar movimientos aprobados. | Verificado |
| RF-12 | OBJ-03, OBJ-05 | Registrar cambios de decisión y eventos históricos; respetar aprobaciones previas. | Verificado |
| RF-13 | OBJ-03 | Mostrar cortes de efectivo, depósitos elegibles y saldos pendientes; vincular importes manualmente con evidencia. | Verificado |
| RF-14 | OBJ-03, OBJ-05 | Desvincular efectivo y conservar registro de lo ocurrido. | Verificado |
| RF-15 | OBJ-03 | Buscar candidatos de transferencias, incluyendo coincidencia de referencia, importe y fecha. | Verificado |
| RF-16 | OBJ-03, OBJ-05 | Aprobar asignaciones parciales de transferencias y permitir rechazo o anulación auditada. | Verificado |
| RF-17 | OBJ-04 | Registrar cobertura comprobada del estado de cuenta por fecha y cuenta. | Verificado |
| RF-18 | OBJ-04, OBJ-05 | Diagnosticar incidencias de cobertura y pendientes de tarjetas, efectivo y transferencias. | Verificado |
| RF-19 | OBJ-05 | Cerrar el periodo si se cumplen condiciones, o cerrar con pendientes mediante justificación. | Verificado |
| RF-20 | OBJ-05 | Reabrir periodos cerrados registrando responsable, motivo e historial. | Verificado |
| RF-21 | OBJ-06 | Consultar cobros, propuestas, grupos, efectivo, transferencias, historial y periodos desde interfaz. | Verificado |
| RF-22 | OBJ-06 | Generar Excel de revisión con datos, fórmulas, asignaciones y eventos. | Verificado |
| RF-23 | OBJ-06, OBJ-05 | Registrar en SQLite decisiones de tarjeta tomadas en el Excel controlado, validando datos originales. | Verificado |
| RF-24 | OBJ-05 | Crear respaldos consistentes de SQLite. | Verificado |
| RF-25 | OBJ-01, OBJ-05 | Informar el total de filas nuevas importadas y errores de entrada. | Verificado |
| RF-26 | OBJ-01 | Modificar cobros ya importados por ID permanente, manteniendo historial y sin duplicados lógicos. | **Propuesta, NO implementado** |
| RF-27 | OBJ-01 | Mostrar en importación nuevos, omitidos, conflictos y correcciones autorizadas por fila. | **Propuesta, NO implementado** |

## 3. Reglas de importación y normalización

**RN-01 — Fuentes.** El programa recibe cinco tipos de CSV normalizados (véase MMD-IO-01). Los originales son evidencia externa: el programa no debe alterar su contenido. Los archivos de resultados o diagnósticos no sustituyen a los de entrada.

**RN-02 — Atomicidad e identidad.** Cada importación es transaccional. Un ID inexistente se inserta; un ID existente con datos idénticos se omite; un ID existente con contenido diferente provoca error; dos filas indistinguibles en el mismo lote se rechazan. El hecho de que un archivo se llame igual no constituye la identidad del registro.

**RN-03 — Fechas y dinero.** Las fechas se aceptan normalizadas `AAAA-MM-DD`; los importes no usan símbolo de moneda ni separadores de millares; se aceptan hasta dos decimales. Se almacena dinero en centavos exactos. Identificadores, referencias y folios se tratan como texto para preservar ceros iniciales.

**RN-04 — Corrección no implementada.** Cambiar una fila ya importada no significa sincronizarla; si cambian atributos que forman el ID puede nacer un registro distinto. Borrar la fila de un CSV no borra su copia en SQLite. Las correcciones requieren atención manual fuera del flujo corriente; ver MMD-DEC-01.

**RN-05 — Periodos.** La inserción de nuevos datos en un periodo declarado cerrado debe impedirse; no se reescribe la historia para incorporar un CSV de otro mes. Para depósitos de una venta del final de mes, los movimientos del siguiente mes también deben importarse.

## 4. Tarjetas: candidatos y decisiones

**RN-06 — Tipos y clasificación.** Los cobros se normalizan a tarjeta de crédito o débito. Solo se pueden considerar depósitos que el clasificador reconoce como `deposito_tarjeta` y para los que se identifica sucursal/medio compatibles. La implementación original utiliza reglas basadas en códigos, terminales y descripciones de un banco concreto; se debe adaptar al cambiar de banco.

**RN-07 — Plazo.** La búsqueda básica utiliza **días naturales desde la venta**: mínimo 1 día y máximo 4 días para cada día de la semana, parámetros actuales en `conciliar_tarjetas.py`. La configuración por día permite otros valores en una revisión autorizada. No se consideran automáticamente operaciones fuera de la ventana.

**RN-08 — Exactitud básica.** Para una venta, se evalúa cada fecha bancaria de la ventana; se agrupan depósitos de **una misma fecha, sucursal y medio** y se solicita igualdad exacta entre suma depositada e importe reportado. Si la venta identifica terminal, se exige la misma terminal. Las referencias pueden elevar la fuerza de la evidencia, pero nunca justifican aprobación automática.

**RN-09 — Estados.** Una operación puede aparecer como propuesta por verificar, ambigua, aprobada históricamente, sin propuesta, sin cobertura posterior u otros estados de validación. Una coincidencia de importe no prueba origen. Los movimientos previamente aprobados o reservados no deben proponerse de nuevo como libres.

**RN-10 — Grupos avanzados.** Se consideran dos patrones: `DEPOSITO_AGRUPADO` (varios cobros ↔ un depósito) y `DEPOSITOS_PARCIALES` (un cobro ↔ varios depósitos), siempre bajo controles de fechas, importes y ocupación de registros. La implementación actual limita las búsquedas a **4 cobros por grupo, 3 depósitos parciales, 18 opciones por cobro o depósito y 600 propuestas mostradas**; son límites técnicos, no una regla comercial permanente. Comisiones: se examinan por separado; no se descuentan silenciosamente para hacer cuadrar una propuesta.

**RN-11 — Revisión y aprobación.** La persona revisora debe examinar importes, fechas, origen, referencias disponibles y evidencia externa antes de aprobar. La decisión es transaccional y preserva las reservas e historial. Un movimiento no puede utilizarse dos veces en aprobaciones incompatibles. La aprobación previa solo cambia mediante una operación válida y auditada.

## 5. Efectivo

**RN-12 — Validación de corte.** Un corte identifica sucursal, fecha, folio y tres valores: efectivo bruto, fondo fijo e importe esperado. Debe cumplirse `efectivo_bruto – fondo_fijo = importe_esperado` sin importes negativos. Los cortes indistinguibles necesitan folios reales diferenciadores.

**RN-13 — Vinculación manual.** El banco no informa de manera suficientemente confiable la sucursal del depósito de efectivo. MMD **no debe proponer ni aprobar automáticamente** su correspondencia. La persona selecciona depósito elegible, importe positivo y evidencia/justificación. El depósito no puede ser anterior al corte; el saldo asignado no puede superar importe esperado ni depósito disponible.

**RN-14 — Parcialidad y anulación.** Un corte puede cubrirse con varias asignaciones y un depósito puede estar aplicado parcialmente a distintos cortes según disponibilidad y evidencia. Desvincular exige proceso controlado y conserva evento de auditoría. Los depósitos de efectivo no deben cruzarse con reservas de tarjetas o transferencias.

## 6. Transferencias recibidas

**RN-15 — Origen y clasificación.** La fuente reportada por la sucursal se compara contra movimientos **de abono** identificados como transferencia recibida por el clasificador. En el formato original, `codigo_transaccion=3`, depósito positivo y retiro cero; no se consideran traspasos o salidas como ingresos.

**RN-16 — Ventana y búsqueda.** Se consideran movimientos desde **1 día antes hasta 7 días después** de la fecha reportada (`DIAS_ANTES=1`, `DIAS_DESPUES=7`). Se priorizan referencias normalizadas, importe exacto y proximidad temporal. El algoritmo limita la lista a 150 candidatos y señala ambigüedad. Un candidato rechazado puede excluirse de las propuestas habituales hasta que se solicite mostrar todos.

**RN-17 — Aprobación parcial.** Una transferencia puede corresponder a uno o varios depósitos, y el saldo de un movimiento puede aplicarse parcialmente cuando las reglas y evidencias lo permiten. Aprobar requiere responsable y justificación/evidencia suficiente. Los saldos se comprueban de nuevo al guardar. Rechazos y anulaciones se registran con responsable y motivo.

## 7. Cobertura de extractos y control de periodos

**RN-18 — Cobertura no inferida.** La presencia de movimientos fechados no demuestra que se dispone del extracto completo. La persona debe registrar documento de respaldo, cuenta, intervalo real revisado y responsable. Un mes con ventas al final debe comprobar cobertura de los días posteriores requeridos para acreditación (configuración actual: máximo 4 días).

**RN-19 — Diagnóstico.** Se informa sobre cuentas e intervalos faltantes, cobros de tarjeta pendientes de aprobación, efectivo no vinculado y transferencias pendientes. Los reportes no deben llamar «faltante definitivo» a un registro pendiente sin prueba bancaria.

**RN-20 — Cierre.** No se cierra sin registros ni sin cobertura requerida y confirmada. Un cierre sin pendientes exige que no existan importes pendientes. El cierre **con** pendientes exige responsable y justificación de al menos 12 caracteres; registra modo y diagnóstico. El cierre no transforma pendientes en conciliados.

**RN-21 — Reapertura.** Solo es válida sobre un periodo cerrado, con responsable y motivo de al menos 12 caracteres. Se preservan eventos y diagnóstico previo.

## 8. Reportes, interacción y auditabilidad

**RN-22 — Interfaz.** La aplicación permite seleccionar periodo, actualizar consultas, importar CSV, revisar cobros sin propuesta, aprobar/rechazar tarjetas, evaluar grupos, gestionar efectivo, transferencias, historial, cobertura y Excel. El estado mostrado debe distinguir «propuesto», «aprobado» y «pendiente».

**RN-23 — Excel.** Se genera desde SQLite y resultados calculados, con fórmulas editables para supervisión. En la hoja controlada de decisiones de tarjetas se admiten `Aprobar` y `Rechazar`. Antes de registrar desde Excel se verifican identificadores, fecha, sucursal, referencia, importe y medio; no se acepta que el Excel altere originales.

**RN-24 — Respaldo.** Antes de importar lotes importantes se recomienda respaldo consistente de SQLite y conservación de originales. Un respaldo nunca debe sobrescribir inadvertidamente una base con actividad real.

## 9. Priorización y límites de reconstrucción

La réplica funcional debe cubrir RF-01 a RF-25, preservando reglas RN-01 a RN-24, **con pruebas antes de la operación real**. RF-26 y RF-27 no forman parte de la equivalencia estricta y se documentan por separado. La seguridad de acceso, rendimientos y otros atributos se detallan en MMD-RNF-01.

### Control documental

| Versión | Fecha | Descripción |
|---|---|---|
| 0.1 | 20/12/2026 | Consolidación inicial de reglas verificadas, ventanas, decisiones, importaciones y límites. |
