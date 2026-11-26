[[Climate MOC]]
**Tags**:: #remotesensing #kayrros #superresolution 
**Links**::
Jeremy Anger
16 sep 2024

Kayrros & centre borelli

Sentinel 2
- 13 bands
- 4 bands: 10m / pixel, 6 bands: 20m / pixel
- different levels for different level of pre-processing
	- level-1c: available for public
	- level-2a: scene classification, atmospheric correction

Previous projects
1. optimization-based multi-frame super resolution
	- skysat (15 images of a single scene)
2. unsupervised
	- multi-frame super resolution  but keep reference frame apart
	- model output, downsample, and compare with low-res ref frame to compute loss
3. extend to sentinel 2
	- found additional low-res samples in L1b product
	- single image super-resolution
1. now extend to L1C

Data
- get pixels not used in creating l1c product (overlapping pixels that were discarded) 
- use as ref image
Model
- input: L1C\
- model output: L1C at 5m
- model reconstruction, un-othorectified reconstruction - to produce image to compare with target
- target: L1B
architecture
- convolution (across all channels)
- upsampling

how to you validate super resolution? golden ground truth?
- check quantitatively on google earth (lol)
- venus satellite - acquisition at same time of sentinel 2, diff view point, 5m per pixel (except bands 11 and 12)
issues
- very bright reflectance spots in some bands, contaminate other bands

