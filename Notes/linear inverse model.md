**forward model**: predict obs 
**inverse model**: deduce underlying params (hidden) from observed data

assumes that the evolution of a state vector x (which could represent Sea Surface Temperature anomalies) is governed by a multivariate linear differential equation:

$$ \frac{dt}{dx​}=Lx+ξ $$

Where:

- x :  state vector of the system. (ie. SST)
	- To make this computationally efficient, the system is often projected onto a **lower-dimensional basis**, such as a few Empirical Orthogonal Functions (EOFs).[](http://rh/312360?content_ref=use+a+lower+dimensional+basis+eg+several+eofs+to+represent+the+ocean)
- L:  constant linear feedback matrix that captures the predictable, deterministic dynamics of the system. 
	- The model is called "inverse" because this L matrix is derived _inversely_ from the observed statistical covariance of historical data at different time lags.
- ξ : rapidly varying stochastic "white noise" 
	- accounts for all the unpredictable, non-linear, and small-scale processes not captured by L




[[NeuralGCM]]

