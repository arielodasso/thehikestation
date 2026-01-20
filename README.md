# The Hike Station – Prueba Técnica

Este proyecto corresponde a una prueba técnica realizada a partir del diseño provisto en Figma.

El objetivo fue maquetar el sitio respetando la estética, jerarquías visuales y comportamiento responsive, priorizando una estructura clara, escalable y fácil de mantener.

## Diseño de referencia

Figma provisto:
https://www.figma.com/design/V04nGlb4uUnATGaiJkphq3/Prueba

## Stack utilizado

- HTML5 semántico
- CSS3 (Custom Properties / variables)
- Bootstrap 5 (grid y helpers, no componentes visuales)
- JavaScript (estructura preparada para interacciones)
- GSAP (incluido para futuras animaciones)
- Font Awesome 6 (iconografía)
- Fuentes locales (Aeonik) + tipografía editorial (Ogg / Playfair)

Bootstrap fue utilizado únicamente para el sistema de grillas y utilidades de layout.
Los estilos visuales principales están controlados desde CSS propio.

## Estructura del proyecto

/  
├── assets  
│   ├── img        # Imágenes del sitio  
│   ├── fonts      # Tipografías locales  
│  
├── css  
│   └── styles.css # Estilos globales  
│  
├── js  
│   ├── main.js        # Lógica general  
│   └── animation.js  # Animaciones (GSAP)  
│  
├── index.html  
└── README.md

## Decisiones técnicas

- Se utilizaron CSS Variables para centralizar colores, tipografías y tokens visuales.
- El header incluye una capa de overlay para asegurar legibilidad del contenido sobre imágenes.
- La navegación está preparada para evolucionar a menú mobile (hamburguesa).
- Se cargaron tipografías locales para mejorar performance y control visual.
- El proyecto no depende de frameworks JS para facilitar mantenimiento.

## Responsive

- Layout adaptable desde mobile a desktop.
- Uso de grillas Bootstrap para control de columnas.
- Imágenes responsivas.

## Accesibilidad (básica)

- Uso de etiquetas semánticas (`header`, `nav`, `ul`, `li`)
- Contrastes adecuados para texto sobre imagen
- Navegación clara y jerarquizada

## Posibles mejoras

- Implementar menú mobile animado con GSAP.
- Agregar microinteracciones en hover.
- Optimización adicional de imágenes.
- Integración con CMS o backend.

## Cómo ejecutar el proyecto

Abrir el archivo `index.html` en cualquier navegador moderno.
No requiere instalación ni dependencias adicionales.
