# MMD — Sistema de conciliación bancaria

**Paquete de especificaciones para análisis, rediseño y reconstrucción independiente**  
**Versión documental:** 0.1 · **Fecha:** 20/12/2026 · **Formato:** Markdown UTF-8 (GitHub Flavored Markdown)

> **Python procesa · SQLite conserva · Excel informa.** Esta frase describe la implementación de referencia, no necesariamente una obligación tecnológica para toda reconstrucción.

## Propósito

Documentar de forma verificable el problema que resuelve MMD, la información que utiliza, las operaciones que permite, las interfaces, las decisiones, las restricciones y las pruebas necesarias. El objetivo es que una persona o una IA pueda **replicar el comportamiento esperado** sin depender de las conversaciones que originaron el proyecto.

MMD dispone de software implementado; esta colección **no es un acta de aprobación de una nueva versión** ni una certificación de funcionamiento en producción. Se basa en el código de módulos 1–7 y en sus manuales. El sistema todavía requiere validación operativa de la empresa.

## Principio de interpretación

Se mantienen cuatro etiquetas de estado documental:

| Etiqueta | Significado |
|---|---|
| **VERIFICADO EN CÓDIGO** | Comportamiento observado en el código de referencia y descrito de forma comprobable. No implica validación en producción. |
| **REGLA DE RECONSTRUCCIÓN** | Invariante funcional o de integridad que la reconstrucción debe preservar para ser equivalente. |
| **PROPUESTA** | Mejora o convención razonable, aún no implementada o no aprobada específicamente. |
| **PENDIENTE DE VALIDACIÓN** | Decisión de negocio, dato o prueba que requiere confirmación del operador o de la empresa. |

Si dos documentos parecen discrepar, usar esta jerarquía: **03 Especificación funcional** (reglas de negocio) → **02 Diseño de datos** (persistencia e invariantes) → **04 Interfaz** (presentación e interacción) → **05 Flujos** (representación de secuencias). **07 Arquitectura** describe la tecnología de referencia, no puede introducir requisitos funcionales nuevos. Las propuestas nunca sustituyen una regla verificada sin una revisión explícita.

## Documentos

| ID | Archivo | Función |
|---|---|---|
| MMD-VIS-01 | [01 · Visión y alcance](docs/01_Vision_y_alcance_MMD_v01.md) | Problema, actores, objetivos y límites. |
| MMD-DAT-01 | [02 · Diseño de base de datos](docs/02_Diseno_base_de_datos_MMD_v01.md) | Entidades, claves, relaciones, transacciones y protección de históricos. |
| MMD-FUN-01 | [03 · Especificación funcional](docs/03_Especificacion_funcional_MMD_v01.md) | Requisitos RF, reglas RN y resultados observables. |
| MMD-UI-01 | [04 · Diseño de interfaz e interacción](docs/04_Diseno_de_interfaz_e_interaccion_MMD_v01.md) | Pantallas UI, acciones, datos visibles y estados. |
| MMD-FLU-01 | [05 · Diagramas de flujo](docs/05_Diagramas_de_flujo_MMD_v01.md) | Flujos Mermaid DF de las operaciones centrales. |
| MMD-RNF-01 | [06 · Requisitos no funcionales](docs/06_Requisitos_no_funcionales_MMD_v01.md) | Integridad, protección de información, operación y rendimiento. |
| MMD-ARQ-01 | [07 · Arquitectura y componentes](docs/07_Arquitectura_y_componentes_MMD_v01.md) | Mapeo al código Python de referencia, comandos y dependencias. |
| MMD-PRU-01 | [08 · Pruebas de aceptación](docs/08_Casos_de_prueba_y_aceptacion_MMD_v01.md) | Casos reproducibles y criterios de aprobación. |
| MMD-IO-01 | [09 · Entradas y salidas](docs/09_Entradas_y_salidas_MMD_v01.md) | Contratos de CSV, normalización y reportes Excel. |
| MMD-DEC-01 | [10 · Decisiones pendientes](docs/10_Decisiones_y_pendientes_MMD_v01.md) | Ambigüedades, riesgos, alternativas y cambios futuros. |

## Cómo usar estas especificaciones con otra IA

1. Compartir **README** y **01–06** para establecer el comportamiento requerido; añadir **09** si se cargarán archivos y **08** antes de implementar.
2. Pedir a la IA una **matriz de trazabilidad** (requisito → componente → prueba), sin escribir código en el primer paso.
3. Solicitar diseño de datos, lógica, interfaz y plan de pruebas; revisar incompatibilidades y decisiones no aprobadas.
4. Implementar por incrementos con datos **sintéticos**; no utilizar en pruebas públicas estados de cuenta o datos de clientes reales.
5. Ejecutar las pruebas de aceptación, comparar resultados con la implementación de referencia y registrar diferencias.
6. No activar funcionalidades identificadas como **PROPUESTA** sin una decisión de alcance. En particular, no habilitar actualizaciones automáticas de registros importados.

## Fuente de referencia auditada

- Paquete de referencia: `conciliacion_bancaria_modulo_7_completo.zip` y corrección `actualizacion_modulo_7_corregida.zip` (incluye `conciliacion_avanzada.py`, necesario en la integración).
- Fuentes principales: `sistema_sqlite.py`, `interfaz_grafica.py`, `servicio_interfaz.py`, `clasificar_movimientos.py`, `conciliar_tarjetas.py`, `conciliacion_avanzada.py`, `conciliar_efectivo.py`, `conciliar_transferencias.py`, `control_periodos.py`, `generar_excel.py`, `excel_efectivo.py`, `historial_decisiones.py` y `pruebas_*.py`.
- Manuales de referencia: `Manual_01_Instalacion_y_Puesta_en_Marcha.docx`, `Manual_02_Preparacion_e_Importacion_de_Datos.docx`, `Manual_03_Operacion_de_la_Interfaz_Grafica.docx`, `Manual_04_Documentacion_Tecnica_del_Codigo.docx`.
- No se incluyen estados de cuenta, CSV reales, bases SQLite de demostración ni nombres de clientes.

**Control documental:** versión 0.1 — primera reconstrucción documental del comportamiento existente; pendiente de aprobación integral del propietario y de validación de la empresa. Las versiones siguientes deberán modificar cada documento afectado y el registro de cambios de este README.
