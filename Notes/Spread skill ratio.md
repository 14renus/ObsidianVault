tags:: #math #metrics #generative #ensemble 
[[Math MOC]]

SSR = 1 : good
SSR < 1 : model overconfident, under dispersed
SSR > 1 : model under confident, over dispersed


TLDR; measures uncertainty of ensemble matches model error to grounthtruth --> this is assuming when that next_states are IID (we avg over all dataset)

# Formula

$$\text{SSR} = \frac{\text{Average Spread}}{\text{RMSE of the Ensemble Mean}}$$


**Numerator (Spread):** How far apart are the ensemble members from each other (Standard Deviation).

**Denominator (Skill/RMSE):** How far is the _Ensemble Mean_ from the Ground Truth
# The "Honesty" Check

The golden rule of probabilistic forecasting is: **Your Spread should equal your Error.**

If your model has an average error (RMSE) of **5 units**, it implies the model _doesn't know_ the exact answer within a margin of 5. Therefore, the model _should_ have a spread of **5 units** to cover that uncertainty.

# Exchangability

DEF: **Observation** should be statistically indistinguishable from the **Ensemble Member**

SSR = 1 means exchangeability:

- The variance of the members (Spread) should match the variance of the truth relative to the mean (RMSE).

# Unpredictability

- **Spread:** The model's _estimate_ of the intrinsic unpredictability.
- **RMSE:** The _actual realized_ unpredictability (summed over many "one outcomes").

# Difference to [[CRPS]]

- **SSR ignores Sharpness.** It does not care if your spread is 0.1 or 1,000, as long as it matches your error.

#### Scenario: The "Useless but Honest" Model

Imagine a climate model that predicts temperature for tomorrow. It says:

"I have no idea. It will be between -100°C and +100°C."
- **Spread:** Massive ($\sigma = 100$).
- **RMSE:** Massive (Error $\approx 100$).
- **SSR:** **1.0 (Perfect Score).** The model was honest about how bad it is. SSR says this is a perfectly calibrated system.
- **CRPS:** **Terrible Score.** The distribution is so wide that the "area" between the forecast CDF and the observation is huge. CRPS punishes the model for being useless.