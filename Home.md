Software elaborado por Fredy Alonso Almeyda  código 100132687 
Estudiante Ingeniería Software 5to Semestre 
Corporación Universitaria Iberoamericana

Bienvenidos al aplicativo creado para reservar espacio en linea en el centro comercial cañaveral de Floridablanca Santander
este software esta basado en estructura cliente servidor, elaborado en lenguajes de programación java

Para su ejecución, 
1) dar run file al archivo servidorParqueadero
2) dar run fil al archivo  ParkingClientGUI


comparto las historias de usuario:

Historias de Usuario para el Aplicativo de Parqueadero
A continuación, se presentan las historias de usuario basadas en las funcionalidades y requisitos del aplicativo del parqueadero desarrollado en Java:

HU001: Autenticación de Usuario
Como usuario del sistema,
quiero ingresar mis datos de identificación (cédula y nombre) en la interfaz,
para poder realizar reservas de espacios de parqueadero.

Criterios de Aceptación:

El usuario debe ingresar su cédula y nombre completos.
El sistema debe validar que los campos no estén vacíos.
Si los datos son correctos, se habilitará la opción para continuar con la reserva de espacio.
HU002: Registro de Vehículo
Como usuario del sistema,
quiero registrar las placas y tipo de mi vehículo,
para que el sistema pueda asociar el vehículo a mi cuenta y gestionar la reserva.

Criterios de Aceptación:

El usuario debe ingresar las placas y el tipo de vehículo (automóvil, motocicleta, etc.).
El sistema debe validar que ambos campos sean ingresados antes de continuar.
Una vez registrado el vehículo, se habilita el botón para proceder con la selección del espacio.
HU003: Visualización de Espacios Disponibles
Como usuario del sistema,
quiero visualizar los espacios de parqueadero disponibles,
para seleccionar un espacio adecuado para mi vehículo.

Criterios de Aceptación:

El sistema debe mostrar una lista de espacios disponibles al usuario.
La lista de espacios debe actualizarse dinámicamente si otro usuario reserva uno.
HU004: Reserva de Espacio
Como usuario del sistema,
quiero seleccionar un espacio de parqueadero de la lista de disponibles,
para realizar la reserva del mismo para mi vehículo.

Criterios de Aceptación:

El sistema debe permitir al usuario seleccionar un espacio ingresando su código (por ejemplo, "P1-5").
Si el espacio está disponible, el sistema debe confirmar la reserva y mostrar un mensaje de éxito.
Si el espacio ya está ocupado, el sistema debe notificar al usuario y permitirle seleccionar otro espacio.
HU005: Confirmación de Reserva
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
HU006: Validación de Hora de Reserva
Como usuario del sistema,
quiero ingresar la hora de reserva en formato de 24 horas,
para que el sistema pueda procesar correctamente mi solicitud.

Criterios de Aceptación:

El usuario debe ingresar la hora en el formato "HH:mm" (ejemplo: 14:30).
Si el formato es incorrecto, el sistema debe notificar al usuario y solicitar una corrección.
HU007: Conexión al Servidor
Como usuario del sistema,
quiero que la aplicación cliente se conecte automáticamente al servidor,
para poder enviar y recibir información de reserva en tiempo real.

Criterios de Aceptación:

La aplicación cliente debe conectarse automáticamente al servidor al iniciar.
Si la conexión falla, debe mostrar un mensaje de error al usuario.
Una vez establecida la conexión, debe permitir la interacción entre el cliente y el servidor.
HU008: Gestión de Mensajes del Servidor
Como usuario del sistema,
quiero visualizar los mensajes del servidor en tiempo real,
para estar informado sobre el estado de mi solicitud y reserva.

Criterios de Aceptación:

Los mensajes enviados por el servidor deben mostrarse en el área de mensajes de la interfaz.
Los mensajes deben incluir información relevante como espacios disponibles, confirmaciones, o errores.
HU009: Desconexión Segura
Como usuario del sistema,
quiero que la aplicación se desconecte de manera segura del servidor,
para finalizar mi sesión correctamente y liberar recursos.

Criterios de Aceptación:

Al cerrar la aplicación, debe cerrarse la conexión al servidor de forma segura.
No deben quedar conexiones abiertas ni procesos en ejecución.
HU010: Manejo de Errores
Como usuario del sistema,
quiero recibir notificaciones claras en caso de errores,
para corregirlos y continuar con la operación.

Criterios de Aceptación:

El sistema debe mostrar mensajes claros y comprensibles en caso de errores de conexión o validación de datos.
Los mensajes deben indicar qué acción debe realizar el usuario para corregir el problema.


