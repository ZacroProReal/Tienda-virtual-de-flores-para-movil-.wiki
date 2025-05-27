## Daily sprint 3
⬜✅
#### Daily 9. Fecha: 21-05-2025 2:00 pm
----------------------------------------------------------------------------------------------
Asistentes: ✅ `_David_ ` - Scrum Master- ⬜ `__` - Product Owner - ✅`_Camilo_` - Developer 
| HU | Desarrollador | Que hice | Que hago | Que voy hacer |
| -| -| -| -|-|
| [HU-18](HU_18) | Camilo | Se diseñó una interfaz de restauración de cuenta usando el correo.| Se enlazó el botón con un formulario que envía el correo al backend. | Se mejorará la validación del campo email y los mensajes de respuesta.|
| [HU-19](HU_19)  | David | Se creó la pantalla de perfil mostrando nombre, correo y estado.| Se extrajo la información desde shared_preferences y se cargó al iniciar. | Se añadirá botón para editar nombre o cambiar contraseña .|
#### Daily 8. Fecha: 21-05-2025 2:00 pm
----------------------------------------------------------------------------------------------
Asistentes: ✅ `_David_ ` - Scrum Master- ⬜ `__` - Product Owner - ✅`_Camilo_` - Developer 
| HU | Desarrollador | Que hice | Que hago | Que voy hacer |
| -| -| -| -|-|
| [HU-18](HU_18) | Camilo |Se creó la funcionalidad para restaurar cuentas marcadas como inactivas.| Se realiza prueba restaurando una cuenta eliminada.|Se agregará validación para restaurar solo si el correo sigue registrado.|
| [HU-19](HU_19)  | David |Se integró la pantalla de perfil con la sesión activa del usuario. |Implemento el boton que muestra la cantidad y el costo de los productos.|Se agregará un botón de "editar perfil" y que todos los datos queden almacenados en la base de datos.|
#### Daily 7. Fecha: 17-05-2025 4:00 pm
----------------------------------------------------------------------------------------------
Asistentes: ✅ `_David_ ` - Scrum Master- ⬜ `__` - Product Owner - ✅`_Camilo_` - Developer 
| HU | Desarrollador | Que hice | Que hago | Que voy hacer |
| -| -| -| -|-|
| [HU-18](HU_18) | Camilo |Se conectó un botón en el login para activar cuentas inactivas.| Se valida que el usuario restaurado recupere sus datos correctamente.|Se incluirá mensaje al usuario indicando que su cuenta fue restaurada.|
| [HU-19](HU_19)  | David |Se integró la pantalla de perfil con la sesión activa del usuario.|Se prueba la visibilidad de datos después de iniciar sesión.|Se revisará diseño que corresponde a la imagen .|

#### Daily 6. Fecha: 16-05-2025 8:00 pm
----------------------------------------------------------------------------------------------
Asistentes: ✅ `_David_ ` - Scrum Master- ⬜ `__` - Product Owner - ✅`_Camilo_` - Developer 
| HU | Desarrollador | Que hice | Que hago | Que voy hacer |
| -| -| -| -|-|
| [HU-05](HU_05) | Camilo |Se aplicó estilo con Card y ListTile para separar productos.| Se agregó el botón "Generar Factura" al finalizar compra.| Se integrará la fecha y hora actual al formato visual de la factura.|
| [HU-14](HU_14)  | David |Se añadió una advertencia clara sobre la eliminación permanente.| Se hacen pruebas de que la sesión se cierre si la cuenta fue borrada.|  Se deshabilitará el botón si no hay sesión activa.|                             


