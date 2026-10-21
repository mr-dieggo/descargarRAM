# Cloud RAM: descarga RAM desde la nube

<a href="https://cloudram.netlify.app/"><img src="./.github/social-preview.png" alt="Cloud RAM: una nube descarga un módulo de memoria RAM con una barra de progreso detenida en 99 %." width="100%"></a>

[![Netlify Status](https://api.netlify.com/api/v1/badges/5a23ea6c-2385-41e7-9b15-7d78920e1230/deploy-status)](https://app.netlify.com/projects/cloudram/deploys)
![Astro 5](https://img.shields.io/badge/Astro-5-BC52EE?logo=astro&logoColor=fff)
![Licencia MIT](https://img.shields.io/badge/licencia-MIT-green)

Página satírica que simula un servicio para "descargar RAM desde la nube": protocolos ficticios, testimonios inventados y una barra de descarga que termina anunciando "16 GB de RAM instalados".

**Demo:** [cloudram.netlify.app](https://cloudram.netlify.app/)

> [!NOTE]
> **Es una broma.** La RAM es hardware y no se puede descargar.

> **English:** a satirical landing page for a fake "download more RAM from the cloud" service. Bilingual (Spanish and English), with light and dark themes and a fake download bar that ends by "installing" 16 GB of RAM. Built with Astro.

## Características

- Bilingüe español e inglés; el idioma elegido se recuerda en el navegador.
- Tema claro y oscuro.
- Carrusel con reproducción automática, gestos táctiles y control con teclado.
- Selector de protocolo: v2.0 o v1.1 *legacy*.
- Descarga simulada con barra de progreso animada.
- Diseño adaptable a móvil, tablet y escritorio.

## Tecnologías

[Astro](https://astro.build) 5 · TypeScript · CSS con propiedades personalizadas · JavaScript sin frameworks · desplegado en [Netlify](https://www.netlify.com/)

## Inicio rápido

Requiere Node.js y [pnpm](https://pnpm.io/).

```bash
pnpm install
pnpm dev       # http://localhost:4321
pnpm build     # producción en ./dist/
pnpm preview   # sirve ./dist/ localmente
```

## Estructura

```text
src/
├── components/   # una sección por componente: Navbar, Features, Carousel, Download, FAQ…
├── i18n/         # textos en español e inglés (translations.ts)
├── layouts/      # Layout.astro: <head>, temas y estilos globales
└── pages/        # index.astro
```

## Licencia

[MIT](LICENSE). Hecho por [Diego Molina](https://mrdieggo.dev/).
