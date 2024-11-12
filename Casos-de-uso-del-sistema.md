| Campo                   | Descripción                                                                                                       |
|-------------------------|-------------------------------------------------------------------------------------------------------------------|
| **ID y Nombre**         | CU01 - Alta de cliente                                                                                           |
| **Versión**             | 1.0 (12/11/2024)                                                                                                 |
| **Autores**             | Juan Pérez (Café Descentralizado)                                                                                |
| **Fuentes**             | Investigación académica, encuestas a usuarios de cafeterías, entrevistas con personal de cafetería               |
| **Objetivo asociado**   | OBJ–2: Gestionar de manera eficiente la información de los clientes.                                             |
| **Requisitos asociados**| R1–2: Registro seguro de los datos personales de los clientes.<br>R1–3: Interfaz amigable y accesible para el registro de clientes. |
| **Descripción**         | El sistema permite registrar a un nuevo cliente en la plataforma de la cafetería, recopilando y validando sus datos personales. |
| **Precondición**        | El cliente no debe estar registrado previamente en el sistema.                                                   |
| **Secuencia Normal**    |                                                                                                                  |
| Paso                    | Acción                                                                                                           |
| p1                      | El empleado de la cafetería inicia el proceso de alta en el sistema.                                             |
| p2                      | El sistema solicita los datos del cliente (nombre, correo, teléfono).                                            |
| p3                      | El sistema valida y almacena los datos proporcionados.                                                           |
| p4                      | El sistema confirma el registro y genera un código de cliente.                                                   |
| **Postcondición**       | El cliente queda registrado en el sistema con un código de cliente único.                                        |
| **Excepciones**         |                                                                                                                  |
| Paso                    | Acción                                                                                                           |
| p1                      | Si el cliente ya está registrado, el sistema alerta al empleado.                                                 |
| p2                      | Si los datos no son válidos, el sistema solicita al empleado verificarlos nuevamente.                            |
| **Rendimiento**         | 2 segundos para almacenar los datos.                                                                             |
| **Frecuencia esperada** | Aproximadamente 5 veces/día.                                                                                     |
| **Importancia**         | Alta: Fundamental para la gestión de clientes en la aplicación.                                                  |
| **Urgencia**            | Alta: Necesario desde la implementación inicial del sistema.                                                     |
| **Estado**              | En desarrollo                                                                                                    |
| **Estabilidad**         | Alta: Basado en un proceso estándar de registro de clientes.                                                     |
| **Comentarios**         | Es posible que la frecuencia aumente durante eventos especiales o promociones.                                   |

----------

| Campo                   | Descripción                                                                                                         |
|-------------------------|---------------------------------------------------------------------------------------------------------------------|
| **ID y Nombre**         | CU02 - Baja de cliente                                                                                             |
| **Versión**             | 1.0 (12/11/2024)                                                                                                   |
| **Autores**             | Juan Pérez (Café Descentralizado)                                                                                  |
| **Fuentes**             | Investigación académica, encuestas a usuarios de cafeterías, entrevistas con personal de cafetería                 |
| **Objetivo asociado**   | OBJ–2: Gestionar de manera eficiente la información de los clientes.                                               |
| **Requisitos asociados**| R1–4: Capacidad de eliminar registros de clientes de forma segura y definitiva.<br>R1–3: Interfaz amigable y accesible para el manejo de datos de clientes. |
| **Descripción**         | El sistema permite dar de baja a un cliente registrado, eliminando su información de la plataforma.                |
| **Precondición**        | El cliente debe estar registrado en el sistema.                                                                    |
| **Secuencia Normal**    |                                                                                                                    |
| Paso                    | Acción                                                                                                             |
| p1                      | El empleado de la cafetería selecciona al cliente para dar de baja.                                                |
| p2                      | El sistema muestra una confirmación de eliminación.                                                                |
| p3                      | El empleado confirma la baja del cliente.                                                                          |
| p4                      | El sistema elimina los datos del cliente de la base de datos.                                                      |
| **Postcondición**       | La información del cliente es eliminada del sistema.                                                               |
| **Excepciones**         |                                                                                                                    |
| Paso                    | Acción                                                                                                             |
| p1                      | Si el cliente no existe en el sistema, el sistema alerta al empleado.                                              |
| p2                      | Si la confirmación no es realizada, el sistema cancela la baja.                                                    |
| **Rendimiento**         | 2 segundos para eliminar los datos.                                                                                |
| **Frecuencia esperada** | Aproximadamente 1 vez/día.                                                                                         |
| **Importancia**         | Media: Permite mantener actualizada la base de datos de clientes.                                                 |
| **Urgencia**            | Media: Importante para la depuración de registros.                                                                 |
| **Estado**              | En desarrollo                                                                                                      |
| **Estabilidad**         | Alta: Basado en procedimientos estándar de eliminación de datos.                                                  |
| **Comentarios**         | Es importante confirmar la eliminación para evitar pérdidas accidentales de datos.                                |

