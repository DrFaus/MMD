# Diagramas de flujo del sistema MMD

**Proyecto:** MMD  
**Identificador:** MMD-FLU-01 · **Versión:** 0.1 · **Fecha:** 20/12/2026  
**Estado:** Traducción de las reglas verificadas a secuencias Mermaid; sujeto a revisión. No añade requisitos.

## 1. Propósito y convenciones

Representar entradas, procesos, decisiones, transacciones y resultados. **MMD-FUN-01 es la fuente de las reglas de negocio**; los diagramas no inventan operaciones ni establecen tecnología obligatoria. Mermaid se puede previsualizar en GitHub.

- Óvalo: inicio y final.
- Rectángulo: operación.
- Rombo: decisión.
- Subproceso: `[[DF-XX: descripción]]`.
- Si una importación falla, los cambios de ese lote se revierten, no se hace una importación parcial.
- Las aprobaciones no son acciones automáticas del motor de búsqueda.

## 2. Inventario

| ID | Flujo | Requisitos | Pantallas |
|---|---|---|---|
| DF-01 | Preparar e importar CSV | RF-01–RF-06, RF-25 | UI-01 |
| DF-02 | Generar propuestas básicas de tarjetas | RF-07–RF-09 | UI-02, UI-03 |
| DF-03 | Aprobar/rechazar tarjeta | RF-11, RF-12 | UI-03, UI-07 |
| DF-04 | Evaluar grupo avanzado | RF-10, RF-11 | UI-04 |
| DF-05 | Vincular efectivo | RF-13, RF-14 | UI-05 |
| DF-06 | Proponer y asignar transferencia | RF-15, RF-16 | UI-06 |
| DF-07 | Validar cobertura y cerrar periodo | RF-17–RF-20 | UI-08 |
| DF-08 | Generar Excel y registrar revisiones | RF-22, RF-23 | UI-09 |

## 3. DF-01 — Importación de fuentes

**Entrada:** rutas CSV y periodo(s) implícitos en sus registros. **Salida:** resumen de nuevos registros o error sin persistencia parcial.

```mermaid
flowchart TD
    A(["Elegir archivos CSV"]) --> B["Validar columnas, codificación y tipos"]
    B --> C{"¿Archivo y datos válidos?"}
    C -->|No| X["Informar error; no guardar el lote"]
    C -->|Sí| D["Abrir transacción de importación"]
    D --> E["Calcular ID estable de cada fila"]
    E --> F{"¿ID duplicado en el mismo CSV?"}
    F -->|Sí| R["Revertir lote e informar duplicado"]
    F -->|No| G{"¿Existe el ID en SQLite?"}
    G -->|No| H{"¿Periodo abierto y datos válidos?"}
    H -->|No| R
    H -->|Sí| I["Insertar registro nuevo"]
    G -->|Sí| J{"¿Contenido idéntico?"}
    J -->|Sí| K["Omitir registro existente"]
    J -->|No| R
    I --> L{"¿Quedan filas?"}
    K --> L
    L -->|Sí| E
    L -->|No| M["Confirmar transacción"]
    M --> N["Actualizar contadores y periodos"]
    N --> Z(["Fin"])
    X --> Z
    R --> Z
```

Una modificación de datos que intervienen en el ID puede generar un nuevo identificador, por lo que esta secuencia **no** implementa la corrección de registros. El caso se documenta en MMD-DEC-01.

## 4. DF-02 — Propuestas básicas para tarjetas

**Entrada:** cobros de un mes, movimientos bancarios, catálogo de terminales, aprobaciones anteriores, grupos y cobertura comprobada. **Salida:** propuestas y estados por cobro.

