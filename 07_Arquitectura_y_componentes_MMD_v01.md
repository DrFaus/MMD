# Arquitectura y componentes de la implementación de referencia

**Proyecto:** MMD  
**Identificador:** MMD-ARQ-01 · **Versión:** 0.1 · **Fecha:** 20/12/2026  
**Estado:** Descripción técnica verificada del paquete Python, no requisito tecnológico universal.

## 1. Alcance

Este documento traduce requisitos de MMD-FUN-01 a módulos existentes. A diferencia del diseño lógico, **sí** menciona Python, SQLite, Tkinter y `openpyxl`. Una implementación independiente puede utilizar otras herramientas si supera las mismas pruebas de aceptación y conserva las garantías del modelo de datos.

## 2. Arquitectura funcional

```mermaid
flowchart LR
    A["CSV de entrada"] --> B["Importación y validación"]
    B --> C[("SQLite: origen y auditoría")]
    C --> D["Clasificación de movimientos"]
    D --> E["Motor de propuestas"]
    C --> E
    E --> F["Servicios de consulta"]
    F --> G["Interfaz de escritorio"]
    G --> H["Revisión y decisiones humanas"]
    H --> I["Validación y transacciones"]
    I --> C
    C --> J["Generación de Excel"]
    E --> J
    J --> K["Supervisión / Excel de revisión"]
    K -->|"Decisiones controladas"| I
```

SQLite es la **fuente autoritativa** de registros y decisiones. Los CSV son entradas y algunos CSV temporales se derivan de SQLite para ejecutar componentes legados. El archivo Excel es un producto de salida y canal controlado para ciertas decisiones de tarjeta, no una base de datos paralela.

## 3. Mapeo de módulos

| Módulo | Responsabilidad principal | Funciones / puntos de entrada representativos | Requisitos |
|---|---|---|---|
| `sistema_sqlite.py` | Conexión, esquema, importación, lectura para motores, decisiones, Excel, respaldo y CLI | `conectar`, `importar`, `extraer_entradas`, `validar_propuesta`, `guardar_decisiones`, `importar_revisiones`, `generar`, `respaldar` | RF-01–RF-06, RF-11, RF-22–RF-25 |
| `clasificar_movimientos.py` | Validar/reportar cobros y clasificar movimientos de banco | `cargar_terminales`, `buscar_terminal_y_medio`, `clasificar`, `procesar_banco` | RF-07 |
| `conciliar_tarjetas.py` | Identidad de cobros, depósitos de tarjeta, búsqueda y resultados básicos | `clave_estable_cobro`, `id_bancario`, `buscar_candidatos`, `conciliar` | RF-08, RF-09 |
| `conciliacion_avanzada.py` | Grupos de varios cobros/depósitos, exclusión de reservas y auditoría | `propuestas`, `validar_propuesta`, `decidir`, `reservas_para_motor` | RF-10–RF-12 |
| `conciliar_efectivo.py` | Cortes, depósitos de efectivo, vinculación y auditoría | `importar_cortes`, `cortes_del_mes`, `depositos_del_corte`, `vincular`, `desvincular` | RF-04, RF-13, RF-14 |
| `conciliar_transferencias.py` | Transferencias declaradas, candidatos, parcialidades y auditoría | `importar_reportes`, `buscar_candidatos`, `asignar`, `rechazar`, `anular` | RF-05, RF-15, RF-16 |
| `control_periodos.py` | Cobertura, diagnóstico, cierre, reapertura y hoja de estado | `registrar_cobertura`, `diagnostico`, `cerrar`, `reabrir`, `agregar_hoja` | RF-17–RF-20 |
| `servicio_interfaz.py` | Adaptador entre SQLite y pantallas, consultas, propuestas e historial | `periodos_disponibles`, `propuestas_del_mes`, `decisiones_del_mes`, `tomar_decision`, `cobros_del_mes` | RF-08–RF-12, RF-21 |
| `interfaz_grafica.py` | Ventana principal y nueve pestañas Tkinter | `VentanaConciliacion`, `crear_inicio`, `crear_cobros`, `crear_revision`, `crear_grupos_tarjeta`, etc. | RF-21 |
| `generar_excel.py` | Libro básico de tarjetas y fórmulas de supervisión | `generar_excel`, `preparar_banco`, `preparar_cobros`, `preparar_resumen` | RF-22 |
| `excel_efectivo.py` | Hojas de efectivo y resumen general | `agregar_efectivo` | RF-22 |
| `historial_decisiones.py` | Compatibilidad con registro de decisiones desde Excel y validación | `validar_aprobacion`, `registrar_decisiones_excel` | RF-11, RF-23 |
| `pruebas_*.py` | Pruebas automáticas de módulos | Varios casos `unittest` | MMD-PRU-01 |

## 4. Organización de archivos de referencia

