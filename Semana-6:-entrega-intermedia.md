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

En la siguiente sección se pueden observar las evidencias de la integración y despliegue continuo de las feature trabajadas en este sprint:

<details>
<summary>CLICK PARA EXPANDIR EVIDENCIA DE EJECUCIÓN</summary>

[Ejecuciones Pipeline CI/CD backend](https://github.com/MISO-projects/medisupply-backend/actions?query=branch%3Amain)

<img alt="image" src="https://github.com/user-attachments/assets/7ddfef2b-f238-457d-8678-870220532744" />


[Ejecuciones Pipeline CI/CD web](https://github.com/MISO-projects/medisupply-web/actions?query=branch%3Amain)

<img alt="image" src="https://github.com/user-attachments/assets/3cd546b9-66a8-4ba2-b52e-479f660a2488" />


[Ejecuciones Pipeline CI/CD mobile](https://github.com/MISO-projects/medisupply-mobile/actions?query=branch%3Amaster)

<img alt="image" src="https://github.com/user-attachments/assets/51eb4cbb-3f72-48c6-874f-4040f871b691" />


</details>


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

<img width="100%" height="auto" alt="Screenshot 2025-11-16 at 8 15 59 PM" src="https://github.com/user-attachments/assets/a09a8f14-08b6-4885-955d-962e8be8e31f" />
c-fac5173a571c" />

### Business value chart

<img width="100%" height="auto" alt="Screenshot 2025-11-16 at 8 03 24 PM" src="https://github.com/user-attachments/assets/7f32866f-1fe3-4e69-9902-da3b46b8605f" />

## Tablero del proyecto
https://medisupply-miso.atlassian.net/jira/software/projects/MEDSUP/boards/1

## Video con evidencias
[Link del video en voicethread](https://voicethread.com/myvoice/thread/31893877)



