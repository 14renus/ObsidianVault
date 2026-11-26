tags:: #math #metrics #generative #ensemble
https://towardsdatascience.com/crps-a-scoring-function-for-bayesian-machine-learning-models-dd55a7a337a8
slide 24 of ECMWF Ensemble verification metrics https://www.ecmwf.int/sites/default/files/elibrary/2017/17626-ensemble-verification-metrics.pdf#page=24.00
[[Math MOC]]

# overview
used to compare a distribution of predictions (ensemble)

can be seen as a continuous version of quantile errors between pred and gt
-  (continuous [[RPS]])
- also [[Brier score]] integrated over all thresholds

Rewards small spread (sharpness) if the forecast is accurate
# metric

for one groundtruth y, it's difference between [[CDF]] of predictions F(x) and CDF of groundtruth (step function) : 

PDF vs. CDF
![[Pasted image 20250624122815.png]]
![[Pasted image 20251114112725.png]] (https://events.ecmwf.int/event/335/contributions/3924/attachments/2419/4183/1_Leutbecher_verification2.pdf)
- turns point-wise ground truth into a degenerate function (aka. step function)
- reduces to MAE if point prediction


# expectation

Proper scoring rules like CRPS are designed so that if you repeat this over many events, the **true conditional distribution** wins in expectation.


Q: however, doesn't it force distribution to have unnecessarily low variance, and assumes the point-wise ground truth is the mode/mean?
- Guillaume Couairon: no there is no such assumption, CRPS is minimal when the exact same distribution is produced
	- there is a loss term w.r.t to the ground truth as single point but this term cannot go to 0 (and is not meant to)
- what is shown is 1(x>y) so not the true distribution of y. in order to minimize CRPS theoretically you can reach 0 if you can predict exactly y but since y is drawn from a distribution, your best guess is to exactly match that distribution.
	- when we average over the dataset, you are assuming y is being drawn from the true distribution

Q: ok also interesting because sometimes we talk about a time sequence of observations being one possible trajectory, but here, we talk about observations as if they are independently sampled?
- yes we just average the scores along the trajectory


# fair CRPS
Using 1/ [2M(M − 1)] as normalisation factor for the second term yields the fair
CRPS

the expected value of the fair CRPS is independent of ensemble size
# skill score (CRPSS)
wrt climatology

$$CRPSS = 1 - \frac{CRPS}{CRPS_{clim}}$$

# energy score
generalization to higher dimensions
Euclidean norm of the vector differences of members and observation

$$ energy score = \frac1 M \sum_j ∥x_j − y∥ − \frac 1 {2M^2} \sum_j \sum_k ∥x_j − x_k ∥ $$