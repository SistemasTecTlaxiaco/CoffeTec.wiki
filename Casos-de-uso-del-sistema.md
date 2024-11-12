| Campo               | Descripción                                                                 |
|---------------------|-----------------------------------------------------------------------------|
| **ID y Nombre**      | CU01 - Realizar Pedidos y Confirmaciones de Pedido                          |
| **Versión**          | 1.0 (12/11/2024)                                                             |
| **Autores**          | Juan Pérez (Café Descentralizado)                                            |
| **Fuentes**          | Investigación sobre gestión de pedidos, encuestas a clientes y entrevistas con personal de cafetería |
| **Objetivo asociado**| OBJ–2: Gestionar pedidos de manera eficiente y confirmar correctamente los pedidos realizados. |
| **Requisitos asociados**| R1–2: Registro seguro de los datos de los clientes.                        |
| **Descripción**      | El sistema permite a los clientes realizar pedidos, confirmar su pedido y recibir un código de confirmación. |
| **Precondición**     | El cliente debe estar registrado en el sistema y haber seleccionado al menos un producto. |
| **Secuencia Normal** |                                                                             |
| **Paso**             | **Acción**                                                                   |
| p1                   | El cliente selecciona los productos que desea comprar.                      |
| p2                   | El sistema muestra el total de la compra y los detalles del pedido.         |
| p3                   | El cliente confirma el pedido y procede a la confirmación.                   |
| p4                   | El sistema confirma el pedido y genera un código de confirmación.           |
| **Postcondición**    | El pedido queda registrado y confirmado en el sistema con un código único. |
| **Excepciones**      |                                                                             |
| **Paso**             | **Acción**                                                                   |
| p1                   | Si el cliente intenta realizar un pedido sin productos seleccionados, el sistema alerta al cliente. |
| p2                   | Si el cliente no confirma el pedido, el sistema no registra la compra.     |
| **Rendimiento**      | 3 segundos para confirmar el pedido y generar el código.                    |
| **Frecuencia esperada** | Aproximadamente 100 pedidos/día.                                           |
| **Importancia**      | Alta: Fundamental para la operación de ventas de la cafetería.              |
| **Urgencia**         | Alta: Es un paso clave en el proceso de compra.                             |
| **Estado**           | En desarrollo                                                               |
| **Estabilidad**      | Alta: Proceso estándar de confirmación de pedidos.                           |
| **Comentarios**      | Es posible que el cliente decida modificar su pedido antes de la confirmación final. |

---
| Campo               | Descripción                                                                 |
|---------------------|-----------------------------------------------------------------------------|
| **ID y Nombre**      | CU02 - Pagos Descentralizados y Sin Intermediarios                           |
| **Versión**          | 1.0 (12/11/2024)                                                             |
| **Autores**          | Juan Pérez (Café Descentralizado)                                            |
| **Fuentes**          | Investigación sobre pagos descentralizados, Blockchain, entrevistas con expertos en criptomonedas |
| **Objetivo asociado**| OBJ–3: Permitir pagos seguros sin intermediarios utilizando tecnología blockchain. |
| **Requisitos asociados**| R2–1: Procesamiento seguro de pagos sin necesidad de terceros.              |
| **Descripción**      | El sistema permite realizar pagos directamente con criptomonedas sin intermediarios. |
| **Precondición**     | El cliente debe tener una billetera compatible con el sistema de pagos descentralizado. |
| **Secuencia Normal** |                                                                             |
| **Paso**             | **Acción**                                                                   |
| p1                   | El cliente selecciona la opción de pago con criptomonedas.                   |
| p2                   | El sistema muestra el monto y la dirección de wallet del comerciante.        |
| p3                   | El cliente realiza el pago desde su billetera.                              |
| p4                   | El sistema confirma el pago a través de la blockchain.                       |
| **Postcondición**    | El pago se ha realizado exitosamente y el pedido queda registrado.          |
| **Excepciones**      |                                                                             |
| **Paso**             | **Acción**                                                                   |
| p1                   | Si el pago no se confirma en un plazo determinado, el sistema alerta al cliente y cancela la operación. |
| p2                   | Si el cliente tiene saldo insuficiente, el sistema muestra un mensaje de error. |
| **Rendimiento**      | 5 segundos para procesar el pago.                                           |
| **Frecuencia esperada** | Aproximadamente 50 pagos/día.                                              |
| **Importancia**      | Alta: Permite transacciones más rápidas y seguras.                           |
| **Urgencia**         | Media: Necesario, pero puede coexistir con otros métodos de pago.            |
| **Estado**           | En desarrollo                                                               |
| **Estabilidad**      | Alta: La tecnología blockchain asegura la estabilidad de los pagos.         |
| **Comentarios**      | Es importante garantizar la seguridad de las transacciones a través de la blockchain. |