```mermaid
flowchart TD
    A(["Seleccionar mes de ventas"]) --> B["Leer cobros, banco, terminales e historial desde SQLite"]
    B --> C["Clasificar abonos de tarjeta; descartar movimientos inválidos"]
    C --> D["Excluir depósitos ya reservados o incompatibles"]
    D --> E["Tomar un cobro no aprobado"]
    E --> F{"¿Cobro válido y con importe positivo?"}
    F -->|No| G["Mostrar estado de dato inválido o importe cero"]
    F -->|Sí| H["Buscar entre día 1 y día 4 natural tras la venta"]
    H --> I["Agrupar por misma fecha bancaria, sucursal y tipo de tarjeta; filtrar terminal si consta"]
    I --> J{"¿Suma exacta del importe?"}
    J -->|Sí| K["Registrar propuesta y fuerza de referencia"]
    J -->|No| L["No hay propuesta para esa fecha"]
    K --> M{"¿Varios candidatos o conflicto?"}
    M -->|Sí| N["Marcar ambigüedad para revisión"]
    M -->|No| O["Marcar por verificar"]
    G --> P{"¿Quedan cobros?"}
    L --> P
    N --> P
    O --> P
    P -->|Sí| E
    P -->|No| Q["Distinguir sin propuesta y posible cobertura incompleta"]
    Q --> R(["Mostrar listas; no aprobar"])
```

La búsqueda avanzada de grupos corresponde a DF-04; las propuestas sencillas no consideran todas las combinaciones posibles por diseño conservador.

## 5. DF-03 — Aprobar o rechazar correspondencia individual

```mermaid
flowchart TD
    A(["Usuario selecciona propuesta de tarjeta"]) --> B["Mostrar movimientos originales y justificación de propuesta"]
    B --> C{"¿Decisión humana?"}
    C -->|Volver sin decidir| Z(["Sin cambios"])
    C -->|Aprobar o rechazar| D["Abrir transacción y comprobar periodo abierto"]
    D --> E{"¿Cobro, depósitos, fechas, importe y medio válidos?"}
    E -->|No| X["Revertir; mostrar causa"]
    E -->|Sí| F{"¿Aprobación o rechazo?"}
    F -->|Aprobar| G{"¿Sin reservas o aprobaciones incompatibles?"}
    G -->|No| X
    G -->|Sí| H["Guardar decisión y reservar depósitos"]
    F -->|Rechazar| I["Guardar rechazo y liberar reservas previas de esa decisión si procede"]
    H --> J["Anotar evento de auditoría"]
    I --> J
    J --> K["Confirmar transacción y actualizar pantalla"]
    K --> L(["Fin"])
    X --> L
```

## 6. DF-04 — Grupos avanzados de tarjetas

```mermaid
flowchart TD
    A(["Consultar cobros y movimientos sin reserva"]) --> B["Generar combinaciones con límites técnicos configurados"]
    B --> C{"¿Hay igualdad exacta y compatibilidad?"}
    C -->|No| Z(["Sin propuesta de grupo"])
    C -->|Sí| D["Mostrar grupo: varios cobros/un depósito o un cobro/varios depósitos"]
    D --> E{"¿Persona revisora aprueba?"}
    E -->|No; rechazar o cancelar| F["Registrar decisión válida, sin nueva reserva aprobada"]
    E -->|Sí| G["Revalidar importes, periodos, evidencias y ocupación"]
    G --> H{"¿Sin conflictos?"}
    H -->|No| X["Revertir y explicar conflicto"]
    H -->|Sí| I["Reservar todos los cobros y movimientos del grupo"]
    I --> J["Guardar grupo aprobado y evento"]
    F --> K(["Actualizar revisión"])
    J --> K
    X --> K
```

## 7. DF-05 — Efectivo: vinculación manual

```mermaid
flowchart TD
    A(["Elegir corte de efectivo"]) --> B["Mostrar esperado, vinculado y pendiente"]
    B --> C["Mostrar depósitos de efectivo elegibles y disponibles"]
    C --> D["Usuario selecciona depósito e ingresa importe y evidencia"]
    D --> E{"¿Importe positivo y justificación presente?"}
    E -->|No| X["Solicitar corrección"]
    E -->|Sí| F["Abrir transacción; validar tipo, fecha y periodo"]
    F --> G{"¿Importe ≤ saldo del corte y saldo del depósito, sin reservas incompatibles?"}
    G -->|No| X
    G -->|Sí| H["Guardar asignación parcial o completa"]
    H --> I["Registrar evento y confirmar"]
    I --> J(["Actualizar saldos"])
    X --> J
```

No se infiere automáticamente la sucursal de un depósito de efectivo.