#### Daily 5. Fecha: 14-05-2025 8:00 pm
----------------------------------------------------------------------------------------------
Asistentes: ✅ `_David_ ` - Scrum Master- ⬜ `__` - Product Owner - ✅`_Camilo_` - Developer 
| HU | Desarrollador | Que hice | Que hago | Que voy hacer |
| -| -| -| -|-|
| [HU-05](HU_05) | Camilo |Se agregó la opción para eliminar cuenta desde el perfil del usuario.|Se realiza prueba de eliminación lógica en la base de datos.|Se integrará un mensaje de confirmación antes de eliminar cuenta. y se le muestra al ususrio que su cuenta a sido eliminada existosamente|
| [HU-14](HU_14)  | David |Se implementó el controlador que arma la factura al confirmar compra.|Se prueba la lógica de cálculo de totales con diferentes escenarios y se muestra el reespectivo calculo de los productos de que el usuario añadio al carrito.|Se añadirá identificación de factura con número único donde se le integraran los datos de registro parar el proceso de facturacion.|

#### Daily 4. Fecha: 13-05-2025 9:00 am
----------------------------------------------------------------------------------------------
Asistentes: ✅ `_David_ ` - Scrum Master- ⬜ `__` - Product Owner - ✅`_Camilo_` - Developer 
| HU | Desarrollador | Que hice | Que hago | Que voy hacer |
| -| -| -| -|-|
| [HU-05](HU_05) | Camilo |Se creó el endpoint en el backend para manejar la eliminación.|Se verifica que el usuario eliminado no pueda iniciar sesión.|	Se actualizará el estado del usuario a "inactivo" en futuras consultas.|
| [HU-14](HU_14)  | David |Se generó el modelo de factura con productos, subtotal, impuestos, total.|Se conectan los datos de carrito y usuario para poblar la factura.|Se evaluará cómo presentar la factura de forma visual o exportable (PDF).|

#### Daily 3. Fecha: 11-05-2025 11:00 am
----------------------------------------------------------------------------------------------
Asistentes: ✅ `_David_ ` - Scrum Master- ⬜ `__` - Product Owner - ✅`_Camilo_` - Developer 
| HU | Desarrollador | Que hice | Que hago | Que voy hacer |
| -| -| -| -|-|
| [HU-04](HU_04) | Camilo |Se agregó funcionalidad para borrar los datos de sesión con shared_preferences. | Se configuró la navegación para evitar que el usuario regrese atrás.| Se agregará una alerta de confirmación antes de cerrar sesión.|
| [HU-11](HU_11)  | David  | Se agregó un ícono de eliminar junto a cada producto en el carrito.| Se conectó el botón para que quite el producto del ListView.| Se probará que al eliminar se actualice el total del carrito.|
              
#### Daily 2. Fecha: 09-05-2025 11:00 am
----------------------------------------------------------------------------------------------
Asistentes: ✅ `_David_ ` - Scrum Master- ⬜ `__` - Product Owner - ✅`_Camilo_` - Developer 
| HU | Desarrollador | Que hice | Que hago | Que voy hacer |
| -| -| -| -|-|
| [HU-04](HU_04) | Camilo |Se implementó el método para cerrar sesión eliminando el token.|Por parte del front end se prueba que el botón de cerrar sesión funcione correctamente.|Se revisarán posibles errores de sesión en la funcionalidad de inicio y cierre de sesion.|
| [HU-11](HU_11)  | David |Se conectó el botón eliminar al backend y base de datos.| Se valida que al eliminar se mantenga la consistencia del carrito.| 	Se mejorará la interfaz para mostrar mensajes de confirmación a nivel de mostrarle el mensaje al usuario por medio del front end.|

#### Daily 1. Fecha: 07-05-2025 1:00 pm
----------------------------------------------------------------------------------------------
Asistentes: ✅ `_David_ ` - Scrum Master- ⬜ `__` - Product Owner - ✅`_Camilo_` - Developer 
| HU | Desarrollador | Que hice | Que hago | Que voy hacer |
| -| -| -| -|-|
| [HU-04](HU_04) | Camilo |Se validó que tras cerrar sesión no se pueda acceder sin login.|Se verifica que el token no quede almacenado en memoria o caché.|Se notificara al usuario que si sesion a sido cerrada.|
| [HU-11](HU_11)  | David |Se desarrolló la opción de eliminar productos individualmente.|Se verifica que el producto se elimine visualmente del carrito.|Se iniciará con pruebas de actualización automática del total en el carrito y el estado de los productos de carrito.|
