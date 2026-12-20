# Visión y alcance del producto

**Proyecto:** MMD — Sistema de conciliación bancaria  
**Identificador:** MMD-VIS-01 · **Versión:** 0.1 · **Fecha:** 20/12/2026  
**Estado:** Reconstrucción documental de funciones verificadas; alcance sujeto a revisión operativa. No autoriza cambios en producción.

## 1. Propósito

Diseñar y mantener una aplicación que apoye la conciliación de ingresos reportados por sucursales frente a movimientos de cuentas bancarias, especialmente pagos con tarjeta, depósitos en efectivo y transferencias recibidas. El sistema debe reducir el trabajo repetitivo, conservar evidencia revisable y producir informes legibles para supervisión, **sin confundir una coincidencia matemática con un pago comprobado**.

## 2. Problema y oportunidad

El proceso original dependía de libros de Excel modificados sucesivamente, reglas de fecha poco flexibles y revisión manual. Algunos pagos con tarjeta llegan al banco varios días después; un depósito puede agrupar operaciones o una venta puede reflejarse en más de un depósito. Los reportes originales a veces carecen de referencias suficientes para demostrar la correspondencia. La información dispersa genera riesgo de reprocesamiento, asignación duplicada y pérdida de trazabilidad.

Se busca separar: (a) **captura e importación** de registros, (b) **almacenamiento confiable**, (c) **propuestas de correspondencia**, (d) **decisiones humanas auditables** y (e) **reportes de supervisión**.

## 3. Actores y contexto

| Actor | Necesidad / responsabilidad |
|---|---|
| Operadora de conciliación | Importa archivos, revisa movimientos y propuestas, vincula importes y justifica decisiones. |
| Supervisor/a | Comprueba evidencias, totales, cobertura de extractos, pendientes y cierre mensual. |
| Administrador/a técnico/a | Instala el programa, mantiene los archivos, realiza respaldos y verifica cambios. |
| Sucursales / área de captura | Aportan cortes y reportes de operaciones, no necesariamente utilizan directamente MMD. |

**Implementación de referencia:** programa de escritorio para Windows, Python + Tkinter, SQLite local y generación de Excel mediante `openpyxl`. No se han documentado cuentas de usuario, permisos por rol ni sincronización multiusuario: no deben darse por existentes.

## 4. Objetivos

| ID | Objetivo |
|---|---|
| OBJ-01 | Consolidar y preservar ingresos reportados y movimientos bancarios sin duplicar cargas idénticas. |
| OBJ-02 | Encontrar posibles correspondencias entre cobros de tarjeta y depósitos considerando retrasos y agrupaciones. |
| OBJ-03 | Permitir aprobación, rechazo, anulación y asignaciones respaldadas por evidencia. |
| OBJ-04 | Detectar faltantes de cobertura y distinguir operaciones pendientes de ingresos realmente no acreditados. |
| OBJ-05 | Conservar trazabilidad de cambios, decisiones, reservas y cierre de periodos. |
| OBJ-06 | Facilitar la supervisión mediante pantallas comprensibles y Excel con datos y fórmulas revisables. |

## 5. Alcance verificado

- Importar CSV de **terminales, cobros de tarjeta, movimientos bancarios, cortes de efectivo y transferencias reportadas**.
- Almacenar registros históricos en una base SQLite y evitar la repetición de entradas idénticas; detener ante ciertas discrepancias.
- Identificar depósitos de tarjeta mediante reglas del formato bancario trabajado, comparar sucursal, medio de pago, fecha e importe, y presentar propuestas sin aprobación automática.
- Calcular opciones de agrupación: **varios cobros ↔ un depósito** y **un cobro ↔ varios depósitos** bajo límites configurados.
- Vincular manualmente importes de cortes de efectivo con depósitos clasificados como efectivo; permitir parcialidades y registrar justificación.
- Buscar candidatos de transferencias recibidas mediante referencias, importe y ventana temporal; permitir asignaciones parciales, rechazo y anulación auditables.
- Registrar cobertura bancaria comprobada por cuenta y periodo; diagnosticar pendientes y cerrar o reabrir periodos con responsable y motivo.
- Generar libros Excel con fórmulas y hojas de detalle y seguimiento; registrar decisiones de tarjetas ingresadas en una hoja controlada.
- Respaldar la base SQLite; la evidencia y los registros aprobados no se borran al cambiar de mes.

## 6. Límites explícitos

- **No** acredita que un cobro fue pagado solo porque coincida el importe.
- **No** convierte registros «Sin propuesta» en pérdidas, faltantes bancarios o fraude confirmado.
- **No** edita automáticamente en SQLite un registro de origen cuando se cambia el CSV. La eliminación de una fila en el CSV tampoco elimina el registro histórico.
- **No** se considera implementada una sincronización bidireccional CSV ↔ SQLite ni una actualización por ID permanente de cobro.
- **No** incluye autenticación de usuarios ni controles de permisos por rol conocidos.
- **No** supone que todo formato bancario sea compatible; la clasificación original emplea códigos y descripciones del banco utilizado para el piloto.
- **No** incluye pagos de salida, contabilidad general, facturación ni integración automática con portales bancarios.
- **No** se considera verificada su eficacia operativa final solo por producir propuestas o reportes de prueba.

## 7. Criterios de éxito a validar con la empresa

- El procedimiento permite importar varios periodos sin duplicar registros idénticos y mantiene aprobaciones previas.
- Las conciliaciones aprobadas tienen una relación verificable con documentos bancarios y no consumen indebidamente el mismo importe.
- Es posible explicar por qué un cobro no tiene propuesta y comprobar la cobertura de estados de cuenta antes de interpretar pendientes.
- Un operador puede revisar, respaldar, generar informes y reconstruir la secuencia de decisiones desde la aplicación.
- Disminuye el tiempo total de conciliación **sin aumentar los errores**; medir frente al proceso original con periodos representativos. No se afirma una reducción porcentual sin evidencia.

## 8. Documentos relacionados

MMD-DAT-01 (datos), MMD-FUN-01 (comportamiento), MMD-UI-01 (pantallas), MMD-FLU-01 (procesos), MMD-RNF-01 (calidad), MMD-IO-01 (archivos) y MMD-PRU-01 (aceptación).

### Control documental

| Versión | Fecha | Descripción |
|---|---|---|
| 0.1 | 20/12/2026 | Primera reconstrucción del alcance con base en código de módulos 1–7 y manuales. |
