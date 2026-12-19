# Andrés CV — Migración inicial a Astro

Este proyecto migra el sitio HTML/CSS/JavaScript original a Astro, conservando el contenido, estilos, imágenes, PDF y rutas principales.

## Requisitos

- Node.js 22.12.0 o superior (recomendado para Astro 7).
- npm.

## Ejecutar

```bash
npm install
npm run dev
```

Abre la URL local que muestra Astro (normalmente http://localhost:4321).

## Compilar para producción

```bash
npm run build
npm run preview
```

El resultado estático se genera en `dist/`, listo para un hosting estático como Netlify.

## Estructura

```text
src/
  layouts/
    BaseLayout.astro       # HTML común, SEO base, fuentes y estilos
  pages/
    index.astro            # Página principal
    desarrollo-web/
      index.astro          # Ruta /desarrollo-web/
public/
  css/                     # CSS original conservado
  img/                     # Imágenes y recursos originales
  js/                      # JavaScript original
  CV_Andres_...pdf         # CV descargable
```

## Qué conceptos de Astro aparecen aquí

1. **Frontmatter**: el bloque `---` al inicio de cada `.astro` ejecuta JavaScript en el servidor durante la construcción.
2. **Layouts**: `BaseLayout.astro` centraliza el documento HTML y recibe propiedades (`title`, `description`, `canonical`).
3. **Slots**: `<slot />` inserta el contenido de cada página; `slot="head"` permite añadir metadatos particulares.
4. **Rutas basadas en archivos**: `src/pages/desarrollo-web/index.astro` genera `/desarrollo-web/`.
5. **Archivos públicos**: `public/` conserva recursos que se sirven con su ruta directa, por ejemplo `/img/foto5.jpg`.
6. **Renderizado estático**: Astro genera HTML para desplegarlo en un hosting estático.

## Notas de migración y revisión pendiente

- Se conservó la mayor parte del HTML y CSS original para que la primera migración no mezcle cambios visuales con cambios de framework.
- Se mantuvieron los formularios Netlify existentes. Después de desplegar, verifica que Netlify los detecte correctamente.
- Revisa las rutas y metadatos SEO antes de publicar. El dominio canonical sigue siendo `andrespiedra.netlify.app`, igual que en el proyecto original.
- El JavaScript del menú se conserva en `public/js/app.js`. En una siguiente iteración podemos convertirlo en un módulo Astro y mejorar la navegación accesible.
- El selector de tema y sus botones deben probarse en navegador; la migración inicial conserva el mecanismo existente, no rediseña esa funcionalidad.
- No se ha cambiado el contenido profesional ni se han inventado logros o tecnologías.

## Siguiente etapa de aprendizaje

1. Arrancar el proyecto y comparar ambas versiones.
2. Convertir el encabezado en un componente `Header.astro`.
3. Extraer tarjetas de soluciones y proyectos como componentes reutilizables.
4. Mover la información repetida de proyectos a objetos TypeScript.
5. Añadir React solo si aparece una interacción que realmente lo necesite.
