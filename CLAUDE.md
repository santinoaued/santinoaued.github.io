Contexto de alto nivel y estado: ver nota en C:\Cerebro\Cerebro\Wiki\Desarrollo Web\Portfolio personal.md

# Portfolio de Santino Aued - Reglas del proyecto

Este archivo lo lee Claude Code en cada sesión. Contiene las reglas fijas del proyecto. El contenido y las especificaciones originales del sitio están en BRIEF.md.

## Stack
- HTML, CSS y JavaScript puros. Sin frameworks, sin build step, sin dependencias de npm.
- Sitio estático publicado con GitHub Pages desde la rama main del repo santinoaued/santinoaued.github.io (https://santinoaued.github.io/). Cada push a main se publica en 1 o 2 minutos.
- Fuentes desde Google Fonts (Fraunces, Source Sans 3, JetBrains Mono). Nada más externo.

## Estructura de archivos
- index.html (incluye SEO: canonical, Open Graph, datos estructurados WebSite y ProfilePage)
- css/styles.css
- js/content.js (todos los textos en ES y EN, links, logos, proyectos destacados y la pestaña raudo; separados de la lógica)
- js/main.js (idioma y pestañas, URL/localStorage, render, carrusel de perfiles, header, tipeo del hero, reveal al hacer scroll)
- js/scene.js (escena del hero en canvas: bosque con niebla, lluvia, parallax con el mouse)
- assets/img/ (foto, logos, íconos, favicons, og-image; assets/img/raudo/ con el logo de Raudo Estudio)

## Estructura de la página
- Dos vistas dentro de main, marcadas con data-view: "about" (el portfolio) y "raudo" (la agencia). Las pestañas del header cambian state.view; va solo en la URL (?view=raudo) y no se guarda en localStorage, así quien vuelve arranca en el portfolio.
- El modo web se sacó: MODES tiene solo "game" y quedó la lógica de modos con un comentario shortcut por si vuelve.
- La vista raudo usa la paleta del brief de Raudo (tokens --color-raudo-* en :root). Reglas de esa marca: nombre siempre en minúscula, el mostaza solo como acento (nunca de fondo), logo 11A negativo sobre verde. El brief está en C:\Raudo-Estudio\Documentacion.
- favicon.ico, robots.txt, sitemap.xml y google299cdf76353a0734.html (verificación de Search Console, no borrar) en la raíz

## Reglas de código
- Nombres de variables, funciones, clases y comentarios en inglés.
- Código simple y legible antes que ingenioso. Nada de abstracciones innecesarias.
- Todos los textos visibles salen de js/content.js. Nunca texto hardcodeado en el HTML que dependa de idioma o modo.
- Colores, tipografías y espaciados definidos como variables CSS en :root. Nunca valores sueltos repetidos.
- Mobile first. Tiene que verse bien desde 360px de ancho, sin scroll horizontal.
- HTML semántico (header, main, section, footer) y accesible: contraste suficiente, alt en imágenes, switches operables con teclado y con aria-pressed o aria-checked.
- Commits con conventional commits (feat:, fix:, style:, docs:, refactor:, perf:).
- Al cambiar CSS o JS, subir el ?v= de los links en index.html para que los navegadores no mezclen archivos viejos de caché con HTML nuevo.

## Reglas de diseño
- Estética outdoor: verde bosque, marrones, tonos tierra. Debe sentirse natural y cálido, no corporativo ni "plantilla de IA".
- Sin emojis. Sin íconos decorativos de relleno. Íconos solo donde aportan (links a plataformas).
- Pocas negritas. Jerarquía con tamaño y tipografía, no con negrita en todos lados.
- Respetar prefers-reduced-motion en todas las animaciones (intro, tipeo, escena, reveal).

## Aprendizajes técnicos
- Firefox: la unidad ch no coincide con el ancho real de JetBrains Mono y no recalcula anchos medidos cuando carga la webfont. Por eso el tipeo del hero agrega letras con JS en vez de animar un ancho.
- Canvas del hero: dibujar a 1x, estampar un sprite de niebla prerenderizado con globalAlpha y hornear el cielo en la capa lejana. Rellenar degradados de pantalla completa en cada frame lo hacía ir lento, sobre todo en Firefox.
- Google Search toma el favicon de un raster cuadrado múltiplo de 48px (favicon.ico de 48 y PNG de 192); el SVG es solo para la pestaña.
- No hay Node ni Python instalados. Para previsualizar se usó un servidor HttpListener en PowerShell, o abrir index.html directo.
- Capturas de prueba en Firefox: firefox.exe -headless -no-remote -profile <perfil temporal> --screenshot. Con ui.prefersReducedMotion=1 en el user.js del perfil se evita que la intro tape la captura.
- Carrusel de perfiles: se mueve con translate3d sobre un offset en float, no con scrollLeft (scrollLeft avanza de a píxeles enteros y se ve a saltos). Tres juegos de tarjetas (copia, reales, copia) y el offset se envuelve en el juego del medio para el loop sin corte. No se pausa con hover ni con rueda vertical, solo con interacción real. Las tarjetas no llevan reveal propio porque parpadeaban al cruzar el borde.
- La escena del hero usa ResizeObserver sobre el hero, no el resize de la ventana: así se redibuja cuando el hero se vuelve visible al pasar de la pestaña raudo a Sobre mí.
- El panel de navegador de Claude y Edge headless no corren requestAnimationFrame, IntersectionObserver ni ResizeObserver. Para probar animaciones hay que cargar la página en un iframe con esos APIs reemplazados por timers y medir valores (por ejemplo el transform), no confiar en capturas.
- pdftotext viene con Git (C:\Program Files\Git\mingw64\bin). Falla con nombres de archivo con guion largo (—): copiar el PDF a una ruta simple antes de leerlo.

## Forma de trabajar
- Antes de cambios grandes, explicar el plan en pocas líneas y esperar confirmación.
- Después de cada cambio, decir qué archivos se tocaron.
- No inventar datos personales. Si falta algo, dejar un placeholder claro tipo [COMPLETAR: email].
