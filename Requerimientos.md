| Código| Descripción| Rol| Usuario Funcional|
|-------------|---------|--------|--------|
|RQ-01|El sistema debe permitir a los clientes registrarse proporcionando información básica, tales como nombre, apellido, correo electrónico y número de teléfono. |Desarrollador | Cliente|
|RQ-02| Los clientes deben poder solicitar citas para servicios específicos, como transacciones en caja, asesoría financiera, o adquisición de nuevos productos, con al menos 1 hora de anticipación. El sistema deberá proporcionar una interfaz intuitiva que permita a los clientes seleccionar el tipo de servicio deseado, elegir un horario disponible y confirmar la cita con un mínimo de 1 hora de antelación a la hora deseada de la cita. Además, se debe garantizar que los clientes reciban una confirmación inmediata de la cita una vez que se haya programado correctamente. El sistema deberá gestionar eficientemente las citas programadas y notificar tanto a los clientes como al personal correspondiente sobre las citas pendientes con la debida antelación. En caso de cancelación por parte del cliente, el sistema deberá liberar automáticamente la franja horaria reservada con al menos 30 minutos de anticipación a la hora de inicio programada de la cita. | Desarrollador  |Cliente  |
|RQ-03|Deben poder seleccionar la sede y el horario deseado para la cita     | Desarrollador | Cliente |
|RQ-04| Los empleados deben tener la capacidad de visualizar todas las citas asignadas específicamente a ellos en el sistema. Esto incluye acceso a información detallada sobre la fecha, hora, ubicación y detalles del cliente para cada cita asignada. Además, se espera que los empleados puedan realizar acciones relacionadas con estas citas, como confirmar, reprogramar o cancelar según sea necesario. El sistema debe proporcionar una interfaz clara y fácil de usar para que los empleados gestionen eficientemente sus citas asignadas.|
|RQ-05|Los usuarios deben tener la capacidad de marcar una cita como completada una vez que hayan atendido al cliente.   | Desarrollador  | Empleado |
|RQ-06|El sistema deberá asignar automáticamente citas a empleados disponibles basándose en la disponibilidad de servicios y horarios en cada sede||Sistema| Empleado |  
|RQ-07|Confirmación automática de citas por correo electrónico| Sistema  | Cliente  |
|RQ-08|Si un cliente no llega a su cita dentro de los 3 minutos posteriores a su inicio, el empleado debe cerrar la cita y liberar el turno para otro cliente. | Desarrollador   |Empleado    |
|RQ-09|E El sistema debe generar informes que muestren:

|  |1.El servicio más utilizado por sede.
|  |2.El tiempo promedio de atención por servicio y sede.
|  |3.Identificar al empleado que atiende más y menos citas, junto con el servicio prestado.  | Desarrollador  | Gerente banco|