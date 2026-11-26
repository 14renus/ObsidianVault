# Normalizing flows for simulation-based inference

18 sep 2024
[[Climate MOC]]
**Tags**:: #astrophysics #physics #ml #bayesian #normalizingflow
**Links**:: [[ML for bayesian inference in cosmology and beyond  (part 2)]]
Bruno Régaldo-Saint Blancard

cosmology: study of past of universe

window of early universe-cosmic microwave background (CMB)
- of the sky
galaxy large-scale structure: when you zoom out
- 3d positions of galaxies in space

### bayesian inference
$\theta$ is parameters you want to infer
x: observation
$x = f(\theta)$
if given x, what can you say about $\theta$?

to get idea of uncertainty, rather than just point inference
$p(\theta | x)$ ~ $p(x|\theta)  * p(\theta)$ 

where,
$p(\theta)$ - prior: prior info about parameters
- in this case, just give bounds, and uniform distro within bonds
$p(x|\theta)$ - likelihood
$p(\theta | x)$ - posterior


## summary of approach
1. simulation to generate x from different parameters 
2. generate training points $\theta$ and $x$
3. learn connection between params and x (learning mapping from theta to x)
4. apply this to observation x, and infer constraints on parameters

baseline:
- method wont learn likelihood from simulation
- but rather analytical (assume gaussian distribution)
## model likelihood
#### 1. simulation of galaxy structure
numerical model
- n-body simulation
- solve PDE - can do only on large scales, bc non linear on small scales
	- cannot have close formed formula
	- but can only simulate
- made independent of observations

simulation produces: position of points 
objective: 
- statistically consistent with real observation
- so not match deterministic position of points exactly but statistical properties are the same
#### 2. compute features x
get features x based on point clouds

using some type of convolution (wavelets) at different scales

now, you have simulation from theta to x
so you can generate pairs of training points: theta and x
supervised problem
## learn posterior w/ conditional normalizing flows


## 4. constraints with bispectrum and CNN




