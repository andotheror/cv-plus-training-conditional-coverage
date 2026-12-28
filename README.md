# The Price of Folds in Training-Conditional Coverage for CV+

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/the-price-of-folds-in-training-conditional-coverage-for-cv-plus.html) | [DOI](https://doi.org/10.5281/zenodo.25723192)

How large must a validation fold be for CV+ prediction intervals to cover reliably conditional on the training data?

At nominal miscoverage α, the distribution-free upper bound exceeds 2α by at most order √(log(1/δ)/m) at failure probability δ, where m is the fold size. The bound removes the number of folds from the logarithm. A matching lower bound up to constants and saturation holds for fixed 0 < α < 1/2 and sufficiently small δ when the learning algorithm may use the observation order. Even for permutation-invariant learners, the fold size must diverge for a uniform guarantee of 2α plus a vanishing term in probability.

Keywords: conformal prediction, CV+, training-conditional coverage, cross-conformal prediction, prediction intervals, jackknife+
