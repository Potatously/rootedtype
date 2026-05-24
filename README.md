# RootedType

Biblioteca personal de fuentes self-hosted optimizada para GitHub Pages.

## Propósito
Alojar múltiples familias tipográficas (en formato WOFF2) en un solo repositorio y consumirlas globalmente desde una única hoja de estilos pública (`css/fonts.css`).

## Uso

1. **Importar CSS**:
   Añade el enlace a la hoja de estilos en el `<head>` de tu proyecto:
   ```html
   <link rel="stylesheet" href="https://potatously.github.io/rootedtype/css/fonts.css" />
   ```

2. **Aplicar en CSS**:
   ```css
   .mi-clase {
     font-family: "Mattone", sans-serif;
     font-weight: 900;
   }
   ```

## Cómo añadir una nueva fuente

1. Crea una carpeta dentro de `fonts/` (ej. `fonts/mi-fuente/`).
2. Sube tus archivos `.woff2` a esa carpeta.
3. Abre `css/fonts.css` y añade las directivas `@font-face` correspondientes.
4. Haz commit y push al repositorio. GitHub Pages actualizará tu CDN estático en unos minutos.

---
*Curiosidad del nombre: ¿Por qué RootedType? Porque las patatas crecen de la raíz, y los servidores self-hosted también tienen "root".*
