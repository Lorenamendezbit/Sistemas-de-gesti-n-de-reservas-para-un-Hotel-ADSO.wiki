# Sistema de Gestión de Reservas para un Hotel - ADSO

---
*Autores:* CAMILO CORREA - CRISTIAN CAMACHO - 
JAIDER MORALES – KAREN MÉNDEZ - RICARDO ROJAS<br>


ANALISIS Y DESARROLLO DE SOFTWARE<br>
FICHA: 3066243

  
*Instructor(a):*
MARIETH MARIA PERPIÑAN ARAUJO

 
CÚCUTA, NORTE DE SANTANDER<br>

*Fecha:* Octubre de 2025  


---

## Introducción

El presente proyecto tiene como objetivo el desarrollo de un sistema de gestión hotelera en consola, implementado en Python bajo el paradigma de Programación Orientada a Objetos. La solución busca simular de manera estructurada los procesos principales de un hotel, abarcando desde el registro de clientes hasta la gestión de reservas, habitaciones y pagos, garantizando además la correcta integración de todos los módulos.

***
## Alcance
El sistema cubrirá las siguientes funcionalidades principales:
1.	Gestión de reservas: permitir la creación, modificación y cancelación de reservas, asegurando la validación de fechas y disponibilidad de habitaciones.
2.	Gestión de clientes: registro, consulta y actualización de información de clientes, incluyendo historial de reservas.
3.	Gestión de habitaciones: administración del estado en tiempo real (disponible, ocupada, en mantenimiento), clasificación por tipo de habitación y control de tarifas.
4.	Gestión de pagos: simulación del procesamiento de pagos asincrónicos, validación de medios de pago y generación de confirmaciones automáticas.
5.	Reportes y consultas: generación de reportes de ocupación, ingresos y estadísticas básicas, así como consultas de historial por cliente.
6.	Pruebas y documentación: elaboración de pruebas de integración en consola que validen el flujo completo de reserva, cliente y pago; además de la documentación técnica y comentada del código y arquitectura.

---

# Historias de Usuario del Sistema 

---

##  Módulo 1: Gestión de Reservas

Este módulo se centra en las acciones que pueden realizar tanto los clientes como el personal administrativo para crear, modificar y gestionar las reservas.

---

### Rol: Cliente

| ID | Historia de Usuario | Descripción | Criterios de Aceptación |
|----|----------------------|--------------|--------------------------|
| HU1 | Creación de una reserva | Como cliente, quiero poder buscar habitaciones disponibles por fecha y tipo, y crear una reserva para mi estancia, para asegurar mi alojamiento en el hotel de forma autónoma. | 1. El sistema debe permitir seleccionar una fecha de entrada y de salida.<br>2. Dado un rango de fechas, el sistema debe mostrar solo las habitaciones disponibles.<br>3. Se debe poder seleccionar el tipo y la cantidad de habitaciones deseadas.<br>4. El sistema debe solicitar datos personales básicos (nombre, contacto, email).<br>5. Al finalizar, el sistema debe confirmar la reserva con un número de identificación único. |
| HU2 | Cancelación de una reserva | Como cliente, quiero poder cancelar una reserva existente a través del sistema, para tener flexibilidad en caso de que mis planes cambien. | 1. El sistema debe permitir buscar la reserva usando el número de identificación y/o correo electrónico.<br>2. Debe existir una opción clara para "Cancelar" la reserva.<br>3. El sistema debe pedir una confirmación antes de la cancelación definitiva.<br>4. Al confirmar, el estado de la reserva cambiará a "Cancelada" y la habitación quedará liberada. |
| HU3 | Modificación de una reserva | Como cliente, quiero poder modificar las fechas de mi reserva existente, para ajustar mi estancia si mis planes de viaje cambian. | 1. Se debe poder acceder a la reserva con el número de identificación y correo electrónico.<br>2. El sistema debe mostrar una opción para "Modificar Reserva".<br>3. Se debe permitir cambiar la fecha de entrada y/o salida.<br>4. El sistema debe verificar la disponibilidad para las nuevas fechas.<br>5. La reserva se actualizará si hay disponibilidad; en caso contrario, se informará al usuario. |
| HU4 | Consulta de historial de reservas | Como cliente, quiero poder ver un historial de mis reservas pasadas y futuras, para llevar un registro de mis estancias. | 1. Se debe poder acceder a una sección de "Mis Reservas".<br>2. El sistema debe listar todas las reservas asociadas a la cuenta.<br>3. La lista debe incluir fechas, tipo de habitación y estado (confirmada, completada, cancelada). |

