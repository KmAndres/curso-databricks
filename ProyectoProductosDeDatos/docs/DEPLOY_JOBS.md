# Jobs y YAML del bundle

## `Job_Comercial`

- **Producto:** Comercial (batch).
- **Flujo:**
  1. `bronce`: carga `clientes`, `productos` y `ventas` desde landing a `comercial.bronce` con `COPY INTO`; publica `archivos_cargados`.
  2. `evaluar_carga`: valida que haya archivos nuevos (`archivos_cargados > 0`).
  3. `plata_clientes` y `plata_productos`: SCD2 si la condición es `true`.
  4. `plata_ventas`: transforma ventas; depende de las dos tareas anteriores.
  5. `oro`: genera las métricas de oro.
- **Trigger:** diario.
- **Notificación:** correo en caso de falla.

## `Job_Telemetria`

- **Producto:** Telemetría (llegada de archivos).
- **Flujo:**
  1. `config`: prepara catálogo, schemas y volúmenes.
  2. `bronce`: lee CSV en streaming hacia `telemetria.bronce.lecturas`.
  3. `plata`: limpia y aplica MERGE idempotente a `telemetria.plata.lecturas`.
  4. `oro`: crea lecturas más recientes, tendencias y resumen de 10 minutos.
- **Trigger:** llegada de archivos a `/Volumes/telemetria/landing/eventos/`.
- **Estado:** pausado.
- **Notificación:** correo en caso de falla.

## YAML del bundle

- `databricks.yml`: define el bundle `curso-databricks`, incluye `resources/*.yml` y expone el target `default`.
- `resources/comercial.job.yml`: definición de `Job_Comercial` y sus tareas/dependencias.
- `resources/telemetria.job.yml`: definición de `Job_Telemetria` y su trigger de llegada de archivos.
- Los notebooks referenciados están en `ProyectoProductosDeDatos/.../resources/notebook/`.

## Validación

```sh
databricks bundle validate --strict --target default
```