Links::
Tags:: #autoencoder #MAE #generative #intro 


autoencoder
- train decoder, encoder - keep encoder for feature extraction
- additional training constraints to make representations more specific for downstream tasks
	- eg. spectral analysis to learn phase information
	- eg. k-means constraints
	- eg. adversarial learning to enhance representation
	- eg. graph learning to learn relationships between vars

denoising AE (DAE) - add noise to input, reconstruct clean

masked AE (MAE) - mask part of input and predict masked part (loss on masked part only)
- mask by timestep-wise (finegrained learning)
- segment-wise (trends) - learn semantics (phrases rather than words)
- variable-wise - handle missing data
- TARNet: masking strategy can change performance on diff tasks

 [[VAE]]
- good at sparse and irregular time series
- better interpretability