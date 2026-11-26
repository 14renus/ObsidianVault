Tags:: #ml #generative #intro  #scorematching 
Links:: [[Diffusion MOC]]

*Song and Ermon. Neurips 2019*, Generative modeling by estimating gradients of the data distribution
- Noise conditional score model approach

https://www.youtube.com/watch?v=wMmqCMwuM2Q  (score-based generative models)
- based on [[score function]]

# based on [[score function]]

Goal of a generative model:
- minimize distance between $p_{data}$ and $p_{\theta}$ (model distribution)

Alternative to modeling $p(x)$ directly like [[VAE]] [[Autoencoder]] [[Normalizing flow]]
- when modeling p(x) directly - turn output f(x) of nn into positive prob value, given input high dimensional value x
- take exponent $e^{f(x)}$
- then divide by normalizing constant $Z_{\theta}$ 
	- which is the integral for all values of x:  $\int e^{f(x)} dx$ 
- however this integral is intractable for complex distributions (unlike normal distribution)

advantages of modeling score $\nabla_x p(x)$ vs. $p(x)$
- bypass need for normalizing constant 
- generative power
	- can directly generate samples - better than GANs
	- controllable
- accurate probability evaluation
	- better estimation of data probability

# formulation

given: data points samples $x_1, x_2,...$ from underlying data distribution  $p_{data} (x)$
goal: $\nabla_x \log p_{data} (x)$
score model output: $s_{\theta} (x)$ 
- which aims to approximate true data score $\nabla_x \log p_{data} (x)$
- takes d dim data and outputs d dim data
# loss function (score-matching)

model objective: compare 2 vector fields of scores 
- between true data $\nabla_x \log p_{data} (x)$ and model output $s_{\theta} (x)$ 


fisher divergence objective: 
- euclidian distance between data score and model score, averaged over samples from data distribution
- however don't know underlying data score  $\nabla_x \log p_{data} (x)$ - only given data points sampled from underlying distribution

## score matching

score-matching function (Hyvarinen 2005)
- convert fisher divergence using integration of parts
- equivalent up to a constant - so optimum is still the same
- but not scalable for deep network for high d data
	- due to trace of jacobian of $s_{\theta} (x)$ 

## sliced score matching
sliced Fisher divergence
- 1-D problems is easier
- randomly project score vectors onto 1-D vector v

sliced score matching 
- integration by parts of sliced Fisher divergence
## denoising score matching (Vincent 2011)
to help compute trace of jacobian term, add noise

add additional noise to input x  --> noisy term $\tilde x$
- using perturbation kernel $q_\sigma(\tilde x|x)$

model: estimate distribution of noisy $\tilde x$ ie. $q_\sigma(\tilde x|x)$ rather than noise-free $x$ ie. $p(x)$

cannot estimate score of noise-free distribution

# inference - sampling new data points

theory: follow score to find optimal x vector
- but if follow exactly, will collapse onto one point

idea: follow noisy version of score function - called Langevin dynamics
- inject gaussian noise into score function

## Langevin dynamics
sample from some density p(x) using only the score function, gradient $\nabla_x \log p(x)$

1. init sample $x^0$ from some prior distribution (ie. uniform, gaussian)
2. repeat following for time steps t <- 1,...,T
	- init random vector $z^t$ from gaussian
	- update $x^t$ with gradient and the noise z
		-  $x^t = x^{t-1} + \frac {\epsilon}2 \nabla_x \log p(x^{t-1}) + \sqrt \epsilon z^t$ 
	- if step size $\epsilon$ close to 0 and T -> $\inf$, then guaranteed $x^T$ ~ $p(x)$
		- theoretically takes infinite time to reach the true distribution and it's convergence depends on proper choice of $\sigma$, a tiny number that acts like step size

## con

Langevin Dynamics has trouble navigating low-density regions in score function
because score function is very accurate in high density regions
- because by definition, it's where it saw a lot of data

# improve generation - noise conditional score model
intuition: need to increase density of data in low density regions, so model can train better
## 1. add noise to input (naive)
perturb data points to everywhere in the space --> low density regions become smaller --> estimated score function become more accurate everywhere in the space

con: noised data densities are not longer good approx of true data density

## 2. sequence of noise levels (better)
multiple noised datasets with varying degrees of noised densities $p_{\sigma_i}(x)$
- gaussian mean 0
- increasing standard deviation $\sigma_i$ (noise level) 

naive approach: learn separate models for each separate noised dataset
scalable approach: noise conditional score model
- simple modification to score model
- noise level $\sigma_i$ as 1 additional input dimension
- expected output: score function of the data density perturbed with noise level $\sigma_i$

loss:
- match score function $p_{\sigma_i}(x)$ and model output
- weighting scheme $\lambda (\sigma_i)$ to weight loss from different noise levels - empirical or from analysis

## Annealed Langevin Dynamics
sampling (inference)
- sample from score model with biggest perturbation noise
- then use to init sample from next score model with second biggest perturbation noise

# Dataset
CIFAR-10 important benchmark for generative models
metrics: inception score and FID

first time method outperformed inception than GANs

# Conditional inference
[[Diffusion - score based classifier guidance (conditional score based modeling)]] - use same unconditional score model for different tasks that rely on conditional inference such as image generation (from text), inpainting, colorization