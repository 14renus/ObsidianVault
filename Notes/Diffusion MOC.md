Tags:: #intro #generative 

Introduced in 2015: [[Deep unsupervised learning using nonequilibrium thermodynamics (Sohl et al, 2015)]]

[[Diffusion - learns conditional expectation]]

Diffusion models
- TODO generic from tutorial

Denoising Diffusion Models:
- now we just call them Diffusion models
- simply diffusion models (SDE) with Gaussian probability paths $p_t(·|z) = N (α_tz; {β_t}^2I_d$) [^1]
- early papers @hoDenoisingDiffusionProbabilistic2020,  @songGenerativeModelingEstimating2019 :
	- construct prob path with forward process (additive noise)
		- only converges when time t --> $\infty$ (never train on pure noise $p_{init}$)
		- prob path gives closed formulat (is simpler/more restrictive than forward process formulation) - we never actually simluate SDE forward process because too expensive while training so we need closed formula for $X_t | X$ anyways
	- inverted time convention
- network ${s^θ}_t$ essentially learns to predict the noise that was used to corrupt a data sample z


# Later formulations

Different formulations to learn the reverse process (denoising)
- [[Score-matching - Generative modeling by estimating gradients of the data distribution (Song et al 2019)]] @songGenerativeModelingEstimating2019  (Score-matching diffusion models)
	- used Langevin Dynamics to sample 
- [[DDPM (Denoising Diffusion Probabilistic Model) (Ho et al 2020)]]  @hoDenoisingDiffusionProbabilistic2020 
	- reparameterize ${s^θ}_t$ to noise predictor ${ε^θ}_t : R^d × [0, 1] → R^d$
	- network ${ε^θ}_t$ essentially learns to predict the noise that was used to corrupt a data sample z
- DDIM


##  connected score matching with diffusion
[[Score-matching - Generative modeling by estimating gradients of the data distribution (Song et al 2019)]] @songGenerativeModelingEstimating2019  (Score-matching diffusion models)
- use Langevin Dynamics to sample
- [guillaume slides](https://docs.google.com/presentation/d/1vt5V_KDhAkYkjAn0BOXZ4zMZYiNsVb6xw5mtKxOENOI/edit?slide=id.g32d35812bf5_0_0#slide=id.g32d35812bf5_0_0)

## connection with SDE
[[Score-based generative modeling through stochastic differential equations (Song et al, 2020)]]
- showed DDPM paper construction is approximation of time-continuous SDEs:
- SDE construction popular because it was considered mathematically "cleaner"
	- can use ODE/SED samplers - 


**TO learn** 
classifier free guidance
cfg++

recurrent interface networks - basis for chatgpt image gen 
- extension for perceivers
- mix w some latent diffusion 
- less sample complexity

# Sources

[^1]: MIT intro intro to diffusion and flow matching: https://diffusion.csail.mit.edu/docs/lecture-notes.pdf#page=6.35

[^2]: blog: [diffusion meets flow matching 2 sides of the same coin](https://diffusionflow.github.io/)

[^3] slides: 