clement brochet 
thesis defense
15 nov 2024

ensemble - estimate distribution of probable trajectories

AROME - model meteo france
- region: france and around
- res: 1.3 km
PEARO - ensemble predictions of AROME
- uncertainty in init conditions, surface borders, model params, 
- only had 16 members

problem:
- how to add members (sampling of PEARO)
	- keep bias low
	- improve prediction of extreme events
- at low cost
- impose physical contraint on added members

method:
- gen modeling - GAN

intro to gen modeling
- argmax log(p(x))
sampling 
- easy to sample from normal distribution, latent variable z
GANs
- 2 models: generator and discriminator
- gen: given latent noise z, generate sample
- discriminator: scores gen output, prob of real image
style gan 2
- hierarchical generation - low to high resolution
- noise Z -> (f(z)) --> latent W
- W 

dataset
- temp, u v wind, rain rate precipitation

method to add members:
- train conditional style gan on data
- invert PEARO members -> get latent W vectors
- sampling new members:
	- linear combination of W vector + random W 
	- constants tuned on validation set

compare
- 16 PEARO members
- 16 inversed members
- more members

eval:
- bias of mean (~RMSE of ens mean)
- brier score
- error on diff quantiles

precipitation
- sparse - log scale
- preferential sampling

