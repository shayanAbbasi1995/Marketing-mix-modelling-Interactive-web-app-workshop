# Marketing mix modelling - Interactive web app workshop

An interactive, no-code course on Bayesian marketing mix modelling (MMM) with **PyMC-Marketing** and **Google Meridian**. It is built from the workshop notebook in [mmm-synth-data-pymc-meridian](https://github.com/shayanAbbasi1995/mmm-synth-data-pymc-meridian), which uses synthetic data with a known answer, so every model can be graded against the truth.

**Live app:** https://shayanabbasi1995.github.io/Marketing-mix-modelling-Interactive-web-app-workshop/

## What's inside

An overview plus ten stations, one for each part of the notebook. Each station has a figure you can change, the steps an analyst takes with the tools used at each step, key takeaways, and a short quiz.

| Station | Interactive figure |
|---|---|
| Overview | True weekly sales split into baseline and five channels |
| I. The causal question | Clickable causal diagram; search ROAS under OLS, M0 and M1 against the truth |
| II. Bayesian basics | Prior × likelihood → posterior calculator; sampler diagnostics checker (R-hat, ESS, divergences) |
| III. Adstock and saturation | Carry-over and logistic/Hill curve playgrounds; average vs marginal return |
| IV. A known truth | Guess the hard-to-measure channels; the 14 built-in data problems |
| V. Exploring the data | Triage outliers and missing weeks; OLS vs truth; VIF |
| VI. PyMC-Marketing | M0 → M1 → M2 (lift-test calibration) intervals against the truth |
| VII. Google Meridian | Knots demo; national vs 20-region vs calibrated fits; geo experiments |
| VIII. Graded against truth | Error, interval width and coverage for all six models |
| IX. Budget decision | Reallocate the weekly budget yourself, scored with the true response curves |
| X. Workflow | 21-item checklist, library chooser, glossary, limits and sources |

Progress and quiz answers are saved in your browser's local storage.

## Run it locally

It is a single self-contained `index.html` with no build step and no dependencies. Open it in any modern browser.

## Notes

- The knots figure in Station VII uses an illustrative curve, not workshop data.
- The media-share figure in Station VIII covers the three PyMC models only; the notebook did not save the Meridian figures.
