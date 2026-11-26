Tags:: #generative 

gilles loupe
Sep 27, 2024

score-based data assimilation

goal:
- input: noisy observation y 
- remove noise  --> clean image x
	- more like distribution: because there might be several options for x

observation model: 
- collect noisy raw data y
- usually have idea of how raw data can be transformed to data you record
- $\theta$ --> physical model --> $x$ --> observation model --> y
	- good understanding of $\theta$ - params that physics theories depend on
	- and good understanding of observational instrument

formal statement

estimate latent state x
p(x|y) = p(y|x) p(x) / p(y)

- p(y|x) = instrument
- p(x): prior of latent var x (given)
- p(y): marginal density of estimations


simulation based inference: derive posterior distribution
simulator


## option 1: density estimator
conditional density estimator q(x|y): use NN to estimate directly posterior
- can maximize E_... [log(x|y)]

problems: 
- neural density estimators like conditional normalizing flows: don't scale to high dimensions
- needs paired data (x,y)

## option 2: score-based gen models
pros:
+ can model high D distribution
+ can train without paired dataset

### intro
samples x ~ p(x)

steps
1. perturbed by forward SDE - add gaussian noise
	- $p(x_t | x)$ = N ()
2. reverse process: reverse time SDE 
	- can be found analytically
	- can use equation to simulate data
	- sample from gaussian distribution, and go back through time
	- will be samples as if they were drawn from og dist x

can approx score function reverse SDE with NN
- train NN to take as input noisy image $x_t$ + timestep $t$, train to recover x
- minimize sq error 
- expectation over timesteps t, $p(x_t | x)$

### sci application option 1
make conditional

instead of just noisy $x_t$ and t, take additional input on y
need pair of x and y - use observation model to sample y and create pairs

### option 2
only need score of posterior
use bayes rule - can rewrite in terms of score of prior p(x) and score of p(y|x_t) 
- score $p(y|x_t)$ - not completely observation model since obs model takes in x, but can approximate


# how  to estimate score of $p(y|x_t)$
integral of $p(y|x) * p(x|x_t) dx_t$
marginalize out $x_t$

options:
- DPS
	- issues with estimated covariance
- SDA
- MMPS


## application to data assimilation
dynamic - changes over time
