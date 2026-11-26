tags:: #math  #fourier 

# resources
intuition of fourier transform and derivation of equation: https://www.youtube.com/watch?v=spUNpyF58BY

FFT --> amplitude --> power: https://youtu.be/pfjiwxhqd1M?si=VsAf2Zi7BvcxzwMo&t=573
- note: for 1 D only

# what is it
fourier transform : transforms from space/time domain f(x,y) to frequency domain f(u,v)
- input: space or time domain
	- space or time vs function value
- output: frequency domain
	- amplitude vs. frequency

intuition
- if spikes at certain frequencies, very periodical data, little noise
# math intuition

signal on each res is measured by setting up a periodic function consisting of sines and cosines
- k = period of these sines and cosines
- k linked to the resolution (period k=1 corresponds to a sine wave that fits exactly once inside the frame of the image)

FT returns amplitudes for corresponding sin and cos waves that best fit pixels in one dimension
- sin and cos amplitudes combines into single complex number for convenience

# output of FFT

The output of the 2D FFT is a complex-valued 2D array.

by convention, center = zero frequency 
- average brightness of entire image
- aka. DC offset

Each point in this array corresponds to a specific spatial frequency $(k_x,k_y)$ and orientation within the original image.
- distance: farther from center --> higher frequency (sharper smaller details)
- angle from center: orientation of the patter

## Magnitude and phase 
Each element in this array is a complex number. This complex number encodes information about a specific spatial frequency and its orientation within the original image. A complex number has both :
- **magnitude/intensity** (representing the strength of that frequency component) :  It indicates the strength or prominence of each spatial frequency in the image, without considering their exact spatial positioning. High magnitudes at certain frequencies suggest strong patterns or textures at those scales.
- **phase** (representing its spatial position or shift).


# multi dimensional
For an N-D function $f(x,y,...)$, the Fourier transform $F(k_x,k_y, ...)$
- frequency k  has N components  $\vec k=(k_x,k_y,...)$, with magnitude k
- ie. image has 2D, so 2 k components

there are many combinations of → $k=(k_x,k_y,...)$ that represent the same resolution $k=|\vec k|$
- $k = \sqrt{k_x^2 + k_y^2 + ...}$

**wave vector** k is a vector representation of the spatial frequency:
- **magnitude** of the frequency (how fast oscillations occur in space)
- **direction** of wave propagation in space


## code

blog post: https://bertvandenbroucke.netlify.app/2019/05/24/computing-a-power-spectrum-in-python/

compute on n-dimensional array, computes FT in all directions (represented by wave vectors)
```
np.fft.fftn(image)
```
# spherical

for a function defined in spherical space, $f(\vec r)$
- where $\vec r$ is vector in spherical coordinates, $\vec r=(r,θ,ϕ)$
Fourier transform, $F_l^m (k)$
- k: Magnitude of the wavevector in 3D space
- m,l: angular components

## code

https://astro-informatics.github.io/s2fft/
1. 1D Fourier transform over longitude, for each latitudinal ring
2. projection onto the real polar-d functions

https://weatherbench2.readthedocs.io/en/latest/_autosummary/weatherbench2.derived_variables.ZonalEnergySpectrum.html#weatherbench2.derived_variables.ZonalEnergySpectrum

## 1D DFT for each lat rin

ith latitude ring:
- L = number of longitude samples
	- longitude(l), l = 0, …, L - 1
- f(l), l = 0,…, L - 1,  dataset values along a zonal circle of constant latitude
- circumference C(i) = C₀ cos(π latitude(i) / 180).

1-D discrete fourier transform (DFT):
- $F(k) = \frac 1 L \sum_l f(l) e^{-i2πkl/L}$
- k = 0, …, L // 2
- frequencies: f(k, i) = longitude(k) / (C(i) 360)
