# bayesian source separation

18 sep 2024
[[Climate MOC]]
**Tags**:: #astrophysics #physics #ml #bayesian 
Links:: [[ML for bayesian inference in cosmology and beyond (part 1)]]
Bruno Régaldo-Saint Blancard

# 
Diffusion to denoise cosmic microwave background of universe
- diffusion models to clean CMB sky

deterministic denoising model: learn to minimize mse - learn posterior mean (power spectra to low and smaller scales)

source

two statistical problems
1. need dust emission model
2. need source-separation method, disentangle x and $\epsilon$
	- we observe y = x + $\epsilon$
	- y: observation
	- $\epsilon$: source = CMB (clean view of sky)
	- x: dust

diffusion problem
- assume gaussian distribution (with complicated covariance - diagonal in fourier space) of CMB
- dust x (time=0) --> cmb $\epsilon$ (time=1)
	- forward SDE: corrupt dust with CMB
- source separation = solving backward SDE

inference
- start from intermediate step
	- y is sample from intermediate step
- solve backward SDE starting from y: sample from p(x|y, $\phi$)

$\phi$: cosmic params