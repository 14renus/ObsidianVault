# stochastic process
have to generalize to infinite noise levels $\sigma_i$, with infinite noised datasets $p_{\sigma_i} (x)$
- t is continuous param param between 0...T
- $p_t (x)$ : data density at continuous noise level parameterized by t
	- when t=0, $p_0(x) = p(x)$
	- when t=T, $p_T(x) is gaussian dist

stochastic process:
- collection of infinite number of random variables
	- random variables are indexed by the continuous param t ${x_t}$ where $t \epsilon [0,T]$
- each random var $x_t$ has corresponding probability density $p_x(t)$
- prob distribution over space of paths
deterministic process:
- fixed trajectory that the process follows

# SDE
stochastic process can be modeled as SDE

stochastic differential equation (SDE):
- ODE +  one additional stochastic term

forward SDE: continuous noising of the sample
- original data distribution --> fully noised distribution (gaussian)

reverse SDE: 
- start from guassian process
- analytical form (closed form) depends on 
	- score function of noisy data density $p_t(x)$ 
	- noise term

train time conditioned score model (conditioned on t)
- $s_{\theta} (x,t)$ 
- output ~ $\nabla_x \log p_t(x)$
	- at data density at time t


use any SDE solver like Euler's