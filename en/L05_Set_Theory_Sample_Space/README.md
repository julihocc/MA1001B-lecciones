# Lesson 05 - Set Theory and Sample Spaces

## Current routes by audience — 24 September 2026

- **Instructor presentation:** [compact slides and notebook](instructor/README.md).
  The slides introduce theory with a self-contained example; the notebook
  explains its own synthetic case before the code.
- **Student independent study:** [extended slides and notebook](student/README.md),
  with supporting scripts and figures.

The two routes are consulted separately. File names were retained, but compact
artifacts now live in `instructor/` and extended artifacts in `student/`.
Path references in dated records below describe earlier versions where noted.

## Compact-route teaching correction — 24 September 2026

The compact slides teach set foundations through a self-contained die
example. They do not mention the notebook, its case, or its results.
The compact notebook is self-contained too: it introduces the synthetic case
of 480 dispatches, states the seed and probabilities, distinguishes possible
outcomes from records, and explains each output. Here $A$ and $B$ are sets of record identifiers, so
$|A\cap B|=45$ dispatches. $S$ lists only the eight possible category
combinations. The $F$ operations now give $|F|=40$, $|F\cap A^c|=25$, and
$|F\cup A^c|=323$.

The five code cells and their saved outputs were preserved from two prior local
runs in fresh namespaces; this revision changes only notebook prose. Each compact PDF compiled twice, and all eight pages were
visually reviewed. Hosted Colab execution and synchronization of the published
link still need a new check.

## Accessibility correction — 23 September 2026

The membership matrix retains its data, categories, and colors, while its
numeric annotations are now black (`#000000`). Against `#EC2661`, the
calculated contrast is 5.02:1 (previously 4.19:1 with white digits); it is
higher on the pale background. I regenerated the figure, the extensive
notebook outputs, and both PDF decks, and visually checked the matrix slide.
The three scripts retain their canonical counts. The compact notebook now
links to the extensive notebook via its public GitHub path, which also works
from Colab; the local copy remains beside it. The new hosted run and weekly
propagation are recorded separately.
The extensive notebook now points to the current 75-page deck. The deck
identifies the worked F solution as part of the companion notebook rather
than promising a separate solution slide; older page counts below are history.

The subsequent accessibility review added a text equivalent for all 40
positions of the membership matrix (eight outcomes by five operations) to
the extensive notebook. The other two figures already state their values and
units in nearby text. Only the `operations-interpretation` Markdown cell
changed: all 23 code cells and saved outputs match the preceding run.
`nbformat.validate` passed with 41 cells, and HTML rendered again. The HTML
exporter still warns that the three output images lack `alt` attributes;
adjacent explanation does not remove that warning or constitute a screen
reader test.

This package provides an extended student guide and a 40-minute class route.
One fully synthetic dispatch experiment connects
Cartesian products, events, union, intersection, complement, disjointness, and
exhaustiveness with readable Python.

- **Track:** English, MA1001B.
- **Class route:** `instructor/lesson_05_compact.pdf` (8 slides) and
  `instructor/lesson_05_compact.ipynb` (16 cells, five code cells).
- **Extended study:** `student/lesson_05.pdf` and
  `student/lesson_05_set_theory_sample_space.ipynb`.
- **Deck:** `student/lesson_05.pdf`. There is no
  slide-count ceiling; explanations are divided into student-readable pages.
- **Reference:** OpenStax, *Introductory Business Statistics 2e*, Sections 3.1
  and 3.2.
- **Data:** all 480 dispatches, frequencies, and probabilities are invented
  teaching assumptions. They are not data or estimates from a company.

## Compact route — 40-minute class

The compact slides teach the mathematical foundations with a self-contained
die example: elements, universe, cardinality, intersection, union, complement,
disjointness, and exhaustiveness. The notebook introduces its own case,
simulation assumptions, and mathematical definitions before the practice. It
simulates 480 dispatches with seed 42 and applies set operations to their
identifiers. Thus $|A\cap B|=45$ counts night,
delayed dispatches. The eight-outcome space only describes the combinations
of category values. This practice uses NumPy and pandas from the lesson environment.

