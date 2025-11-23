## Introducción
La aplicación móvil de **MediSupply** es una herramienta que ha sido diseñada para optimizar la gestión logística y comercial de suministros médicos.
El presente documento sirve como guía paso a paso para los dos roles principales del sistema:
* **Vendedores:** Para la gestión de rutas, visitas, inventarios y toma de pedidos.
* **Clientes Institucionales:** Para la autogestión de pedidos y seguimiento de entregas.

## Funcionalidades
### **Usuario con Rol 'Vendedor'**
Este módulo está diseñado para asistir al vendedor en su trabajo de campo, optimizando sus desplazamientos y facilitando el cierre de ventas.

* **Inicio de sesión:** Permite al vendedor acceder a la aplicación de forma segura utilizando su correo electrónico y contraseña asignados. El sistema valida las credenciales y carga el perfil con los permisos correspondientes.
<img width="303" height="661" alt="inicio-sesión" src="https://github.com/user-attachments/assets/bed481da-0f78-4349-b572-9eba7f5fc231" />


* **Consulta de clientes asignados:** Muestra un listado completo de las instituciones y contactos que están bajo la responsabilidad del vendedor. Permite visualizar información clave como dirección, teléfono y estado del cliente.
<img width="299" height="661" alt="consulta-clientes-asignados" src="https://github.com/user-attachments/assets/b6a8e36f-e5f1-4de6-905c-2272746824e5" />

* **Consulta de inventario en tiempo real:** Herramienta crítica para la venta. Permite verificar la cantidad exacta de stock disponible de cualquier producto disponible en tiempo real, evitando la venta de productos agotados.
<img width="298" height="660" alt="consulta-inventario" src="https://github.com/user-attachments/assets/0bdafe88-732f-40c1-9161-b08bf29ffeaa" />

* **Localización de productos en bodega - Detalle del producto:** Funcionalidad que indica la ubicación física exacta (pasillo, estante, nivel) de un producto dentro del almacén principal y demás información relacionada al producto. Ideal para agilizar procesos de verificación física o alistamiento. Permite ver detalles técnicos, presentaciones y especificaciones de cada insumo médico.
<img width="300" height="658" alt="detalle-producto" src="https://github.com/user-attachments/assets/f3b30a8f-84b5-44f1-bc5c-357023616a7d" />
<img width="305" height="664" alt="detalle-producto2" src="https://github.com/user-attachments/assets/d4f0d91f-669d-482f-87c9-7bb48cba2c7d" />

* **Lista de ruta óptima de las visitas programadas:** Despliega la agenda del día organizada inteligentemente. El sistema sugiere el orden de las visitas basándose en la ubicación geográfica para minimizar tiempos de desplazamiento y combustible.
<img width="301" height="658" alt="lista-ruta-optima" src="https://github.com/user-attachments/assets/eeb0c8d3-6c03-45af-a599-27b2354dfdaa" />
<img width="297" height="660" alt="lista-ruta-optima-estados" src="https://github.com/user-attachments/assets/8df91555-ad27-4200-a3a2-7bd55544f99c" />

* **Detalle de la visita:** Al seleccionar una visita de la lista, se muestra información detallada: nombre de la institución, dirección (con opción de ver en mapa), contacto principal, hora programada y notas de visitas anteriores para contexto.
<img width="299" height="659" alt="detalle-visita" src="https://github.com/user-attachments/assets/2de967b1-e8b5-4cd4-a94d-dfba7cce6016" />
<img width="297" height="658" alt="detalle-visita2" src="https://github.com/user-attachments/assets/bf0dfef9-eff0-43b8-a5b6-cb519f26ee3d" />

* **Registrar visita realizada** (con evidencia imagen/video): Formulario para finalizar una gestión. Permite ingresar observaciones, registrar la hora real de inicio/fin y, como novedad, adjuntar evidencia multimedia. El vendedor puede tomar una foto o grabar un video corto directamente desde la app (o cargarlo de la galería) para certificar la visita o mostrar necesidades del cliente.
<img width="297" height="661" alt="registrar-visita" src="https://github.com/user-attachments/assets/3afb2fb2-7015-40c4-988e-d03d74f6f858" />
<img width="300" height="663" alt="registrar-visita2" src="https://github.com/user-attachments/assets/45e1eaeb-03e7-49a8-8019-a70df900d0ac" />
<img width="296" height="659" alt="registrar-visita3" src="https://github.com/user-attachments/assets/ec307b69-1a90-47b9-9b95-64fa88c3c3ad" />
<img width="299" height="660" alt="generacion-recomendacion" src="https://github.com/user-attachments/assets/00bc1d8f-a023-46a6-a9e6-16cdb5db1829" />
<img width="299" height="660" alt="registrar-visita4" src="https://github.com/user-attachments/assets/79a80ecd-0fa4-48ea-87be-13548ed166e1" />

