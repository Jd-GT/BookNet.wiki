# Logo
<img width="584" height="120" alt="imagen_2025-09-08_201233599-removebg-preview (1)" src="https://github.com/user-attachments/assets/2f712997-a362-4cca-8073-53d087c486df" />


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
<img width="1565" height="641" alt="image" src="https://github.com/user-attachments/assets/4e2f1339-781f-4837-ad58-19f2aaada628" />



# Diagrama de arquitectura  
<img width="1077" height="611" alt="image" src="https://github.com/user-attachments/assets/5d5b5827-bebf-4a88-9d3e-a1274ab6851c" />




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

## Secciones más importantes de la aplicación
1. Catálogo de libros (exploración, detalle y reseñas)
Qué hace: lista el catálogo, permite buscar por título/autor, ver detalle de un libro y sus reseñas. Está en shop/urls.py
<img width="856" height="44" alt="image" src="https://github.com/user-attachments/assets/febd7ff4-44fe-4c07-935a-13ed1f260486" />

2. Autenticación y registro de usuarios
Qué hace: login/logout con el sistema de Django y registro de usuarios. Está en bookstore/urls.py
<img width="874" height="215" alt="image" src="https://github.com/user-attachments/assets/bae717d6-383f-47fa-97c1-a1e93e915bb9" />

3. Carrito, checkout y órdenes
Qué hace: agregar al carrito, actualizar/eliminar ítems, realizar checkout y ver histórico de pedidos. Está en shop/urls.py
<img width="1066" height="152" alt="image" src="https://github.com/user-attachments/assets/ab445592-5e7a-427d-a58a-564e636787bc" />


##OTROS
Pruebas unitarias:
python manage.py test

Información formato JSON: 
http://127.0.0.1:8000/api/books-in-stock/

servicio JSON,
consumir un servicio JSON externo,
Servicio JSON en /api/books-in-stock/,
Vista para consumir servicio externo en /productos-aliados/,
Plantilla mostrando los datos:
http://127.0.0.1:8000/productos-aliados/



Descargar pdf:
http://127.0.0.1:8000/reportes/libros-stock/pdf/

Descargar csv:
http://127.0.0.1:8000/reportes/libros-stock/excel/

Hay una interfaz (ReportGenerator).
Hay dos implementaciones concretas (PdfReportGenerator, ExcelReportGenerator).