## 8. DF-06 — Transferencias reportadas

```mermaid
flowchart TD
    A(["Elegir reporte de transferencia"]) --> B["Leer saldo pendiente, referencias y fecha"]
    B --> C["Examinar abonos SPEI elegibles entre -1 y +7 días"]
    C --> D["Ordenar por referencia, importe exacto y cercanía; marcar ambigüedad"]
    D --> E["Mostrar candidatos y movimiento original"]
    E --> F{"¿Acción solicitada?"}
    F -->|Rechazar| G["Registrar rechazo con responsable y motivo"]
    F -->|Aprobar parcialmente o totalmente| H["Capturar importe, responsable y evidencia"]
    H --> I["Transacción: validar saldo de ambas partes, periodo y no doble uso"]
    I --> J{"¿Todo válido?"}
    J -->|No| X["Revertir con explicación"]
    J -->|Sí| K["Guardar asignación y evento"]
    F -->|Anular asignación| L["Validar anulación y registrar evento"]
    K --> M(["Actualizar pendientes y asignaciones"])
    G --> M
    L --> M
    X --> M
```

## 9. DF-07 — Cobertura, cierre y reapertura

```mermaid
flowchart TD
    A(["Seleccionar mes"]) --> B["Revisar cuentas, documentos e intervalos de cobertura"]
    B --> C["Calcular intervalos faltantes hasta el plazo de acreditación"]
    C --> D["Diagnosticar tarjetas, efectivo y transferencias pendientes"]
    D --> E{"¿Operación?"}
    E -->|Registrar extracto comprobado| F["Guardar cuenta, intervalo, documento y responsable"]
    F --> B
    E -->|Cerrar| G{"¿Hay registros y cobertura completa?"}
    G -->|No| X["No autorizar cierre"]
    G -->|Sí| H{"¿Quedan importes pendientes?"}
    H -->|No| I["Cerrar sin pendientes; guardar evento"]
    H -->|Sí| J{"¿Se autoriza cierre con pendientes, responsable y motivo suficiente?"}
    J -->|No| X
    J -->|Sí| K["Cerrar con pendientes; registrar diagnóstico sin conciliar saldos"]
    E -->|Reabrir| L{"¿Está cerrado y hay motivo/responsable válidos?"}
    L -->|No| X
    L -->|Sí| N["Reabrir conservando auditoría"]
    I --> Z(["Actualizar estado del mes"])
    K --> Z
    N --> Z
    X --> Z
```

## 10. DF-08 — Excel de supervisión

```mermaid
flowchart TD
    A(["Seleccionar periodo y Generar Excel"]) --> B["Consultar SQLite, decisiones, grupos, efectivo y transferencias"]
    B --> C["Calcular propuestas y preparar hojas con fórmulas y datos de apoyo"]
    C --> D{"¿Existe un Excel previo?"}
    D -->|Sí| E["Confirmar sustitución y respaldar archivo"]
    D -->|No| F["Guardar nuevo libro"]
    E --> F
    F --> G["Supervisión examina el Excel y, si procede, marca decisiones permitidas"]
    G --> H{"¿Solicitar registrar decisiones?"}
    H -->|No| Z(["Conservar informe; SQLite sin cambios"])
    H -->|Sí| I["Validar IDs, importe, fecha, sucursal, medio, referencia y periodo"]
    I --> J{"¿Todas las decisiones válidas?"}
    J -->|No| K["Rechazar carga de decisiones; corregir Excel"]
    J -->|Sí| L["Guardar decisiones, reservas y eventos de forma atómica"]
    K --> M(["Fin"])
    L --> M
```

## 11. Flujos todavía no definidos

**DF-P01 — Corrección por ID permanente** y **DF-P02 — conciliación manual de una operación sin propuesta** no forman parte de los procesos implementados. Requieren decidir quién autoriza, cómo se protegen aprobaciones y cómo se registran reversos antes de dibujarlos como flujos oficiales.

### Control documental

| Versión | Fecha | Descripción |
|---|---|---|
| 0.1 | 20/12/2026 | Ocho flujos principales trazados a las reglas MMD-FUN-01. |
