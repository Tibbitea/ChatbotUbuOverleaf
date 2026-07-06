# Chatbot UBU Overleaf

Repositorio con la documentación en LaTeX del Trabajo de Fin de Grado **Chatbot UBU: asistente académico con API REST para consultas sobre Moodle**.

## Contenido

Este repositorio contiene los documentos principales del TFG:

- `memoria.tex`: documento principal de la memoria.
- `anexos.tex`: documento principal de los anexos.
- `tex/`: capítulos y anexos separados en archivos LaTeX.
- `img/`: imágenes, diagramas y capturas utilizadas en la documentación.
- `bibliografia.bib`: bibliografía principal.
- `bibliografiaAnexos.bib`: bibliografía utilizada en los anexos.

## Documentos generados

Los documentos finales se generan como:

- `memoria.pdf`
- `anexos.pdf`

La memoria contiene los capítulos principales del trabajo, mientras que los anexos incluyen la planificación, requisitos, diseño, documentación técnica, manual de usuario y sostenibilidad.

## Compilación

Para compilar la memoria:

```powershell
pdflatex -interaction=nonstopmode -file-line-error memoria.tex
biber memoria
pdflatex -interaction=nonstopmode -file-line-error memoria.tex
pdflatex -interaction=nonstopmode -file-line-error memoria.tex