| Minutes | Objective and slides/cells | Instructor action and check | Transition |
|---:|---|---|---|
| 00–10 | Foundations; slides 1–8. | Explain the events in the self-contained die example. | Start a new case. |
| 10–13 | Possibilities; cell 1. | List the eight possible combinations. | Simulate records. |
| 13–20 | Simulation; cell 2. | Generate 480 rows and read the calculated frequencies. | Form sets. |
| 20–28 | Operations; cell 3. | Ask for predictions and count identifiers in intersection, union, and complement. | Compare pairs. |
| 28–33 | Properties; cell 4. | Contrast disjointness and exhaustiveness over the 480 records. | New query. |
| 33–40 | Integration; cell 5. | Form $F$, check the union, and interpret every value in dispatches. | End L05. |

This is an instructor timing estimate, not a timed classroom rehearsal.

## Learning outcomes

By the end, a student can:

1. Define the dispatch experiment, represent an outcome, and construct its
   sample space.
2. Distinguish possible outcomes, observed records, cardinalities, and
   frequencies.
3. Represent events as subsets and calculate union, intersection, and the
   complement relative to a stated universe.
4. Justify disjointness and exhaustiveness as separate set properties.
5. Implement and interpret these operations in Python, including the new event
   `F = Express and Delayed`.

The compact deck gives a self-contained mathematical example; the notebook
provides a separate executable dispatch practice and numerical checks.

## Synthetic dispatch model

One outcome is the ordered tuple

$$
(\text{shift},\ \text{service},\ \text{status}).
$$

The categories are Day/Night, Standard/Express, and On time/Delayed. The
sample space has $2\times2\times2=8$ possible outcome types. A `dispatch_id`
labels a row but is not part of the outcome; repeated rows can share one tuple.

The scripts generate 480 rows with `SEED = 42`. Shift and service probabilities
are unequal, and the delay probability is 0.10 plus 0.08 for Night and 0.12
for Express. The Express increment is deliberately synthetic: it must not be
read as a claim about a real service.

## Incremental source scripts

Each script is standalone and reconstructs the same model. Its calculation and
figure-building functions do not write files; `main()` coordinates execution
and uses `save_figure()` to retain the PNG. The functions separate academic
calculation from presentation and I/O:

| Step | Source | New functions | Verified result |
|:---:|---|---|---|
| 1 | `src/set_theory_01_sample_space.py` | `build_sample_space()`, `simulate_dispatches()`, `build_frequency_figure()` | $|S|=8$; 480 rows; frequencies `196/16/71/25/89/30/38/15`; maximum 196. |
| 2 | `src/set_theory_02_set_operations.py` | `define_events()`, `summarize_set_operations()`, `build_membership_figure()` | Cardinalities `4/4/2/6/4`; observed counts `172/86/45/213/308`. |
| 3 | `src/set_theory_03_disjoint_events.py` | `define_service_events()`, `compare_event_pairs()`, `build_pair_figure()` | A/B `2/6/False/False`; C/D `0/8/True/True`. |

Seaborn handles bar placement, grouped bars, and heatmap rendering after the
code has built explicit semantic tables. It does not replace the calculations:
the count, membership matrix, intersection, union, and universe comparison
remain visible and testable.

## Student deck

`student/lesson_05.tex` and its compiled PDF follow the route

`intuition -> formal definition -> worked example -> implementation -> interpretation`.

The deck explains the dispatch context before notation, distinguishes the eight
possibilities from 480 observations, works through `4 + 4 - 2 = 6`, defines
relative complement, separates disjointness from exhaustiveness, and closes
with F, counterexamples, simulation assumptions, data structures, graphics, and
validation. Code fragments are included with `\lstinputlisting`; the complete
source remains in `src/`. The deck is student-facing: it contains no instructor
notes or facilitation instructions.

