# GA-EXP-02 — FORM · Coevaluación de exposiciones (ISR-701)

Repositorio de coevaluación individual de exposiciones de la asignatura **Aplicaciones Distribuidas (ISR-701)**, Carrera de Software, Universidad Técnica Estatal de Quevedo.

- **Evaluador:** Cesar Macias (`Equipo BCM`, Séptimo nivel, Paralelo B)
- **Repositorio público:** https://github.com/CesarMacias007/calificacionexposicion

## Estructura del repositorio

- `Informe_Coevaluacion.tex` / `Informe_Coevaluacion.pdf`: Informe principal con la evaluación por equipo (identificación, niveles D1–D6 con evidencia observable, cálculo de nota sugerida, retroalimentación y declaración final de cumplimiento).
- `Hojas_Campo_Coevaluacion.tex` / `Hojas_Campo_Coevaluacion.pdf`: Compilación conjunta de las fichas transcritas desde `hojas_campo/`.
- `Formato_Hoja_Campo.tex`: Plantilla LaTeX compartida para las fichas individuales en blanco y negro.
- `Caratula_SGA.tex` / `Caratula_SGA.pdf`: Carátula de una sola página para la entrega en el SGA con la URL completa del repositorio en una línea.
- `assets/`: Logotipos institucionales (`logo_uteq.png` y `logo_fcc.png`) empleados en `Caratula_SGA.tex`.
- `hojas_campo/`: Fichas individuales en `.tex` y fotografías/escaneos legibles de las hojas de campo manuscritas observadas en sesión.

## Instrucciones de compilación

- **Compilador requerido:** `pdfLaTeX` (MiKTeX o TeX Live).
- **Archivo principal:** `Informe_Coevaluacion.tex` (junto con `Hojas_Campo_Coevaluacion.tex` y `Caratula_SGA.tex`).
- **Dependencias LaTeX:** `fontenc`, `inputenc`, `babel` (opción `spanish`), `lmodern`, `mathptmx`, `geometry`, `amsmath`, `hyperref`, `xcolor` (opción `table`), `graphicx`, `tikz`, `tabularx`, `array`, `amssymb`, `tcolorbox`.

Ejecutar dos pasadas desde la raíz del repositorio para resolver referencias y marcadores:

```powershell
pdflatex -interaction=nonstopmode -halt-on-error Informe_Coevaluacion.tex
pdflatex -interaction=nonstopmode -halt-on-error Informe_Coevaluacion.tex

pdflatex -interaction=nonstopmode -halt-on-error Hojas_Campo_Coevaluacion.tex
pdflatex -interaction=nonstopmode -halt-on-error Hojas_Campo_Coevaluacion.tex

pdflatex -interaction=nonstopmode -halt-on-error Caratula_SGA.tex
pdflatex -interaction=nonstopmode -halt-on-error Caratula_SGA.tex
```
