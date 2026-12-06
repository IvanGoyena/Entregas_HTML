# WMS Intelligence

Sitio web institucional y comercial desarrollado como proyecto académico del curso de Desarrollo Web de Coderhouse. Presenta una propuesta tecnológica orientada a la gestión de depósitos y la optimización de procesos logísticos.

## Sitio publicado

[Visitar WMS Intelligence en GitHub Pages](https://ivangoyena.github.io/Entregas_HTML/)

## Páginas

- **Inicio:** presentación del proyecto, galería de imágenes y soluciones logísticas.
- **Sobre el proyecto:** misión, visión, valores y metodología de trabajo.
- **Proyectos:** gestión de inventario, preparación de pedidos y planificación de despachos, con ventanas modales de funcionalidades.
- **Servicios:** planes Essential, Advanced y Professional, con tabla comparativa.
- **Contacto:** formulario responsive con validación nativa de HTML. Es una demostración académica sin envío real de datos.

## Tecnologías utilizadas

- HTML5 semántico.
- CSS3, CSS Grid y Flexbox.
- Diseño mobile first y media queries.
- Bootstrap 5.3.3 mediante CDN (navbar, carousel, modales, tablas y formularios).
- Pseudoclases y transiciones CSS.
- Git, GitHub y GitHub Pages.

## Estructura del proyecto

```text
Entregas_HTML/
├── index.html
├── pages/
│   ├── sobre-mi.html
│   ├── proyectos.html
│   ├── servicios.html
│   └── contacto.html
├── styles/
│   └── styles.css
├── assets/
│   └── carousel/
└── README.md
```

## Ejecución local

Clonar el repositorio y abrir `index.html` en el navegador, o utilizar Live Server desde Visual Studio Code. Se requiere conexión a internet para cargar Bootstrap desde su CDN y los recursos externos.

```bash
git clone https://github.com/IvanGoyena/Entregas_HTML.git
```

## Control de versiones

El proyecto se desarrolla mediante commits descriptivos y ramas de trabajo integradas a `main`:

- `feature/contenido`: contenido institucional y comparador de servicios.
- `feature/interaccion`: formulario de contacto y navegación comercial.
- `feature/documentacion`: documentación y revisión final.

La publicación del sitio se realiza mediante GitHub Pages desde la rama `main` y la carpeta raíz.

## Autor

Iván Goyena — Proyecto académico de Desarrollo Web, Coderhouse.