```text
MMD/
├── INICIAR.bat
├── INSTALAR.bat
├── requirements.txt
├── LEEME.md
├── sistema_sqlite.py
├── interfaz_grafica.py
├── servicio_interfaz.py
├── clasificar_movimientos.py
├── conciliar_tarjetas.py
├── conciliacion_avanzada.py
├── conciliar_efectivo.py
├── conciliar_transferencias.py
├── control_periodos.py
├── historial_decisiones.py
├── generar_excel.py
├── excel_efectivo.py
├── pruebas_*.py
├── datos/
│   ├── conciliacion.db
│   ├── cobros_tarjeta.csv
│   ├── movimientos_bancarios.csv
│   ├── terminales.csv
│   ├── efectivo.csv
│   └── transferencias_reportadas.csv
├── resultados/
├── respaldos/
└── docs/                       # Documentación nueva
```

Los archivos CSV y SQLite listados son rutas orientativas; **no deben incluirse datos reales de trabajo en repositorios públicos**. La base de producción es persistente; no debe sustituirse al desplegar una nueva versión.

## 5. Flujos de ejecución y comandos

En Windows, se inicia la interfaz con `INICIAR.bat` o, desde la carpeta del proyecto, con:

```powershell
python interfaz_grafica.py
```

La dependencia adicional principal del Excel se instala con:

```powershell
python -m pip install -r requirements.txt
```

La herramienta de consola admite, entre otros, estos ejemplos de uso documentados:

```powershell
python sistema_sqlite.py iniciar
python sistema_sqlite.py importar --cobros datos\cobros_tarjeta.csv --banco datos\movimientos_bancarios.csv
python sistema_sqlite.py estado
python sistema_sqlite.py respaldo
python sistema_sqlite.py generar 2026-10
```

El CLI debe verificarse con `python sistema_sqlite.py --help` en la versión instalada antes de automatizar scripts, dado que módulos y opciones evolucionaron durante el desarrollo.

## 6. Desacoplamiento importante

**Ruta de propuestas:** la interfaz llama a `servicio_interfaz.propuestas_del_mes`; este crea temporalmente archivos derivados de SQLite y reutiliza el clasificador y el motor de tarjetas. La propuesta resultante es **solo lectura**.  
**Ruta de aprobación:** la interfaz delega en servicios y `sistema_sqlite.guardar_decisiones` (o funciones especializadas de grupos, efectivo y transferencias), que ejecutan verificaciones y transacciones sobre SQLite.  
**Ruta de reporte:** `sistema_sqlite.generar` consulta la base y utiliza `generar_excel` junto a extensiones de efectivo, grupos, transferencias y periodos.  
**Ruta de cobertura:** el estado del periodo se calcula desde SQLite y declaraciones de extractos; no se debe derivar exclusivamente de la fecha máxima del banco.

## 7. Dependencias del formato bancario

`clasificar_movimientos.py` emplea datos y patrones de terminales, descripciones y códigos de transacción que se observaron en el archivo de prueba del banco. Los códigos de abono de tarjeta, efectivo y transferencias deben parametrizarse o revisarse si la empresa cambia de institución o formato. **No se debe eliminar esta dependencia del documento fingiendo que el algoritmo clasifica cualquier estado bancario**.

## 8. Pasos para reconstrucción asistida por IA

1. Leer primero MMD-VIS-01, MMD-FUN-01 y MMD-DAT-01; producir matriz de trazabilidad RF → componente → prueba.
2. Diseñar esquema de persistencia, importadores y pruebas de idempotencia/atomicidad antes de agregar una interfaz.
3. Implementar clasificador y motores por tipo de ingreso; probar cada uno con datos ficticios.
4. Incorporar reservas y operaciones auditables. **Nunca** inferir aprobación a partir de una coincidencia exacta.
5. Implementar servicio de consultas y las nueve vistas equivalentes.
6. Generar Excel y verificar fórmulas, datos originales y registro de decisiones.
7. Probar cobertura de fin de mes, cierre, reapertura, respaldo y recuperación.
8. Comparar con las pruebas de aceptación del documento 08, y revisar los pendientes del documento 10 antes de declarar equivalencia.

## 9. Control de versiones del código

**Fuente técnica utilizada:** `conciliacion_bancaria_modulo_7_completo.zip`, complementado con `actualizacion_modulo_7_corregida.zip`. La corrección incluye `conciliacion_avanzada.py`, que no se debe omitir al reconstruir el proyecto. Hay otros paquetes de actualización históricos; no asumir que son acumulativos ni sobrescribir una versión más reciente indiscriminadamente. Se recomienda fijar una versión de referencia en Git antes de trabajar en una nueva arquitectura.


## 10. Huellas de paquetes fuente

Estas huellas SHA-256 identifican los archivos ZIP consultados en esta revisión; permiten comprobar que una reconstrucción parte del mismo material técnico. No contienen registros bancarios.

| Archivo de referencia | SHA-256 |
|---|---|
| `conciliacion_bancaria_modulo_7_completo.zip` | `81b37d4c143009f3c8b9a38bb28a194570798f100a9501e179aa3a67237446e7` |
| `actualizacion_modulo_7_corregida.zip` | `f910482b2d6b14f0e22971a0be7781aa39860898f72bbd04d3476892296edce4` |

### Control documental

| Versión | Fecha | Descripción |
|---|---|---|
| 0.1 | 20/12/2026 | Mapa de módulos, responsabilidades y guía para reconstrucción incremental. |
