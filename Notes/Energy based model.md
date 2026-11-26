https://johfischer.com/2022/09/18/denoising-score-matching/

model the pdf directly in order to sample from this distribution (explicit generative models)

We can represent such a pdf with an energy-based model

 $$p_\theta (x)=\frac{e^{-f_\theta (x)}}{Z_\theta}$$


$\theta$ : learnable parameters of the model, 
$Z_\theta$ :  normalizing constant or partition function that ensures that ensures add pdf adds up to 1
$f_\theta(x)$ is the energy-function or unnormalized probability model, which is usually a deep neural network

# problem: Z is intractable

to convert model logits into exact probabilities 

The output of the energy-function or neural network $f_\theta(x)$ is easy to evaluate, however, in order to ensure that the pdf integrates to one, we need to find the normalizing constant $Z_\theta$ which is usually intractable 

requires integrating over the entire input space dx to normalize

# EBM
operating directly on the unnormalized energy surface $E_\theta(x)$


# other methods to sidestep bottleneck
- actually tractable for:
	- autoregressive language model : discrete vocabulary --> softmax gives probs over all values --> can compute $Z_\theta$
- other work around is [[ELBO]]
	- [[VAE]]: learns a lower bound on the log-likelihood of the data [[ELBO]]. By maximizing this lower bound, the VAE implicitly maximizes the likelihood of the data


Hence, score-based modeling by learning [[score function]]