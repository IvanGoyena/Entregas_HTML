# WMS Intelligence

## Descripción del proyecto

Sitio web institucional y comercial desarrollado como proyecto
académico del curso de Desarrollo Web de Coderhouse.

Presenta una propuesta tecnológica orientada a la gestión de
depósitos, la planificación operativa y la optimización de
procesos logísticos mediante un sistema WMS.

## Sitio publicado

[Visitar WMS Intelligence en GitHub Pages](https://ivangoyena.github.io/Entregas_HTML/)

## Páginas del sitio

- **Inicio:** presentación del proyecto, galería de imágenes
  y soluciones logísticas.
- **Sobre el proyecto:** misión, visión, valores y metodología
  de trabajo.
- **Proyectos:** gestión de inventario, preparación de pedidos
  y planificación de despachos, con ventanas modales de
  funcionalidades.
- **Servicios:** planes Essential, Advanced y Professional,
  con tabla comparativa.
- **Contacto:** formulario responsive con validación nativa
  de HTML. Es una demostración académica sin envío real de datos.

## Tecnologías utilizadas

- HTML5 semántico.
- CSS3.
- Sass (SCSS).
- CSS Grid.
- Flexbox.
- Bootstrap 5.3.3 mediante CDN.
- AOS (Animate On Scroll) 2.3.1 mediante CDN.
- Diseño responsive y metodología Mobile First.
- Node.js y NPM.
- Git, GitHub y GitHub Pages.

## Refactorización CSS a SCSS

En esta etapa del proyecto se realizó la migración de la hoja
de estilos original a una arquitectura modular basada en Sass.

El objetivo fue mejorar la organización, reutilización y
mantenimiento del código, conservando la estructura HTML y
el diseño visual del sitio.

### Conceptos implementados

- **Variables:** centralización de colores, tipografías,
  espaciados, bordes, sombras y transiciones.
- **Partials:** separación de estilos según su responsabilidad.
- **Mixins:** reutilización de propiedades de Flexbox, bordes,
  estados de foco y media queries.
- **@include:** incorporación de mixins en diferentes componentes.
- **@use:** vinculación de módulos SCSS.
- **Nesting:** anidamiento de selectores.
- **Operador &:** referencia al selector padre para gestionar
  estados interactivos.
- **Interpolación:** integración de variables Sass con
  propiedades personalizadas de Bootstrap.
- **Source Map:** vinculación del CSS compilado con los
  archivos SCSS originales.

El archivo main.scss funciona como único punto de entrada
para la compilación.

## SCSS avanzado

La arquitectura modular se complementa con herramientas avanzadas de Sass:

- **Mixins con parámetros:** reutilización de reglas configurables,
  como la elevación de tarjetas y los estados de foco.
- **Selectores placeholder y @extend:** las tarjetas de soluciones,
  valores y metodología comparten la estructura definida en
  `%tarjeta-base`, evitando duplicaciones.
- **Operadores:** cálculo de espaciados a partir de una unidad base.
- **Media queries reutilizables:** mixins para los puntos de quiebre
  de tablet y escritorio.

Los estilos nuevos se integran en los partials existentes,
conservando `main.scss` como único punto de entrada.

## Animaciones e interactividad

Las animaciones acompañan las interacciones sin modificar la estructura
ni la identidad visual del sitio.

### Animaciones nativas

- **Navegación:** aparición de una línea de acento mediante
  `@keyframes linea-navegacion`.
- **Botones:** efecto de reflejo mediante `@keyframes reflejo-boton`.
- **Tarjetas y controles:** transiciones y transformaciones
  asociadas a estados interactivos como `:hover`, `:focus`
  y `:active`.

### Animaciones con AOS

La librería se incorpora mediante CDN solamente en las páginas
donde se utiliza, con efectos sobre las imágenes de las tarjetas:

| Página | Efecto |
| ------ | ------ |
| Inicio | `fade-up` |
| Proyectos | `zoom-in` |
| Servicios | `flip-left` |

Las animaciones se ejecutan al ingresar en el área visible y
utilizan demoras escalonadas para acompañar la presentación
del contenido. La configuración `once: true` evita que se
repitan al volver a recorrer la página.

Las páginas Sobre el proyecto y Contacto conservan sus estados
interactivos sin incorporar AOS.

### Accesibilidad

Las animaciones nativas de navegación y reflejo, así como AOS,
contemplan la preferencia del usuario por reducir el movimiento
(`prefers-reduced-motion`). Se mantienen los indicadores de foco
para la navegación mediante teclado.

## Arquitectura del proyecto

```text
Entregas_HTML/
├── index.html
├── pages/
│   ├── sobre-mi.html
│   ├── proyectos.html
│   ├── servicios.html
│   └── contacto.html
│
├── scss/
│   ├── utilities/
│   │   ├── _variables.scss
│   │   └── _mixins.scss
│   │
│   ├── base/
│   │   ├── _reseteo.scss
│   │   ├── _tipografia.scss
│   │   └── _base.scss
│   │
│   ├── layout/
│   │   ├── _header.scss
│   │   ├── _nav.scss
│   │   ├── _main.scss
│   │   ├── _grid.scss
│   │   ├── _footer.scss
│   │   └── _responsive.scss
│   │
│   ├── components/
│   │   ├── _botones.scss
│   │   ├── _tarjetas.scss
│   │   ├── _galeria.scss
│   │   ├── _modales.scss
│   │   ├── _formularios.scss
│   │   └── _tablas.scss
│   │
│   └── main.scss
│
├── styles/
│   ├── styles.css
│   └── styles.css.map
│
├── assets/
├── package.json
└── README.md
```

## Organización de los partials

| Carpeta    | Responsabilidad                                            |
| ---------- | ---------------------------------------------------------- |
| utilities  | Variables y mixins reutilizables.                          |
| base       | Reset, tipografía y estilos globales.                      |
| layout     | Estructura, navegación, grillas y responsive.              |
| components | Botones, tarjetas, galería, modales, formularios y tablas. |

La arquitectura está compuesta por 17 partials y un archivo
maestro main.scss.

## Diseño responsive

El proyecto utiliza una metodología Mobile First, adaptando
la distribución del contenido a diferentes resoluciones.

- Mobile: resolución base.
- Tablet: desde 768 px.
- Desktop: desde 1024 px.

Se utilizan CSS Grid, Flexbox y los componentes responsivos
de Bootstrap para organizar el contenido.

Se verificaron las cinco páginas en Chromium entre 375 y 1400 px,
incluidos los puntos de quiebre de 768 y 1024 px. Las comprobaciones
de ancho no detectaron desbordamientos horizontales de la página.

La tabla comparativa de servicios permite desplazamiento horizontal
dentro de su propio contenedor cuando el ancho disponible es insuficiente.
También se comprobó el funcionamiento del menú hamburguesa, el carrusel,
los modales de proyectos, las animaciones AOS y la validación de campos
obligatorios del formulario de contacto.

## Instalación y ejecución local

### 1. Clonar el repositorio

```bash
git clone https://github.com/IvanGoyena/Entregas_HTML.git
cd Entregas_HTML
```

### 2. Instalar Sass

Se requiere tener Node.js y NPM instalados.

```bash
npm install -g sass
```

### 3. Compilar SCSS

```bash
npm run build
```

### 4. Activar la compilación automática

```bash
npm run watch
```

Este comando permite actualizar automáticamente el CSS
cada vez que se modifica un archivo SCSS.

### 5. Visualizar el sitio

Abrir index.html en el navegador o utilizar la extensión
Live Server de Visual Studio Code.

Se requiere conexión a internet para cargar Bootstrap, AOS,
Google Fonts y los demás recursos externos.

## Zero CSS Manual

Todos los estilos propios del proyecto se desarrollan
mediante archivos SCSS.

El archivo styles.css se genera automáticamente mediante
el compilador Sass y no debe editarse manualmente.

Bootstrap se conserva como dependencia externa mediante CDN.

## Control de versiones

La refactorización se desarrolló de manera progresiva
mediante commits descriptivos:

1. Implementación de la arquitectura SCSS y partials.
2. Migración de variables, mixins, estilos base y layout.
3. Migración de componentes y personalizaciones de Bootstrap.
4. Validación final, limpieza y actualización de documentación.

Posteriormente se incorporaron las correcciones de tipografía y scripts,
las herramientas avanzadas de Sass, las animaciones nativas y la librería
AOS mediante commits descriptivos en una rama de trabajo dedicada.

El repositorio utiliza Git para el control de versiones
y GitHub Pages para la publicación del sitio.

## Objetivo académico

Aplicar los conocimientos adquiridos durante el curso
de Desarrollo Web de Coderhouse, implementando una
arquitectura de estilos modular, organizada, reutilizable
y escalable mediante Sass, con componentes interactivos,
animaciones y un diseño adaptable a diferentes dispositivos.

## Autor

**Iván Goyena**

Proyecto académico de Desarrollo Web — Coderhouse.

2026.
