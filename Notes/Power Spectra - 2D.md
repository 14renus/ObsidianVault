[[Math MOC]]
**Tags**:: #metrics #math #fourier 
**Links**::

blog post: https://bertvandenbroucke.netlify.app/2019/05/24/computing-a-power-spectrum-in-python/
# intuition
measure of the strength of the different features at the different resolutions

A large spread means a strong signal and hence a lot of variation on this scale

always compare to ground truth
- if ground truth has less drop off than prediction, predictions are too smooth
- vice versa, predictions is noisy
- large drop off from small to large frequencies - noisy data

1D, 2D or spherical - changes the way fourier transform is applied

# mathy explanation
For each resolution, it is defined as the _variance_ of the features on that resolution, i.e. how much total spread there is in values. 

[[Fourier transform]]

# 

## multi dimensional
since the function (image) has 2 dimensions, frequency k  has 2 components  $k=(k_x,k_y,...)$ 

there are many combinations of → $k=(k_x,k_y,...)$ that represent the same resolution $k=|\vec k|$
- $k = \sqrt{k_x^2 + k_y^2 + ...}$
- but usually function's properties are isotropic in k-space (e.g., no preferred direction in space)
- so just bin all values with the same $k$ together 
- and calculate the power = average power * bin volume

bin corresponds to an annular ring in k-space:
- collect all Fourier modes $\vec k$ that fall within a small shell of thickness Δk at radius k in k-space
- 2D: its area increases linearly with k, as $Volume=πk_1^2 - \pi k_2^2$
# definitions

**period** (T): time per cycle 
**frequency**: cycles per unit distance
- 1/T

**amplitude** (A): strength or intensity of wave (max peak height on time vs. intensity graph)
**power**: 
- energy is stored in the oscillations of the wave
- $A^2 / 2$

**wave vector**: vector used to describe a wave
- $k=(k_x,k_y,...)$
- has magnitude and direction
**wavenumber** (unitless): spatial frequency of wave 
- number of full wave cycles in the full space (ie. world grid)
- umber of complete wave cycles that fit across the entire spatial grid (the image).

**wavelength**: distance between peaks
- inversely proportional to wavenumber/frequency

# implementations

weather bench 2: zonal spectral density
https://github.com/google-research/weatherbench2/blob/main/weatherbench2/derived_variables.py#L532

