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

En la siguiente sección se pueden observar las evidencias de la integración y despliegue continuo de las feature trabajadas en este sprint:

<details>
<summary>CLICK PARA EXPANDIR EVIDENCIA DE EJECUCIÓN</summary>

[Ejecuciones Pipeline CI/CD backend](https://github.com/MISO-projects/medisupply-backend/actions?query=branch%3Amain)

<img alt="image" src="https://github.com/user-attachments/assets/881f15ac-5153-42bb-ad75-b23da8a302ed" />
<img alt="image" src="https://github.com/user-attachments/assets/2895231c-3de6-46d7-ba01-cf3cd70006f1" />


[Ejecuciones Pipeline CI/CD web](https://github.com/MISO-projects/medisupply-web/actions?query=branch%3Amain)
<img alt="image" src="https://github.com/user-attachments/assets/4d7f0368-2c1d-4195-a89e-37115c978ce9" />


[Ejecuciones Pipeline CI/CD mobile](https://github.com/MISO-projects/medisupply-mobile/actions?query=branch%3Amaster)
<img alt="image" src="https://github.com/user-attachments/assets/f6098f90-21e8-403a-93d2-d248e097de6f" />

</details>

### Ejecución de pruebas
Para este sprint se consideraron pruebas unitarias y una prueba de integración, de acuerdo con la estrategia de pruebas.

Las pruebas unitarias se ejecutan automáticamente en cada pull request para verificar que los cambios no rompan la funcionalidad existente; el merge se bloquea si alguna prueba falla.

#### Pruebas unitarias backend

<details>
<summary>CLICK PARA EXPANDIR EVIDENCIA DE EJECUCIÓN</summary>

Todos los pull request ejecutan las pruebas, a continuación se agrega evidencia de un caso puntual, se puede acceder a los enlaces para visualizar la ejecución en el pipeline, las imágenes se agregan como soporte visual.

[Pruebas ejecutadas para pull requests](https://github.com/MISO-projects/medisupply-backend/actions/workflows/ci-tests.yml)

<img alt="image" src="https://github.com/user-attachments/assets/2d6794e9-8f88-4612-b817-50c54bd16066" />

[Ejecución específica pruebas PR registro de visitas](https://github.com/MISO-projects/medisupply-backend/actions/runs/19019868720)

<img alt="image" src="https://github.com/user-attachments/assets/907a5fc2-405c-4f72-a678-4d8aa2398743" />

[Ejecución pruebas sobre servicio de clientes](https://github.com/MISO-projects/medisupply-backend/actions/runs/19019868720/job/54313178770)

<img alt="image" src="https://github.com/user-attachments/assets/232eb3ce-6e01-469f-8a23-fe1dde2ad061" />

</details>

#### Pruebas de integración backend
Se implementó una prueba de integración correspondiente al flujo **pedido → inventario**, con el objetivo de validar el descuento de stock y la trazabilidad mínima en la base de datos tras la creación de un pedido.

<details>
<summary>CLICK PARA EXPANDIR EVIDENCIA DE EJECUCIÓN</summary>


[Pruebas de integración ejecutadas para pull requests](https://github.com/MISO-projects/medisupply-backend/actions/workflows/ci-integration-tests.yml)

<img alt="image" src="https://github.com/user-attachments/assets/951588c6-d5e2-4d5a-9794-11125a1de1a9" />

[Ejecución prueba de integración servicio pedido -> inventario](https://github.com/MISO-projects/medisupply-backend/actions/runs/19020068853/job/54313666968)

<img alt="image" src="https://github.com/user-attachments/assets/267d21cb-9447-4846-b233-2655304f73f4" />


</details>


#### Coverage de los servicios backend
Mediante la ejecución del script [run_tests_coverage.sh](https://github.com/MISO-projects/medisupply-backend/blob/main/run_tests_coverage.sh) se genera el siguiente reporte de coverage:

[coverage-backend.pdf](https://github.com/user-attachments/files/23294758/coverage-backend.pdf)

#### Pruebas unitarias frontend
Las pruebas unitarias para la aplicación Angular se ejecutan también en el pipeline

<details>
<summary>CLICK PARA EXPANDIR EVIDENCIA DE EJECUCIÓN</summary>

[Pruebas unitarias ejecutadas para pull requests](https://github.com/MISO-projects/medisupply-web/actions/workflows/main-ci.yml)

<img alt="image" src="https://github.com/user-attachments/assets/70e08321-0db1-4b12-b25b-5b8a458ae7c7" />

[Ejecución de pruebas de PR específico](https://github.com/MISO-projects/medisupply-web/actions/runs/18999766502/job/54264802138)

<img alt="image" src="https://github.com/user-attachments/assets/df3bbbea-fa2f-405a-b535-f05080253b8f" />


</details>


#### Coverage de la aplicación web
Este coverage se genera ejecutando el comando `ng test --code-coverage --no-watch --browsers=ChromeHeadless`

[coverage-web.pdf](https://github.com/user-attachments/files/23294760/coverage-web.pdf)


#### Pruebas unitarias app movil
Las pruebas unitarias para la aplicación móvil se ejecutan también en el pipeline

<details>
<summary>CLICK PARA EXPANDIR EVIDENCIA DE EJECUCIÓN</summary>

[Pruebas unitarias ejecutadas para pull requests](https://github.com/MISO-projects/medisupply-mobile/actions/workflows/ci-tests.yml)

<img alt="image" src="https://github.com/user-attachments/assets/dcd8daf6-9c51-4d80-9d6b-ee99f489cae9" />

[Ejecución específica](https://github.com/MISO-projects/medisupply-mobile/actions/runs/19002892467/job/54272105927)

<img alt="image" src="https://github.com/user-attachments/assets/13683af2-f028-4260-98e9-66566610793b" />

</details>


#### Coverage de la aplicación móvil
<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/d408f515-571d-4a1e-b04a-6e616b94c7f3" />


## Evidencias de cierre sprint

### Burndown chart

<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/7ace93a7-d110-47a4-9279-209b561fab83" />

### Velocity chart

<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/de522baf-093c-43b4-ab36-f06bda496aba" />

### Business value chart

<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/e4425576-f93a-4794-a9c8-19e1bb4b39d8" />

### Release burndown chart

<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/0fb86cc1-1ef7-4ce4-a332-14a749db62bd" />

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
[Link del video en voicethread](https://voicethread.com/myvoice/thread/31863952/180375773)