---
| Campo               | Descripción                                                                 |
|---------------------|-----------------------------------------------------------------------------|
| **ID y Nombre**      | CU03 - Programa de Recompensas y Puntos de Lealtad                           |
| **Versión**          | 1.0 (12/11/2024)                                                             |
| **Autores**          | Juan Pérez (Café Descentralizado)                                            |
| **Fuentes**          | Investigación sobre programas de recompensas, encuestas a clientes          |
| **Objetivo asociado**| OBJ–4: Fomentar la lealtad de los clientes mediante recompensas y puntos.   |
| **Requisitos asociados**| R3–1: Sistema para acumular puntos de lealtad por cada compra.            |
| **Descripción**      | El sistema permite a los clientes acumular puntos por sus compras, que pueden canjear por descuentos o productos. |
| **Precondición**     | El cliente debe estar registrado y haber realizado al menos una compra.     |
| **Secuencia Normal** |                                                                             |
| **Paso**             | **Acción**                                                                   |
| p1                   | El cliente realiza una compra en la cafetería.                               |
| p2                   | El sistema asigna puntos de lealtad a la cuenta del cliente según el monto de la compra. |
| p3                   | El cliente puede consultar sus puntos acumulados en su perfil.              |
| p4                   | El cliente puede canjear los puntos por productos o descuentos en futuras compras. |
| **Postcondición**    | El cliente acumula puntos y puede canjearlos en futuras compras.            |
| **Excepciones**      |                                                                             |
| **Paso**             | **Acción**                                                                   |
| p1                   | Si el cliente intenta canjear más puntos de los disponibles, el sistema muestra un mensaje de error. |
| p2                   | Si el cliente no tiene puntos suficientes, el sistema ofrece alternativas.  |
| **Rendimiento**      | 2 segundos para actualizar puntos y mostrar el saldo.                       |
| **Frecuencia esperada** | Aproximadamente 200 interacciones/día.                                      |
| **Importancia**      | Alta: Fomenta la fidelidad de los clientes y aumenta las ventas.             |
| **Urgencia**         | Alta: Debe ser implementado lo antes posible para mantener la lealtad.      |
| **Estado**           | En desarrollo                                                               |
| **Estabilidad**      | Alta: Funciona sobre un sistema de recompensas probado.                     |
| **Comentarios**      | El sistema debe ofrecer promociones adicionales para incentivar el uso de los puntos. |

---

| Campo               | Descripción                                                                 |
|---------------------|-----------------------------------------------------------------------------|
| **ID y Nombre**      | CU04 - Gestión de Inventario                                                 |
| **Versión**          | 1.0 (12/11/2024)                                                             |
| **Autores**          | Juan Pérez (Café Descentralizado)                                            |
| **Fuentes**          | Investigación sobre gestión de inventarios, entrevistas con personal de cafetería |
| **Objetivo asociado**| OBJ–5: Mantener actualizado el catálogo de productos.                        |
| **Requisitos asociados**| R4–1: Capacidad para agregar nuevos productos al sistema.                  |
| **Descripción**      | El sistema permite a los empleados agregar, editar y eliminar productos del inventario. |
| **Precondición**     | El empleado debe estar autenticado y autorizado para gestionar el inventario. |
| **Secuencia Normal** |                                                                             |
| **Paso**             | **Acción**                                                                   |
| p1                   | El empleado accede a la sección de gestión de inventario.                    |
| p2                   | El sistema muestra los productos disponibles en el inventario.              |
| p3                   | El empleado puede agregar nuevos productos, editar existentes o eliminar productos. |
| p4                   | El sistema valida los cambios y actualiza el inventario.                     |
| **Postcondición**    | El inventario se actualiza con éxito tras realizar cualquier cambio.       |
| **Excepciones**      |                                                                             |
| **Paso**             | **Acción**                                                                   |
| p1                   | Si algún dato del producto es incorrecto, el sistema alerta al empleado.    |
| p2                   | Si el producto ya existe en el inventario, el sistema muestra un mensaje de advertencia. |
| **Rendimiento**      | 3 segundos para actualizar el inventario tras una modificación.            |
| **Frecuencia esperada** | Aproximadamente 5 cambios de inventario/día.                               |
| **Importancia**      | Alta: Mantiene el inventario actualizado para la correcta operación.       |
| **Urgencia**         | Alta: Es esencial para el funcionamiento continuo del negocio.             |
| **Estado**           | En desarrollo                                                               |
| **Estabilidad**      | Alta: Proceso estándar de gestión de inventario implementado.               |
| **Comentarios**      | El sistema debe proporcionar informes de stock en tiempo real.             |
--------

