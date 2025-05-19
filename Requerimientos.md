
## Requerimientos funcionales


|Código | Requerimiento | Descripción | Rol | Usuario funcional | 
|-| - | - | - | - |
|RF-01 | Registro de usuario | El sistema permite que cualquier persona interesada en usar la app se registre completando un formulario con su nombre completo, dirección, teléfono, correo electrónico y contraseña. El sistema valida que el correo sea único y que la contraseña cumpla con los estándares de seguridad antes de crear la cuenta. | @Camilo | Paula |
|RF-02 | Autenticación | Los usuarios registrados pueden iniciar sesión con su correo electrónico y contraseña. El sistema verifica las credenciales y mantiene la sesión activa si son correctas. | @Camilo | Paula |
|RF-03 | Actualización de perfil | Los usuarios autenticados pueden actualizar su nombre, correo, teléfono, dirección, y contraseña. Si desea cambiar correo o contraseña, el sistema solicita reautenticación antes de guardar. | @David | Paula |
|RF-04 | Cierre de sesión | El sistema debe permitir a los usuarios cerrar sesión para proteger su privacidad y seguridad en distintos dispositivos. | @Camilo | Paula | 
|RF-05 | Eliminación de cuenta | El propio usuario o un administrador pueden cambiar el estado de la cuenta a "inactivo". Esto impide futuros accesos y protege los datos del usuario. | @David | Paula |
|RF-06 | Búsqueda de productos | El sistema permite a los usuarios buscar productos utilizando filtros o palabras clave. | @Camilo | Paula | 
|RF-07 | Ver productos disponibles | Los usuarios pueden acceder a un listado organizado de productos disponibles, mostrando nombre, precio, y disponibilidad. | @David | Paula | 
|RF-08 | Agregar producto al carrito | Los usuarios autenticados pueden agregar productos al carrito, especificando cantidad (máximo 5). El sistema valida disponibilidad de stock. | @Camilo | Paula | 
|RF-09 | Ver productos del carrito | El sistema permite a los usuarios ver todos los productos agregados al carrito en cualquier momento. | @David | Paula | 
RF-10 | Modificar cantidad en el carrito | Los usuarios pueden ajustar la cantidad de productos agregados al carrito, respetando el máximo de 5 unidades por producto y stock disponible. | @David | Paula | 
|RF-11 | Eliminar productos del carrito | Los usuarios pueden eliminar productos del carrito, actualizando la lista y el total. | @Camilo | Paula | 
|RF-12 | Historial de usuario | El sistema guarda el historial de compras y transferencias con detalles como fecha, productos, montos, estado y métodos de pago. | @David | Paula | 
|RF-13 | Realizar compras | Los usuarios autenticados pueden completar la compra de los productos del carrito, seleccionando método de pago y confirmando la transacción. | @David | Paula | 
|RF-14 | Generar factura | Tras realizar la compra, el sistema genera una factura en formato PDF con datos del usuario, productos, precio total e impuestos, enviada al correo electrónico y disponible en el historial. | @Camilo | Paula | 
|RF-15 | Agregar productos | Los administradores pueden añadir nuevos productos al catálogo con nombre, descripción, precio, stock y estado. El sistema valida la información. | @Camilo | Paula | 
|RF-16 | Cambiar estado de productos | Los administradores pueden actualizar el estado de un producto como “Disponible” o “No disponible”, afectando su visibilidad para los usuarios. | @David | Paula | 
|RF-17 | Registro de actividad administrativa | El sistema registra todas las acciones administrativas: compras, historial de usuarios, productos más vendidos, transacciones, fecha y usuario responsable. | @Camilo | Paula | 
|RF-18 | Restaurar cuenta | El sistema debe permitir a los usuarios que hayan desactivado su cuenta solicitar la restauración. Si se valida su identidad correctamente, el sistema reactiva la cuenta con sus datos anteriores. | @Camilo | Paula | 
|RF-19| Ver perfil | El sistema permite a los usuarios autenticados ver una vista previa de sus datos personales registrados. | @David | Paula | 

## Requerimientos No funcionales
Código | Requerimiento | Descripción | Rol | Usuario funcional
|- | - | - | -| -|
|RNF-01 | Compatibilidad móvil | Debe ser accesible desde dispositivos Android e iOS, en versiones recientes y anteriores. | @Camilo | Paula|
|RNF-02 | Seguridad de contraseñas | Las contraseñas se almacenan cifradas y solo los usuarios autenticados pueden acceder a sus datos personales. | @David | Paula|
|RNF-03 | Rendimiento | El sistema debe responder a cualquier solicitud en menos de 2 segundos, soportar al menos 100 usuarios concurrentes, y cada vista debe cargar en menos de 3 segundos. | @Camilo | Paula|
|RNF-04 | Usabilidad | El sistema debe tener una interfaz amigable e intuitiva, permitiendo que cualquier usuario pueda navegar sin necesidad de capacitación previa. | @David | Paula|
