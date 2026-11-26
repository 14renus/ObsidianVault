Link:: https://www.imsi.institute/videos/exploring-all-possible-climates-with-earth-system-emulation/
[[Duncan Watson-Parris]] , University of California, San Diego
Friday, March 31, 2023

Diff in ML for weather and climate
- climate has bounday conditions

Natural aerosol: 
- eg. sea salt particles, dust, smoke from natural wildfires, farms
- effect: cooling (reflect sunlight back into space)
- seeds for cloud droplets- water needs particle on which to condense
	- even further cooling

Intro: Climate models:
- discretization of the atmosphere
- integrate atmospheric flow, 
	- limited grid size to 10-100km
	- any processes smaller than that need to be parameterized

Forcing:
- change in energy balance at the top of the atmosphere, coming into and out of the earth
- uncertainty in effective radiative forcing (W/m^2)

Split of uncertainty:
- model uncertainty - climate models, diff parameterizations of subprocesses, etc
- scenario uncertainty - what we decide to do as humans
- variance - internal noise in the system

# Problem 
climate model $F(X, \theta) = Y$
- X: forcers
- $\theta$ : model params

would like to know params, given set of observations Y denoted $Y^0$
- $F^{-1}(Y^0) = \theta$

## Bayes formulation
we want the posterior probability : see [[Bayes]]

$$p(\theta | Y^0 ) = \frac{p(Y^0|\theta)p(\theta)}{p(Y^0)} $$

but intractable likelihood:
- no analytical form for $p(Y^0|\theta)$

## Likelihood free inference
cannot compute full likelihood but can approximate

### eg. Approximate Bayesian computation (ABC)
rejection sampling

1. draw $\theta$ from $p(\theta)$
2. calculate $F(\theta)$ to determine Y
3. accept if distance $(Y^0, Y) <= \epsilon$

repeat until you have a sufficient number of accepted θ∗ samples.
collection of accepted θ∗ values form the approximation of the posterior distribution 

Benefits
** avoids the _explicit calculation of the likelihood function itself_.

Cons:
- intractable with climate model bc computational
- so need emulator

closely related to MCMC

## emulator
use gaussian process to emulate climate model

distance function : take into account uncertainty due to emulator, etc.