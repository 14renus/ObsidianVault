#ssl #satellite #remotesensing 

[[Loïc Landrieu]], ENPC
23 May 2025

for france

# Tasks
## canopy height estimation 
why? (carbon) biomass estimation
data: from cheap satellite (1.5m) vs LiDAR

[[OpenCanopy]]: first open dataset map sat with LiDAR [CVPR2025]
- foundational models don't perform well out of the box

infrared channel - probably important
- model trained on natural images didnt perform well
- worked well: force band, train on ImageNet

## monitor forest disturbance 
disturbance disease, human, etc.)
- tree level deforestation

## historical maps
weakly supervised

## crop type mapping
why? 
- subsidies allocation (gov money allocation) - fraud ("misclick") verification
- yield optimization (realtime updates of crop health)
- food security

task
- segment agricultural parcels
	- instance
	- need high temporal resolution

## land use classification
why?
- soil artificialization/urban sprawl - monitor not making more urban area

task
- need high spatial res
- semantic segmentation
- diff w natural image
	- larger images, different perspective

## archaeological mapping
- detect historical artifacts (buried) from LiDAR scans

task
- automatic segementation
	- too long to do by hand

input:
- rgb
- 3d point clouds, remove trees

## global visual geolation
why? geo intelligence, journalism

task: detect location from images, probabilistic geolocation

model: conditional flow matching (rumanian)
- start w uniform distribution on global
- on s2 (2d sphere in 3d)
- could not do diffusion: could not generate uniform on s2

eval:
- metric: negative log likelihood, with true location
- model produce distribution: solve ODE, sample everywhere and give likelihood

Dufor, Picard, Kalogeiton, Landrieu CVPR 2025


# SITS (sat image time series)

diff with natural image
- size: larger images (sentinel), or small with more interesting spectral or temporal dim
- pixel resolution: cm/mm to dm/km
- spectral: RGB vs 100s bands
- temporal: sampling is irregular 
	- RNN to transformer (smart pos encoding)
		- days vs thermal time (for plants)

# Multi modal SSL
OmniSat (MAE), AnySat (JEPA)

LVM: generalizable, robust to domain shift
- large dataset, large model
- but also need diverse dataset (like dinov2)
	- hard with EO to merge datasets (earth obs), diff res, sensor scale,

modes
- sensors, resolution, scales, datasets
goal
- generalize to unseen sensors
- downstream tasks
- linear probing: rich features to simple readouts
- mix datasets automatically

cross-modal alignment
- pixel-level aligment
- representation on same pixel should be close 
- MAE
	- tokenize modality each separately
	- combiner
		- cross attention across token embeddings of different modalities
	- patch reconstruction loss


good pretraining even with fintune on one modality

problems:
- robustness: pixels different over seasons, clouds
- restricted to one patch size

JEPA
- student learn to predict teacher embeddings




question
- why restricted patch size
- jepa why 



