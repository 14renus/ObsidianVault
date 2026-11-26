
# posterior sampling / guidance?

# perturb input

injecting counterfactual $CO_2$ levels during training, or perturbing the forcing) so the model doesn't overfit to the 1979–2024 trend line.


# include TOA OLR

Increasing GHG concentration must decrease Top-of-Atmosphere (TOA) outgoing longwave radiation (OLR)

# feature engineering: forcing term as input
pass it through a fixed, non-trainable logarithmic radiative forcing transformation:

$$\Delta F_{\text{rad}} = \alpha \cdot \ln\left(\frac{CO_2}{CO_{2,\text{ref}}}\right)$$

# forcing term
$$\mathbf{X}_{t+1} = f_\theta(\mathbf{X}_t) + g_\phi(\mathbf{X}_t) \cdot \underbrace{\ln\left(\frac{CO_2}{CO_{2,\text{ref}}}\right)}_{\mathcal{F}(CO_2)}$$

f: unforced dynamics of atmosphere evolution (no forcing term)
g: Predicts a 3D sensitivity field ($\text{K/s}$, $\text{m/s}^2$, $\text{kg/kg/s}$) per unit logarithmic forcing
- synthetic ESM data