# Requisitos no funcionales y atributos de calidad

**Proyecto:** MMD  
**Identificador:** MMD-RNF-01 · **Versión:** 0.1 · **Fecha:** 20/12/2026  
**Estado:** Controles existentes y metas preliminares diferenciados. No hay certificación de seguridad ni rendimiento.

## 1. Principios

Una coincidencia matemática puede ser errónea; un resultado de conciliación solo es utilizable si se preservan la evidencia, las decisiones y la capacidad de reconstruir la operación. La prioridad de MMD es la **integridad y auditabilidad**, por encima de la cantidad de coincidencias propuestas.

## 2. Requisitos de calidad

| ID | Atributo | Criterio | Estado |
|---|---|---|---|
| RNF-01 | Integridad | No duplicar filas idénticas por reimportación ni reutilizar indebidamente reservas o saldos. | Verificado parcialmente mediante código; pruebas pendientes |
| RNF-02 | Transacciones | Importaciones y operaciones de decisión con fallo deben dejar SQLite en estado consistente. | Verificado en código |
| RNF-03 | Precisión monetaria | Usar enteros de centavos o decimal exacto; nunca aproximaciones `float` para verificar importes. | Verificado en código |
| RNF-04 | Auditabilidad | Conservar fechas, responsables, justificaciones y eventos de cambios sustantivos. | Verificado según módulo; requiere validación |
| RNF-05 | Conservación de evidencia | El CSV importado no se reescribe, y el movimiento bancario original es consultable. | Verificado |
| RNF-06 | Operación local | La implementación de referencia ejecuta escritorio y SQLite sin servicio central requerido. | Verificado en arquitectura |
| RNF-07 | Seguridad de la información | Limitar acceso a CSV, SQLite, Excel y respaldos que puedan contener datos financieros/personales. | Control organizacional pendiente |
| RNF-08 | Respaldo | Generar copia consistente de SQLite antes de operaciones riesgosas y conservarla separadamente. | Función existente; política pendiente |
| RNF-09 | Recuperación | Definir procedimiento comprobado de restauración y prueba de integridad antes de usarlo en producción. | Pendiente de validación |
| RNF-10 | Usabilidad | Un operador distingue fácilmente propuesta, aprobación, pendiente y problema de cobertura. | Diseño existente; prueba de usuario pendiente |
| RNF-11 | Portabilidad | Poder reinstalar en Windows con dependencias declaradas sin sobrescribir la base operativa. | Documentado y pendiente de ensayo limpio |
| RNF-12 | Mantenibilidad | Separar interfaz, servicios, motor, persistencia y reportes; comentarios claros y pruebas reproducibles. | Organización existente; calidad a evaluar |
| RNF-13 | Tolerancia a errores | Informar encabezados erróneos, fechas no válidas, importes inválidos, IDs ambiguos y periodos cerrados. | Verificado en código |
| RNF-14 | Compatibilidad de bancos | No considerar universal la clasificación basada en descripciones o códigos del banco piloto. | Restricción confirmada |
| RNF-15 | Desempeño | Mantener respuesta fluida con volúmenes mensuales representativos; metas cuantitativas por medir. | Propuesta de pruebas |
| RNF-16 | Evolución de esquema | Poder agregar módulos a una base existente sin borrar movimientos ni decisiones históricos. | Migraciones parciales existentes; revisión pendiente |

## 3. Seguridad y datos confidenciales

MMD procesa registros financieros de la empresa. Las descripciones bancarias pueden contener identificadores de personas, referencias, cuentas, RFC y otros datos. Por ello:

1. Mantener permisos de acceso limitados a personal autorizado de la empresa.
2. Conservar ejemplos de capacitación y repositorios **sin datos reales**.
3. Proteger computadoras, carpetas y unidades de respaldo; SQLite estándar no cifra por sí solo el archivo.
4. Evitar enviar CSV, bases o Excel por canales sin las protecciones establecidas por la empresa.
5. Definir una política de conservación, eliminación y custodia según obligaciones aplicables. **No existe aquí un plazo legal o interno validado**.

**Importante:** disponer de autorización empresarial para el desarrollo no elimina la confidencialidad de los datos ni determina automáticamente el alcance permitido de su publicación.

## 4. Backups y restauración

- **Verificado:** el sistema dispone de función para crear respaldo consistente de SQLite; antes de importar desde interfaz puede generar respaldo. Los manuales recomiendan guardar copia antes de cargas importantes.
- **Pendiente:** definir frecuencia formal (por día, importación o cierre), retención, ubicación cifrada, responsables, pruebas de restauración y comportamiento ante respaldos dañados.
- Una reconstrucción debe disponer de una ruta de recuperación probada antes de operar con datos reales. La propuesta de política no debe confundirse con una función ya probada.
- No se debe reinstalar sobre `datos/conciliacion.db` sin comprobar que sea una base de demostración y no la oficial.

## 5. Concurrencia y consistencia

La implementación utiliza SQLite y transacciones; algunas operaciones de asignación emplean `BEGIN IMMEDIATE` para bloquear escrituras concurrentes mientras comprueban saldos. Esto protege varios escenarios dentro de una sola base SQLite local, **no equivale** a tener un sistema multiusuario en red con gestión de identidad y permisos. No se ha aprobado una arquitectura de servidor compartido.

## 6. Rendimiento: metas propuestas para pruebas, no mediciones

| Operación | Propuesta para medir en entorno de prueba | Métrica a registrar |
|---|---|---|
| Importar CSV acumulativo | Ejecutar lotes de volumen realista y reimportarlos sin crecimiento artificial | Tiempo, nuevos, omitidos, errores |
| Calcular propuestas | Procesar mes con múltiples sucursales y cruce a mes siguiente | Tiempo de cálculo y consumo de memoria |
| Abrir pestañas | Cargar listas extensas y filtrar por periodo | Respuesta percibida y tiempo de actualización |
| Generar Excel | Crear libro con registros y fórmulas de uno o varios meses | Duración, tamaño y exactitud de fórmulas |
| Restaurar respaldo | Probar copia íntegra con entorno aislado | Integridad, tablas, registros, eventos |

No se asignan aquí límites de segundos o capacidad porque no se han medido y podrían inducir decisiones técnicas arbitrarias. Se determinarán al ejecutar MMD-PRU-01.

## 7. Compatibilidad y dependencias

La implementación de referencia requiere Python 3, Tkinter, SQLite (biblioteca estándar de Python) y `openpyxl`; Windows es el entorno principal probado por el proyecto. Cambiar a otro lenguaje, entorno o motor es posible para una réplica, pero exige demostrar equivalencia funcional y de integridad, especialmente en archivos de entrada y reportes.

## 8. Criterios de aceptación de calidad

Aceptación no certificada hasta ejecutar pruebas: reimportación idempotente, importación atómica, no doble uso de depósito, precisión monetaria, auditoría y respaldo/restauración aislados, cobertura documentada, control de periodos y prueba de operador real. Véase MMD-PRU-01.

### Control documental

| Versión | Fecha | Descripción |
|---|---|---|
| 0.1 | 20/12/2026 | Controles técnicos conocidos, controles organizacionales y mediciones pendientes. |
