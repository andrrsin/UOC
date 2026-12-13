# PEC1 en LaTeX

## Compilación

Desde esta carpeta, ejecutar:

```bash
latexmk -pdf main.tex
```

La configuración de [`.latexmkrc`](.latexmkrc) mantiene los archivos auxiliares
de compilación (`.aux`, `.log`, `.toc`, `.bbl`, etc.) dentro de `build/`. El PDF
final se genera directamente en `src/`, mientras que el código fuente editable
se mantiene en [`main.tex`](main.tex), `capitulos/` y [`referencias.bib`](referencias.bib).

Para limpiar todos los archivos generados:

```bash
latexmk -C
rm -rf build
```
