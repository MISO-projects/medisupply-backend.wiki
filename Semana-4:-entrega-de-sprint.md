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
Para este sprint se consideraron pruebas unitarias y una prueba de integración, de acuerdo con la estrategia de pruebas.

Las pruebas unitarias se ejecutan automáticamente en cada pull request para verificar que los cambios no rompan la funcionalidad existente; el merge se bloquea si alguna prueba falla.

Además, se implementó una prueba de integración correspondiente al flujo **pedido → inventario**, con el objetivo de validar el descuento de stock y la trazabilidad mínima en la base de datos tras la creación de un pedido.
En los enlaces asociados en la sección de evidencias de avance se pueden consultar los resultados de las ejecuciones de pruebas.

## Evidencias de cierre sprint

### Burndown chart

<img width="100%" height="auto" alt="Screenshot 2025-11-02 at 7 52 48 PM" src="https://github.com/user-attachments/assets/938a9cef-b173-4dec-acb0-b4d9f0d83a62" />

### Velocity chart

<img width="100%" height="auto" alt="Screenshot 2025-11-02 at 7 53 44 PM" src="https://github.com/user-attachments/assets/65558221-b5e9-4dd9-a717-16924978f2cc" />

### Business value chart

<img width="100%" height="auto" alt="Screenshot 2025-11-02 at 7 32 12 PM" src="https://github.com/user-attachments/assets/3fa368bb-e7af-4075-b99b-7580533a98d7" />

### Release burndown chart

<img width="100%" height="auto" alt="Screenshot 2025-11-02 at 7 36 34 PM" src="https://github.com/user-attachments/assets/c02e8bf7-f8e4-46ab-8a57-99d119065845" />

### Codecoverage chart
#### Coverage de los servicios backend
![render1760928970467](https://github.com/user-attachments/assets/414c0d97-ccb5-4d06-87b4-0f7442dc775d)


#### Coverage de la aplicación web

<img width="100%" height="auto" alt="Screenshot 2025-11-02 at 8 24 31 PM" src="https://github.com/user-attachments/assets/2d29fe58-d33c-4504-8056-fc6008bf6b33" />


#### Coverage de la aplicación móvil
<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/d408f515-571d-4a1e-b04a-6e616b94c7f3" />

## Retrospectiva
Después de la retrospectiva realizada con el equipo, se evidenciaron las siguientes conclusiones:

* Es necesario validar las dependencias entre HU previo a la asignación.
* Mejorar la coordinación con el tutor para las reuniones de demo.
* Ser más explícitos con los entregables de la semana.
* Es necesario evitar dejar desarrollos y PRs para la última semana y asegurarse de incluir las pruebas unitarias desde el inicio.
* Se mantendrá la comunicación constante y colaboración entre compañeros como fortaleza clave del equipo.

<img width="100%" height="auto" alt="Screenshot 2025-11-02 at 7 34 09 PM" src="https://github.com/user-attachments/assets/80760891-c605-4a1b-84d6-6fe480b7e840" />

## Historias de usuario detalladas del Sprint 3

[Link a historias de usuario del Sprint 3](https://medisupply-miso.atlassian.net/jira/software/projects/MEDSUP/boards/1/backlog)

## Video con evidencias
[Link del video en voicethread](https://voicethread.com/myvoice/thread/31802398)