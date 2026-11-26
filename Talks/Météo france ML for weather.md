[[Laure Raynaud]], Météo-France
Séminaire IPSL, 11 June 2025

more weather than climate

AI applications
- treatment of images
	- super-resolution
	- calibration
	- data assimilation
	- structure detection - 
- predictions
	- replace completely models
	- hybrid models

## Detect extreme events

### Estimate precipitation with satellite (ESPRESSO)
Radar coverage is low

U-Net
- light frugal model, < 1M params
- cheap CPU inference

### Snow detection with webcams

real-time observation

classification: snow, no snow, increase/decrease between 2 images

ResNet50
- semi-supervised
- learning-to-rank
### Severe thunderstorms detection in forecasts
(structure detection)
- visualisation for forecasters instead of manual detection

based on Arome (climate model 1km res from météo-france) :
- deterministic and ensemble forecasts

semantic segmentation
- U-Net
- CPU cluster, light model

similar approaches for tropical cyclines, weather fronts, supercells thunderstorms
### Predict urban heat island
superresolution - refine course temp prediction over cities (eg. Paris)
- 5km to 300m

similar approaches to climate simulations

deep learning
- U-Net

## Weather forecasts
2 branches
- Hybrid Physics/ML: paramaterization
- Pure ML: 

Big companies:
- [[Gencast and Graphcast by Rémi Lam]]
- [[PanguWeather]]
### high-res regional forecasting
météo-france 

integration of boundary forecasting - open question how to do this better

GNN with refined mesh over France

### generative modeling
 generative models
	- uncertainty estimation
	- realism (sharpness): detect structures/events etc.

GenCast
Diffusion-LAM
ArchesWeatherGen
AIFS-CRPS: ensemble modeling with CRPS loss function

## Next steps
- extended range prediction
- interpretable ML - does it learn the physics?
- learning from heterogeneous observations
	- one of the biggest challenges - bypass need for re-analysis
	- different temporal, spatial, format, quality
		- encoder for each type of observation
- extreme events: 
	- cyclone
	- droughts
	- cold
- foundation models
- coupled systems

### learn from obs

Deep Learning for Day forecasts from Sparse Observations
GraphDOP (ECMWF)

Aardvark Weather (2024): End-to-end data-driven 
- ViT backbone of encoder and processor

### foundation models

Aurora (May 2025)
- weather, ocean waves, air pollution
- backbone transformer, encoder decoder
Weather Generator (2025-2029)
- builds on [[AtmoRep]] (Lessig)
- from weather, similation, observation
- downstream tasks
	- energy
	- health
	- weather prediction

## Cross-cutting challenges

physical consistency: how to enforce/measure
- why?
	- enhance representation
	- improve interpretability - eh. ID dynamical structures 
	- generalize outside training set
- analysis
	- On some limitations of current ML Weather Prediction Models (Bonavita)
	- Are weather models learning atmospheric physics? A senseitivy analysis of cyclone Xynthia (Baño-Medina)
		- pangu weather, graph cast work pas mal
- how?
	- hard constraints
		- hybrid emulator, downscaling, correct model error
	- soft constraints
		- loss
	- nudging

generalization: OOD (rep of extreme events)

optimization and frugal AI

explainable AI (XAI)
- finding the right XAI method: guide for evaluation and ranking of explainable AI methods in Climate Science @bommerFindingRightXAI2024 
- @yangInterpretableMachineLearning2024 
