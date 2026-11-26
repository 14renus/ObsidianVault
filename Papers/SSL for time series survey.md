Links:: https://ieeexplore.ieee.org/abstract/document/10496248 (Oct 2024)
Tags:: #timeseries #autoencoder #generative #ssl
Notes taken: 7 Nov 2024

def time series:
- univariate time series: ordered sequence of observations of same var
- multivariate time series
- multiple multivariate time series: distinct sets suc as data from different cities

3 categories: generative-based, contrastive-based, and adversarial-based

# generative-based

autoregressive-based forecasting
- predict future time windows, or relationships between time windows

[[Autoencoder]]-based reconstruction

[[Score-matching - Generative modeling by estimating gradients of the data distribution (Song et al 2019)]]-based generation
- powerful generating ability

# contrastive-based
learn data representative by contrasting between pos and neg examples

challenges
1. sampling bias: choosing pos and neg samples
2. representation bias: representations relate to downstream task

sampling contrast
- assume 2 neighboring time windows or timestamps are similar
- TNC: handle sampling bias

prediction contrast
- predict target (future) from context (present)
- CPC proposes InfoNCE loss
	- pos samples from $p(x_{t+k} | x_t)$ ,  neg samples from $p(x_{t+k})$ 
	- preserve mutual information between $x_{t+k}$ and $x_t$

augmentation contrast
- generate different views of input - learn representations by maximizing similarity of views from same sample
- augmentation in time and frequency domain (fourier transform)
	- time domain: dropout certain timestamps, jitter, mixup
	- freq domain: freq perturbations (phase shift, amplitude changes)
- multi-view variance
	- across space, time, patient (in case of medical), domain (diff device, settings)

prototype contrast
- encourage samples to present cluster friendly distribution - cluster contraints
	- rather than just encourage samples to form uniform distribution
- cluster-level triplet loss - distance between anchor and multiple pos examples, and between neg samples

expert knowledge contrast
- incorporate expert prior knowledge to guide model training
- eg. DTW (dynamic time warping) as measure of similarity
- ExpCLR - continuous distance (rather than 0 or 1) to better represent relationship between samples

# adversarial-based methods
GANs 

time series generation 
- generate completely new time series

time series imputation
- fill in missing values

auxiliary representation enhancement
- added as aux loss to basic learning objective

# applications and datasets
anomaly detection: id outlier time points or sequences
- SSL method: autoregressive-based forecasting and AE-based reconstruction
- assume anomalous sequences are not predictable
- also adversarial SSL to amplify difference
forecasting
- SSL method: autoregressive-based forecasting - resembles task
- also adversarial SSL for better handling missing values
classification and clustering
- SSL method: contrastive-based
- also adversarial SSL (or prob generative AI?) for fake sample generation


discussion
- data augmentation - performance changes based on evaluation method - need benchmark
- inductive bias - take advantage of seasonal, periodic, trend, and frequency domain
- 