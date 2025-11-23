## Introducción
La aplicación móvil de MediSupply es una herramienta que ha sido diseñada para optimizar la gestión logística y comercial de suministros médicos.
El presente documento sirve como guía paso a paso para los dos roles principales del sistema:
* **Vendedores:** Para la gestión de rutas, visitas, inventarios y toma de pedidos.
* **Clientes Institucionales:** Para la autogestión de pedidos y seguimiento de entregas.

## Funcionalidades
### **Usuario con Rol 'Vendedor'**
Este módulo está diseñado para asistir al vendedor en su trabajo de campo, optimizando sus desplazamientos y facilitando el cierre de ventas.

* **Inicio de sesión:** Permite al vendedor acceder a la aplicación de forma segura utilizando su correo electrónico y contraseña asignados. El sistema valida las credenciales y carga el perfil con los permisos correspondientes.

* **Consulta de clientes asignados:** Muestra un listado completo de las instituciones y contactos que están bajo la responsabilidad del vendedor. Permite visualizar información clave como dirección, teléfono y estado del cliente.

* **Consulta de inventario en tiempo real:** Herramienta crítica para la venta. Permite verificar la cantidad exacta de stock disponible de cualquier producto disponible en tiempo real, evitando la venta de productos agotados.

* **Localización de productos en bodega:** Funcionalidad que indica la ubicación física exacta (pasillo, estante, nivel) de un producto dentro del almacén principal y demás información relacionada al producto. Ideal para agilizar procesos de verificación física o alistamiento. Permite ver detalles técnicos, presentaciones y especificaciones de cada insumo médico.

* **Lista de ruta óptima de las visitas programadas:** Despliega la agenda del día organizada inteligentemente. El sistema sugiere el orden de las visitas basándose en la ubicación geográfica para minimizar tiempos de desplazamiento y combustible.

* **Detalle de la visita:** Al seleccionar una visita de la lista, se muestra información detallada: nombre de la institución, dirección (con opción de ver en mapa), contacto principal, hora programada y notas de visitas anteriores para contexto.

* **Registrar visita realizada** (con evidencia imagen/video): Formulario para finalizar una gestión. Permite ingresar observaciones, registrar la hora real de inicio/fin y, como novedad, adjuntar evidencia multimedia. El vendedor puede tomar una foto o grabar un video corto directamente desde la app (o cargarlo de la galería) para certificar la visita o mostrar necesidades del cliente.

* **Cancelar visita:** Opción para marcar una visita como "No Realizada". El sistema solicitará obligatoriamente un motivo de cancelación (ej: "Cliente cerrado", "Falta de tiempo") para fines de auditoría y reprogramación automática.

* **Generación de recomendación:** Sistema inteligente que gracias a LLM sugiere productos al vendedor para ofrecer a un cliente específico, basado en su historial de compras anterior o en productos complementarios a los que suele llevar, además de tener en cuenta las notas tomadas en visitas anteriores.

* **Creación de pedidos a los clientes asignados:** Flujo completo de venta donde el vendedor selecciona al cliente, agrega productos al carrito (verificando stock), define cantidades y confirma la orden de compra en nombre del cliente.

### **Usuario con Rol 'Cliente Institucional'**
Este módulo permite a hospitales y clínicas autogestionar sus necesidades de abastecimiento de manera autónoma.

* **Registro/Creación de cliente institucional:** Formulario de autoservicio que permite a una nueva institución solicitar el alta en la plataforma, ingresando datos fiscales (NIT, Razón Social), dirección de entrega y contactos autorizados.

* **Inicio de sesión:** Acceso seguro para los encargados de compras de la institución, permitiéndoles entrar a su panel privado de pedidos y seguimiento.

* **Creación de pedido:** Catálogo digital (e-commerce) donde el cliente puede buscar insumos médicos, ver disponibilidad, agregarlos y enviar la orden de pedido directamente a MediSupply sin esperar la visita de un vendedor.

* **Consulta de entregas programadas:** Vista de calendario o listado que informa al cliente las fechas y franjas horarias estimadas en las que llegarán los camiones de reparto con sus pedidos confirmados.

* **Consulta de estado de pedido:** Permite el seguimiento en tiempo real del ciclo de vida de una orden (ej: "Recibido", "En preparación", "En ruta", "Entregado"), brindando transparencia sobre el proceso logístico.

