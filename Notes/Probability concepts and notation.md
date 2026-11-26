Tags:: #probability #math 

# Normal distribution

$N(z∣μ,\text{diag}(σ^2))$ represents a multivariate normal (Gaussian) distribution, where:

- $z$  is a random vector (the variable of interest),
- $\mu$ is the mean vector (the expected value of $z$),
- $\text{diag}(σ^2)$ is a diagonal covariance matrix, meaning that the variables in the vector $z$ are independent of each other, and the variance of each variable is specified by the corresponding entry on the diagonal of the matrix.
# Marginal probability of x
probability distribution of x when considering the distribution of a joint random variable

discrete: $p(x)=\sum_{z}p(x,z)$
continuous: $p(x)=∫p(x,z)dz$

# Expectation wrt probability distribution
Taking the **expectation of a log probability** with respect to a probability distribution:
- means you're computing the average value of the log probability across all possible values of a random variable
- where each value is weighted by its probability under the given distribution.
- other words:
	- This means you're computing the average value of log ⁡p(x) across all possible values of x, but instead of each value being equally weighted, you're weighting them according to how probable they are under q(x)

$$E_{q(x)}​[\text{log }p(x)]=∫q(x)\text{ log }p(x)dx$$

# Dirac delta function
δ(x−c): 
- is zero everywhere except at x=c, where it is infinite
- its integral over all x is equal to 1
- can be thought of as a way to "pinpoint" the exact location of x=c.