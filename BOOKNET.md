# Logo
<img width="180" height="48" alt="image" src="https://github.com/user-attachments/assets/0cfad237-ae40-4991-b7fe-ae728de71ae8" />


# Modelo verbal definitivo

BookNet consiste en el desarrollo de una plataforma web integral para la venta de libros, que busca ofrecer a los usuarios una experiencia de compra sencilla, segura y completa. La plataforma centraliza todo el proceso de adquisición de libros en línea, desde la exploración del catálogo hasta la confirmación del pago y seguimiento de los pedidos.

## Alcance del Proyecto
El sistema estará compuesto por cinco módulos principales:
Gestión de Usuarios y Administradores: permitirá el registro, inicio de sesión y actualización de perfiles. Los administradores gestionarán el contenido, agregando, actualizando y eliminando libros, además de moderar reseñas.

Catálogo de Libros: mostrará información detallada de cada producto (título, autor, categoría, precio, stock) y permitirá a los administradores mantener actualizada la disponibilidad en tiempo real.

Carrito de Compras y Órdenes: los usuarios podrán añadir libros al carrito, modificar cantidades, revisar detalles y proceder al checkout, generando órdenes con información de cliente, estado y fecha de creación.

Reseñas de Productos: los usuarios podrán publicar y editar reseñas con calificaciones, fomentando la interacción y ayudando a otros clientes en su decisión de compra. Los administradores podrán eliminar reseñas inapropiadas.

Procesamiento de Pagos: incluirá el cálculo del total de la compra, asegurando confiabilidad y transparencia.

## Actores Involucrados
Usuarios: compradores que gestionan su perfil, exploran el catálogo, realizan pedidos y dejan reseñas.

Administradores: responsables de la gestión del catálogo de libros, supervisión de reseñas y control del stock.

Sistema de Pagos: encargado de procesar y calcular costos.

## Beneficio de la Propuesta
BookNet brindará a los lectores una plataforma accesible y confiable para adquirir libros de manera rápida y segura, fomentando la interacción mediante reseñas y recomendaciones. Para los administradores, representará una herramienta robusta de gestión que asegura el control del inventario y la calidad del contenido. En conjunto, el proyecto busca fortalecer el mercado de libros en línea, acercando la lectura a más personas y garantizando una experiencia de compra eficiente y satisfactoria.


# Diagrama de clases
<img width="933" height="647" alt="image" src="https://github.com/user-attachments/assets/cd84f305-6569-4072-8e80-8badc98e8244" />


# Diagrama de arquitectura  
<img width="1150" height="486" alt="image" src="https://github.com/user-attachments/assets/a70968ab-98c4-4d01-9f40-3c73c6942607" />

# Funcionalidades interesantes
1) Contador de resultados + enlace “Limpiar”
Archivo: shop/templates/shop/book_list.html
Empieza en la línea: 25
* Qué hace:
Si hay búsqueda, muestra: X resultados para "..." — Limpiar
Si no hay búsqueda, muestra la cantidad total de libros.
Primera línea del bloque (línea 25):
{% if request.GET.q %}
El bloque completo va (aprox.) de la línea 25 a la 33.
Ej: ls media/book_images
Renombrar una foto -> mv "media/book_images/el-hobbit.jpg" "media/book_images/el-hobbit.jpg.bak"
Restaurar: mv "media/book_images/el-hobbit.jpg" "media/book_images/el-hobbit.jpg.bak"



2) Fallback de imagen (placeholder si falla la portada)
Archivo: shop/templates/shop/book_list.html
Empieza en la línea: 54
* Qué hace:
Si la portada no carga (ruta mala, archivo faltante), muestra un placeholder en lugar del ícono roto.
Usa onerror en el <img>.
Primera línea relevante (línea 54):
<img src="{{ book.image.url }}" alt="{{ book.title }}" class="mb-3"
El bloque de imagen (con el if) va (aprox.) de la línea 52 a la 57.

Extra que añadimos: badge con # de reseñas en el detalle
Archivo: shop/templates/shop/book_detail.html
Empieza en la línea: 72 (sección “Reviews”)
Línea del badge: 75
Líneas clave:
div id="reviews" class="card p-3 shadow-sm mb-4">   {línea 72}
h3
Reviews
<span class="badge bg-secondary">{{ reviews|length }}</span>   {línea 75}
h3


3) Edición de comentarios y registro de fecha y hora de publicación

* Qué hace: Esta funcionalidad está disponible únicamente para usuarios registrados en la página web. Una vez realizado un comentario, aparecerá un botón que permitirá al usuario editarlo. Esto resulta útil en caso de que el usuario haya cometido un error en su comentario inicial o simplemente desee añadir información adicional. Además, se registra la fecha y hora de publicación del comentario, de modo que tanto el autor como otros usuarios puedan identificar en qué momento fue realizado o modificado.

4) Creacion de historial de compras

* Qué hace: Esta funcionalidad añade un botón llamado “My Orders” en la página principal, el cual permite a cada usuario acceder a un historial con todas las compras que haya realizado en la tienda. En esta sección se muestra un listado de pedidos, incluyendo la fecha de la compra, el precio total del pedido y el detalle de los libros adquiridos con su respectivo precio.

De esta manera, los usuarios pueden consultar fácilmente sus transacciones anteriores, verificar los productos adquiridos y llevar un control de sus gastos dentro de la plataforma.