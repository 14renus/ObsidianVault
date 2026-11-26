# ICLR
focused on deep learning less theoretical
overview
- lots of AI vs ML
- define benchmarks 
- define intelligence
- chinese researchers
- less - consistency models, diffusion, flow matching
- more - LLMs, RL for LLMs
workshops
- foundational models for science
- very applied, specific problems

## CFG++ improve classifier free guidance for diffusion
in context for DDPM

#### def: [[Classifier guidance]]
combines the score estimate of a diffusion model with the gradient of an image classifier

requires training an image classifier separate from the diffusion model
#### def: classifier free guidance
when learning conditional distribution
learn network to predict noise conditioned on label c
jointly train a conditional and an unconditional diffusion model
#### approach
linear combo between conditional and non conditional
simple tweak but works better

# EGU
david impressions:
- AI less impressive except christian lessig
- lots of unets, deterministic forecasting
## fast scale adaptive and uncertainty aware downscaling of ESM fields with generative ML
downscaling with consistency model
train on ERA5, but generalized well

### def: consistency model
diffusion
after training, reverse step in one step - fast sampling process
### approach
train on ERA5, but generalized well
generalize to diff ESMs for precip downscaling
### critique
ground truth: bilinear interpolation
only compare to physics, no other ML methods like GANs

## learning physical contraints from data
alabaster white UK
## david: weather postprocessing w flow matching
flow matching - start with standard gaussian
can start with already ensemble from data

## global atmospheric data assimilation with multi modal masked auto-encoders
satellite images

big transformer in the middle 
MAE: 5 data sources, tokenize, sequence, reconstruct

impressed by scale - 5 data modalities

## christian lessig talks
just a fact of uncertain chaotic situation - normal that predictions are blurry
- normally focus on high frequency details
- pushed to generative modeling 
	- good for interpretability
	- can feedback autoregressively
deterministic weather forecasting models work better
- better model large scale patterns of atmosphere
- in line with archesweather - deterministic to model mean, diffusion for the residual

## predictability limit of the 2021 pacific northwest heatwave from deep-learning sensitivity analysis
- prompt engineering for init conditions

probably: more applicable for short term forecasts

ERA5-bis: using graphcast to backpropagate??
- but ML biases

# CI

## prithvi wxc
similar to atmorep
train on reanalysis
MAE

diff w atmorep
- cheaper attention - swin
- more recent
- have different ones - earth obs (satellite), wxc weather/climate
pretrain
- 2 timesteps as input
	- learns reconstruction and forecasting
downstream tasks
- better only 12hr forecast than pangu and graphcast - but also not fair not on ERA5

efficiency:
- Flash attention
- checkpointing

didn't use swin/transformers in a lot of applications

## benchmark for evaluating outputs of ESMs based on perceptual similarity metrics
Gabriele Accarino
second day 

take into account low and high freq features

*** looks differentiable and can be used in loss

similar to SSIM

Terra torch