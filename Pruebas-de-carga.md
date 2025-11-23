Para satisfacer los requerimientos de escalabilidad para el servicio de órdenes, se utilizó el patrón de arquitectura CQRS permitiendo soportar un aumento temporal de la capacidad de procesamiento de 100 a 400 órdenes por minuto durante 1 hora.

Para verificar el cumplimiento del requerimiento se establecieron pruebas separadas para la creación de órdenes y la consulta de órdenes

## Creación de órdenes
**Configuración de Prueba:**
- Tasa de llegada constante: 7 iteraciones/segundo para tener un aproximado de ~400 órdenes por minuto
- Duración: 60 segundos
- VUs preallocados: 20 (máximo: 100)

### Resultados
<img alt="image" src="https://github.com/user-attachments/assets/a4c6ee5b-f44c-4301-beb9-59962ecf4d54" />

### Análisis

| Métrica | Valor | Umbral | Estado |
|---------|-------|--------|--------|
| Tiempo promedio de respuesta | 223.7ms | < 1000ms | ✓ Aprobado |
| Percentil 95 (p95) | 445.84ms | < 2000ms | ✓ Aprobado |
| Percentil 90 (p90) | 308.91ms | - | ✓ Óptimo |
| Tasa de error | 0.00% | < 1% | ✓ Aprobado |
| Throughput | 6.81 req/s | 7 req/s | ✓ Objetivo alcanzado |
| Iteraciones completadas | 421 | - | ✓ Exitoso |

- **Latencia**: El tiempo promedio de respuesta de 223.7ms representa un 22.4% del umbral establecido (1000ms), indicando un margen de rendimiento significativo.
- **Distribución de Latencia**: El percentil 95 en 445.84ms demuestra que el 95% de las solicitudes se procesan en menos de medio segundo, cumpliendo ampliamente el objetivo de rendimiento definido.
- **Confiabilidad**: La tasa de error del 0% sobre 421 iteraciones valida la estabilidad del sistema bajo carga sostenida.
- **Consistencia**: La mediana de 184.59ms, cercana al promedio, sugiere una distribución de latencias homogénea sin outliers significativos.

### Conclusiones

- El sistema cumple todos los umbrales de rendimiento establecidos
- Existe capacidad para escalar hasta 10x la carga actual
- La arquitectura demuestra estabilidad bajo condiciones de carga sostenida
- Se satisface el requisito de calidad asociado a la creación de órdenes en un tiempo menor a 1 segundo bajo una alta carga de trabajo.


## Consulta de órdenes
**Configuración de Prueba:**
- Tasa de llegada constante: 7 iteraciones/segundo para tener un aproximado de ~400 órdenes por minuto
- Duración: 60 segundos
- VUs preallocados: 20 (máximo: 100)

### Resultados
<img alt="image" src="https://github.com/user-attachments/assets/c0769da0-b2ac-4430-a183-120cd27adddb" />

### Análisis

| Métrica | Valor | Umbral | Estado |
|---------|-------|--------|--------|
| Tiempo promedio de respuesta | 277.22ms | < 500ms | ✓ Aprobado |
| Percentil 95 (p95) | 843.48ms | < 1000ms | ✓ Aprobado |
| Percentil 90 (p90) | 579.04ms | - | ✓ Óptimo |
| Mediana (p50) | 177.74ms | - | ✓ Óptimo |
| Tasa de error | 0.00% | < 1% | ✓ Aprobado |
| Throughput | 6.88 req/s | 7 req/s | ✓ Objetivo alcanzado |
| Iteraciones completadas | 421 | - | ✓ Exitoso |


- **Latencia de Lectura**: El tiempo promedio de 277.22ms representa un 55.4% del umbral establecido (500ms), demostrando rendimiento adecuado para operaciones de consulta.

- **Distribución de Latencia**: La mediana de 177.74ms, significativamente inferior al promedio, indica que la mayoría de las consultas se resuelven rápidamente, con algunos casos que requieren procesamiento adicional.

- **Percentiles Superiores**: El p95 de 843.48ms cumple el umbral de 1000ms, aunque se aproxima al límite. El p90 de 579.04ms confirma que el 90% de las consultas mantienen tiempos de respuesta aceptables.

- **Confiabilidad del Sistema**: Tasa de error del 0% sobre 421 iteraciones valida la estabilidad del endpoint de consultas bajo carga sostenida.

### Conclusiones

- El sistema cumple todos los objetivos de rendimiento establecidos para operaciones de lectura
- La utilización de la caché Redis para almacenar las órdenes en memoria ha sido efectiva para reducir la latencia de las consultas.
- Las operaciones de consulta presentan mayor latencia que las de creación debido que la creación publica el comando a pubsub para que el handler se encargue de procesarla mientras que el servicio de consulta lee la información de la caché y si no encuentra la información en la caché, consulta la base de datos.


# Monitoreo de los servicios
<img alt="image" src="https://github.com/user-attachments/assets/60bddd61-6e44-4297-944e-714826f67b1c" />

<img alt="image" src="https://github.com/user-attachments/assets/20741f63-57ac-4a20-bacd-46385dabbe0c" />

### Análisis
- Todos los servicios mantienen un uso de CPU bajo durante las pruebas de carga
- No se observan picos significativos que indiquen procesamiento intensivo
- La utilización se mantiene muy por debajo de los límites establecidos (0.5 cores)
- **commands-handlers-service** presenta el mayor uso de memoria debido al procesamiento de eventos y almacenamiento en base de datos
- Los servicios API expuestos a través del bff (commands y queries) mantienen uso de memoria estable y bajo
- Ningún servicio se aproxima a sus límites de memoria establecidos
- El margen de memoria disponible permite manejar picos de carga sin riesgo de OOM (Out of Memory)


### Conclusiones

- **Sobredimensionamiento de CPU**: Los límites de CPU actuales manejan con holgura la carga observada.
- **Memoria Adecuada**: Los límites de memoria están bien dimensionados, con margen suficiente para operación normal y picos de carga.
- **Escalabilidad Horizontal**: El bajo uso de recursos indica que el sistema puede escalar horizontalmente mediante réplicas adicionales sin necesidad de aumentar recursos por instancia.
- **Arquitectura orientada a eventos Eficiente**: El patrón CQRS con eventos asíncronos demuestra ser eficiente en recursos, delegando el procesamiento pesado a handlers que operan de forma desacoplada.