* **Cancelar visita:** Opción para marcar una visita como "No Realizada". El sistema solicitará obligatoriamente un motivo de cancelación (ej: "Cliente cerrado", "Falta de tiempo") para fines de auditoría y reprogramación automática.
<img width="304" height="662" alt="cancelar-visita" src="https://github.com/user-attachments/assets/26854724-6916-44ad-8e72-abbef91624ec" />

* **Generación de recomendación:** Sistema inteligente que gracias a LLM sugiere productos al vendedor para ofrecer a un cliente específico, basado en su historial de compras anterior o en productos complementarios a los que suele llevar, además de tener en cuenta las notas tomadas en visitas anteriores.
<img width="299" height="660" alt="generacion-recomendacion" src="https://github.com/user-attachments/assets/87df3d34-62a5-4924-84bc-1f2b18aec8cd" />

* **Creación de pedidos a los clientes asignados:** Flujo completo de venta donde el vendedor selecciona al cliente, agrega productos al carrito (verificando stock), define cantidades y confirma la orden de compra en nombre del cliente.
<img width="296" height="658" alt="crear-pedido" src="https://github.com/user-attachments/assets/af3c4fd8-74d5-454b-b59a-d66ac1221f88" />
<img width="293" height="656" alt="crear-pedido1" src="https://github.com/user-attachments/assets/74d6237b-0aa9-48d0-8a23-4e8b14b0e359" />
<img width="294" height="651" alt="crear-pedido2" src="https://github.com/user-attachments/assets/8ff00cfd-7017-4473-862b-5073a3407eec" />
<img width="297" height="654" alt="crear-pedido3" src="https://github.com/user-attachments/assets/3fd47c35-59dd-46c7-90e3-4178494ee609" />

* **Visualizar el estado de los pedidos creados por el vendedor:** Funcionalidad que ayuda a que el vendedor conozca el estado de los pedidos que ha realizado a sus clientes institucionales asignados.
<img width="302" height="658" alt="lista-pedidos-creados" src="https://github.com/user-attachments/assets/d0d15cda-89b4-4c3e-adae-ee56bcca7c4a" />


### **Usuario con Rol 'Cliente Institucional'**
Este módulo permite a hospitales y clínicas autogestionar sus necesidades de abastecimiento de manera autónoma.

* **Registro/Creación de cliente institucional:** Formulario de autoservicio que permite a una nueva institución solicitar el alta en la plataforma, ingresando datos fiscales (NIT, Razón Social), dirección de entrega y contactos autorizados.
<img width="297" height="656" alt="registro-cliente-institucional" src="https://github.com/user-attachments/assets/f625e519-07f0-4693-95aa-39c7de94e839" />

* **Inicio de sesión:** Acceso seguro para los encargados de compras de la institución, permitiéndoles entrar a su panel privado de pedidos y seguim
<img width="303" height="661" alt="inicio-sesión" src="https://github.com/user-attachments/assets/f9a3639a-60bd-4c8e-ada1-fb2638ad8e36" />
iento.

* **Creación de pedido:** Catálogo digital (e-commerce) donde el cliente puede buscar insumos médicos, ver disponibilidad, agregarlos y enviar la orden de pedido directamente a MediSupply sin esperar la visita de un vendedor.
<img width="443" height="951" alt="cliente-crear-predido" src="https://github.com/user-attachments/assets/fd91bc33-1e80-4c1f-91f1-9b2e74d5c33d" />
<img width="439" height="943" alt="cliente-crear-pedido1" src="https://github.com/user-attachments/assets/6995f005-cb66-40b4-85e9-e05c27081f3c" 
<img width="443" height="949" alt="cliente-crear-pedido2" src="https://github.com/user-attachments/assets/bc93a2fc-d310-460e-bcf9-e2bdb2264e26" />
/>

* **Consulta de entregas programadas:** Vista de calendario o listado que informa al cliente las fechas y franjas horarias estimadas en las que llegarán los camiones de reparto con sus pedidos confirmados.
<img width="444" height="949" alt="entregas" src="https://github.com/user-attachments/assets/c5d00d96-0910-4b4b-96f9-ef6e5cdf9765" />
<img width="443" height="947" alt="detalle-entregas" src="https://github.com/user-attachments/assets/4f9bd30b-c2aa-4ab0-b525-dbb09a4cd929" />
<img width="442" height="947" alt="detalle-entregas1" src="https://github.com/user-attachments/assets/7c9de195-73bd-4822-aa45-c780689c2847" />

* **Consulta de estado de pedido:** Permite el seguimiento en tiempo real del ciclo de vida de una orden (ej: "Recibido", "En preparación", "En ruta", "Entregado"), brindando transparencia sobre el proceso logístico.

<img width="441" height="942" alt="Captura de pantalla 2025-11-22 a las 8 17 39 p  m" src="https://github.com/user-attachments/assets/4a9883c8-dd19-4842-9a8d-2dc9b646bea6" />
