# Aurea Legal

Sitio corporativo responsive para una firma ficticia de abogados en Bogotá, creado con HTML5, CSS3 y JavaScript ES6 sin frameworks.

## Ejecución

Abra la carpeta en Visual Studio Code e inicie `index.html` con la extensión Live Server. No requiere instalación de paquetes; las tipografías, iconos y GSAP se cargan desde CDN.

## Arquitectura

- `index.html`: estructura semántica, SEO y contenido.
- `css/style.css`: sistema visual, componentes y tema oscuro.
- `css/responsive.css`: puntos de quiebre para tablet y móvil.
- `js/app.js`: menú, FAQ, carrusel, formulario, tema, contadores y GSAP.
- `assets/logos`: identidad visual SVG.

## Buenas prácticas

Se usan etiquetas semánticas, controles accesibles, contraste alto, foco visible, navegación por teclado, imágenes con texto alternativo y diseño mobile-first. Para producción se recomienda alojar localmente las imágenes/CDN, conectar el formulario a un servicio seguro y añadir una política de privacidad completa.
