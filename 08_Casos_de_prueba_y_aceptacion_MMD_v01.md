# Plan de pruebas y criterios de aceptación

**Proyecto:** MMD  
**Identificador:** MMD-PRU-01 · **Versión:** 0.1 · **Fecha:** 20/12/2026  
**Estado:** Propuesta de pruebas de aceptación derivada de reglas existentes. **No se declara que todas hayan sido ejecutadas con éxito.**

## 1. Principio

Una prueba debe poder repetirse sin datos reales, preferentemente con una **base SQLite temporal e independiente**. Comparar entradas, registros insertados, decisiones, saldos y eventos. No basta con que aparezca un mensaje de éxito o un Excel visualmente correcto.

## 2. Inventario de casos

| ID | Funcionalidad / requisito | Entrada o situación sintética | Resultado esperado |
|---|---|---|---|
| CP-01 | RF-02, RF-06 | Importar dos veces exactamente el mismo CSV de cobros válidos. | Segundo lote no agrega nuevos cobros; IDs y cantidades no cambian. |
| CP-02 | RF-03, RF-06 | Importar dos veces movimientos bancarios válidos, con mismos identificadores y contenido. | Segundo lote omite registros, sin duplicados. |
| CP-03 | RF-06 | Añadir una fila genuinamente nueva al CSV y reimportar. | Se inserta solo la fila nueva. |
| CP-04 | RF-06 | Mismo ID bancario con diferente importe o descripción. | Error; el registro anterior no se altera. |
| CP-05 | RF-06 | Cambiar importe de cobro que forma parte del hash. | Detectar que puede insertarse un cobro con nuevo ID: documentar riesgo; **no considerarlo actualización**. |
| CP-06 | RF-02, RF-06 | Dos cobros indistinguibles en un único CSV. | Rechazo y explicación de necesidad de folio identificador real. |
| CP-07 | RF-02–RF-06 | CSV con fecha inválida, columna faltante o importe de tres decimales. | Rechazo y reversión de cualquier inserción parcial del lote. |
| CP-08 | RF-08 | Venta de tarjeta el día 1; depósito compatible el día 3, exacto en importe. | Propuesta por verificar, **sin aprobación automática**. |
| CP-09 | RF-08 | Venta día 1; depósito compatible día 6 (fuera de 1–4). | No hay propuesta básica por ese movimiento. |
| CP-10 | RF-08, RF-09 | Dos movimientos o ventas que producen candidatos incompatibles. | Estado de ambigüedad; no aprobación automática. |
| CP-11 | RF-11 | Intentar aprobar dos cobros individuales usando el mismo depósito íntegro. | Segunda aprobación rechazada; reserva original preservada. |
| CP-12 | RF-10 | Dos cobros cuya suma coincide exactamente con un depósito compatible. | Propuesta avanzada de depósito agrupado, pendiente de decisión. |
| CP-13 | RF-10 | Una venta con dos depósitos parciales cuya suma coincide. | Propuesta avanzada de depósitos parciales, pendiente de decisión. |
| CP-14 | RF-10, RF-11 | Grupo intenta usar depósito ya reservado individualmente. | Aprobación del grupo rechazada por conflicto. |
| CP-15 | RF-04 | Corte con bruto 1 200, fondo 200, esperado 900 (MXN ficticios). | Importación rechazada; esperado correcto sería 1 000. |
| CP-16 | RF-13 | Corte esperado 1 000, depósito efectivo 600 y otro 400, evidencia válida. | Dos vínculos; total cubierto, pendiente cero. |
| CP-17 | RF-13 | Intento de vincular 700 a depósito con saldo disponible 600. | Rechazo y saldos sin cambios. |
| CP-18 | RF-14 | Desvincular asignación de efectivo existente. | Se libera saldo y se registra evento de desvinculación. |
| CP-19 | RF-15 | Transferencia reportada y abono SPEI exacto, fecha dentro de -1 a +7. | Candidato visible, sin aprobación automática. |
| CP-20 | RF-16 | Transferencia 1 000, aprobar 600 y luego 400 con saldos comprobados. | Dos asignaciones válidas; pendiente cero; auditoría. |
| CP-21 | RF-16 | Intentar asignar más del saldo bancario disponible a transferencias. | Operación rechazada, sin doble utilización. |
| CP-22 | RF-17 | Registrar cobertura parcial que deja sin extractos días de acreditación de fin de mes. | Diagnóstico informa intervalos incompletos. |
| CP-23 | RF-19 | Intentar cerrar mes sin cobertura completa. | Cierre rechazado. |
| CP-24 | RF-19 | Cobertura completa con pendientes y cierre sin pendientes. | Cierre rechazado. |
| CP-25 | RF-19 | Cobertura completa con pendientes, responsable y justificación suficiente. | Cierre con pendientes posible; importe pendiente se conserva. |
| CP-26 | RF-20 | Reabrir periodo cerrado con responsable y motivo válido. | Estado abierto y evento de reapertura preservado. |
| CP-27 | RF-22 | Generar Excel de un periodo válido. | Hojas de supervisión, valores comprobables y fórmulas presentes. |
| CP-28 | RF-23 | Modificar fecha, sucursal o importe original en Excel e intentar registrar aprobación. | Rechazo de la decisión; origen no alterado. |
| CP-29 | RF-23 | Registrar decisión válida desde Excel y volver a registrarla. | No duplica efectos ni reservas; auditoría coherente. |
| CP-30 | RF-24 | Crear respaldo y abrir copia de prueba aislada. | Base consistente, conserva registros y eventos. |
| CP-31 | RF-18 | Mes con cobros sin propuesta por falta de extracto posterior. | Mostrar «Sin propuesta» o «cobertura insuficiente», no «faltante confirmado». |
| CP-32 | RF-21 | Navegar por nueve pestañas con un mes seleccionado. | Vistas coherentes del mismo periodo y fuente de datos. |

