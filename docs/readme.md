# 📐 Detalle del flujo de automatización

## Trigger

El flujo se activa con cada nuevo correo recibido en el **buzón compartido de monitoreo**, filtrando únicamente los enviados por Veeam. La frecuencia de verificación es de **1 minuto**.

---

## Acciones principales

### 1. Extracción de datos del correo
Se parsea el asunto del email para obtener:
- **Nombre del job** de backup
- **Estado** de la ejecución: `Success`, `Warning` o `Error`

### 2. Consulta del historial (SharePoint)
Se busca en la lista de SharePoint el registro correspondiente al job, filtrando por nombre (`Title eq JobName`). Esto permite conocer el estado de ejecuciones anteriores.

### 3. Inicialización de variables de fecha
Se calculan dos variables:
- `Today` → fecha actual en formato `yyyy-MM-dd`
- `Yesterday` → fecha del día anterior

Estas variables se usan para comparar la última vez que el job ejecutó en Warning o Error.

### 4. Lógica de decisión

```
Si estado == "Error"
  → Notificar siempre

Si estado == "Warning"
  → ¿Última ejecución también fue Warning?
      Sí → Warning persistente → Notificar y escalar
      No → Warning nuevo → Registrar, no notificar aún

Si estado == "Success"
  → Actualizar registro, no notificar
```

### 5. Actualización del histórico
Al finalizar, se actualiza (o crea) el registro del job en SharePoint con el estado y fecha de la última ejecución. Esto alimenta la lógica de detección de persistencia en la próxima ejecución.

---

## Variables del flujo

| Variable | Tipo | Descripción |
|---|---|---|
| `JobName` | String | Nombre del job extraído del email |
| `JobStatus` | String | Estado: Success / Warning / Error |
| `Today` | String | Fecha actual (yyyy-MM-dd) |
| `Yesterday` | String | Fecha de ayer (yyyy-MM-dd) |

---

## Almacenamiento en SharePoint

La lista de SharePoint actúa como memoria del flujo. Estructura de columnas:

| Columna | Descripción |
|---|---|
| `Title` | Nombre del job (clave de búsqueda) |
| `LastStatus` | Último estado registrado |
| `LastRun` | Fecha de la última ejecución |
| `WarningCount` | Contador de warnings consecutivos |
