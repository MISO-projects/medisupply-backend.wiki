# Sistema de Detección de Alertas Sospechosas en Inventario

## Descripción

Sistema automatizado de auditoría y detección de patrones sospechosos en las operaciones de inventario. Genera alertas en tiempo real cuando detecta actividades que podrían indicar manipulación o errores graves.

## Arquitectura

### Flujo de Datos

```
┌─────────────────┐
│   INVENTARIO    │  1. Operaciones (CREAR, DISMINUIR, etc.)
│   Service       │     ↓
└────────┬────────┘  2. Publica evento a Pub/Sub
         │
         ▼
┌─────────────────┐
│   Pub/Sub       │  3. Topic: inventory-events
│  Topic          │     ↓
└────────┬────────┘  4. Suscripción push
         │
         ▼
┌─────────────────┐
│   AUDITORIA     │  5. Procesa evento
│   Service       │  6. Detecta patrones
│                 │  7. Genera alertas
└────────┬────────┘  8. Envía notificaciones
         │
         ├──────────────────┬─────────────────┐
         ▼                  ▼                 ▼
    ┌─────────┐       ┌──────────┐     ┌─────────┐
    │  Email  │       │   Logs   │     │  BD     │
    └─────────┘       └──────────┘     └─────────┘
                                             │
                                             ▼
                                      ┌──────────┐
                                      │Dashboard │
                                      │ (BFF-Web)│
                                      └──────────┘
```

## Patrones Detectados

### 1. AJUSTE_MASIVO
- **Descripción**: Múltiples ajustes en corto tiempo por el mismo usuario
- **Umbral**: 5+ ajustes en 30 minutos
- **Severidad**: ALTA

### 2. ELIMINACION_SOSPECHOSA
- **Descripción**: Eliminación de grandes cantidades de stock
- **Umbral**: Cantidad > 100 unidades
- **Severidad**: CRITICA

### 3. ACTIVIDAD_NOCTURNA
- **Descripción**: Operaciones fuera del horario laboral
- **Umbral**: Operaciones entre 22:00 - 06:00
- **Severidad**: MEDIA

### 4. CAMBIO_ESTADO_RAPIDO
- **Descripción**: Cambios de estado frecuentes del mismo lote
- **Umbral**: 3+ cambios en 1 hora
- **Severidad**: ALTA

### 5. DISMINUCION_SOSPECHOSA
- **Descripción**: Disminución significativa de stock
- **Umbral**: Reducción > 50% y > 50 unidades
- **Severidad**: ALTA

### 6. MULTIPLES_PRODUCTOS_MODIFICADOS
- **Descripción**: Muchos productos modificados por un usuario en poco tiempo
- **Umbral**: 10+ productos diferentes en 1 hora
- **Severidad**: MEDIA


## Notificaciones por Email

### Formato del Email

Las alertas de severidad ALTA y CRITICA se envían por email automáticamente con:

- **Asunto**: Alerta de Inventario: {TIPO} - {SEVERIDAD}
- **Contenido**:
  - Tipo de alerta
  - Severidad (con código de color)
  - Mensaje descriptivo
  - Detalles del evento (operación, usuario, IP, timestamp)
  - Información adicional (metadatos)

### Configuración de Emails

Los destinatarios pueden configurar qué severidades desean recibir:

```json
{
  "severidades_minimas": ["ALTA", "CRITICA"]
}
```

Opciones:
- `["BAJA", "MEDIA", "ALTA", "CRITICA"]` - Todas
- `["MEDIA", "ALTA", "CRITICA"]` - Media y superiores
- `["ALTA", "CRITICA"]` - Solo altas y críticas (recomendado)
- `["CRITICA"]` - Solo críticas

## Dashboard

### Estadísticas Disponibles

- Total de alertas generadas
- Distribución por severidad
- Distribución por estado (PENDIENTE, REVISADO, RESUELTO, FALSA_ALARMA)
- Distribución por tipo
- Alertas en las últimas 24 horas
- Alertas pendientes de revisión

### Estados de Alertas

- **PENDIENTE**: Alerta nueva, requiere revisión
- **REVISADO**: Alerta revisada por un administrador
- **RESUELTO**: Problema identificado y resuelto
- **FALSA_ALARMA**: Alerta generada sin problema real


## Logs

Los eventos y alertas se registran en los logs con el siguiente formato:

```
INFO - Evento de inventario recibido: CREAR
WARNING - ALERTA DE SEGURIDAD: AJUSTE_MASIVO - Severidad: ALTA - Usuario ha realizado 5 ajustes en los últimos 30 minutos
INFO - Email enviado a seguridad@medisupply.com
```




