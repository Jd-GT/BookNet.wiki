### 1) Rutas (URLs)
R1.1 Toda ruta en shop/urls.py debe estar asociada a una view (función o clase).
R1.2 Las rutas deben estar nombradas (name="...") y usarse con reverse()/{% url %}.
R1.3 No hardcodear URLs absolutas en templates.
R1.4 bookstore/urls.py incluye include("shop.urls") como punto de entrada de la app.

### 2) Vistas (Views / Controladores)
R2.1 Las vistas que renderizan HTML deben usar templates que extiendan shop/base.html.
R2.2 PRG (Post/Redirect/Get): tras un POST exitoso, usar redirect() para evitar reenvíos.
R2.3 Manejar errores/validaciones con mensajes (Django messages) o form.errors.
R2.4 Seguridad:
     {% csrf_token %} en formularios POST.
     Acciones de carrito y reseñas con @login_required.
R2.5 Evitar lógica pesada en templates; usar vistas/métodos de modelo.
R2.6 Filtros de catálogo con Q(); evitar N+1 (usar select_related/prefetch_related si aplica).

### 3) Modelos (Models)
R3.1 Implementar __str__ significativo.
R3.2 Usar related_name en relaciones (book.reviews).
R3.3 Validaciones y restricciones (validators, choices, unique) cuando corresponda.
R3.4 Migraciones: se suben al repo; no reescribir migraciones publicadas sin coordinación.
R3.5 Campos de imagen/archivo: guardar rutas relativas (book_images/archivo.jpg), no prefijar /media/.

### 4) Templates (HTML)
R4.1 Todos los templates viven en shop/templates/shop/ y son HTML.
R4.2 Deben extender shop/base.html y definir block title y block content.
R4.3 Estilos: usar Bootstrap (CDN en base.html); estilos inline mínimos.
R4.4 Evitar duplicación de HTML; crear parciales cuando haya bloques repetidos.

### 5) Formularios
R5.1 Formularios complejos en forms.py. En cualquier POST, incluir {% csrf_token %}.
R5.2 Validación del lado del servidor obligatoria; mostrar form.errors.
R5.3 Tras éxito: PRG + mensaje al usuario.

### 6) Archivos estáticos y media
R6.1 STATIC_URL, MEDIA_URL, MEDIA_ROOT configurados.
R6.2 En desarrollo, servir media en bookstore/urls.py:

if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)

R6.3 Portadas en media/book_images/. El campo image guarda solo book_images/<archivo>.

### 7) Seguridad
R7.1 Autenticación obligatoria en acciones sensibles (carrito, reseñas).
R7.2 No exponer datos de otros usuarios; verificar ownership/permisos si aplica.
R7.3 No confiar en validación del front; validar siempre en servidor.

### 8) Calidad de código
R8.1 Formatear y lint antes de cada commit:

isort .
black .
flake8
djlint shop/templates --reformat --lint

R8.2 Evitar print() permanentes; usar logging si es necesario.
R8.3 Eliminar código muerto/comentarios obsoletos.

### 9) Git / Ramas / PRs
R9.1 Ramas feature: feature/<descripcion-corta>.
R9.2 Commits pequeños, claros y en imperativo.
R9.3 Antes de push: git pull --rebase origin main para evitar merges innecesarios.
R9.4 Si un push no sigue estas reglas, referir a esta Wiki y requerir cambios en el PR.


### Checklist rápido antes de subir
- Templates extienden shop/base.html.
- Formularios POST con {% csrf_token %}.
- Rutas nombradas y usadas con {% url %} / reverse().
- Código formateado con Black/isort; sin errores críticos en Flake8/djLint.
- Migraciones incluidas si hay cambios de modelos.
- Mensajes de commit claros y en imperativo.