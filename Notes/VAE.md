[[ML MOC]]
Tags:: #generative #intro #autoencoder
Links:: [[KL Divergence]] [[Probability concepts and notation]]
From:  [[Tutorial on Diffusion Models for Imaging and Vision.pdf]] (https://arxiv.org/pdf/2403.18103)

## Probability terms

$x$: input
$z$: latent variable
$\hat{x}$: output reconstructed

$p(x)$:  true distribution of data x
- never known - if we did know, we can just draw a sample x that maximizes $\log p(x)$
$p(z)$: (prior?) distribution of the latent variable. 
- **assumed**: typically, we make it a zero-mean unit-variance Gaussian
$p(z|x)$: likelihood z given x, associated with **encoder**
- encoder network outputs parameters of the approximate posterior $q(z∣x)$
- learned from data
$p(x|z)$: posterior probability of getting x given z, associated with **decoder**
- return a sample x which is drawn from pX|Z
- learned from data

Approximations of likelihood with $q_φ(z|x)$ 
Encoder network parameterized by φ, outputs mean and variance: 
$$
\displaylines{
(μ, σ^2) = EncoderNetwork_φ(x) \\
q_φ(z|x) = N (z | μ, diag(σ^2)
}
$$
($diag(σ^2)$ is a diagonal covariance matrix, meaning that the variables in the vector z are independent of each other)

Similarly, approximations of posterior with $p_θ (x|z)$
Decoder network parameterized by θ:
$$
\displaylines{
f_θ (z) = DecoderNetwork_θ (z) \\
p_θ (x|z) = N (x | f_θ (z), σ^2_{dec}I)
}
$$
where $σ_{dec}$ is a hyper parameter that can be pre-determined or it can be learned
## Loss function

[[ELBO]] (x) function is a lower bound for prior distribution,  log p(x)
so if we maximize ELBO(x), we can maximize p(x)

$$ELBO(x) = E_{q_φ (z|x)}[\log p_θ (x|z) ] + D_{KL} (qφ(z|x) ∥ p(z)) $$
2 terms in ELBO:
1. **reconstruction**:  first term is how good decoder is
	- we want to maximize $\log p_θ (x|z)$
	- expectation here is taken with respect to the samples z:
		- samples z are used to assess the quality of the decoder
		- so, z needs to be sampled from $q_φ(z|x)$
	- averaging the log-likelihood $\log⁡ p_θ(x∣z)$ over the different possible values of z, where each z is weighted by how likely it is under the distribution $q_\phi(z \mid x)$
2. **prior matching**: second term is how good encoder is
	- We want the encoder to turn x into a latent vector z such that the latent vector will follow our choice of distribution, e.g., z ∼ N (0, I).

## optimization
find params $(φ, θ)$ to maximize p(x). but since p(x) not accessible, maximize lower bound ELBO:
$$
(φ, θ) = argmax_{φ,θ} \sum_{x∈X} ELBO(x)
$$
math to show:
- first term = mse reconstruction loss
	- assumption: decoder outputs a Gaussian distribution with a fixed variance σ2 (which is often set to a small constant or even a learnable parameter)
	- negative log-likelihood of a data point x simplifies to a form that is proportional to MSE
- second term = KL divergence formula



## inference
- drop the encoder and only keep the decoder
- pick a random latent vector $z ∈ R^d$
-  generate a new image $x = f_θ (z)$



con: VAEs have intractable marginal likelihoods
- marginal likelihood p(x) requires the model to explain x by **averaging over all possible causes z**
- 