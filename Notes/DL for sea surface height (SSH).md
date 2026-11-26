theo these (anethase)
10/1/2024

Tags:: #climate #ocean

swath interpolation - spatio temporal

- duacs linear optimal interpolation



idea:
- use SST info to reconstruct SSH (mutli variate reconstruction)
	- SST - higher resolution observations
	- both SSH and SST physically related to current

downscaling / super-resolution
- eg. Forward operator F = average pooling
interpolation / inpainting

problem:
- no groundtruth - clean X
- only obervations. - Y

solution 1: simulation-based: simulation from numerical model
- emulate forward operator to generate observations F(X) + noise = Y
- supervised learning
- con
	- diff between distribution between simulation and observations

solution 2: observation-based
- self supervised 
	- estimate X (X hat) --> forward operator --> Y hat --> loss between Y and Y hat

## downscaling

architecture:
- subpixel convolution - for upsampling
	- but produces artifacts
	- but can fix with initialization
- residual connections


limitations
- decimator (forward operator) is not realisitic - avg pooling
	- DUACS model errors hard to model
- SST obs are noisy
- NATL60 simulation is computational - limited groudtruth

## interpolation

spatiotemporal
unsupervised
- y -> x hat -> y hat -> loss between y and y hat
- extra masking in y input - to avoid model just copying y to output

attention based encoder decoder (abed)

