## Evidencias de avance DevOps
Se han realizado las configuraciones necesarias para la integración continua y el despliegue continuo de los servicios. 

En los siguientes links se pueden ver las evidencias de la integración continua y el despliegue continuo:
#### Backend
- [Integración continua](https://github.com/MISO-projects/medisupply-backend/actions/workflows/ci-tests.yml)
- [Despliegue continuo](https://github.com/MISO-projects/medisupply-backend/actions/workflows/cd-deploy.yml)

#### Frontend
- [Integración continua](https://github.com/MISO-projects/medisupply-web/actions/workflows/main-ci.yml)
- [Despliegue continuo](https://github.com/MISO-projects/medisupply-web/actions/workflows/deploy-gke.yml)

#### Mobile
- [Integración continua](https://github.com/MISO-projects/medisupply-mobile/actions/workflows/ci-tests.yml)
- [Despliegue continuo](https://github.com/MISO-projects/medisupply-mobile/actions/workflows/cd-deploy.yml)

### Sprint Backlog y asignación por integrante
Se puede ver la asignación de tareas y la puntuación respectiva en el [tablero del proyecto](https://medisupply-miso.atlassian.net/jira/software/projects/MEDSUP/boards/1)

### Commits / pullrequest
En los siguientes links se pueden ver los commits y los pull requests para cada repositorio:
- [Backend - Commits](https://github.com/MISO-projects/medisupply-backend/commits/main)
- [Backend - Pull requests](https://github.com/MISO-projects/medisupply-backend/pulls)
- [Frontend - Commits](https://github.com/MISO-projects/medisupply-web/commits/main)
- [Frontend - Pull requests](https://github.com/MISO-projects/medisupply-web/pulls)
- [Mobile - Commits](https://github.com/MISO-projects/medisupply-mobile/pulls)
- [Mobile - Pull requests](https://github.com/MISO-projects/medisupply-mobile/pulls)

### Flujo de trabajo y estrategia de versionamiento

Para el flujo de trabajo se utilizó el flujo de trabajo trunk based development, donde 
se mantiene una rama principal (main) y se crean ramas para cada funcionalidad o bugfix.
Cuando se completa una funcionalidad o se soluciona un bug, se crea un pull request a la rama main. 
En este pull request se ejecutan las pruebas unitarias para verificar que el cambio no rompa la funcionalidad existente.
El merge se bloquea si no pasan las pruebas unitarias.
Cuando se completa un pull request, se mergea a la rama main donde se realiza el despliegue al cluster de GKE, 
utilizando los archivos de configuración de Kubernetes en el repositorio. La siguiente imagen muestra el flujo de trabajo:

<img width="50%" alt="thrunk" src="https://github.com/user-attachments/assets/6ae882ad-e91b-4a25-9a13-b6158c76c0e5" />

### Ejecución de pruebas
Para este sprint se consideraron únicamente pruebas unitarias, de acuerdo a la estrategia de pruebas.
Las pruebas unitarias se ejecutan en el pull request para verificar que el cambio no rompa la funcionalidad existente.
El merge se bloquea si no pasan las pruebas unitarias. En los enlaces asociados en la sección de evidencias de avance se pueden ver las pruebas unitarias.

- [Ejecución de pruebas unitarias para integración continua backend](https://github.com/MISO-projects/medisupply-backend/actions/workflows/ci-tests.yml)
- [Ejecución de pruebas unitarias para integración continua frontend](https://github.com/MISO-projects/medisupply-web/actions/workflows/main-ci.yml)
- [Ejecución de pruebas unitarias para integración continua app mobile](https://github.com/MISO-projects/medisupply-mobile/actions/workflows/ci-tests.yml)


Durante el transcurso del sprint se crearan las pruebas de integración entre el servicio de pedido e inventario

## Métricas de avance semanal

### Burndown chart

<img width="100%" height="auto" alt="Screenshot 2025-11-16 at 8 00 59 PM" src="https://github.com/user-attachments/assets/f41c2f27-bfd5-417b-a22a-5b1e7f05b1f8" />

### Velocity chart

<img width="100%" height="auto" alt="Screenshot 2025-11-09 at 4 47 53 PM" src="https://github.com/user-attachments/assets/3bd41671-130a-4916-81a0-10c498b9cde3" />


### Business value chart

<img width="100%" height="auto" alt="Screenshot 2025-11-09 at 4 43 00 PM" src="https://github.com/user-attachments/assets/4051bee8-dd76-405b-8034-557993ff0d00" />

## Sistema de Detección de Alertas Sospechosas en Inventario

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

1. AJUSTE_MASIVO
- **Descripción**: Múltiples ajustes en corto tiempo por el mismo usuario
- **Umbral**: 5+ ajustes en 30 minutos
- **Severidad**: ALTA

2. ELIMINACION_SOSPECHOSA
- **Descripción**: Eliminación de grandes cantidades de stock
- **Umbral**: Cantidad > 100 unidades
- **Severidad**: CRITICA

3. ACTIVIDAD_NOCTURNA
- **Descripción**: Operaciones fuera del horario laboral
- **Umbral**: Operaciones entre 22:00 - 06:00
- **Severidad**: MEDIA

4. CAMBIO_ESTADO_RAPIDO
- **Descripción**: Cambios de estado frecuentes del mismo lote
- **Umbral**: 3+ cambios en 1 hora
- **Severidad**: ALTA

5. DISMINUCION_SOSPECHOSA
- **Descripción**: Disminución significativa de stock
- **Umbral**: Reducción > 50% y > 50 unidades
- **Severidad**: ALTA

6. MULTIPLES_PRODUCTOS_MODIFICADOS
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

## Tablero del proyecto
https://medisupply-miso.atlassian.net/jira/software/projects/MEDSUP/boards/1

## Video con evidencias
[Link del video en voicethread](https://voicethread.com/myvoice/thread/31893877)