---

### Rol: Administrativo

| ID | Historia de Usuario | Descripción | Criterios de Aceptación |
|----|----------------------|--------------|--------------------------|
| HU5 | Creación de una reserva para un cliente | Como personal administrativo, quiero registrar una reserva en nombre de un cliente, para asistirlo por teléfono o en persona. | 1. Se debe poder acceder a un panel de gestión de reservas.<br>2. El sistema debe permitir buscar un cliente existente o registrar uno nuevo.<br>3. Se debe poder ver la disponibilidad de todas las habitaciones por fecha.<br>4. Se debe poder asociar la reserva al perfil del cliente.<br>5. El sistema debe generar una confirmación de reserva. |
| HU6 | Modificación de una reserva existente | Como personal administrativo, quiero poder modificar los detalles de una reserva, para atender solicitudes de cambio de los clientes. | 1. La búsqueda de la reserva debe poder hacerse por ID, nombre del cliente o fecha.<br>2. Se deben poder editar campos como fechas o tipo de habitación.<br>3. El sistema debe verificar la nueva disponibilidad si se realizan cambios.<br>4. Todo cambio debe quedar registrado en el historial de la reserva. |
| HU7 | Cancelación de una reserva a petición del cliente | Como personal administrativo, quiero poder cancelar una reserva en el sistema, para liberar la disponibilidad de las habitaciones. | 1. La búsqueda debe poder realizarse por nombre del cliente o ID de la reserva.<br>2. Debe existir una opción clara para "Cancelar Reserva".<br>3. El sistema debe solicitar confirmación para evitar errores.<br>4. Al confirmar, el estado cambiará a "Cancelada" y la habitación se liberará. |

---

##  Módulo 2: Gestión de Clientes

Este módulo define las funcionalidades para la administración de la información de los clientes por parte del personal del hotel.

---

### Rol: Administrativo

| ID | Historia de Usuario | Descripción | Criterios de Aceptación |
|----|----------------------|--------------|--------------------------|
| HU8 | Registrar cliente | Como administrador, quiero registrar un nuevo cliente con sus datos básicos, para poder asociarlo a una reserva. | 1. El sistema debe validar que no exista otro cliente con el mismo documento.<br>2. El registro debe almacenar datos de identificación y contacto.<br>3. Se debe generar un identificador único para el cliente. |
| HU9 | Actualizar cliente | Como administrador, quiero actualizar los datos de un cliente existente, para mantener la información vigente. | 1. Solo se deben poder actualizar datos de contacto (teléfono, correo, dirección). |
| HU10 | Consultar cliente | Como administrador, quiero buscar y consultar la información de un cliente, para verificar sus datos y su historial de reservas. | 1. La búsqueda debe poder hacerse por documento.<br>2. Si el cliente no tiene reservas, debe mostrarse el mensaje "Sin reservas registradas". |
| HU11 | Eliminar cliente | Como administrador, quiero eliminar un cliente del registro, para depurar información en caso de errores. | 1. Solo el administrador debe tener acceso a esta función.<br>2. Si el cliente tiene reservas activas, el sistema debe impedir su eliminación. |

---

##  Módulo 3: Gestión de Habitaciones

Este módulo cubre todas las operaciones administrativas relacionadas con el inventario de habitaciones del hotel.

---

### Rol: Administrativo

