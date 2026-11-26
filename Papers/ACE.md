tags:: #climate #ml #atmosphere #climateemulation 
https://arxiv.org/pdf/2310.02074

specs:
- autoregressive ML
- 200M-param
- 100km res
- 6h res
- global
- atmospheric
- emulates -  NOAA's FV3GFS

method:
-  spherical fourier neural operators

requirements:
- stable for indefinite period
- realistic weather - cosvervation of mass, moisture, energy
- surface and top-of-atmosphere fluxes --> enable assessment of climate sensitivity and coupling with ocean

forcings (for atmosphere only model):
- SST (sea surface temp)
- solar radiation 

# previous methods
- [[ClimateBench]]: predict annual mean directly
	- but misses subannual variability - limited physical interpretability
- [[ClimaX]]: 14 or 30 day lead time
	- smooth predictions near climatological mean

# method
## dataset
didn't use ERA5 <-- limited:
- recent past
- model might not generalize to future
- not physically consistent (adjusted by obs)

NOAA's climate model FV3GFS:
- 11 member
	- 10 for training
	- 1 for validation
- 10-year simulations
- cubed-sphere grid

pre-processing:
- cubed-sphere geometry --> 1° Gaussian grid

## architecture
SFNO