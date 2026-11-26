[[ML MOC]]
Tags:: #generative #ml #intro 
Links:: [[Tutorial on Diffusion Models for Imaging and Vision.pdf]]  (https://arxiv.org/pdf/2403.18103)
[[SSL for time series survey]] (https://ieeexplore.ieee.org/abstract/document/10496248)
Published: 2020
Sep 27 2024

*J. Ho, A. Jain and P. Abbeel, "Denoising diffusion probabilistic models", _Proc. Adv. Neural Inf. Process. Syst._, pp. 6840-6851, 2020.*

One of many different formulations to learn the reverse process of [[Score-matching - Generative modeling by estimating gradients of the data distribution (Song et al 2019)]]

Difference with VAE:
- incremental
- one step: latent distribution p(z) directly to source distribution p(x)

# Transitions (blocks)
sequence of variables $x_0, . . . , x_T$
- markov chain dependency

$x_0$: original image (equivalent to x in VAE)
$x_T$: latent variable (equivalent to z in VAE)
- we choose $x_T ∼ N (0, I)$ for simplicity, tractability, and computational efficiency
$x_1, . . . , x_{T −1}$: intermediate states. 
- also the latent variables, but they are not white Gaussian

## Transitions are gaussian
- posterior $p(x|z)$ will remain a Gaussian if the likelihood $p(z|x)$ and  prior $p(z)$ are
both Gaussians
- Therefore, if each transitional distributions above are Gaussian, the joint distribution is also a Gaussian
- transition distributions $p(x_t|x_{t+1})$ and $p(x_t|x_{t−1})$ are not accessible (??? don't we define forward process), but we can approximate them by Gaussians

## Forward 
- resembles encoder
- with approximated joint distribution $q_φ(x0:T)$ = $\prod q(x_t|x_{t-1})$
- from $x_0$ to $x_T$

Define:
$$ q_ϕ(x_t|x_{t−1}) = N(x_t | √(α_t) x_{t−1}, (1 − α_t)I)  $$
* $N(x_t | ax_{t−1}, b^2I)$: choose scalars a and b such that the distribution of $x_t$ will become N(0, I)
* can replace $α$ by $α_t$, if you prefer a noise schedule
## Reverse 
- resembles decoder 
- with approximated join distribution $p_θ (x0:T )$
	- $θ$ is model parameters
	- 
- from $x_T$ to $x_0$

# Loss function
Goal: train parameters $\theta$ to match actual reverse process - minimize [[KL Divergence]] between 2 joint distributions: $$KL(  q_φ(x0:T) ||  p_θ (x0:T ) )$$

[[ELBO]] (X) function

3 terms (below)
## Reconstruction
how good initial block is
$$ E_{q_ϕ(x_1|x_0)} [log p_θ(x_0|x_1)]$$
- how good network recovers $x_0$ from the latent variable $x_1$
- expectation is taken with respect to the samples drawn from $q_ϕ(x_1|x_0)$, since that is the distribution that generates $x_1$
## Prior matching
how good last block is

$$_−E_{q_ϕ(x_{T−1}|x_0)} [ D_{KL}(q_ϕ(x_T|x_{T−1})∥p(x_T)) ]$$
- assume that $p(x_T) = N(0, I)$
- want $q_ϕ (x_T|x_{T−1})$ to be as close to $N(0, I)$ as possible --> use _KL divergence_

convert to condition on $x_0$ to remove dep on $x_{t-1}$ (remove expectation over prob of $x_{T-1}$):
$$D_{KL} (q_ϕ(x_T|x_0)∥p(x_T))$$

## Consistency
how good transition blocks are





# Distribution of the Reverse Process

# Noise schedule


proof for why we scale $x_{t-1}$ by $\sqrt{1-\beta_t}$ : https://stats.stackexchange.com/questions/600127/purpose-of-scaling-mean-by-sqrt1-beta-t-in-forward-diffusion-process
- scaling factor is needed just to avoid making the variance "explode".

# Training 


# inference
