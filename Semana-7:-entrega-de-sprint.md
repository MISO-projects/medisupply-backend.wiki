## 1. Evidencias de avance DevOps
Se han realizado las configuraciones necesarias para la integración continua y el despliegue continuo de los servicios. 

### a) Commits / Pull requests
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

### Commits / pullrequest
En los siguientes links se pueden ver los commits y los pull requests para cada repositorio:
- [Backend - Commits](https://github.com/MISO-projects/medisupply-backend/commits/main)
- [Backend - Pull requests](https://github.com/MISO-projects/medisupply-backend/pulls)
- [Frontend - Commits](https://github.com/MISO-projects/medisupply-web/commits/main)
- [Frontend - Pull requests](https://github.com/MISO-projects/medisupply-web/pulls)
- [Mobile - Commits](https://github.com/MISO-projects/medisupply-mobile/pulls)
- [Mobile - Pull requests](https://github.com/MISO-projects/medisupply-mobile/pulls)

### b) Flujo de trabajo y estrategia de versionamiento

Para el flujo de trabajo se utilizó el flujo de trabajo trunk based development, donde 
se mantiene una rama principal (main) y se crean ramas para cada funcionalidad o bugfix.
Cuando se completa una funcionalidad o se soluciona un bug, se crea un pull request a la rama main. 
En este pull request se ejecutan las pruebas unitarias para verificar que el cambio no rompa la funcionalidad existente.
El merge se bloquea si no pasan las pruebas unitarias.
Cuando se completa un pull request, se mergea a la rama main donde se realiza el despliegue al cluster de GKE, 
utilizando los archivos de configuración de Kubernetes en el repositorio. La siguiente imagen muestra el flujo de trabajo:

<img width="60%" alt="thrunk" src="https://github.com/user-attachments/assets/6ae882ad-e91b-4a25-9a13-b6158c76c0e5" />

En la siguiente sección se pueden observar las evidencias de la integración y despliegue continuo de las feature trabajadas en este sprint:

[Ejecuciones Pipeline CI/CD backend](https://github.com/MISO-projects/medisupply-backend/actions?query=branch%3Amain)
<details>
<summary>CLICK PARA EXPANDIR EVIDENCIA DE EJECUCIÓN</summary>

<img alt="image" src="https://github.com/user-attachments/assets/881f15ac-5153-42bb-ad75-b23da8a302ed" />
<img alt="image" src="https://github.com/user-attachments/assets/2895231c-3de6-46d7-ba01-cf3cd70006f1" />

</details>


[Ejecuciones Pipeline CI/CD web](https://github.com/MISO-projects/medisupply-web/actions?query=branch%3Amain)
<details>
<summary>CLICK PARA EXPANDIR EVIDENCIA DE EJECUCIÓN</summary>

<img alt="image" src="https://github.com/user-attachments/assets/4d7f0368-2c1d-4195-a89e-37115c978ce9" />
</details>

[Ejecuciones Pipeline CI/CD mobile](https://github.com/MISO-projects/medisupply-mobile/actions?query=branch%3Amaster)
<details>
<summary>CLICK PARA EXPANDIR EVIDENCIA DE EJECUCIÓN</summary>

<img alt="image" src="https://github.com/user-attachments/assets/f6098f90-21e8-403a-93d2-d248e097de6f" />
</details>

[APK generado](https://github.com/MISO-projects/medisupply-mobile/actions/runs/19599382366)

### c) Ejecución de pruebas
Para este sprint se siguieron agregando pruebas unitarias y se mejoraron las pruebas de integración para cubrir un flujo más extenso.

Las pruebas unitarias se ejecutan automáticamente en cada pull request para verificar que los cambios no rompan la funcionalidad existente; el merge se bloquea si alguna prueba falla.

#### Pruebas unitarias backend
Todos los pull request ejecutan las pruebas, a continuación se agrega evidencia de un caso puntual, se puede acceder a los enlaces para visualizar la ejecución en el pipeline, las imágenes se agregan como soporte visual.

<details>
<summary>CLICK PARA EXPANDIR EVIDENCIA DE EJECUCIÓN</summary>


[Pruebas ejecutadas para pull requests](https://github.com/MISO-projects/medisupply-backend/actions/workflows/ci-tests.yml)

<img alt="image" src="https://github.com/user-attachments/assets/a9f49dcb-0e5b-4123-930c-2206b1c7055b" />

[Ejecución específica pruebas PR auditoría de movimientos](https://github.com/MISO-projects/medisupply-backend/actions/runs/19596899913/job/56122718940)

<img alt="image" src="https://github.com/user-attachments/assets/606d80c3-e11c-400d-91f6-6d5f1bc6af56" />


</details>

#### Pruebas de integración backend
Se implementó una prueba de integración correspondiente al flujo **crear vendedor → crear proveedor → crear producto → crear inventario → crear cliente → crear orden → verificar orden → crear conductor → crear vehículo → crear ruta**, con el objetivo de validar el flujo completo de todos los pasos necesarios para crear un pedido y una ruta de entrega.

<details>
<summary>CLICK PARA EXPANDIR EVIDENCIA DE EJECUCIÓN</summary>

[Pruebas de integración ejecutadas para pull requests](https://github.com/MISO-projects/medisupply-backend/actions/workflows/ci-integration-tests.yml)

<img alt="image" src="https://github.com/user-attachments/assets/e12c3858-a675-4e76-8845-77f93f10ed45" />

[Ejecución prueba de integración completa](https://github.com/MISO-projects/medisupply-backend/actions/runs/19600754223/job/56131928786#step:15:208)

<img alt="image" src="https://github.com/user-attachments/assets/37e88c14-4b82-4317-89c7-0c5423cab3a5" />

<img alt="image" src="https://github.com/user-attachments/assets/e3c9e655-f03d-41f0-b37c-0e1ebcb42d35" />

<img alt="image" src="https://github.com/user-attachments/assets/8f1f0de2-51fd-4c39-bf6d-4599f5bf971a" />

</details>

#### Pruebas unitarias frontend
Las pruebas unitarias para la aplicación Angular se ejecutan también en el pipeline

<details>
<summary>CLICK PARA EXPANDIR EVIDENCIA DE EJECUCIÓN</summary>

[Pruebas unitarias ejecutadas para pull requests](https://github.com/MISO-projects/medisupply-web/actions/workflows/main-ci.yml)

<img alt="image" src="https://github.com/user-attachments/assets/b478cd28-c543-41ea-9751-47d241f1ca83" />

[Ejecución de pruebas de PR específico](https://github.com/MISO-projects/medisupply-web/actions/runs/19187164181/job/54855957916#step:7:599)

</details>

#### Pruebas unitarias app movil
Las pruebas unitarias para la aplicación móvil se ejecutan también en el pipeline

<details>
<summary>CLICK PARA EXPANDIR EVIDENCIA DE EJECUCIÓN</summary>

[Pruebas unitarias ejecutadas para pull requests](https://github.com/MISO-projects/medisupply-mobile/actions/workflows/ci-tests.yml)

<img alt="image" src="https://github.com/user-attachments/assets/e3a12019-7885-48f4-af12-ab832adae6a4" />


[Ejecución específica](https://github.com/MISO-projects/medisupply-mobile/actions/runs/19597814683/job/56124851207#step:5:168)

<img alt="image" src="https://github.com/user-attachments/assets/91459bc5-d998-4d7b-8cd6-64d6369712a7" />

</details>

#### Pruebas e2e 
Se construyó una prueba e2e para verificar el happy path, tal como describe el [documento de la prueba](https://github.com/MISO-projects/medisupply-backend/wiki/Prueba-E2E).

Estas pruebas se ejecutan con el script `./tests/e2e/run_e2e_tests.sh`

[test-e2e.pdf](https://github.com/user-attachments/files/23692234/test-e2e.pdf)

#### Pruebas de carga
Se realizaron pruebas de carga sobre los servicios que conforman el componente de órdenes utilizando K6. Los resultados se detallan en el documento de [pruebas de carga](https://github.com/MISO-projects/medisupply-backend/wiki/Pruebas-de-carga)

#### Pruebas de accesibilidad

Las pruebas de accesibilidad realizadas con Axe se detallan en el documento de [pruebas de accesiblidad](https://github.com/MISO-projects/medisupply-backend/wiki/Pruebas-de-accesibilidad)


## 2. Evidencias de cierre sprint

### a) Burndown chart

<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/7ace93a7-d110-47a4-9279-209b561fab83" />

### b) Velocity chart

<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/de522baf-093c-43b4-ab36-f06bda496aba" />

### c) Business value chart

<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/e4425576-f93a-4794-a9c8-19e1bb4b39d8" />

### d) Release burndown chart

<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/ed103166-7501-4131-ab95-8a5c93126ad4" />

### e) Code coverage 

* Coverage de los servicios backend
Mediante la ejecución del script [run_tests_coverage.sh](https://github.com/MISO-projects/medisupply-backend/blob/main/run_tests_coverage.sh) se genera el siguiente reporte de coverage:

  [test-coverage-backend.pdf](https://github.com/user-attachments/files/23692105/test-coverage-backend.pdf)

* Coverage de la aplicación web
Este coverage se genera ejecutando el comando `ng test --code-coverage --no-watch --browsers=ChromeHeadless`

  [test-coverage-web.pdf](https://github.com/user-attachments/files/23692163/test-coverage-web.pdf)

### f) Retrospectiva
Después de la retrospectiva realizada con el equipo, se evidenciaron las siguientes conclusiones:

* La comunicación constante y colaboración entre compañeros fue una de las fortalezas clave del equipo.
* Es importante verificar tareas que pueden tener una misma dependencias común para evitar implementaciones similares en paralelo
* Mejorar las evidencias de los pull request para facilitar su revisión y entendimiento
* Es necesario evitar dejar desarrollos y PRs para la última semana y asegurarse de incluir las pruebas unitarias desde el inicio.


<img alt="image" src="https://github.com/user-attachments/assets/bfb68c4a-1038-45af-88f7-ccd86151f61b" />

## 3. Documentación del producto final

### a) Documentación técnica

[Link a documentación](https://github.com/MISO-projects/medisupply-backend/wiki/Documentación-técnica)

### b) Instructivo de usuario para el uso del producto

* [Instructivo Web](https://github.com/MISO-projects/medisupply-backend/wiki/Instructivo-de-usuario-para-el-uso-del-producto-%E2%80%90-Web)

* [Instructivo Movil](https://github.com/MISO-projects/medisupply-backend/wiki/Instructivo-de-usuario-para-el-uso-del-producto-%E2%80%90-Movil)

## 4. Tablero del proyecto
https://medisupply-miso.atlassian.net/jira/software/projects/MEDSUP/boards/1

[Listado historias completadas Jira](https://medisupply-miso.atlassian.net/issues/?jql=type%20%3D%20Story%20AND%20project%20%3D%20MEDSUP%20AND%20status%20%3D%20Finalizado%20AND%20statuscategory%20%3D%20Complete%0AORDER%20BY%20updated%20DESC%2C%20%22cf%5B10020%5D%22%20ASC)


## 5. Video con evidencias
[Link del video en voicethread](https://voicethread.com/myvoice/thread/31863952/180375773)