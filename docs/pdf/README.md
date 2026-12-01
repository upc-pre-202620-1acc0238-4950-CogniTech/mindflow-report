# Exportar el informe a PDF

El informe se exporta desde `README.md` con la extensión **Markdown PDF** (`yzane.markdown-pdf`) de VS Code.
Esta carpeta guarda los estilos y la configuración para que todos los integrantes obtengan el mismo resultado.

## Configuración

En `.vscode/settings.json` del repositorio (esa carpeta no se sube a Git) o en la configuración del usuario:

```json
{
  "markdown-pdf.styles": ["docs/pdf/report-pdf.css"],
  "markdown-pdf.stylesRelativePathFile": true,
  "markdown-pdf.format": "A4",
  "markdown-pdf.scale": 1.5,
  "markdown-pdf.displayHeaderFooter": true,
  "markdown-pdf.headerTemplate": "<div style=\"width:100%;font-size:8px;text-align:center;color:#555;\">MindFlow — Informe de Trabajo Final · CogniTech</div>",
  "markdown-pdf.footerTemplate": "<div style=\"width:100%;font-size:8px;text-align:center;color:#555;\"><span class=\"pageNumber\"></span> / <span class=\"totalPages\"></span></div>"
}
```

El valor de `scale` importa: con Chrome 158 (el que usa la extensión), `scale: 1.0` imprime la letra del informe a 6 pt y
las tablas a 5 pt, que no se leen. Con `1.5` el texto queda a 9 pt y las tablas a 8 pt. Si cambia `scale`, revise que las
tablas anchas sigan entrando en la hoja.

Con `stylesRelativePathFile` en `true` la ruta se lee relativa al archivo que se exporta (`README.md`). Si la extensión no
encuentra la hoja, use la ruta absoluta de `docs/pdf/report-pdf.css`.

## Pasos

1. Abra `README.md` y ejecute **Markdown PDF: Export (pdf)** desde la paleta de comandos.
2. Revise la portada (una sola página), el índice, las tablas anchas y las figuras que quedan al final de una hoja.
3. Nombre el archivo según el enunciado del curso: `upc-pre-202620-1acc0238-4950-cognitech-report-tb2.pdf`.

El PDF generado (`README.pdf`) no se versiona.

## Qué hace la hoja de estilos

- Quita las líneas de todas las tablas y las ordena con espaciado, cabecera con fondo y filas alternas.
- Evita que una tabla o una imagen se salga de la hoja A4 (los identificadores de código largos se parten para que la tabla entre completa) y que una fila se parta entre dos páginas.
- Evita partir identificadores (US01, T01, usuarios de GitHub, estados) y hashes de commit.
- Mantiene cada título de tabla junto a su tabla y cada título de figura junto a su imagen (requiere un Chromium reciente).
- La portada usa una tabla HTML propia, sin bordes.