| ID | Historia de Usuario | Descripción | Criterios de Aceptación |
|----|----------------------|--------------|--------------------------|
| HU12 | Registrar habitación | Como administrador del hotel, quiero registrar una nueva habitación con sus datos básicos, para poder gestionarla en las reservas. | 1. El sistema debe validar que no exista otra habitación con el mismo número.<br>2. El registro debe almacenar: número, tipo, tarifa y estado.<br>3. Se debe generar un identificador único para la habitación. |
| HU13 | Actualizar habitación | Como administrador del hotel, quiero actualizar la información de una habitación, para mantener sus datos vigentes. | 1. Solo se debe poder actualizar el tipo, la tarifa y el estado.<br>2. No se debe permitir cambiar el número identificador de la habitación. |
| HU14 | Consultar habitación | Como administrador del hotel, quiero buscar y consultar la información de una habitación, para verificar su disponibilidad y características. | 1. La búsqueda debe poder hacerse por número de habitación.<br>2. La consulta debe mostrar: número, tipo, tarifa y estado actual. |
| HU15 | Estado de disponibilidad | Como administrador del hotel, quiero gestionar el estado de una habitación (disponible, ocupada, en mantenimiento), para asegurar que el sistema refleje la disponibilidad real. | 1. No se puede asignar una habitación "ocupada" a otra reserva.<br>2. Una habitación en "mantenimiento" no podrá seleccionarse en nuevas reservas.<br>3. Los cambios de estado deben reflejarse inmediatamente. |
| HU16 | Listado general de habitaciones | Como administrador del hotel, quiero visualizar un listado de todas las habitaciones, para tener un control completo del inventario. | 1. El listado debe mostrar: número, tipo, tarifa y estado.<br>2. El sistema debe permitir filtrar el listado por estado.<br>3. La información debe mostrarse de forma clara y estructurada. |

---

##  Módulo 4: Gestión de Pagos

Este módulo cubre la gestión de las transacciones financieras asociadas a las reservas, incluyendo la validación, el registro y la confirmación de los pagos.

---

### Rol: Cliente

| ID | Historia de Usuario | Descripción | Criterios de Aceptación |
|----|----------------------|--------------|--------------------------|
| HU17 | Realización del pago de la reserva | Como cliente, quiero poder seleccionar un medio de pago y efectuar la transacción de mi reserva, para asegurar la confirmación final de mi estancia de forma inmediata. | 1. El sistema debe mostrar el monto total a pagar para la reserva seleccionada.<br>2. Se debe permitir seleccionar el tipo de pago (tarjeta de crédito/débito u otro, efectivo).<br>3. Se solicitará la información básica del medio de pago.<br>4. Tras el procesamiento, el sistema debe mostrar un estado de la transacción (éxito o fallo).<br>5. Si el pago es exitoso, el estado de la reserva asociada debe cambiar a "Confirmada". |

---

### Rol: Administrativo

| ID | Historia de Usuario | Descripción | Criterios de Aceptación |
|----|----------------------|--------------|--------------------------|
| HU18 | Registro de pago manual | Como personal administrativo, quiero poder registrar manualmente un pago en el sistema, para procesar transacciones hechas fuera de línea. | 1. Se debe poder buscar la reserva por ID o nombre del cliente.<br>2. El sistema debe permitir ingresar el monto pagado, la fecha y el medio de pago (efectivo, transferencia).<br>3. El sistema debe validar que el monto registrado sea igual al monto total de la reserva o al saldo pendiente.<br>4. Al registrar el pago completo, el estado de la reserva asociada debe cambiar a "Confirmada" y generar una confirmación automática. |
| HU19 | Consulta de estado de pago por reserva | Como personal administrativo, quiero poder consultar el estado de pago de cualquier reserva, para realizar un seguimiento financiero y resolver discrepancias con los clientes. | 1. La búsqueda debe poder hacerse por ID de reserva o nombre del cliente.<br>2. El sistema debe mostrar claramente: monto total, monto pagado y saldo pendiente.<br>3. La consulta debe listar el historial de pagos asociados a esa reserva si hay más de una transacción registrada. |
| HU20 | Gestión de reembolsos/cancelaciones de pago | Como personal administrativo, quiero poder registrar el proceso de un reembolso asociado a una reserva cancelada, para mantener la contabilidad precisa y confirmar la liberación de fondos. | 1. Solo se debe permitir el registro de reembolso para reservas con estado "Cancelada" y que tengan un pago registrado.<br>2. El sistema debe permitir ingresar el monto reembolsado y una fecha/nota de la transacción de devolución.<br>3. El registro debe actualizar el estado financiero de la reserva, indicando que el pago ha sido "Reembolsado". |

---

##  Conclusión

El establecimiento de estas historias de usuario para el sistema de gestión hotelera permite estructurar de manera organizada y modular los procesos esenciales de un hotel, tales como la administración de reservas, clientes, habitaciones, pagos y reportes. La división en módulos facilitó la asignación de responsabilidades específicas a cada integrante, lo cual promovió un trabajo colaborativo más eficiente y una integración clara de cada componente.


