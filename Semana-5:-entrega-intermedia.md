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

<img width="100%" height="auto" alt="Screenshot 2025-11-09 at 4 48 31 PM" src="https://github.com/user-attachments/assets/b08f06f5-5176-41d2-8e87-fbc9bef1099d" />

### Velocity chart

<img width="100%" height="auto" alt="Screenshot 2025-11-09 at 4 47 53 PM" src="https://github.com/user-attachments/assets/3bd41671-130a-4916-81a0-10c498b9cde3" />


### Business value chart

<img width="100%" height="auto" alt="Screenshot 2025-11-09 at 4 43 00 PM" src="https://github.com/user-attachments/assets/4051bee8-dd76-405b-8034-557993ff0d00" />


## Tablero del proyecto
https://medisupply-miso.atlassian.net/jira/software/projects/MEDSUP/boards/1

## Video con evidencias
[Link del video en voicethread](https://voicethread.com/myvoice/thread/31893877)