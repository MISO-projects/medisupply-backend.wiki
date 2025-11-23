## **Descripción de la prueba E2E**

La prueba **end-to-end por API** valida de forma integral el flujo operativo más crítico del sistema: **Pedido → Actualización de inventario → Generación de ruta → Confirmación de entrega programada**. Este flujo representa exactamente el *happy path* comprometido en la estrategia de pruebas, asegurando que todos los módulos clave funcionan correctamente como un sistema unificado.

Este tipo de prueba es adecuado porque:

* **Ejercita los componentes centrales del negocio**: creación de pedidos, afectación del inventario, lógica logística y programación de entregas.
* **Valida las integraciones reales del sistema**, ya que la API es el punto de cohesión utilizado por la aplicación web y la móvil.
* **Comprueba las interacciones entre servicios** (pedidos, inventario, logística, rutas), verificando que los eventos y actualizaciones ocurren en el orden esperado.
* **Garantiza que el estado del sistema evoluciona correctamente** desde la solicitud del cliente hasta la preparación para la entrega.
* **Simula el flujo exacto que experimentarían los usuarios finales**.

El resultado exitoso confirma que:

1. El inventario inicial es correcto.
2. Se puede crear un pedido válidamente.
3. El inventario se descuenta automáticamente.
4. Se genera una ruta de entrega coherente con el pedido.
5. El sistema expone la información final de entrega de forma consistente y verificable.

Con este recorrido completo —de extremo a extremo— el equipo valida que MediSupply funciona correctamente, cumpliendo así con lo establecido en la estrategia E2E y asegurando que el sistema es capaz de ejecutar su flujo crítico sin fallos.

<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/4d6c9736-36aa-4b71-b3ec-0494958063f7" />
