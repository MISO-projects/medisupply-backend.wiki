### Evidencias de avance DevOps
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

## Evidencias de cierre sprint

### Burndown chart

<img width="100%" height="auto" alt="Screenshot 2025-10-19 at 9 30 48 PM" src="https://github.com/user-attachments/assets/97bd7206-b770-4d17-8dfc-7081ceaeb673" />


### Velocity chart

<img width="100%" height="auto" alt="Screenshot 2025-10-19 at 9 31 34 PM" src="https://github.com/user-attachments/assets/54b41554-8203-463f-882d-9e57defd31bd" />


### Business value chart

<img width="80%" height="auto" alt="Screenshot 2025-11-02 at 7 32 12 PM" src="https://github.com/user-attachments/assets/3fa368bb-e7af-4075-b99b-7580533a98d7" />

### Release burndown chart

<img width="80%" height="auto" alt="Screenshot 2025-11-02 at 7 36 34 PM" src="https://github.com/user-attachments/assets/c02e8bf7-f8e4-46ab-8a57-99d119065845" />

### Codecoverage chart
#### Coverage de los servicios backend
![render1760928970467](https://github.com/user-attachments/assets/414c0d97-ccb5-4d06-87b4-0f7442dc775d)


#### Coverage de la aplicación web
<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/1d44bd5e-f42f-4355-9ac7-76805ce886a6" />


#### Coverage de la aplicación móvil
<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/d408f515-571d-4a1e-b04a-6e616b94c7f3" />

## Retrospectiva
Después de la retrospectiva realizada con el equipo, se evidenciaron las siguientes conclusiones:

* Es necesario evitar dejar desarrollos y PRs para la última semana y asegurarse de incluir las pruebas unitarias desde el inicio.
* Se acordó mejorar el seguimiento del progreso mediante el uso constante del tablero y reuniones diarias cortas.
* Se mantendrá la comunicación constante y colaboración entre compañeros como fortaleza clave del equipo.
* Se priorizará mejorar la estabilidad de las pruebas y actualizar el tablero y las métricas a tiempo para reflejar el avance real del Sprint.

<img width="100%" height="auto" alt="Screenshot 2025-11-02 at 7 34 09 PM" src="https://github.com/user-attachments/assets/80760891-c605-4a1b-84d6-6fe480b7e840" />

## Historias de usuario detalladas del Sprint 2

[Link a historias de usuario del Sprint 2](https://medisupply-miso.atlassian.net/jira/software/projects/MEDSUP/boards/1/backlog)

## Video con evidencias
[Link del video en voicethread](https://voicethread.com/myvoice/thread/31802398)