# 99 PILCHAS

Proyecto final de desarrollo web estático realizado con HTML, SASS y Bootstrap.

## Descripción

99 PILCHAS es una web de indumentaria urbana. El sitio cuenta con una página principal, páginas de productos y detalle, una sección Sobre nosotros, formularios de contacto y arrepentimiento, y una página personalizada de error 404.

## Tecnologías utilizadas

- HTML5
- CSS3
- SASS
- Bootstrap
- Bootstrap Icons
- Git y GitHub Pages

## Estructura del proyecto

- `index.html`
- `pages/productos.html`
- `pages/contacto.html`
- `pages/jeansouthpole.html`
- `pages/arrepentimiento.html`
- `pages/sobrenosotros.html`
- `404.html`
- `sass/`
- `css/`
- `img/`

## Criterios aplicados

- Estructura semántica en HTML.
- Estilos generados con SASS.
- Uso de variables, nesting, partials, mixins y extend.
- Navegación disponible hacia las cinco páginas del sitio.
- Atributos `alt` en imágenes para mejorar accesibilidad.
- Etiquetas `meta` para SEO básico.
- Diseño responsive mediante media queries.

## Por qué de las decisiones técnicas

Se utilizó HTML semántico para organizar el contenido de forma clara, accesible y fácil de mantener. Etiquetas como `header`, `nav`, `main`, `section`, `article` y `footer` ayudan a describir la función de cada parte del sitio.

SASS fue elegido para mantener los estilos divididos en partials y reutilizar variables, mixins y extends. Esta estructura permite evitar repeticiones y facilita futuras modificaciones del diseño.

Bootstrap y Bootstrap Icons se incorporaron para aprovechar recursos responsivos e iconografía, pero los componentes fueron adaptados a la identidad visual de 99 PILCHAS mediante estilos propios.

La separación entre `pages`, `img`, `sass` y `css` permite mantener el proyecto ordenado. El archivo `style.scss` centraliza los módulos de SASS y genera `main.css`, que es el archivo utilizado por todas las páginas.

Git y GitHub se utilizaron para registrar los cambios del proyecto, conservar un historial de versiones y publicar el sitio mediante GitHub Pages.
