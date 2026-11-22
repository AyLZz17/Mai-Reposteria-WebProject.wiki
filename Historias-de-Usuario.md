# Historias de Usuario

Estas historias describen los flujos disponibles en la versión implementada de la tienda.

## HU-01 – Explorar el catálogo
Como cliente, quiero consultar y buscar productos por categoría y texto, para encontrar lo que deseo comprar.

### Criterios de aceptación
- Se muestran productos activos con nombre, imagen y precio.
- Se puede filtrar el catálogo por categoría y buscar por texto.
- El cliente puede abrir la tienda desde la portada.

## HU-02 – Consultar la portada
Como cliente, quiero ver los productos destacados y la información principal del negocio, para descubrir la oferta de la tienda.

### Criterios de aceptación
- La portada obtiene sus productos y contenido desde la configuración del catálogo.
- Administración puede actualizar el contenido y los productos que aparecen en la portada.

## HU-03 – Crear una cuenta e iniciar sesión
Como cliente, quiero registrarme e iniciar sesión, para usar un carrito asociado a mi cuenta y consultar mis pedidos.

### Criterios de aceptación
- El frontend permite registro e inicio de sesión con correo y contraseña.
- La API emite tokens de acceso y protege las operaciones de cuenta.
- Users Service también expone login con ID token de Google, pero el frontend actual no presenta ese flujo.

## HU-04 – Administrar el carrito
Como cliente autenticado, quiero agregar, cambiar y quitar productos, para preparar mi pedido.

### Criterios de aceptación
- Puedo agregar productos y modificar o eliminar sus cantidades.
- El carrito y sus totales persisten en el backend y pertenecen a la cuenta autenticada.

## HU-05 – Indicar datos de entrega
Como cliente, quiero indicar mis datos de contacto, modalidad de entrega e instrucciones, para que la tienda pueda gestionar mi pedido.

### Criterios de aceptación
- El checkout solicita nombre, teléfono y modalidad de entrega o recogida.
- Para domicilio solicita dirección; permite agregar barrio e instrucciones.
- El cliente debe aceptar el uso de sus datos para gestionar el pedido.

## HU-06 – Consultar el costo y total del pedido
Como cliente, quiero conocer el domicilio y el total antes de registrar el pedido, para confirmar los datos de compra.

### Criterios de aceptación
- El domicilio se calcula con la tarifa configurada y es cero para recogida.
- El backend valida disponibilidad, cantidad y precio actuales del catálogo al registrar el pedido.

## HU-07 – Registrar el pedido y solicitar confirmación
Como cliente, quiero registrar mi pedido y enviarlo a la tienda por WhatsApp, para coordinar su confirmación.

### Criterios de aceptación
- El pedido se guarda con un ticket `MAI-...` y estado `PENDING_CONFIRMATION`.
- La aplicación prepara un mensaje de WhatsApp con el ticket y la información del pedido.
- El cliente revisa y envía el mensaje desde WhatsApp; la aplicación no lo envía automáticamente ni procesa pagos.

## HU-08 – Consultar mis pedidos
Como cliente autenticado, quiero consultar mis pedidos recientes y su estado, para hacer seguimiento.

### Criterios de aceptación
- `/pedido` muestra hasta 50 pedidos de la cuenta autenticada.
- Se puede consultar un ticket directamente sin mostrar el nombre, teléfono ni dirección del cliente.
- La información de seguimiento se actualiza periódicamente.

## HU-09 – Escribir una reseña de producto
Como cliente autenticado, quiero calificar y comentar un producto, para compartir mi opinión.

### Criterios de aceptación
- La reseña tiene calificación de 1 a 5 estrellas, título y comentario.
- Cada cuenta puede tener una reseña por producto; al editarla vuelve a moderación.
- Solo reseñas aprobadas se muestran públicamente y afectan el promedio.

## HU-10 – Moderar reseñas
Como administradora, quiero aprobar o rechazar reseñas de productos, para controlar lo que se publica en la tienda.

### Criterios de aceptación
- El panel permite revisar reseñas por estado y aprobarlas o rechazarlas.
- Las decisiones de moderación quedan registradas en auditoría.

## HU-11 – Administrar productos y categorías
Como administradora, quiero crear, editar, desactivar y eliminar productos y categorías, para mantener el catálogo actualizado.

### Criterios de aceptación
- El panel permite gestionar productos y categorías.
- Se puede desactivar un producto o eliminarlo permanentemente con confirmación.
- Los cambios se reflejan en el catálogo público.

## HU-12 – Administrar la portada
Como administradora, quiero editar el contenido visual y los productos de la portada, para mantener actualizada la presentación de la tienda.

### Criterios de aceptación
- El panel permite editar textos, imágenes y enlaces de la portada.
- Los cambios persisten en el catálogo y se muestran en la página principal.

## HU-13 – Administrar pedidos
Como administradora, quiero consultar y actualizar pedidos, para coordinar su preparación y entrega.

### Criterios de aceptación
- Puedo buscar un pedido por su ticket y revisar sus datos de gestión.
- Puedo confirmar un pedido pendiente y actualizar su estado y fecha estimada.
- Los cambios administrativos se registran en auditoría.

## HU-14 – Administrar roles y consultar auditoría
Como SUPER_ADMIN, quiero gestionar los roles de administración y consultar las acciones administrativas, para controlar los accesos privilegiados.

### Criterios de aceptación
- SUPER_ADMIN puede asignar o quitar el rol ADMIN a una cuenta por correo.
- Solo SUPER_ADMIN puede consultar el registro de auditoría administrativa.
