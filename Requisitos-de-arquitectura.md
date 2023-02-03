# Sistema de Soporte CCP

Algunos ejemplos de requisitos de calidad del sistema son los siguientes. Como equipo de trabajo deben proponer ASRs asociados a los atributos de calidad mencionados.
* El sistema debe estar en capacidad de consultar la existencia de un producto en bodega en menos de 2 segundos desde la aplicación móvil del vendedor.
* El sistema debe ser capaz de registrar una orden de pedido de un vendedor, validar que es posible cumplirla y retornar la fecha de envío estimada en menos de 3 segundos.
* El sistema debe poder escalar para recibir ordenes de pedido y procesarlas efectivamente pasando de 30 ordenes por minuto a 100 ordenes por minuto.
* El sistema debe estar altamente disponible para consultas y recepción de pedidos, entre las 7 am y las 5 pm de lunes a viernes.
* Un vendedor no puede tener acceso a la información de los clientes, planes de ventas y ventas realizadas de otro vendedor.
* El sistema debe poder interactuar con entidades financieras para realizar transacciones comerciales de forma segura.
* El sistema debe garantizar la identidad de los usuarios que ingresan a realizar operaciones críticas.
* El Sistema debe garantizar la confidencialidad de los datos transmitidos entre la aplicación móvil y el Sistema central.
* El Sistema debe garantizar que solo las personas autorizadas pueden tener acceso a los clientes, y a los los productos vendidos a cada uno de ellos, esta información es confidencial.
*  El sistema debe estar disponible todas las noches de lunes a viernes para poder realizar los cálculos de las rutas de entrega del día siguiente.
* En caso de fallas en las comunicaciones, la aplicación móvil debe permitir el trabajo fuera de línea. Cuando la comunicación se restablezca se debe enviar y recibir la información que permita actualizar el estado del sistema.
* Se espera un crecimiento en el número de clientes surtidos por CCP en un 15% anual.
* Se espera un crecimiento en el número de productos vendidos por CCP en un 10% anual.
* Se espera un crecimiento del 25% cada año en el número de ordenes de compra puestas por los vendedores.
* El cálculo de las ruta que deberá seguir un camión se debe calcular en menos de 2 segundos.
* La consulta del inventario existente de un artículo desde la app móvil debe darse en menos de 3 segundos.
* La empresa requiere que el sistema entre en operación en menos de un año o la competencia conseguirá atraer un 30% de los clientes de CCP.
* CCP desea posicionarse como la principal empresa distribuidora de productos en cada uno de los 5 países.
* El equipo de arquitectura solo puede ser contratado por 4 meses dado que el presupuesto actual tiene esa limitación.
* Dado que el equipo de trabajo tiene experiencia en Python, esta tecnología debe ser utilizada como plataforma de ejecución de la nueva solución
* El equipo de desarrollo solo puede ser pagado por 6 meses por temas de presupuesto.
* Es mandatorio que se tengan clientes móviles y web para la solución.