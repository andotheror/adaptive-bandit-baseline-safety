# The Price of Baseline Safety in Adaptive Bandits

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/adaptive-bandit-baseline-safety.html) | [DOI](https://doi.org/10.5281/zenodo.25687769)

How much safety relative to a baseline policy can an adaptive bandit algorithm guarantee while competing with every individual arm?

The optimal tradeoff against nonanticipating adversaries depends on all the probabilities in the baseline distribution. With horizon T and arm regret budget b in the relevant range, a missing arm contributes order T/b to the safety cost, while positive probabilities give exponential attenuation up to rescaling the budget. A regularized leader algorithm adjusts its curvature to the observation frequency of each arm. The lower bound uses an adaptive environment that charges deviations from the baseline.

Keywords: baseline safety, adversarial multi-armed bandits, regret tradeoffs, stochastic feedback graphs, side observations

The [first release](main_old_2026-12-26.pdf) of December 26, 2026 remains available ([DOI](https://doi.org/10.5281/zenodo.25674707)).
