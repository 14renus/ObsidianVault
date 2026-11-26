measures distance between distributions

- by comparing the mean and standard deviation of the deepest layer in the inceptionv3.

# 1. pass  images through  inception model

Similar to [[Inception score (IS)]], FID also uses pre-trained inceptionv3 network.

pass through both generated and real images (groundtruth)

# 2. fit gaussian 

# 3. Fréchet distance between two multivariate Gaussians

comparing the mean and standard deviation of the deepest layer in the inceptionv3.

squared 2-[[Wassertein Distance]]  between two fitted Gaussians:

FID(pθ , pdata) = ∥μX − μY ∥2 + tr(ΣX + ΣY − 2(ΣY ΣX )1/2)

why? efficient computation: 
- way to bypass the high computational and statistical complexity of a direct, sample-based Wasserstein distance by using a Gaussian approximation.