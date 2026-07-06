# Adaptación a la plantilla LaTeX de TFG UBU

Esta carpeta está organizada siguiendo la estructura de la plantilla `ubutfgm/plantillaLatex`:

- `memoria.tex`: documento principal de la memoria.
- `anexos.tex`: documento principal de anexos/documentación técnica.
- `tex/`: capítulos y apéndices incluidos desde los documentos maestros.
- `bibliografia.bib` y `bibliografiaAnexos.bib`: bibliografía separada.
- `img/`: imágenes utilizadas por la portada.

IMPORTANTE: he incluido imágenes mínimas de marcador para que el proyecto compile. Para entrega final, copia la carpeta `img` oficial de la plantilla UBU o sustituye `cabecera.png` y `escudoInfor.png` por los recursos oficiales.

Compilación recomendada:

```
pdflatex memoria.tex
bibtex memoria
pdflatex memoria.tex
pdflatex memoria.tex

pdflatex anexos.tex
bibtex anexos
pdflatex anexos.tex
pdflatex anexos.tex
```

El manual de programador ya incluye el flujo para que el tutor descargue el proyecto, cree el entorno, instale dependencias, configure Ollama y pruebe el modo cloud mediante `ollama signin` sin guardar API key en el proyecto.
