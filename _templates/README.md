# Templates

Starting points for new pages. Folders starting with `_` are not rendered by Quarto, so nothing here appears on the site.

| Template | Use for | Copy to |
|---|---|---|
| `technical-note.qmd` | Concept explanations (no experiment) | `ml-lab/<topic>/index.qmd` |
| `experiment.qmd` | Your own implementation + measured results | `ml-lab/<topic>/index.qmd` |
| `case-study.qmd` | Projects (personal, team or company) | `projects/<name>.qmd` |

## Adding ML Lab (when the first article is ready)

1. Create `ml-lab/index.qmd` (a listing page, like `msc/index.qmd`).
2. Put each article in its own folder: `ml-lab/<topic>/index.qmd`.
3. Add `ML Lab` to the navbar in `_quarto.yml` and a section to `index.qmd`.

Categories: Mathematical Foundations · Statistics & Bayesian Methods · Machine Learning · Deep Learning · NLP & Transformers · Model Evaluation · ML Systems & MLOps.

## Rules

- Experiments must use code you actually ran and results you actually measured. Keep `freeze: auto` and commit the `_freeze/` folder.
- Do not copy lecture material, assessed coursework answers or private data. Write your own explanation and use public data.
- Write in British English.
