| **Campo**              | **Descripción**                                                                                      |
|------------------------|------------------------------------------------------------------------------------------------------|
| **ID y Nombre**        | CU01 - Alta de cliente                                                                                |
| **Versión**            | 1.0 (12/11/2024)                                                                                     |
| **Autores**            | Juan Pérez (Café Descentralizado)                                                                     |
| **Fuentes**            | Investigación académica, encuestas a usuarios de cafeterías, entrevistas con personal de cafetería    |
| **Objetivos asociados**| OBJ–2: Gestionar de manera eficiente la información de los clientes.                                  |
| **Requisitos asociados**| R1–2: Registro seguro de los datos personales de los clientes.<br>R1–3: Interfaz amigable y accesible para el registro de clientes. |
| **Descripción**        | El sistema permite registrar a un nuevo cliente en la plataforma de la cafetería, recopilando y validando sus datos personales. |
| **Precondición**       | El cliente no debe estar registrado previamente en el sistema.                                        |
| **Secuencia**          | p1: El empleado de la cafetería inicia el proceso de alta en el sistema.<br>p2: El sistema solicita los datos del cliente (nombre, correo, teléfono).<br>p3: El sistema valida y almacena los datos proporcionados.<br>p4: El sistema confirma el registro y genera un código de cliente. |
| **Postcondición**      | El cliente queda registrado en el sistema con un código de cliente único.                            |
| **Excepciones**        | pi: Si el cliente ya está registrado, el sistema alerta al empleado.<br>pj: Si los datos no son válidos, el sistema solicita al empleado verificarlos nuevamente. |
| **Rendimiento**        | q: 2 segundos para almacenar los datos.                                                              |
| **Frecuencia esperada**| Aproximadamente 5 veces/día.                                                                          |
| **Importancia**        | Alta: Fundamental para la gestión de clientes en la aplicación.                                      |
| **Urgencia**           | Alta: Necesario desde la implementación inicial del sistema.                                         |
| **Estado**             | En desarrollo                                                                                         |
| **Estabilidad**        | Alta: Basado en un proceso estándar de registro de clientes.                                          |
| **Comentarios**        | Es posible que la frecuencia aumente durante eventos especiales o promociones.                        |

---

| **Campo**              | **Descripción**                                                                                      |
|------------------------|------------------------------------------------------------------------------------------------------|
| **ID y Nombre**        | CU02 - Baja de cliente                                                                                |
| **Versión**            | 1.0 (12/11/2024)                                                                                     |
| **Autores**            | Juan Pérez (Café Descentralizado)                                                                     |
| **Fuentes**            | Investigación académica, encuestas a usuarios de cafeterías, entrevistas con personal de cafetería    |
| **Objetivos asociados**| OBJ–2: Mantener actualizada la base de datos de clientes.                                            |
| **Requisitos asociados**| R1–3: Control de acceso y permisos para la eliminación de registros de clientes.                     |
| **Descripción**        | Permite eliminar a un cliente registrado en el sistema, retirando su información de la base de datos. |
| **Precondición**       | El cliente debe estar registrado en el sistema para proceder con la baja.                             |
| **Secuencia**          | p1: El empleado accede al perfil del cliente en el sistema.<br>p2: El empleado solicita la baja del cliente.<br>p3: El sistema verifica y confirma la eliminación del registro. |
| **Postcondición**      | La información del cliente es eliminada del sistema.                                                 |
| **Excepciones**        | pi: Si el cliente no está registrado, el sistema informa al empleado y cancela la baja.               |
| **Rendimiento**        | q: 1 segundo para eliminar el registro.                                                              |
| **Frecuencia esperada**| Ocasional, según necesidades de actualización de la base de datos.                                    |
| **Importancia**        | Media: Asegura que la base de datos refleje la información actualizada de clientes.                   |
| **Urgencia**           | Media: Implementación recomendada tras la fase inicial del sistema.                                   |
| **Estado**             | En desarrollo                                                                                         |
| **Estabilidad**        | Alta: La operación de eliminación es confiable y segura.                                              |
| **Comentarios**        | Se recomienda una política de retención para casos en los que el cliente desee volver a registrarse.  |

