Historias de Usuario para el Aplicativo de Parqueadero para el Centro Comercial Cañaveral de Floridablanca Santander

A continuación, se presentan las historias de usuario basadas en las funcionalidades y requisitos del aplicativo del parqueadero desarrollado en Java, Tipo arquitectura Cliente Servidor 

1)HU001: Autenticación de Usuario
Como usuario del sistema,
quiero ingresar mis datos de identificación (cédula y nombre) en la interfaz,
para poder realizar reservas de espacios de parqueadero.

Criterios de Aceptación:

El usuario debe ingresar su cédula y nombre completos.
El sistema debe validar que los campos no estén vacíos.
Si los datos son correctos, se habilitará la opción para continuar con la reserva de espacio.

2) HU002: Registro de Vehículo

Como usuario del sistema,
quiero registrar las placas y tipo de mi vehículo,
para que el sistema pueda asociar el vehículo a mi cuenta y gestionar la reserva.

Criterios de Aceptación:

El usuario debe ingresar las placas y el tipo de vehículo (automóvil, motocicleta, etc.).
El sistema debe validar que ambos campos sean ingresados antes de continuar.
Una vez registrado el vehículo, se habilita el botón para proceder con la selección del espacio.

3) HU003: Visualización de Espacios Disponibles

Como usuario del sistema,
quiero visualizar los espacios de parqueadero disponibles,
para seleccionar un espacio adecuado para mi vehículo.

Criterios de Aceptación:

El sistema debe mostrar una lista de espacios disponibles al usuario.
La lista de espacios debe actualizarse dinámicamente si otro usuario reserva uno.

4) HU004: Reserva de Espacio
Como usuario del sistema,
quiero seleccionar un espacio de parqueadero de la lista de disponibles,
para realizar la reserva del mismo para mi vehículo.

Criterios de Aceptación:

El sistema debe permitir al usuario seleccionar un espacio ingresando su código (por ejemplo, "P1-5").
Si el espacio está disponible, el sistema debe confirmar la reserva y mostrar un mensaje de éxito.
Si el espacio ya está ocupado, el sistema debe notificar al usuario y permitirle seleccionar otro espacio.

5)HU005: Confirmación de Reserva
Como usuario del sistema,
quiero recibir una confirmación con los detalles de la reserva,
para estar seguro de que el espacio ha sido asignado correctamente.

Criterios de Aceptación:

El sistema debe mostrar un mensaje con los detalles de la reserva, incluyendo:
Nombre del usuario.
Placas y tipo de vehículo.
Fecha y hora de reserva.
Espacio asignado.
El mensaje debe ser visible tanto en la interfaz gráfica como en la consola.

6) HU006: Validación de Hora de Reserva
Como usuario del sistema,
quiero ingresar la hora de reserva en formato de 24 horas,
para que el sistema pueda procesar correctamente mi solicitud.

Criterios de Aceptación:

El usuario debe ingresar la hora en el formato "HH:mm" (ejemplo: 14:30).
Si el formato es incorrecto, el sistema debe notificar al usuario y solicitar una corrección.

7)  HU007: Conexión al Servidor
Como usuario del sistema,
quiero que la aplicación cliente se conecte automáticamente al servidor,
para poder enviar y recibir información de reserva en tiempo real.

Criterios de Aceptación:

La aplicación cliente debe conectarse automáticamente al servidor al iniciar.
Si la conexión falla, debe mostrar un mensaje de error al usuario.
Una vez establecida la conexión, debe permitir la interacción entre el cliente y el servidor.


8) HU008: Gestión de Mensajes del Servidor
Como usuario del sistema,
quiero visualizar los mensajes del servidor en tiempo real,
para estar informado sobre el estado de mi solicitud y reserva.

Criterios de Aceptación:

Los mensajes enviados por el servidor deben mostrarse en el área de mensajes de la interfaz.
Los mensajes deben incluir información relevante como espacios disponibles, confirmaciones, o errores.
9) HU009: Desconexión Segura
Como usuario del sistema,
quiero que la aplicación se desconecte de manera segura del servidor,
para finalizar mi sesión correctamente y liberar recursos.

Criterios de Aceptación:

Al cerrar la aplicación, debe cerrarse la conexión al servidor de forma segura.
No deben quedar conexiones abiertas ni procesos en ejecución.

10) HU010: Manejo de Errores
Como usuario del sistema,
quiero recibir notificaciones claras en caso de errores,
para corregirlos y continuar con la operación.

Criterios de Aceptación:

El sistema debe mostrar mensajes claros y comprensibles en caso de errores de conexión o validación de datos.
Los mensajes deben indicar qué acción debe realizar el usuario para corregir el problema.

Historias Adicionales (Futuras Mejoras)
HU011: Integración con sistema de pago en línea.
HU012: Envío de confirmación de reserva por correo electrónico.
HU013: Cancelación y modificación de reservas.
HU014: uso código QR
