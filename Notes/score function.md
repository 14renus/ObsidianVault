names: score function (aka. stein score function or score)

Tags:: #generative #math #intro 
Links:: [[Score-matching - Generative modeling by estimating gradients of the data distribution (Song et al 2019)]]
https://www.youtube.com/watch?v=wMmqCMwuM2Q

intuition and visualizations: https://johfischer.com/2022/09/18/denoising-score-matching/

purpose: 
- circumvents need for normalizing term in [[Energy based model]]
- if model pdf directly with energy based model
- in order to ensure that the pdf integrates to one, we need to find the normalizing constant $Z_\theta$

definition
- gradient of log probability density function $p(x)$ = $\nabla_x p(x)$
	- take with respect to x (not any model param $\theta$)
- can use to compute $p(x)$ w integrals, and vice versa can take derivative of $p(x)$ to get $\nabla_x p(x)$
	- but $\nabla_x p(x)$ is much easier to work with computationally

intuition:
- Intuitively, given an arbitrary point $x$, the score at this point tells us in which direction we would need to move to get to a higher density region

