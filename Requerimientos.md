
## Requerimientos funcionales

* ### Funcionalidad de Usuario

| Requerimiento | Descripción | Rol | Usuario funcional |
| - | - | - | - |
| RF-01| El sistema permite que cualquier persona interesada en usar la app se registre completando un formulario con su nombre completo, correo electrónico y contraseña. El sistema valida que el correo sea único y que la contraseña cumpla con los estándares de seguridad antes de crear la cuenta. | @Camilo | Paula |
|RF-02| Los usuarios registrados pueden autenticarse ingresando su correo electrónico y contraseña. El sistema verifica las credenciales y si son correctas, para mantener la sesión activa | @David | Paula |
|RF-03| Los usuarios autenticados pueden actualizar su información personal como nombre, dirección y teléfono. Si desean cambiar el correo o la contraseña, el sistema solicita una re autenticación. Una vez validados los datos, el sistema guarda los cambios en la base de datos |  @Camilo | Paula |
|RF-04| El propio usuario o un administrador pueden cambiar el estado de la cuenta a "inactivo". El usuario solicita la baja o el administrador la aplica, y el sistema actualiza el estado para impedir futuros accesos. | @David| Paula|
|RF-05| Los usuarios autenticados pueden agregar productos al carrito seleccionando el artículo deseado y especificando una cantidad (máximo 5). El sistema verifica el stock disponible antes de añadirlo al carrito. |  @Camilo | Paula|
|RF-06| Los usuarios pueden ajustar la cantidad de productos en su carrito, respetando el límite máximo de 5 unidades por producto y verificando que haya suficiente stock antes de actualizar. | @David| Paula|
|RF-07| Los usuarios autenticados pueden eliminar productos de su carrito seleccionando el artículo y eligiendo la opción de eliminar, tras lo cual el sistema lo retira del carrito y actualiza la lista de productos. | @Camilo | Paula|
|RF-08| El usuario recibe un recibo de factura con los detalles de la transacción, incluyendo los productos adquiridos, cantidades, precios unitarios, total pagado e impuestos aplicables. El usuario recibe la factura en su correo electrónico con los datos de nombre, tipo de documento, documento de identidad y edad, correo, fecha, la factura llegara en formato pdf, con los datos del usuario también puede acceder a ella desde su historial de compras en la aplicación. | @David | Paula|
|RF-09| El sistema almacena el historial de compras y transferencias realizadas por el usuario. El historial debe incluir información clave sobre cada operación, como la fecha, productos adquiridos, montos, métodos de pago, estado de la transacción (exitosa, pendiente, fallida).| @Camilo | Paula|
|RF-10| El sistema debe permitir a los usuarios consultar su historial completo de compras y transferencias realizadas, proporcionando una vista detallada y organizada de sus transacciones realizadas. El historial debe incluir información clave sobre cada operación, como la fecha, productos adquiridos, montos, métodos de pago, estado de la transacción (exitosa, pendiente, fallida).| @David | Paula|

* ### Funcionalidad del Administrador

| Requerimiento | Descripción | Rol | Usuario funcional |
| - | - | - | - |
|RF-11| Los administradores pueden agregar nuevos productos al catálogo completando un formulario con el nombre, descripción, precio, stock y estado del producto. El sistema valida la información antes de guardar el producto en la base de datos. | @Camilo | Paula |
|RF-12| Los administradores pueden cambiar el estado de un producto a "Disponible" o "No disponible" seleccionándolo y actualizando su estado, lo que afecta su visibilidad para los usuarios.| @David| Paula|
|RF-13| El sistema registra automáticamente todas las acciones administrativas realizadas, guardando detalles como compras realizadas, el historial de cada usuario, los productos más vendidos, las transacciones fallidas o exitosas, la fecha, la hora y el usuario responsable de cada acción.| @Camilo | Paula|
|RF-14| Se debe implementar un listado en la interfaz donde el administrador pueda ver de manera clara las compras realizadas, el historial de cada usuario, los productos más vendidos, las transacciones fallidas o exitosas, la fecha, la hora y el usuario responsable de cada acción.| @David | Paula|

## Requerimientos No funcionales

| Requerimiento | Descripción | Rol | Usuario funcional |
| - | - | - | - |
|RNF-01| Debe ser accesible desde dispositivos móviles con disponibilidad en  Android  y iOS en su ultima versión o antiguas.| @Camilo | Paula|
|RNF-02| El sistema debe garantizar que las contraseñas sean almacenadas de forma segura mediante técnicas de cifrado. Solo usuarios autenticados pueden acceder a sus datos personales. | @David | Paula|
|RNF-03| El sistema debe responder a cualquier solicitud del usuario en menos de 2 segundos, debe poder atender al menos 100 usuarios concurrentes sin degradación del servicio y el tiempo de carga de cada vista no debe superar los 3 segundos | @Camilo| Paula|
|RNF-04| El sistema debe ser usable por un usuario sin capacitación, teniendo así una interfaz intuitiva y manejable. | @David | Paula