---
| **Campo**              | **Descripción**                                                                                      |
|------------------------|------------------------------------------------------------------------------------------------------|
| **ID y Nombre**        | CU03 - Modificación de los datos de un cliente                                                        |
| **Versión**            | 1.0 (12/11/2024)                                                                                     |
| **Autores**            | Juan Pérez (Café Descentralizado)                                                                     |
| **Fuentes**            | Investigación académica, encuestas a usuarios de cafeterías, entrevistas con personal de cafetería    |
| **Objetivos asociados**| OBJ–2: Facilitar la gestión y actualización de la información de los clientes.                        |
| **Requisitos asociados**| R1–3: Interfaz intuitiva para realizar cambios en la información del cliente.                         |
| **Descripción**        | Permite actualizar los datos de un cliente, como su dirección de correo o número de teléfono, para mantener información precisa y actualizada en el sistema. |
| **Precondición**       | El cliente debe estar registrado en el sistema.                                                      |
| **Secuencia**          | p1: El empleado accede al perfil del cliente en el sistema.<br>p2: El empleado selecciona los datos a modificar.<br>p3: El sistema guarda los cambios y confirma la actualización. |
| **Postcondición**      | Los datos del cliente en el sistema se actualizan correctamente.                                      |
| **Excepciones**        | pi: Si los datos ingresados no son válidos, el sistema solicita verificarlos antes de continuar.      |
| **Rendimiento**        | q: 1 segundo para almacenar la modificación.                                                          |
| **Frecuencia esperada**| Aproximadamente 10 veces/día.                                                                         |
| **Importancia**        | Alta: Garantiza la exactitud de los datos de contacto de los clientes.                                |
| **Urgencia**           | Media: Útil desde el inicio del sistema pero no crítico.                                               |
| **Estado**             | En desarrollo                                                                                         |
| **Estabilidad**        | Alta: Operación estándar y estable.                                                                   |
| **Comentarios**        | La funcionalidad de modificación facilita el mantenimiento de datos precisos y actualizados en el sistema. |

---
| **Campo**              | **Descripción**                                                                                      |
|------------------------|------------------------------------------------------------------------------------------------------|
| **ID y Nombre**        | CU04 - Consulta de un cliente                                                                          |
| **Versión**            | 1.0 (12/11/2024)                                                                                     |
| **Autores**            | Juan Pérez (Café Descentralizado)                                                                     |
| **Fuentes**            | Investigación académica, encuestas a usuarios de cafeterías, entrevistas con personal de cafetería    |
| **Objetivos asociados**| OBJ–2: Facilitar el acceso rápido y confiable a la información de los clientes registrados.          |
| **Requisitos asociados**| R1–3: Interfaz de búsqueda optimizada para acceder al perfil de clientes.                            |
| **Descripción**        | Permite al personal de la cafetería consultar la información de un cliente, facilitando la recuperación rápida de datos relevantes para identificar a clientes frecuentes o conocer su historial de pedidos. |
| **Precondición**       | El cliente debe estar registrado en el sistema.                                                      |
| **Secuencia**          | p1: El empleado accede al módulo de búsqueda de clientes en el sistema.<br>p2: El empleado ingresa el identificador o nombre del cliente.<br>p3: El sistema muestra la información del cliente. |
| **Postcondición**      | La información del cliente es visualizada por el empleado.                                           |
| **Excepciones**        | pi: Si el cliente no está registrado, el sistema informa al empleado y ofrece opciones para registrar al cliente. |
| **Rendimiento**        | q: 2 segundos para la consulta.                                                                        |
| **Frecuencia esperada**| Alta, especialmente en horas de alta demanda para identificar a clientes frecuentes.                 |
| **Importancia**        | Alta: Facilita el servicio personalizado y rápido en la cafetería.                                    |
| **Urgencia**           | Alta: Necesario desde la implementación inicial del sistema.                                         |
| **Estado**             | En desarrollo                                                                                         |
| **Estabilidad**        | Alta: Proceso eficiente y confiable para consultas de clientes.                                       |
| **Comentarios**        | Se asegura que los empleados tengan acceso rápido y confiable a los datos de los clientes.            |
