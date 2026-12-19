# Portfolio · Alvaro Almecija Vicente

Mi portfolio personal: quién soy, qué sé hacer y los proyectos que he construido. Está pensado como carta de presentación para puestos junior de desarrollo web (frontend y UX/UI).

Versión publicada: https://alvaroalme.github.io/portfolio-alvaroalme/

## Proyectos

| Proyecto | Qué es | Tecnologías | Enlaces |
|---|---|---|---|
| **Stockpot** | PWA para saber qué hay en la nevera, planificar las comidas y compartir la lista de la compra. Lee tickets del súper con Claude y tiene un ayudante de cocina con IA. Beta cerrada. | Node.js, Express, PostgreSQL, API de Claude | [Código](https://github.com/AlvaroAlme/stockpot) |
| **Lente** | Agregador de noticias que compara la cobertura entre medios, verifica afirmaciones y analiza tono y sesgo con IA. | React, Node.js, Express, Gemini API | [Demo](https://alvaroalme.github.io/lente-noticias/) · [Código](https://github.com/AlvaroAlme/lente-noticias) |
| **Finz** | Control de gastos e ingresos pensado para instalarse en el móvil. Vive en este repositorio, en `proyectos/control-de-gastos/`. | HTML, CSS, JavaScript | [Demo](https://alvaroalme.github.io/portfolio-alvaroalme/proyectos/control-de-gastos/landing.html) |

## Tecnologías del portfolio

HTML5, CSS3 (responsive con media queries) y JavaScript, sin frameworks ni paso de compilación. Tipografías: JetBrains Mono e Inter.

## Estructura

- `index.html`: la página (inicio, sobre mí, experiencia, proyectos y contacto), con metadatos Open Graph para compartir el enlace.
- `style.css`: estilos y variables de diseño.
- `mediaqueries.css`: adaptación a tablet y móvil.
- `script.js`: menú de navegación en móvil.
- `assets/`: imágenes, logotipos, imagen de vista previa y CV en PDF.
- `proyectos/`: código y recursos de los proyectos alojados aquí (Finz) y capturas de los demás.

## Cómo verlo en local

No necesita instalación. Abre `index.html` en el navegador o sirve la carpeta con cualquier servidor estático:

```bash
python -m http.server 5500
```

## Contacto

- Email: a.almecija29@gmail.com
- LinkedIn: [alvaroAlme](https://www.linkedin.com/in/alvaroAlme)
- GitHub: [@AlvaroAlme](https://github.com/AlvaroAlme)
