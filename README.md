# Bayesian Statistics — AIRINA Labs

A Quarto-based course site for **Bayesian Statistics**, hosted by [AIRINA Labs](https://airina-labs.github.io/AIRINA-Labs/).

- **Live site**: <https://airina-labs.github.io/bayesian-statistics/>
- **Catalogue entry**: <https://airina-labs.github.io/courses/applied/statistique-bayesienne/>
- **Sister sites**: [ML](https://airina-labs.github.io/machine-learning/) · [DL](https://airina-labs.github.io/deep-learning/) · [NLP](https://airina-labs.github.io/nlp/) · [RL](https://airina-labs.github.io/reinforcement-learning/) · [MLOps](https://airina-labs.github.io/mlops/) · [TDA](https://airina-labs.github.io/tda/) · [Linear Algebra with Julia](https://airina-labs.github.io/linear-algebra-julia/) · [Numerical Analysis with Python](https://airina-labs.github.io/numerical-analysis-python/)

## Structure

```
.
├── index.qmd
├── about.qmd
├── lectures/   # Bayesian setup · Conjugacy · MCMC · Hierarchical · Diagnostics
├── labs/       # Bayesian linear regression (PyMC, prior/posterior predictive)
├── resources.qmd
├── assets/styles.css      # Bayes-wine + mauve
├── _quarto.yml
└── .github/workflows/publish.yml
```

## Local development

```bash
pip install quarto-cli pymc arviz matplotlib numpy pandas
quarto preview   # live reload
quarto render    # one-shot
```

## Licence

Content: CC BY 4.0 · Code: MIT

## Citation

```bibtex
@misc{airina2026bayes,
  title        = {Bayesian Statistics},
  author       = {{AIRINA Labs}},
  year         = {2026},
  howpublished = {\url{https://airina-labs.github.io/bayesian-statistics/}}
}
```
