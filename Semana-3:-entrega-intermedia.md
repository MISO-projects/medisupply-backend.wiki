## Evidencias de avance DevOps
Se han realizado las configuraciones necesarias para la integración continua y el despliegue continuo de los servicios. 

En los siguientes links se pueden ver las evidencias de la integración continua y el despliegue continuo:
#### Backend
- [Integración continua](https://github.com/MISO-projects/medisupply-backend/actions/workflows/ci-tests.yml)
- [Despliegue continuo](https://github.com/MISO-projects/medisupply-backend/actions/workflows/cd-deploy.yml)

#### Frontend
- [Integración continua](https://github.com/MISO-projects/medisupply-web/actions/workflows/main-ci.yml)
- [Despliegue continuo](https://github.com/MISO-projects/medisupply-web/actions/workflows/deploy-gke.yml)

### Commits / pullrequest
En los siguientes links se pueden ver los commits y los pull requests para cada repositorio:
- [Backend - Commits](https://github.com/MISO-projects/medisupply-backend/commits/main)
- [Backend - Pull requests](https://github.com/MISO-projects/medisupply-backend/pulls)
- [Frontend - Commits](https://github.com/MISO-projects/medisupply-web/commits/main)
- [Frontend - Pull requests](https://github.com/MISO-projects/medisupply-web/pulls)
- [Mobile - Commits](https://github.com/MISO-projects/medisupply-mobile/pulls)
- [Mobile - Pull requests](https://github.com/MISO-projects/medisupply-mobile/pulls)

### Sprint Backlog y asignación por integrante
Se puede ver la asignación de tareas y la puntuación respectiva en el [tablero del proyecto](https://medisupply-miso.atlassian.net/jira/software/projects/MEDSUP/boards/1)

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

Durante el transcurso del sprint se crearan las pruebas de integración entre el servicio de pedido e inventario

## Métricas de avance semanal

### Burndown chart

<img width="100%" height="auto" alt="Screenshot 2025-10-26 at 6 14 47 PM" src="https://github.com/user-attachments/assets/f223eb6f-d85d-4ea3-9e54-20209556c0f6" />

### Velocity chart

<img width="100%" height="auto" alt="Screenshot 2025-10-26 at 6 13 58 PM" src="https://github.com/user-attachments/assets/d4296c87-3de6-40e7-937b-32c3dca55448" />

### Business value chart
<img width="100%" height="auto" alt="Screenshot 2025-10-26 at 6 12 49 PM" src="https://github.com/user-attachments/assets/0dcb7e9d-86d5-4de6-bab1-b9ee692ad567" />

## Tablero del proyecto
https://medisupply-miso.atlassian.net/jira/software/projects/MEDSUP/boards/1

## Video con evidencias
[Link del video en voicethread](https://voicethread.com/myvoice/thread/31802398)