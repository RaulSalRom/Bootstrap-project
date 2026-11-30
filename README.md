# Bootstrap-project

Este repositorio es nuestro trabajo de Bootstrap para la asignatura Diseño de Interfaces Web.

## Sobre el proyecto

Es una web estática de venta de libros de The Witcher hecha con HTML, CSS y Bootstrap 5. El catálogo está en `index.html` y `carrusel.html`, el carrito y los datos de envío en `checkout.html`, y las facturas en `dashboard.html`. Las plantillas oficiales de Bootstrap se guardan como referencia, sin modificar.

## Plantillas usadas

Cada página combina tres plantillas de `ejemplos/`, rotuladas en el código con comentarios en español:

- `index.html`: Product, Carousel y Dashboard.
- `carrusel.html`: Carousel, Album y Pricing.
- `checkout.html`: Checkout, List group y Breadcrumbs.
- `dashboard.html`: Dashboard, Badges y Modals.

Los estilos específicos de Breadcrumbs y Pricing están integrados en `css/estilos.css`.

## Estructura del repositorio

- `index.html`, `carrusel.html`, `checkout.html`, `dashboard.html`: páginas de la tienda de libros.
- `css/`: hojas de estilo propias (`estilos.css`, `product.css`, `carousel.css`, `checkout.css`, `dashboard.css` y sus variantes RTL).
- `js/`: scripts propios (`color-modes.js`, `checkout.js`, `dashboard.js`).
- `img/`: imágenes de la tienda.
- `ejemplos/`: plantillas oficiales descargadas, se mantienen sin modificar como referencia.
- `css/vendor/`: archivos de Bootstrap (`bootstrap.min.css`, `bootstrap.rtl.min.css` y sus `.map`) que usan las páginas.
