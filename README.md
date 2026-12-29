# The Price of Baseline Safety in Adaptive Bandits

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/adaptive-bandit-baseline-safety.html) | [DOI](https://doi.org/10.5281/zenodo.25747288)

What does it cost to protect a baseline policy while competing with every arm in an adversarial bandit?

The safety cost depends on every baseline probability, even for arms played very rarely. With horizon T, arm regret budget b and baseline probabilities μᵢ, the frontier is governed by (T/b) times the sum of exp(−b²μᵢ/T) over arms, up to constant rescaling of b in the nontrivial budget range. A regularized leader uses the baseline to set its curvature, while a common adaptive environment gives a matching lower bound. The analysis includes heterogeneous free observations and multiple evaluation horizons. At geometrically separated checkpoints, safety costs can accumulate even when the policy only needs to meet a separate regret budget at each checkpoint.

Keywords: adversarial bandits, baseline safety, Pareto regret frontier, side observations, anytime regret

The [first release](main_old_2026-12-26.pdf) of December 26, 2026 remains available ([DOI](https://doi.org/10.5281/zenodo.25674707)).