| Campo               | Descripción                                                                 |
|---------------------|-----------------------------------------------------------------------------|
| **ID y Nombre**      | CU04 - Agregar un Producto                                                   |
| **Versión**          | 1.0 (12/11/2024)                                                             |
| **Autores**          | Juan Pérez (Café Descentralizado)                                            |
| **Fuentes**          | Investigación sobre gestión de inventarios, entrevistas con personal de cafetería |
| **Objetivo asociado**| OBJ–5: Mantener actualizado el catálogo de productos.                        |
| **Requisitos asociados**| R4–1: Capacidad para agregar nuevos productos al sistema.                  |
| **Descripción**      | El sistema permite a los empleados agregar productos al inventario de la cafetería. |
| **Precondición**     | El empleado debe estar autenticado y autorizado para agregar productos.     |
| **Secuencia Normal** |                                                                             |
| **Paso**             | **Acción**                                                                   |
| p1                   | El empleado accede a la sección para agregar productos.                      |
| p2                   | El sistema solicita la información del producto: nombre, descripción, precio, cantidad en stock. |
| p3                   | El empleado ingresa los datos del producto.                                  |
| p4                   | El sistema valida los datos y agrega el producto al inventario.              |
| **Postcondición**    | El producto queda registrado en el inventario de la cafetería.              |
| **Excepciones**      |                                                                             |
| **Paso**             | **Acción**                                                                   |
| p1                   | Si algún dato es incorrecto, el sistema alerta al empleado para corregirlo. |
| p2                   | Si el producto ya existe, el sistema alerta y ofrece opciones para actualizar la información. |
| **Rendimiento**      | 3 segundos para agregar un producto.                                        |
| **Frecuencia esperada** | Aproximadamente 10 productos/día.                                           |
| **Importancia**      | Alta: Es necesario para mantener el inventario actualizado.                 |
| **Urgencia**         | Alta: Es vital para la operación eficiente de la cafetería.                  |
| **Estado**           | En desarrollo                                                               |
| **Estabilidad**      | Alta: Procesos estándar de actualización de inventarios.                     |
| **Comentarios**      | El sistema debe verificar la disponibilidad del producto antes de agregarlo. |

---

| Campo               | Descripción                                                                 |
|---------------------|-----------------------------------------------------------------------------|
| **ID y Nombre**      | CU05 - Realizar una Compra                                                   |
| **Versión**          | 1.0 (12/11/2024)                                                             |
| **Autores**          | Juan Pérez (Café Descentralizado)                                            |
| **Fuentes**          | Investigación sobre compras en línea, entrevistas con clientes               |
| **Objetivo asociado**| OBJ–1: Completar las compras de manera eficiente y rápida.                   |
| **Requisitos asociados**| R1–1: Proceso sencillo y eficiente para realizar compras.                 |
| **Descripción**      | El sistema permite a los clientes realizar una compra y proceder al pago de sus productos. |
| **Precondición**     | El cliente debe haber seleccionado productos y estar listo para proceder al pago. |
| **Secuencia Normal** |                                                                             |
| **Paso**             | **Acción**                                                                   |
| p1                   | El cliente selecciona los productos que desea comprar.                      |
| p2                   | El sistema muestra el total de la compra y solicita al cliente proceder al pago. |
| p3                   | El cliente elige el método de pago (descentralizado o tradicional).          |
| p4                   | El sistema procesa el pago y confirma la compra.                             |
| **Postcondición**    | La compra queda registrada y el pago procesado.                             |
| **Excepciones**      |                                                                             |
| **Paso**             | **Acción**                                                                   |
| p1                   | Si el pago falla, el sistema alerta al cliente y permite intentar de nuevo. |
| p2                   | Si el cliente intenta pagar sin suficientes fondos, el sistema lo notifica. |
| **Rendimiento**      | 4 segundos para procesar la compra y confirmar el pago.                      |
| **Frecuencia esperada** | Aproximadamente 150 compras/día.                                           |
| **Importancia**      | Alta: Fundamental para el éxito del proceso de compra.                      |
| **Urgencia**         | Alta: Es crucial para la operativa diaria de la cafetería.                  |
| **Estado**           | En desarrollo                                                               |
| **Estabilidad**      | Alta: Utiliza un flujo de compra estándar y probado.                         |
| **Comentarios**      | El sistema debería integrar métodos de pago rápidos y seguros.              |