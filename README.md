# MA1001B lessons

Public, reusable lessons for MA1001B (Statistical Modeling for Decision Making).
The repository contains academic lesson material in English and Spanish:
slides, source code, figures, notebooks, and student-facing documentation.
It has no student records, private course operations, or instructor-only notes.

## Lesson routes by audience

For lessons with both routes, keep compact slides and notebook under
`instructor/` or `docente/` for classroom presentation. Keep extended slides
and notebook under `student/` or `estudiante/` for independent study. Each
route explains its own examples. Shared scripts and figures may remain in
technical folders at the lesson root. The [English L05](en/L05_Set_Theory_Sample_Space/README.md)
and [Spanish L05](es/L05_Teoria_Conjuntos_Espacio_Muestral/README.md) show this layout.

## Use

```text
uv sync --frozen
uv run es/L01_Poblacion_Muestras_Datos/src/fundos_datos_01_poblacion_muestra.py
```

Compile a deck from its `slides` or `diapositivas` directory with your local
LaTeX installation. PDFs and notebooks are tracked with Git LFS.

The original course repository includes this repository at `02-lecciones` as a
Git submodule.

