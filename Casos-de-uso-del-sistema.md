| **Requisito Funcional (RF–01)** | **Alta de cliente**                                                                                                       |
|----------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| **Objetivos asociados**          | OBJ–02 Gestionar a los clientes                                                                                            |
| **Requisitos asociados**         | RI–02 Información sobre los clientes                                                                                       |
| **Descripción**                  | Este requisito cubre el proceso de alta de un nuevo cliente en el sistema, recopilando y validando sus datos personales.   |
| **Precondición**                 | El solicitante no está registrado en el sistema de la cafetería y cuenta con la información solicitada disponible.         |
| **Secuencia normal**             | **Paso** | **Acción**                                                                                                             |
|----------------------------------|----------|------------------------------------------------------------------------------------------------------------------------|
| -                                | 1        | El empleado de la cafetería solicita al sistema comenzar el proceso de alta de un nuevo cliente.                      |
| -                                | 2        | El sistema solicita los siguientes datos del nuevo cliente: número de identificación, nombre, apellidos, correo electrónico, fecha de nacimiento y teléfono de contacto. |
| -                                | 3        | El empleado de la cafetería solicita los datos y la identificación del nuevo cliente para verificación.               |
| -                                | 4        | El empleado verifica que los datos del cliente coincidan con su identificación proporcionada.                         |
| -                                | 5        | El empleado proporciona los datos verificados al sistema y solicita que los almacene.                                 |
| -                                | 6        | El sistema almacena los datos proporcionados, emite un código de cliente y notifica al empleado que el registro se ha completado con éxito. |
| -                                | 7        | El empleado entrega al cliente el código de registro para uso en la aplicación de pedidos.                            |
| **Postcondición**                | El solicitante está registrado en el sistema como cliente y puede acceder al menú digital y realizar pedidos.             |
| **Excepciones**                  | **Paso** | **Acción**                                                                                                             |
|----------------------------------|----------|------------------------------------------------------------------------------------------------------------------------|
| -                                | 4        | Si la identificación no es correcta, el empleado cancela la operación, y este caso de uso termina.                    |
| -                                | 5        | Si el sistema detecta que el cliente ya está registrado, informa al empleado y permite modificar los datos, tras lo cual el caso de uso continúa. |
| -                                | 5        | Si el empleado cancela la operación, el sistema elimina los datos ingresados, y este caso de uso termina.             |
| **Rendimiento**                  | **Paso** | **Cota de tiempo**                                                                                                     |
|----------------------------------|----------|------------------------------------------------------------------------------------------------------------------------|
| -                                | 4        | 5 segundos                                                                                                            |
| **Frecuencia esperada**          | 10 veces/día                                                                                                              |
| **Estabilidad**                  | El sistema se mantendrá estable durante todo el proceso, incluso con un aumento significativo en el número de registros de clientes. |
| **Comentarios**                  | La frecuencia esperada podría aumentar durante eventos o promociones, alcanzando hasta 50 veces/día.                     |
