# Taller 1 — Productos de Datos Batch y Real Time

Implementación del Taller 1 con arquitectura medallón en Databricks Free Edition (Serverless, Unity Catalog y Git folder).

## Productos

### Comercial (batch)

Job **`Job_Comercial`** (ID `287715969359460`), con tareas Serverless:

```text
Bronce → HayArchivos → (Plata_Clientes ‖ Plata_Productos) → Plata_Ventas → Oro
```

- Trigger programado diario a las 06:00 (America/Bogota), pausado después de la carga.
- `HayArchivos` es una tarea **If/else** que evalúa `{{tasks.Bronce.values.archivos_cargados}} > 0`; si no llegaron archivos nuevos, no ejecuta Plata ni Oro.
- `1.Nb_Bronce_Comercial` publica la cantidad de archivos nuevos con `dbutils.jobs.taskValues.set`.
- Carga con `COPY INTO`, `mergeSchema` para la evolución de `marca`, SCD2 en clientes y productos y ventas valorizadas con la versión vigente.

### Telemetría (real time)

Job **`Job_Telemetria`** (ID `244375571740142`), con tareas consecutivas Serverless:

```text
Bronce → Plata → Oro
```

- Trigger **File arrival** sobre `/Volumes/telemetria/landing/eventos/`, pausado después de procesar los 10 archivos.
- Structured Streaming con `availableNow`, checkpoints en `telemetria.bronce.checkpoints`, `foreachBatch` + `MERGE` por `LecturaId` y tablas de oro con funciones de ventana.

## Estructura

```text
ProductosDeDatos/
├── Comercial/resources/notebook/
│   ├── 0.Nb_Configuracion.ipynb
│   ├── 1.Nb_Bronce_Comercial.ipynb
│   ├── 2.1.Nb_Plata_Clientes_SCD2.ipynb
│   ├── 2.2.Nb_Plata_Productos_SCD2.ipynb
│   ├── 2.3.Nb_Plata_Ventas.ipynb
│   ├── 3.Nb_Oro_Comercial.ipynb
│   └── 9.Nb_Reiniciar_Comercial.ipynb
└── Telemetria/resources/notebook/
    ├── 0.Nb_Configuracion.ipynb
    ├── 1.Nb_Bronce_Telemetria.ipynb
    ├── 2.Nb_Plata_Telemetria.ipynb
    ├── 3.Nb_Oro_Telemetria.ipynb
    └── 9.Nb_Reiniciar_Telemetria.ipynb
```

Los notebooks `9.Nb_Reiniciar_*` reciben los widgets `alcance` y `confirmar`; solo eliminan datos cuando `confirmar = SI`.

## Validación

### Comercial

| Chequeo | Resultado |
|---|---|
| `bronce.clientes`, `bronce.productos`, `bronce.ventas` | 100 filas cada una |
| `plata.clientes` (versiones / vigentes) | 64 / 37 |
| `plata.productos` (versiones / vigentes) | 47 / 19 |
| `plata.ventas` (filas / monto total) | 70 / 3.530.000 |
| `oro.ventas_diarias` | 10 días, 7 ventas por día |
| Ciudad con mayor monto | Cartagena |
| Top 3 productos por monto | Leche Entera 6 U (538.200), Café Molido 500 G (510.300), Aceite De Oliva 1 L (492.000) |

### Telemetría

| Chequeo | Resultado |
|---|---|
| `bronce.lecturas` | 200 filas (10 archivos × 20 filas) |
| `plata.lecturas` | 160 lecturas únicas y válidas: 40 por sensor |
| Lecturas en alerta (> 30 °C) | 65 |
| `oro.ultima_lectura_dispositivo` | 4 filas |
| `oro.tendencia_lecturas` | 160 filas |
| `oro.resumen_10_minutos` | 40 filas |

La prueba de idempotencia de `Job_Telemetria` se ejecutó sin archivos nuevos y todos los conteos se mantuvieron.

## Capturas de evidencia

- [Capturas de Comercial](capturas/) (`comercial_1_tareas.png`, `comercial_2_trigger.png`, `comercial_3_ejecucion.png`, `comercial_3_historial.png`, `comercial_4_consulta.png`, `comercial_4_validacion.png`, `comercial_ifelse.png`)
- [Capturas de Telemetría](capturas/) (`telemetria_1_tareas.png`, `telemetria_2_trigger.png`, `telemetria_3_ejecucion.png`, `telemetria_4_bronce.png`, `telemetria_4_consulta.png`, `telemetria_4_validacion.png`)
- Captura del dashboard AI/BI: `capturas/comercial_dashboard.png`

## Puntos extra

- Notebooks `9.Nb_Reiniciar_Comercial` y `9.Nb_Reiniciar_Telemetria` con `alcance` y `confirmar = SI`.
- `1.Nb_Bronce_Comercial` publica `archivos_cargados` con `taskValues` y el job usa la tarea If/else `HayArchivos`.
- Dashboard **Dashboard Comercial - Oro**, con ventas acumuladas, ventas por ciudad y top 5 de productos por monto.
