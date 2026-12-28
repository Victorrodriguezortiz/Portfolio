# Portfolio Personal — Actividad 5

## Autor: Víctor Rodríguez Ortiz

URL pública de GitHub Pages: https://victorrodriguezortiz.github.io/Portfolio/

Estructura y contenido del sitio

Las páginas que componen el sitio son:

index.html (Portada): https://victorrodriguezortiz.github.io/Portfolio/index.html

proyectos.html (Proyectos): https://victorrodriguezortiz.github.io/Portfolio/proyectos.html

sobre-mi.html (Sobre mí): https://victorrodriguezortiz.github.io/Portfolio/sobre-mi.html

contacto.html (Contacto): https://victorrodriguezortiz.github.io/Portfolio/contacto.html

Fuentes multimedia e imágenes

Vídeo incrustado: Vídeo de YouTube de perfil motivacional e histórico (Rafa Nadal / cultura de esfuerzo y superación).
URL: [https://www.youtube.com/embed/r1_zX-7reTM?si=Y-AsojlOk6c_e0Fe&mute=1](https://www.youtube.com/watch?v=r1_zX-7reTM)

Logotipo e iconos: Logotipo SVG personal ubicado en img/logo.svg e iconos SVG en línea con aria-hidden="true" y fill="currentColor" integrados en el pie de página.

Recursos gráficos: Todas las imágenes de la carpeta img/ han sido redimensionadas a sus dimensiones reales de visualización y convertidas a formato WebP y PNG, manteniendo un peso inferior a 300 KB por archivo.

## Estilos

### Paleta de colores y contraste WCAG AA

**Modo claro (`:root`)**
- `--color-fondo`: `#fafaf9`
- `--color-superficie`: `#ffffff`
- `--color-texto`: `#18181b` (contraste 16.96:1 sobre fondo, 17.72:1 sobre superficie)
- `--color-texto-suave`: `#52525b` (contraste 7.40:1 sobre fondo)
- `--color-primario`: `#1e3a5f` (contraste 11.01:1 sobre fondo, 11.50:1 sobre superficie)
- `--color-primario-hover`: `#152943` (contraste 14.5:1 sobre superficie)
- `--color-texto-boton`: `#ffffff` (contraste 11.50:1 sobre `--color-primario`)
- `--color-acento`: `#b45309` (contraste 5.02:1 con `--color-texto-insignia`: `#ffffff`)
- `--color-error`: `#b91c1c` (contraste 6.47:1 sobre superficie)

**Modo oscuro (`@media (prefers-color-scheme: dark)`)**
- `--color-fondo`: `#111113`
- `--color-superficie`: `#18181b`
- `--color-texto`: `#f4f4f5` (contraste 17.16:1 sobre fondo, 16.12:1 sobre superficie)
- `--color-texto-suave`: `#a1a1aa` (contraste 7.36:1 sobre fondo)
- `--color-primario`: `#93c5fd` (contraste 10.46:1 sobre fondo, 9.82:1 sobre superficie)
- `--color-primario-hover`: `#bae6fd` (contraste 13.5:1 sobre fondo)
- `--color-texto-boton`: `#111113` (contraste 10.46:1 sobre `--color-primario`)
- `--color-acento`: `#fbbf24` (contraste 11.30:1 con `--color-texto-insignia`: `#111113`)
- `--color-error`: `#f87171` (contraste 6.40:1 sobre superficie)

### Tipografía
- Fuente principal: `"Nunito"` (Google Fonts, pesos 400 y 700), con pila de respaldo `system-ui, -apple-system, sans-serif`.
- Interlineado base: `1.6` (sin unidad).

### Breakpoints (Mobile First)
- Base: móvil en una columna (`< 48rem`).
- `@media (min-width: 48rem)` (768 px): navegación horizontal, proyectos destacados a ancho completo y maquetación con `grid-template-areas` en `sobre-mi.html`.
- `@media (min-width: 64rem)` (1024 px): ampliación de espaciado principal y rejilla de hasta 3 columnas en `proyectos.html`.