## 3. Pruebas cruzadas indispensables

**Integridad entre módulos:** un mismo movimiento no debe destinarse simultáneamente a tarjetas individuales, grupos, efectivo y transferencias de forma incompatible. Probar cruces en ambos órdenes, especialmente parcialidades y operaciones que liberan reservas.

**Transacciones y concurrencia:** forzar un error tras validar algunas filas y comprobar que no quedan inserciones a medias. En operaciones con saldo, simular solicitudes sucesivas y concurrentes cuando sea viable. Evitar `SELECT` seguido de escritura sin bloqueo o nueva verificación de saldo.

**Identidad de CSV:** reordenar filas no debe cambiar identificadores estables. Cambiar datos no clave de movimiento debe detectar conflicto. Cambiar datos clave debe tratarse como evento potencialmente distinto, no como corrección exitosa.

**Fin de mes:** registrar venta el 31 de un mes y depósito el 2 del siguiente. La consulta del mes de venta debe encontrar el candidato si el extracto y las reglas lo permiten; el cierre debe comprobar cobertura posterior adecuada.

**Exactitud de dinero:** utilizar importes con centavos y sumas que podrían resultar incorrectas con `float` binario. Verificar igualdad con centavos o `Decimal`.

## 4. Prueba de operación con la empresa

Preparar al menos un periodo representativo con datos reales **dentro del entorno autorizado**, y registrar:

| Variable | Medición requerida |
|---|---|
| Tiempo con proceso anterior | Tiempo total para conciliar el periodo con el procedimiento previo. |
| Tiempo con MMD | Importación + revisión + aprobación + elaboración de informe. |
| Cobros y cortes importados | Conteos validados contra originales. |
| Propuestas correctas / incorrectas | Confirmadas mediante evidencia bancaria. |
| Casos sin propuesta | Clasificar por falta de cobertura, referencia, demora, agrupación u otra causa. |
| Pendientes reales | Distinguir pendiente documental de importe no acreditado comprobado. |
| Intervenciones manuales | Número y tiempo de revisiones y correcciones. |

**Criterio de aprobación operativa:** documentar resultados, revisar incidencias y obtener aceptación del responsable de la empresa. Este documento no presume que la validación ya ocurrió.

## 5. Evidencias y registro sugerido

Para cada CP, conservar: fecha, versión del código, base de prueba, datos de entrada sintéticos, pasos reproducibles, resultado esperado, resultado observado, archivo o captura de evidencia y estado (`PENDIENTE`, `APROBADO`, `FALLÓ`, `NO APLICA`). No poner cuentas ni identidades de clientes en repositorios públicos.

## 6. Vinculación con pruebas existentes

**Ejecución de referencia realizada el 20/12/2026:** en una carpeta temporal que contenía copias de los módulos Python, se ejecutó:

```powershell
python -m unittest -v pruebas_sqlite pruebas_conciliacion pruebas_efectivo pruebas_transferencias pruebas_avanzadas pruebas_periodos pruebas_presentacion
```

**Resultado observado:** `Ran 52 tests ... OK` (52 pruebas superadas). La ejecución utilizó las bases temporales o en memoria definidas por esas pruebas, sin escribir sobre la base operativa. Esta comprobación respalda parcialmente las reglas de importación, propuestas, asignaciones, reservas, periodos y presentación; **no cubre todos los casos CP, ni equivale a una prueba de aceptación empresarial**. No se incluyeron en esta corrida `pruebas_interfaz.py` ni una inspección humana del funcionamiento de las ventanas Tkinter.

El paquete contiene pruebas `pruebas_basicas.py`, `pruebas_conciliacion.py`, `pruebas_sqlite.py`, `pruebas_efectivo.py`, `pruebas_transferencias.py`, `pruebas_avanzadas.py`, `pruebas_periodos.py`, `pruebas_interfaz.py` y `pruebas_presentacion.py`. Estas pruebas ayudan a verificar componentes, pero **no se consideran equivalentes automáticamente a todos los CP anteriores**. Se requiere una matriz de cobertura y ejecución explícita.

### Control documental

| Versión | Fecha | Descripción |
|---|---|---|
| 0.1 | 20/12/2026 | Primera propuesta de 32 pruebas de aceptación y plan de validación operacional. |
