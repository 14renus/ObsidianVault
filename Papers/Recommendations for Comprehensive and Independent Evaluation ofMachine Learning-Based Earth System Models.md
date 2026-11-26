Tags:: #climate #climateemulation #ml #intro #physics 
https://arxiv.org/pdf/2410.19882

# Motivation
## ML models

 Modeling the Earth system (ESM) harder than weather forecasting:
 - no historical observations for future states

Need eval: build evidence of their consistency with the physical system, given no physical constraints
- need confidence that ESMs can do more than align with past observations

Hypo: already beat weather, now [[Pushing the frontiers in climate modelling and analysis with machine learning]]

** ML-based models could be more skillful than physics-based models because of direct training on observations

Pros:
+ fast and cheap -> more ensembles -> 
	+ uncertainty quantification
	+ extreme events/tails
	+ to increase signal-to-noise ratios
+ interpolate between scenarios

## traditional ESM
- computationally expensive 
- sometimes crude assumptions about fundamental physical processes --> significant biases

**ESMs need to simulate the coupled Earth system under forcings outside the observed range

# Existing work

## intercomparison projects
AMIP: Atmospheric Model Intercomparison Project
CMIPs: Coupled Model Intercomparison Projects
## eval packages 
measure and depict consistency between model simulations & observations
- summary statistics derived from these observations

for global ESMs
- PCMDI Metrics Package (Mean climate, variability, modes, extremes)
- ESMValTool (mean climate)

Cons
- focus on comparing against historical observation -- only one possible trajectory
- limited: ML-based climate models use obs as training data -- cannot use for test

for ML
- ClimateBench: 1 climate model emulation
- WeatherBench 2

## eval future projections
how to eval out-of-sample projections - inspired from traditional ESMs

if projections follow physical principles - ie. conservation laws
- mass conservation 
- energy in coupled systems

other physics constraints
- saturation of water vapor allowed before precip

power spectra
- “effective resolution” of some ML-based weather and climate models more coarse -- bc regress to the mean
	- ie. [[Huge ensembles - Design of ensemble weather forecasts using spherical fourier neural operators]] avoid this

covariance: relationship between vars
- ie. heat waves and weaker wind speed
- ie. precip after dry --> heat peaks

feature structure - cyclone tracking

simple tests for specific components
- ie. moist baroclinic wave test - dry dynamical core test case with prescribed topography and zero radiative forcing
	- no presently available ML-based ESM supports arbitrary, prescribed topography

test causality (not tested in traditional ESMs because encoded directly)
- ie. propagation of local perturbation at the scale of a single grid point, should be limited according to physics principles
- some tests used on Pangu Weather (Dynamical Tests of a Deep Learning Weather Prediction Model: https://journals.ametsoc.org/view/journals/aies/3/3/AIES-D-23-0090.1.xml)