## Reproducible student notebook

[`student/lesson_05_set_theory_sample_space.ipynb`](student/lesson_05_set_theory_sample_space.ipynb)
is an executable companion, not a replacement for the deck. It:

- introduces context, objectives, formulas, and references to PDF revision
  `f38d037` and its verified physical page titles;
- copies the calculation and figure-building functions literally from the
  canonical source, including docstrings and comments, and records each
  source-to-cell mapping in cell metadata;
- introduces imports, constants, and shared state once, then replaces each
  script `main()` with sequential cells;
- displays each returned figure with `display()` and closes it explicitly; the
  notebook writes no PNG and does not use `__file__`, `Agg`, or `DIR_FIGURES`;
- executes the F integration, canonical assertions, and safe rejection checks
  for events outside S and empty pair mappings.

The notebook is self-contained at execution time: it reads no scripts, figures,
data files, network resources, or package-install commands. It can be run in a
clean kernel from the repository or from an isolated directory with the locked
environment.

## Validation record

The package was validated after source revision `f38d037`:

- all three scripts executed and reproduced the table and pair values above;
- all three PNGs were regenerated and visually reviewed;
- the deck compiled twice to 79 pages with no `Overfull \\vbox` warnings;
- the executed notebook passed `nbformat` and AST syntax checks, preserved all
  literal mapped functions, and was executed twice from clean kernels;
- an isolated copy of the notebook executed from a temporary directory;
- notebook checks confirmed exact 480-row reconstruction, canonical frequencies,
  cardinalities, observed counts, pair properties, F values, error contracts,
  and zero open Matplotlib figures;
- HTML export contained the full notebook and three embedded figures.

HTML export was checked structurally for the complete notebook and its three
embedded figures. A full browser visual review of the local HTML remains
subject to the local `file:` URL policy; no Colab validation is claimed.

## Package structure

```text
L05_Set_Theory_Sample_Space/
|-- README.md
|-- notebooks/
|   `-- lesson_05_set_theory_sample_space.ipynb
|-- src/
|   |-- set_theory_01_sample_space.py
|   |-- set_theory_02_set_operations.py
|   `-- set_theory_03_disjoint_events.py
|-- figures/
|   |-- set_theory_01_sample_space.png
|   |-- set_theory_02_set_operations.png
|   `-- set_theory_03_disjoint_events.png
`-- slides/
    |-- lesson_05.tex
    `-- lesson_05.pdf
```

## Running the package

From the repository root:

```bash
uv sync --frozen
uv run en/L05_Set_Theory_Sample_Space/src/set_theory_01_sample_space.py
uv run en/L05_Set_Theory_Sample_Space/src/set_theory_02_set_operations.py
uv run en/L05_Set_Theory_Sample_Space/src/set_theory_03_disjoint_events.py
```

Execute the notebook and retain its outputs:

```powershell
uv run jupyter nbconvert --execute --to notebook --inplace `
  en/L05_Set_Theory_Sample_Space/student/lesson_05_set_theory_sample_space.ipynb
```

Compile twice from `slides/`:

```bash
pdflatex -interaction=nonstopmode -halt-on-error lesson_05.tex
pdflatex -interaction=nonstopmode -halt-on-error lesson_05.tex
```

## OpenStax attribution

The conceptual foundation follows Alexander Holmes, Barbara Illowsky, and Susan
Dean, *Introductory Business Statistics 2e*, Chapter 3:
[Section 3.1](https://openstax.org/books/introductory-business-statistics-2e/pages/3-1-terminology)
for experiments, outcomes, sample spaces, events, unions, intersections, and
complements, and
[Section 3.2](https://openstax.org/books/introductory-business-statistics-2e/pages/3-2-independent-and-mutually-exclusive-events)
for mutually exclusive events. The text is CC BY-NC-SA 4.0. The dispatch case,
simulation, figures, code, results, and F comparison are original course
materials based on synthetic data.

