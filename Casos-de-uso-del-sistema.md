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
| pi                      | Si el cliente ya está registrado, el sistema alerta al empleado.                                                 |
| pj                      | Si los datos no son válidos, el sistema solicita al empleado verificarlos nuevamente.                            |
| **Rendimiento**         | 2 segundos para almacenar los datos.                                                                             |
| **Frecuencia esperada** | Aproximadamente 5 veces/día.                                                                                     |
| **Importancia**         | Alta: Fundamental para la gestión de clientes en la aplicación.                                                  |
| **Urgencia**            | Alta: Necesario desde la implementación inicial del sistema.                                                     |
| **Estado**              | En desarrollo                                                                                                    |
| **Estabilidad**         | Alta: Basado en un proceso estándar de registro de clientes.                                                     |
| **Comentarios**         | Es posible que la frecuencia aumente durante eventos especiales o promociones.                                   |
