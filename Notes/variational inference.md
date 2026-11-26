video for derivation of ELBO: https://www.youtube.com/watch?v=HxQ94L8n0vU
pdf explanation: https://www.cs.princeton.edu/courses/archive/fall11/cos597C/lectures/variational-inference-i.pdf
practical code: https://towardsdatascience.com/variational-inference-the-basics-f70ac511bcea


![[1_Xqna2KYL9cIprJ1TxXR36g.webp|white]]
# def 

traditional ML: loss $ℒ(Θ, X) = \ln p(X|Θ)$ to find one specific solution **$Θ$
- likelihood $P(X| \theta)$ = probability of observing the given data X, given **$Θ$ = 
- training:  adjust model’s params $Θ$ to maximize likelihood / minimize neg log-likelihood (loss)

**bayesian inference**
- use Bayes’ theorem to infer a range — a distribution — of solutions $Θ$, given the training set X
- $p(Θ|X) = p(X|Θ) . p(Θ) / p(X)$

options to solve:
- simulation (markov chain monte carlo)
- optimisation --> **variational inference**
	- **Generative model**: networks that perform variational inference

# intuition

look for a surrogate distribution $q[Θ|Φ(X)]$ that approximates _p_(**_Θ_**|**_X_**)
- similar but simpler
- try to make them similar by changing the values of $Φ$ 
- $Φ$ :  variational params for distribution of model params $p(\theta)$, such as mean/var

This is done by maximizing the evidence lower bound [[ELBO]]:
$ℒ(Φ) = E[\ln p(X, Θ) - \ln q(Θ|Φ)]$
- where E taken over _q_(_Θ|Φ_)

# training
reparam trick to get rid of E dependency on q

estimate ∇ℒ(Φ) with a batch $[Θ₁, Θ₂,..]$ ~ _q_(_Θ|Φ_)
# inference

generate synthetic data: x ~ p(x)

1. sample model param Θ using learned posterior q(Θ|X) that approximates p(Θ|X)
	- **_Θ ~_** _q_(**_Θ_**)
2. sample data
	- x ~ p(x|Θ)
