$p$-th root of the minimum expected cost of moving mass under cost $\Vert{}x - y\Vert{}^p$:

$$W_p(P, Q) = \left( \inf_{\pi \in \Pi(P, Q)} \mathbb{E}_{(X, Y) \sim \pi}\big[\Vert{}X - Y\Vert{}^p\big] \right)^{1/p}$$

[[Earth Mover's Distance (EMD)]]: p=1

not used in loss or weather because: 
- we only have 1 point from groundtruth not a distribution --> Wasserstein ($W_1$) against an observation $y$ reduces to **mean absolute error (MAE)**, which is **not strictly proper** for full probability distributions.



"Quantization in Wasserstein distance suffers from the curse of dimensionality, as discussed in
Bolley et al. (Quantitative concentration inequalities for empirical measures on non-compact spaces)