----------

| Campo                   | Descripción                                                                                                        |
|-------------------------|--------------------------------------------------------------------------------------------------------------------|
| **ID y Nombre**         | CU03 - Modificación de los datos de un cliente                                                                     |
| **Versión**             | 1.0 (12/11/2024)                                                                                                   |
| **Autores**             | Juan Pérez (Café Descentralizado)                                                                                  |
| **Fuentes**             | Investigación académica, encuestas a usuarios de cafeterías, entrevistas con personal de cafetería                 |
| **Objetivo asociado**   | OBJ–2: Gestionar de manera eficiente la información de los clientes.                                               |
| **Requisitos asociados**| R1–5: Permitir la actualización de datos de clientes.<br>R1–3: Interfaz amigable y accesible para la modificación de datos de clientes. |
| **Descripción**         | El sistema permite al empleado de la cafetería modificar la información de un cliente ya registrado.               |
| **Precondición**        | El cliente debe estar registrado en el sistema.                                                                    |
| **Secuencia Normal**    |                                                                                                                    |
| Paso                    | Acción                                                                                                             |
| p1                      | El empleado selecciona el cliente cuyos datos desea modificar.                                                     |
| p2                      | El sistema muestra la información actual del cliente.                                                              |
| p3                      | El empleado modifica los datos necesarios (nombre, correo, teléfono, etc.).                                        |
| p4                      | El sistema guarda los cambios en la base de datos.                                                                 |
| **Postcondición**       | Los datos del cliente quedan actualizados en el sistema.                                                           |
| **Excepciones**         |                                                                                                                    |
| Paso                    | Acción                                                                                                             |
| p1                      | Si el cliente no existe, el sistema alerta al empleado.                                                            |
| p2                      | Si los datos no son válidos, el sistema solicita al empleado revisarlos.                                           |
| **Rendimiento**         | 2 segundos para actualizar los datos.                                                                              |
| **Frecuencia esperada** | Aproximadamente 3 veces/día.                                                                                       |
| **Importancia**         | Media: Asegura la precisión de la información de los clientes.                                                     |
| **Urgencia**            | Alta: Necesario para la actualización continua de los datos de clientes.                                           |
| **Estado**              | En desarrollo                                                                                                      |
| **Estabilidad**         | Alta: Basado en un proceso estándar de modificación de datos.                                                      |
| **Comentarios**         | La actualización debe realizarse con precaución para evitar errores en la información.                             |

---------

| Campo                   | Descripción                                                                                                         |
|-------------------------|---------------------------------------------------------------------------------------------------------------------|
| **ID y Nombre**         | CU04 - Consulta de un cliente                                                                                      |
| **Versión**             | 1.0 (12/11/2024)                                                                                                   |
| **Autores**             | Juan Pérez (Café Descentralizado)                                                                                  |
| **Fuentes**             | Investigación académica, encuestas a usuarios de cafeterías, entrevistas con personal de cafetería                 |
| **Objetivo asociado**   | OBJ–2: Gestionar de manera eficiente la información de los clientes.                                               |
| **Requisitos asociados**| R1–6: Permitir la consulta de información de clientes.<br>R1–3: Interfaz amigable para la consulta de datos de clientes. |
| **Descripción**         | El sistema permite a los empleados de la cafetería consultar la información de los clientes registrados.           |
| **Precondición**        | El cliente debe estar registrado en el sistema.                                                                    |
| **Secuencia Normal**    |                                                                                                                    |
| Paso                    | Acción                                                                                                             |
| p1                      | El empleado selecciona la opción de consulta de clientes en el sistema.                                            |
| p2                      | El sistema solicita los criterios de búsqueda (nombre, correo, teléfono, etc.).                                    |
| p3                      | El empleado ingresa los criterios de búsqueda necesarios.                                                          |
| p4                      | El sistema muestra la información del cliente si cumple con los criterios ingresados.                              |
| **Postcondición**       | La información del cliente es visualizada por el empleado.                                                         |
| **Excepciones**         |                                                                                                                    |
| Paso                    | Acción                                                                                                             |
| p1                      | Si no se encuentran coincidencias, el sistema notifica al empleado.                                                |
| p2                      | Si los criterios son inválidos, el sistema solicita al empleado verificarlos.                                      |
| **Rendimiento**         | 1 segundo para realizar la consulta.                                                                               |
| **Frecuencia esperada** | Aproximadamente 10 veces/día.                                                                                      |
| **Importancia**         | Media: Facilita el acceso rápido a la información de los clientes.                                                 |
| **Urgencia**            | Alta: Fundamental para la operación diaria de la cafetería.                                                        |
| **Estado**              | En desarrollo                                                                                                      |
| **Estabilidad**         | Alta: Basado en un proceso estándar de consulta de datos.                                                          |
| **Comentarios**         | La búsqueda puede ajustarse para mejorar la precisión de los resultados.                                           |
