# Registro de decisiones y asuntos pendientes

**Proyecto:** MMD  
**Identificador:** MMD-DEC-01 · **Versión:** 0.1 · **Fecha:** 20/12/2026  
**Estado:** Cuestiones detectadas para revisión antes de extender o reemplazar el sistema.

## 1. Criterio de gobierno de cambios

La documentación tiene como primer objetivo permitir una **réplica funcional del sistema existente**. Una mejora no se convierte en requisito definitivo por el hecho de parecer útil. Cada nueva decisión debe registrar: descripción, motivo, opciones, efecto en datos/funciones/interfaz/pruebas, responsable y fecha de aprobación. Los documentos afectados cambian de versión de manera coordinada.

## 2. Decisiones existentes de la implementación de referencia

| ID | Decisión constatada | Justificación |
|---|---|---|
| DE-01 | SQLite es el registro oficial; CSV son entradas; Excel es informe. | Separar captura, integridad y supervisión. |
| DE-02 | Coincidencia no equivale a aprobación automática. | La fecha/importe no prueban origen del dinero. |
| DE-03 | Las importaciones omiten idénticos y bloquean cambios detectados con mismo ID. | Proteger operaciones y decisiones existentes. |
| DE-04 | Cobertura de extractos se declara con evidencia documental. | Fecha máxima de movimientos no asegura extracto completo. |
| DE-05 | Efectivo se vincula manualmente. | El banco no identifica sucursal de modo suficientemente confiable. |
| DE-06 | Comisiones de tarjeta no se descuentan silenciosamente. | Evitar «cuadrar» importes sin justificación. |
| DE-07 | Periodos pueden cerrarse con pendientes justificadamente. | No confundir un cierre administrativo con conciliación completa. |
| DE-08 | El código queda visible y modificable, no depende de un ejecutable cerrado. | Facilitar aprendizaje y mantenimiento. |

## 3. Pendientes y riesgos priorizados

| ID | Tema | Riesgo actual | Decisión necesaria | Estado |
|---|---|---|---|---|
| PD-01 | **ID permanente de cobros** | Una corrección de importe/fecha/referencia cambia el hash y puede generar duplicado lógico. | Definir origen y permanencia del ID (`folio_origen`, UUID externo u otro) y tratamiento de registros históricos. | **Pendiente** |
| PD-02 | **Correcciones de registros** | La reimportación no actualiza campos; cambiar la clave puede crear otro ID. | Definir flujo de rectificación, revisión, aprobación, trazabilidad y reversión cuando hay conciliaciones aprobadas. | **Pendiente** |
| PD-03 | Conciliación manual de cobros sin propuesta | El operador no dispone de búsqueda bancaria guiada desde la lista de cobros sin propuesta en el diseño básico. | Decidir búsquedas, evidencia, filtros, autorización y protección de reservas. | Propuesta |
| PD-04 | Clasificación de varios bancos | Reglas actuales están ligadas al formato del banco de prueba. | Crear adaptadores por banco y conjunto de pruebas de cada formato. | Pendiente |
| PD-05 | Cobertura posterior | No es seguro interpretar las ventas de fin de mes si faltan extractos posteriores. | Definir cómo se verifican los extractos y plazos reales del banco. | Pendiente de operación |
| PD-06 | Ventanas de búsqueda | 1–4 días para tarjetas y -1/+7 para transferencias son configuraciones del piloto. | Ajustar solo con evidencia real de liquidación y pruebas de falsos positivos. | Pendiente de calibración |
| PD-07 | Información personal y bancaria | CSV, base y Excel pueden exponer cuentas o datos de terceros. | Definir custodia, acceso, respaldo y conservación según política de la empresa. | Pendiente organizacional |
| PD-08 | Perfiles de usuario | La interfaz no tiene autenticación ni permisos diferenciados. | Decidir si se necesitan responsable, operador y supervisor con autenticación verificable. | Fuera del alcance vigente |
| PD-09 | Importación explicable | Se informa cantidad nueva, pero no listado detallado de omitidos/conflictos por fila. | Aprobar informe de carga con comparación de diferencias y exportación. | Propuesta |
| PD-10 | Rendimiento y mantenimiento | Los motores, reportes y UI se prueban parcialmente; falta evaluación a escala de operación. | Ejecutar aceptación de extremo a extremo y fijar métricas reales. | Pendiente |
| PD-11 | Restauración de respaldo | Hay respaldo consistente, pero no una política ni procedimiento institucional probado para restaurar. | Definir y ensayar restauración sobre copia aislada. | Pendiente |
| PD-12 | Validación de sistema en empresa | Se conocen datos de prueba, pero no aceptación operativa definitiva. | Medir tiempo real, errores, propuestas correctas y pendientes de un mes representativo. | Pendiente |

## 4. Requisitos para una futura edición segura de cobros

Estos puntos son **condiciones propuestas**, no funciones aprobadas:

1. Identificador de negocio permanente independiente del importe y de la fecha que pueden corregirse.
2. Separar **alta de registro** de **corrección explícita**; nunca interpretar una diferencia inesperada en un CSV como aprobación automática de cambio.
3. Mostrar campos anteriores y propuestos, y registrar responsable, motivo, fecha, evidencia y origen.
4. Si el registro ya participa en una conciliación aprobada o reserva, determinar si la corrección requiere **anular/reabrir y volver a validar** antes de cambiarlo.
5. Recalcular propuestas solo después de verificar integridad y conservar las decisiones históricas según la política acordada.
6. Probar simultáneamente cambios de importe, folio, fecha, sucursal y registros que ya cruzaron al siguiente mes.
7. Dar soporte a periodos cerrados exclusivamente mediante un procedimiento de reapertura, si se autoriza.

## 5. Preguntas de aprobación para la empresa

- ¿Qué documento origina de manera confiable cada cobro y qué folio único puede conservarse a lo largo de correcciones?
- ¿Quién puede autorizar la corrección de un cobro o movimiento bancario ya relacionado con una conciliación?
- ¿Se permiten modificaciones del pasado una vez cerrado un mes? En caso afirmativo, ¿quién reabre y cómo se registra el impacto?
- ¿Cuál es la política exacta para guardar originales, respaldos y conservar evidencias?
- ¿Qué plazos reales de acreditación y agregación presenta cada banco y modalidad?
- ¿Cómo se decidirá que la herramienta ya es apta para operación diaria?

Estas preguntas no impiden utilizar las funciones actuales bajo el procedimiento documentado de **alta acumulativa sin edición de históricos**; sí impiden anunciar que MMD ya es un sincronizador bidireccional de CSV y SQLite.

## 6. Plantilla para aprobar un cambio

```markdown
### CAMBIO-MMD-XXXX — Título
- Fecha:
- Responsable de decisión:
- Problema observado:
- Regla actual:
- Solución aprobada:
- Alternativas descartadas y motivo:
- Datos/tablas afectadas:
- Requisitos RF/RN afectados:
- Pantallas UI y flujos DF afectados:
- Pruebas CP que deben agregarse o modificarse:
- Versión de documentación y software:
- Estado: Propuesto / Aprobado / Implementado / Verificado
```

### Control documental

| Versión | Fecha | Descripción |
|---|---|---|
| 0.1 | 20/12/2026 | Inventario inicial de decisiones existentes y mejoras pendientes. |
