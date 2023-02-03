# Sistema de Soporte CCP

CCP desea desarrollar un sistema integrado que le permita tener información en línea y con el menor retardo posible sobre todas las operaciones críticas de la organización.

La misma aplicación debe poderse configurar muy fácil para ser utilizada en cada uno de los cinco países en los que opera CCP.


## Compra
La aplicación a desarrollar debe apoyar la labor de compra de productos a fabricantes e importadores.

Debe poder ser posible crear escenarios de compra, donde se hagan proyecciones de productos y cantidades a comprar versus los planes de venta esperados. En estos escenarios se debe poder incluir información de contexto, como la ciudad, los eventos, los sitios que rodean un cliente, etc,
con el fin de estimar cómo será la demanda de un producto y posteriormente negociar con fabricantes e importadores las cantidades de producto a
comprar.

> ### Aplicación Web
> * Visualización de las bodegas y localización de los productos por fabricante o importador.
> * Visualización de los productos por categoría y por caducidad.
> * Escenarios de compra con cantidades de productos sugeridos para la compra, dependiendo de la demanda estimada de los clientes.


## Ventas
La nueva aplicación debe permitir todo el manejo de la fuerza de ventas. Esto incluye la creación de vendedores, la asignación de un plan de ventas
por cada uno de los clientes asignado, el registro de todas las visitas realizadas por los vendedores a los clientes, el manejo de comisiones por
cumplimiento de ventas, la asignación y desaginación de clientes o zonas dentro de una ciudad.

La aplicación debe generar los planes de visita de un comercial para cada día dependiendo de los planes de ventas asignados y de los clientes que el vendedor debe visitar.

La aplicación le debe dar a conocer a un vendedor los avances en el cumplimiento de sus metas de ventas, incluyendo los clientes y productos
en los que se ha cumplido y en los que no se ha cumplido el plan.

> ### Aplicación Web
> * La aplicación debe permitir todo la administración, es decir, creación, actualización y consultas de la fuerza de ventas.
> * Esto incluye la asignación de zonas dentro de una ciudad y la asignación de clientes dentro de una zona.
> * La aplicación Web debe mostrar en un mapa de la ciudad las diferentes zonas y la ubicación de los clientes en cada zona.

***

## Ventas
La nueva aplicación debe recordarle a un vendedor las citas diarias pactadas con sus clientes. Adicionalmente durante el inicio de una visita, le
debe permitir al vendedor:
* Tomar fotos del sitio y de los productos.
* Consultar las unidades disponibles para la venta de un cierto producto y la fecha de entrega que puede acordar con el cliente.
* Crear ordenes de compra.
* Consultar ordenes de compra y estado de los pedidos.
* Documentar el resultado de la visita y toda aquella información que pueda servir para mejorar las ventas con un cliente.

> ## Aplicación Móvil
> La aplicación móvil debe apoyar al vendedor al máximo durante su visita, particularmente en relación a la consulta de inventarios y la creación
de ordenes de compra.


***

## Bodega y almacenamiento
La aplicación a desarrollar debe permitir conocer la ubicación y cantidad de cada producto que se encuentre en cada una de las bodegas de un país.

La aplicación debe permitir consultar los productos perecederos con sus fechas de vencimiento, generando alarmas y notificaciones en aquellos productos que están próximos a vencerse.

La aplicación debe permitir crear planes de almacenamiento, teniendo en cuenta las ventas estimadas de productos y las compras estimadas de
producto que ayuden al comprador de la organización a estimar en un momento dado cuánto producto puede almacenar en las diferentes bogedas
de CCP. Este cálculo debe buscar la optimización del espacio en las bodegas.

La aplicación debe controlar la salida e ingreso de productos en la bodega para evitar la pérdida de productos. Tecnologías como RFID o códigos de
barras deben ser de ayuda para este control.

> ### Aplicación Web
> * Visualización de las bodegas y localización de los productos por fabricante o importador.
> * Visualización de los productos por categoría y por caducidad.
> * Optimización del espacio para sugerir dónde almacenar producto y qué cantidades es posible almacenar.
> * Control y seguimiento de inventarios para determinar todos los eventos importantes desde que un producto ingresa a la bodegas hasta que sale
de ella.


***

## Logística y distribución
La aplicación debe controlar toda la preparación, empaque y carga de los productos dentro de los camiones. Para ello, se debe tener en cuenta la
cantidad de camiones disponibles para una fecha y los productos a entregar.
En estos casos, se debe buscar la optimización del espacio dentro del camión para minimizar los viajes y aprovechar la ruta de entrega de la mejor
forma.

El sistema debe registrar la salida de productos de la bodega y su ingreso al camión de reparto, generar las guías de entrega para cada camión, y
preparar todo lo necesario para la salida del producto el día siguiente.

La aplicación debe tener en cuenta el estado de cuenta de un cliente. Si el cliente tiene una alerta por parte del área financiera, en caso de
incumplimiento con pagos de pedidos anteriores, este cliente no debe ser tenido en cuenta en las rutas de distribución y entrega.

> ### Aplicación Web
> * Generación de ordenes de salida y de las instrucciones de carga de cada camión, el día anterior a la entrega de productos.
> * El sistema debe registrar qué productos quedan cargados en cada camión.
> * El sistema debe permitir consultar el estado de cuenta de un cliente y excluir a clientes en mora de los planes de entrega.


***

## Logística y distribución
El sistema debe ir notificando a un equipo de entrega dentro del camión (condutor y ayudantes) cuáles clientes debe ir visitando y los productos que debe entregar en dicha parada.

El sistema le debe permitir a los operadores tomar fotos como evidencia de la entrega de los productos y notificar cualquier eventualidad como la
devolución o daño de un producto que impida el cumplimiento de la orden de compra.

Una vez realizada una entrega, el sistema debe generar notificaciones y ajustes en tiempo cercano al real, para poder alimentar tableros de control
con la información de entrega tal como está sucediendo.

La aplicación debe indicar a los operadores, la siguiente parada en la ruta que debe realizarse. Si por motivos de cambios en el estado de las vías, es necesario ajustar la ruta y cambiar el orden de paradas, la aplicación debe notificarlo a los operadores.

> ### Aplicación Móvil
> * Posicionamiento en un mapa de los clientes a visitar, la ruta sugerida y los cambios de ruta que se lleguen a presentar.
> * La aplicación debe facilitar a los operadores la toma de evidencias fotográficas.
> * La aplicación debe permitir el registro de la hora de llegada donde un cliente y la hora de reanudación del viaje.